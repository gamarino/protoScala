cmake_minimum_required(VERSION 3.20)
project(protoScala VERSION 0.6.6 LANGUAGES CXX)

# Default to RelWithDebInfo so casual builds are not -O0 (protoST convention).
# Override with -DCMAKE_BUILD_TYPE=Release for a stripped -O3.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING "Build type" FORCE)
    set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS
        Debug Release RelWithDebInfo MinSizeRel)
endif()

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include(GNUInstallDirs)

# Compiler and platform differences, gathered here so the targets below read the
# same on every platform.  Outside Windows these are the flags and libraries the
# build always used.
option(PROTOSCALA_MSVC_WARNINGS_AS_ERRORS
    "Build protoScala's own targets with /WX (MSVC only; CI turns it on)" OFF)
if(MSVC)
    # Sources are UTF-8; large generated tables need /bigobj.
    add_compile_options(/utf-8 /bigobj)
    # /W3 on protoScala's own targets (protoIO and GoogleTest keep their own).
    # getenv, strerror and the POSIX names read/write/close are used as the C
    # and POSIX standards define them, so MSVC's "deprecated, use the _s
    # variant" advice (C4996) is turned off rather than followed.
    set(PROTOSCALA_WARNINGS /W3 /D_CRT_SECURE_NO_WARNINGS /D_CRT_NONSTDC_NO_DEPRECATE)
    if(PROTOSCALA_MSVC_WARNINGS_AS_ERRORS)
        list(APPEND PROTOSCALA_WARNINGS /WX)
    endif()
else()
    set(PROTOSCALA_WARNINGS -Wall -Wextra -Wpedantic)
endif()
if(WIN32)
    # Threads come from the C++ runtime; there is no libpthread.
    set(PROTOSCALA_THREAD_LIB "")
    # Windows has no rpath: a program finds its DLLs next to itself, so every
    # executable and DLL of the build goes to one directory.
    if(NOT CMAKE_RUNTIME_OUTPUT_DIRECTORY)
        set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
    endif()
else()
    set(PROTOSCALA_THREAD_LIB pthread)
endif()

# --- protoCore ----------------------------------------------------------------
# Resolution order (Phase I, decision D-I1):
#   1. An installed protoCore CMake package: find_package(protoCore 2.1 CONFIG).
#      The only mode that checks protoCore's version and ABI, and therefore the
#      only mode a distributable package may be built in. Name a prefix with
#      -DPROTO_CORE_PREFIX=<prefix> or -DCMAKE_PREFIX_PATH=<prefix>.
#   2. Developer fallback: the sibling source tree ../protoCore with one of its
#      build directories already populated (same logic as protoST and
#      protoClojure). Used only when no installed package was found and no
#      prefix was named; refused by -DPROTOCORE_REQUIRE_PACKAGE=ON.
#
# The floor is 2.6.1, and three independent requirements set it. The lowest is
# ProtoMPSCQueue, which protoScala's actor mailbox is built on and protoCore
# gained in 2.1.0 (PROTOSCALA_PMQ_MIN_PROTOCORE below). The next is the ABI:
# PROTOCORE_ABI_SOVERSION went 2 -> 3 in protoCore 2.2.0, and the assertion
# further down this file is a hard error, so 2.1.0 CANNOT build this tree. The
# binding one is thread creation from a worker: the actor pool grows while
# workers block in I/O (ActorScheduler::enterBlocking), which creates a thread
# from a worker thread, and before protoCore 2.6.1 ProtoSpace::newThread did
# that by replacing the space's main context with a temporary one, so the main
# program's roots stopped being scanned and its values could be freed. 2.6.1 is
# an API- and ABI-compatible fix (SOVERSION stays 3), so the check is on the
# version.
#
# It said 2.1.0 until 2026-09-27, which made the diagnostics actively misleading:
# a configure failure told the reader to "install protoCore 2.1.0 or newer", and
# doing exactly that produced the SOVERSION FATAL_ERROR instead of a build. An
# error message that names an unusable version is worse than no message. The
# floor also travels into the DEB's Depends, for the same reasons.
#
# The ceiling is the next major, because protoCore's major version and its
# soname move together.
# 2.7.0: the Windows port spells protoCore's 64-bit integers
# proto::proto_long / proto_ulong, which first exist there.
# 2.9.0 on Windows: ProtoSpace::setThreadStackBytes is honoured there from 2.9.0
# on, and without it the actor workers -- which run every actor and Future body
# -- would get Windows' 1 MiB default stack instead of the evaluator's 32 MiB
# (src/runtime/StackGuard.cpp). It is also the release whose DLL carries its
# ABI version in its name (protoCore-3.dll).
# 2.11.0, the floor on every platform since 2026-10-03: a constructor stores
# its parameter fields as one write group with ProtoObject::setAttributes
# (STORE_FIELDS_IF_NEW), which first exists there.
# 3.0.0: methods receive their arguments as ProtoArguments /
# ProtoKeywordArguments descriptors (protoCore docs/CALLING_CONVENTION.md).
# 3.4.0: SOVERSION 5, ProtoContext::pendingRoot removed (ProtoContext's layout
# changed). A rebuild, no source change, but a binary built against 3.4.0
# headers does not load with an older libprotoCore, nor the reverse.
# 3.5.0 keeps SOVERSION 5; it changed ProtoSet and ProtoMultiset, which
# protoScala does not use, so the floor stays 3.4.0.
# 3.6.0 keeps SOVERSION 5; ProtoList became an RRB tree.
# 3.6.1: the floor. It keeps SOVERSION 5 and first releases ProtoShape + 4x6^d
# attribute indirection and ProtoObject::newClone, which
# ExecutionEngine::makeClass / instantiate use to clone class instance templates.
# A 3.6.0 library fails to build (undeclared newClone).
set(PROTOCORE_MIN_VERSION      "3.6.1")
set(PROTOCORE_MIN_VERSION_FULL "3.6.1")
set(PROTOCORE_NEXT_MAJOR       "4.0.0")
set(PROTOCORE_ABI_SOVERSION    "5")
# The protoCore release that introduced ProtoMPSCQueue. Kept separate from the
# floor above so the two can be reasoned about independently.
set(PROTOSCALA_PMQ_MIN_PROTOCORE "2.1.0")
# Phase 6 Task 10 / Track Y: the two-runtime interop tests. ON by default since
# Track Y, because `import st.<module>` WORKS and this is the only place it is
# tested — an interop claim nobody runs is a claim nobody keeps. It still links a
# SIBLING repository's build output into a test executable, so it is built only
# when protoST is actually found beside this tree (tests/unit/CMakeLists.txt
# reports it either way) and never into the shipped binary; set it to OFF to
# build protoScala's suite with no reference to another tree's build state. See
# docs/STATUS.md under R5 and docs/INTEROP.md §6.
option(PROTOSCALA_PROTOST_INTEROP
    "Build umd/protost-interop, which links protoST into a test executable (R5)" ON)
option(PROTOCORE_REQUIRE_PACKAGE
    "Require an installed protoCore CMake package; never fall back to ../protoCore" OFF)

# Sanitizer builds. protoScala had no sanitizer option at all until this point,
# which is why the actors' ThreadSanitizer run stayed a declared-unproven item
# from Phase 5 onwards (protoCore/docs/FIELD-NOTES.md records the gap).
#
# A sanitizer build is only meaningful when protoCore is built with the SAME
# sanitizer: TSan cannot see into an uninstrumented shared library, and mixing
# an instrumented executable with an uninstrumented libprotoCore.so produces
# both false negatives (missed races inside protoCore) and false positives
# (unannotated synchronisation read as a data race). Point the build at a
# matching protoCore with
#   -DPROTOCORE_LIBRARY=<tsan-build>/libprotoCore.so
#
# Usage:
#   cmake -B build_tsan -S . -DPROTOSCALA_SANITIZER=thread \
#         -DPROTOCORE_LIBRARY=/path/to/protoCore-tsan/libprotoCore.so
#
# On kernels where vm.mmap_rnd_bits exceeds what TSan's shadow mapping
# tolerates, run the binary under `setarch -R` (ASLR off). Raising
# vm.mmap_rnd_bits needs root; `setarch -R` does not.
set(PROTOSCALA_SANITIZER "" CACHE STRING
    "Build with a sanitizer: thread, address, undefined, or empty for none")
set_property(CACHE PROTOSCALA_SANITIZER PROPERTY STRINGS
    "" thread address undefined)

if(PROTOSCALA_SANITIZER)
    set(_ps_san_allowed thread address undefined)
    if(NOT PROTOSCALA_SANITIZER IN_LIST _ps_san_allowed)
        message(FATAL_ERROR
            "PROTOSCALA_SANITIZER must be one of: ${_ps_san_allowed} "
            "(got '${PROTOSCALA_SANITIZER}').")
    endif()
    # -g so every warning carries a resolvable frame, and a preserved frame
    # pointer so the stacks are not truncated at -O2.
    add_compile_options(-fsanitize=${PROTOSCALA_SANITIZER} -g
                        -fno-omit-frame-pointer)
    add_link_options(-fsanitize=${PROTOSCALA_SANITIZER})
    message(STATUS
        "protoScala: ${PROTOSCALA_SANITIZER} sanitizer ON -- protoCore MUST be "
        "built with -fsanitize=${PROTOSCALA_SANITIZER} too, or the run reports "
        "both false negatives and false positives")
endif()

if(DEFINED PROTO_CORE_PREFIX)
    list(APPEND CMAKE_PREFIX_PATH "${PROTO_CORE_PREFIX}")
endif()

find_package(protoCore ${PROTOCORE_MIN_VERSION} QUIET CONFIG)

if(protoCore_FOUND)
    if(NOT protoCore_SOVERSION STREQUAL PROTOCORE_ABI_SOVERSION)
        message(FATAL_ERROR
            "protoCore package at ${protoCore_DIR} declares SOVERSION "
            "${protoCore_SOVERSION}; protoScala is built against SOVERSION "
            "${PROTOCORE_ABI_SOVERSION}. Install a matching protoCore.")
    endif()
    set(PROTOCORE_LIBRARY protoCore::protoCore)
    set(PROTOCORE_INCLUDE_DIRS "${protoCore_INCLUDE_DIR}")
    # protoCore exports its conformance archive as protoCore::protoCoreConformance;
    # the old name is kept for packages that may still use it.
    if(TARGET protoCore::protoCoreConformance)
        set(PROTOCORE_CONFORMANCE_LIBRARY protoCore::protoCoreConformance)
    elseif(TARGET protoCore::conformance)
        set(PROTOCORE_CONFORMANCE_LIBRARY protoCore::conformance)
    endif()
    set(PROTOCORE_EFFECTIVE_VERSION "${protoCore_VERSION}")
    message(STATUS "protoScala: installed protoCore ${protoCore_VERSION} "
                   "(SOVERSION ${protoCore_SOVERSION}) from ${protoCore_DIR}")
else()
    set(_protoCore_where "")
    if(DEFINED PROTO_CORE_PREFIX)
        set(_protoCore_where " under ${PROTO_CORE_PREFIX}")
    endif()
    if(DEFINED PROTO_CORE_PREFIX OR PROTOCORE_REQUIRE_PACKAGE)
        message(FATAL_ERROR
            "No protoCore >= ${PROTOCORE_MIN_VERSION_FULL} CMake package was "
            "found${_protoCore_where}.\n"
            "  A prefix holding only libprotoCore and protoCore.h is no longer "
            "accepted: without lib/cmake/protoCore/protoCoreConfig.cmake there "
            "is no way to tell protoCore 1.x from 2.x, nor 2.0 from the 2.1 "
            "that provides the ProtoMPSCQueue protoScala's actor mailbox is "
            "built on. Install protoCore ${PROTOCORE_MIN_VERSION_FULL} or "
            "later:\n"
            "    cmake -S ../protoCore -B ../protoCore/build_release "
            "-DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=<prefix>\n"
            "    cmake --build ../protoCore/build_release --target protoCore\n"
            "    cmake --install ../protoCore/build_release\n"
            "  (a full install, not --component protoCore: the exported "
            "protoCore::protoCoreConformance target's .a lives in a different "
            "component, and a component-scoped install leaves find_package "
            "broken for every consumer.)")
    endif()
    unset(_protoCore_where)
    message(WARNING
        "protoScala: no installed protoCore package found; using the developer "
        "build in ../protoCore. This mode performs no package version check "
        "and must not be used to produce a distributable package (configure "
        "with -DPROTOCORE_REQUIRE_PACKAGE=ON to forbid it).")
    set(PROTOCORE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../protoCore)
    find_library(PROTOCORE_LIBRARY NAMES protoCore
        PATHS ${PROTOCORE_DIR}/build_release ${PROTOCORE_DIR}/build ${PROTOCORE_DIR}/build_check
        NO_DEFAULT_PATH)
    if(NOT PROTOCORE_LIBRARY)
        message(FATAL_ERROR
            "protoCore shared library not found. Build it first:\n"
            "  cd ${PROTOCORE_DIR} && cmake -B build_release -S . && cmake --build build_release --target protoCore")
    endif()
    get_filename_component(PROTOCORE_LIB_DIR "${PROTOCORE_LIBRARY}" DIRECTORY)
    if(APPLE)
        set(_protoCore_abi_file "${PROTOCORE_LIB_DIR}/libprotoCore.${PROTOCORE_ABI_SOVERSION}.dylib")
    else()
        set(_protoCore_abi_file "${PROTOCORE_LIB_DIR}/libprotoCore.so.${PROTOCORE_ABI_SOVERSION}")
    endif()
    if(NOT EXISTS "${_protoCore_abi_file}")
        message(FATAL_ERROR
            "The protoCore build in ${PROTOCORE_LIB_DIR} does not provide "
            "${_protoCore_abi_file}, so it is not SOVERSION "
            "${PROTOCORE_ABI_SOVERSION}. Rebuild ../protoCore from clean.")
    endif()
    unset(_protoCore_abi_file)
    # The developer tree has no version to check; probe for the newest API the
    # sources use instead (ProtoObject::newClone, first released in protoCore 3.6.1).
    file(STRINGS "${PROTOCORE_DIR}/headers/protoCore.h" _protoCore_newClone
         REGEX "newClone\\(")
    if(NOT _protoCore_newClone)
        message(FATAL_ERROR
            "The protoCore tree in ${PROTOCORE_DIR} predates "
            "ProtoObject::newClone (protoCore 3.6.1); protoScala needs "
            "protoCore ${PROTOCORE_MIN_VERSION_FULL} or later. Update and rebuild it.")
    endif()
    unset(_protoCore_newClone)
    set(PROTOCORE_INCLUDE_DIRS ${PROTOCORE_DIR} ${PROTOCORE_DIR}/headers)
    # protoCore's embedder conformance suite (P4): a static archive beside
    # libprotoCore in the same build tree.  Optional, so a protoCore older than
    # 2.3 simply does not build the conformance target here.
    find_library(PROTOCORE_CONFORMANCE_LIBRARY NAMES protoCoreConformance
        PATHS ${PROTOCORE_LIB_DIR}/conformance ${PROTOCORE_LIB_DIR}
        NO_DEFAULT_PATH)
    set(CMAKE_BUILD_RPATH "${PROTOCORE_LIB_DIR}")
    set(CMAKE_BUILD_RPATH_USE_LINK_PATH TRUE)

    # The sibling tree declares no package version, so read it from its
    # project() call. This is the developer-mode equivalent of the version the
    # package config reports, and it is what selects the actor mailbox backend
    # below -- a substring search for "newMPSCQueue" in whichever protoCore.h
    # happened to be found would let the discovery mode silently decide which
    # mailbox implementation is compiled in.
    file(STRINGS "${PROTOCORE_DIR}/CMakeLists.txt" _protoCore_version_lines
        REGEX "^[ \t]*VERSION[ \t]+[0-9]+\\.[0-9]+\\.[0-9]+[ \t]*$")
    list(GET _protoCore_version_lines 0 _protoCore_version_line)
    string(REGEX MATCH "[0-9]+\\.[0-9]+\\.[0-9]+"
        PROTOCORE_EFFECTIVE_VERSION "${_protoCore_version_line}")
    unset(_protoCore_version_lines)
    unset(_protoCore_version_line)
    if(NOT PROTOCORE_EFFECTIVE_VERSION)
        message(FATAL_ERROR
            "Could not read protoCore's version from "
            "${PROTOCORE_DIR}/CMakeLists.txt. Install protoCore "
            "${PROTOCORE_MIN_VERSION_FULL} and build against the package "
            "instead (-DPROTO_CORE_PREFIX=<prefix>).")
    endif()
    if(PROTOCORE_EFFECTIVE_VERSION VERSION_LESS PROTOCORE_MIN_VERSION_FULL)
        message(FATAL_ERROR
            "The sibling protoCore at ${PROTOCORE_DIR} is "
            "${PROTOCORE_EFFECTIVE_VERSION}; protoScala requires "
            "${PROTOCORE_MIN_VERSION_FULL} or later. Several requirements set "
            "that floor (the comment above PROTOCORE_MIN_VERSION in "
            "CMakeLists.txt lists them); the binding one is "
            "PROTOCORE_ABI_SOVERSION ${PROTOCORE_ABI_SOVERSION}, which protoCore "
            "first ships in 3.4.0; 3.6.1 added ProtoObject::newClone.")
    endif()
    message(STATUS "protoScala: sibling protoCore ${PROTOCORE_EFFECTIVE_VERSION} "
                   "from ${PROTOCORE_LIB_DIR}")
endif()

include_directories(${PROTOCORE_INCLUDE_DIRS} src include ${CMAKE_CURRENT_BINARY_DIR}/generated)

# --- One C++ runtime per process (MSVC) ----------------------------------------
# A Debug build links the debug C++ runtime (/MDd) and a Release build the
# release one (/MD). protoScala.dll and protoCore-<n>.dll exchange std::string
# and C++ exceptions, so the two must be built against the same one: mixing
# them links, and then fails at run time in ways that do not point here. When
# protoCore's package holds no configuration of the kind this build is, CMake
# would silently pick the other one, so that is refused here.
if(MSVC AND TARGET protoCore::protoCore AND NOT CMAKE_CONFIGURATION_TYPES)
    get_target_property(_pc_configs protoCore::protoCore IMPORTED_CONFIGURATIONS)
    string(TOUPPER "${CMAKE_BUILD_TYPE}" _ps_config)
    set(_pc_has_debug FALSE)
    set(_pc_has_release FALSE)
    foreach(_pc_config IN LISTS _pc_configs)
        if(_pc_config STREQUAL "DEBUG")
            set(_pc_has_debug TRUE)
        else()
            set(_pc_has_release TRUE)
        endif()
    endforeach()
    if(_ps_config STREQUAL "DEBUG" AND _pc_configs AND NOT _pc_has_debug)
        message(FATAL_ERROR
            "protoScala is configured as Debug (debug C++ runtime, /MDd), but the protoCore "
            "package at ${protoCore_DIR} holds only ${_pc_configs} builds (release runtime, "
            "/MD). Build and install protoCore with -DCMAKE_BUILD_TYPE=Debug, or configure "
            "protoScala as Release or RelWithDebInfo.")
    elseif(NOT _ps_config STREQUAL "DEBUG" AND _pc_configs AND NOT _pc_has_release)
        message(FATAL_ERROR
            "protoScala is configured as ${CMAKE_BUILD_TYPE} (release C++ runtime, /MD), but "
            "the protoCore package at ${protoCore_DIR} holds only a Debug build (/MDd). "
            "Build and install protoCore as Release, or configure protoScala as Debug.")
    endif()
    unset(_pc_configs)
    unset(_ps_config)
    unset(_pc_has_debug)
    unset(_pc_has_release)
endif()

# --- The published ABI of libprotoScala.so (Phase 7 D3) -------------------------
# One shared library, one installed header. PROTOSCALA_ABI_SOVERSION moves when
# include/protoScala/GeneratedModule.h changes INCOMPATIBLY, and only then: a
# module built against one soversion and loaded against another must fail with a
# version message rather than with an undefined symbol.
set(PROTOSCALA_ABI_SOVERSION "1")

# --- protoIO: files, processes, TCP, UDP, TLS and HTTP (IoPrimitives.cpp) ------
# protoIO is the POSIX I/O layer the protoCore runtimes share. It is a STATIC
# library linked into libprotoScala.so, so the package gains no dependency on
# protoIO itself -- only on OpenSSL, which protoIO's exported target names as a
# PUBLIC link dependency and dpkg-shlibdeps then records. Resolution order, the
# same as for protoCore: an installed CMake package (the protoio-dev deb, or any
# prefix named with -DCMAKE_PREFIX_PATH, or a build tree named with
# -DprotoIO_DIR), else the sibling source tree ../protoIO built as part of this
# one.
# 0.2.3 is the floor: readBufferedLine, which Socket.readLine uses to take a
# line already in protoIO's read-ahead buffer without leaving the
# collector's quorum (IoPrimitives.cpp). 0.2.2 brought process::run with RunOptions, crash codes as 128 + signal on
# Windows as on POSIX, event-based waits, open files that can be deleted or
# renamed, the Windows certificate store for TLS, and a listener on both IPv4
# and IPv6 when no host is named.
# 0.8.0 is the floor (0.7.0 since protoScala 0.6.6), although protoScala calls
# no API newer than 0.2.3: protoIO's package is SameMinorVersion-compatible, so
# a request for an older minor refuses every newer package, and protoST
# 0.18.0 -- linked into the same test executable by umd/protost-interop --
# requires 0.8.x. Asking for 0.8.0 lets both link the one protoIO archive CI
# builds, and lets an installed protoio-dev 0.8 be found at all.
set(PROTOSCALA_PROTOIO_MIN_VERSION "0.8.0")
find_package(protoIO ${PROTOSCALA_PROTOIO_MIN_VERSION} CONFIG QUIET)
if(protoIO_FOUND)
    message(STATUS "protoScala: installed protoIO ${protoIO_VERSION} from ${protoIO_DIR}")
elseif(EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../protoIO/CMakeLists.txt")
    message(STATUS "protoScala: no installed protoIO package found; building the sibling ../protoIO")
    add_subdirectory("${CMAKE_CURRENT_SOURCE_DIR}/../protoIO"
                     "${CMAKE_CURRENT_BINARY_DIR}/_protoIO" EXCLUDE_FROM_ALL)
    # The sibling tree is checked against the same floor a package is.
    get_directory_property(_protoIO_version
        DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/../protoIO" DEFINITION PROJECT_VERSION)
    if(_protoIO_version VERSION_LESS PROTOSCALA_PROTOIO_MIN_VERSION)
        message(FATAL_ERROR
            "The sibling protoIO at ${CMAKE_CURRENT_SOURCE_DIR}/../protoIO is "
            "${_protoIO_version}; protoScala requires ${PROTOSCALA_PROTOIO_MIN_VERSION} or later.")
    endif()
    unset(_protoIO_version)
else()
    message(FATAL_ERROR
        "protoIO ${PROTOSCALA_PROTOIO_MIN_VERSION} or later not found: install protoio-dev (or name a prefix with "
        "-DCMAKE_PREFIX_PATH / -DprotoIO_DIR), or check out "
        "https://github.com/gamarino/protoIO as ../protoIO")
endif()

# --- readline (interactive REPL) -------------------------------------------------
find_library(READLINE_LIBRARY NAMES readline)
find_path(READLINE_INCLUDE_DIR NAMES readline/readline.h)
if(WIN32 AND (NOT READLINE_LIBRARY OR NOT READLINE_INCLUDE_DIR))
    # The Windows console edits the line and keeps a history itself, so the
    # REPL reads plain lines there (src/repl/Repl.cpp, PROTOSCALA_NO_READLINE).
    message(STATUS "protoScala: no readline; the REPL uses the console's own line editing")
    set(PROTOSCALA_NO_READLINE ON)
    set(READLINE_LIBRARY "")
    set(READLINE_INCLUDE_DIR "")
elseif(NOT READLINE_LIBRARY OR NOT READLINE_INCLUDE_DIR)
    message(FATAL_ERROR
        "libreadline not found. Install it (Debian/Ubuntu: libreadline-dev; "
        "Fedora/RHEL: readline-devel; macOS: brew install readline).")
endif()

# --- Version header -------------------------------------------------------------
configure_file(src/support/Version.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/generated/protoScala/Version.h @ONLY)

# --- Prelude (lib/prelude.scala, embedded in the binary) -------------------------
file(READ "${CMAKE_CURRENT_SOURCE_DIR}/lib/prelude.scala" PROTOSCALA_PRELUDE_SOURCE)
string(FIND "${PROTOSCALA_PRELUDE_SOURCE}" ")proto_prelude" PROTOSCALA_PRELUDE_DELIMITER)
if(NOT PROTOSCALA_PRELUDE_DELIMITER EQUAL -1)
    message(FATAL_ERROR "lib/prelude.scala must not contain the raw-string delimiter")
endif()
if(MSVC)
    # MSVC caps a string literal at 64 KiB, so there the prelude is embedded as
    # a byte array (with the same bytes, hence the same hash).
    file(READ "${CMAKE_CURRENT_SOURCE_DIR}/lib/prelude.scala" PROTOSCALA_PRELUDE_HEX HEX)
    string(REGEX REPLACE "([0-9a-f][0-9a-f])" "0x\\1," PROTOSCALA_PRELUDE_BYTES
        "${PROTOSCALA_PRELUDE_HEX}")
    configure_file(src/support/PreludeSourceBytes.cpp.in
        ${CMAKE_CURRENT_BINARY_DIR}/generated/PreludeSource.cpp @ONLY)
else()
    configure_file(src/support/PreludeSource.cpp.in
        ${CMAKE_CURRENT_BINARY_DIR}/generated/PreludeSource.cpp @ONLY)
endif()
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/lib/prelude.scala")

# --- Support library ------------------------------------------------------------
# Shared by every later library (frontend, compiler, runtime, repl). Phase 1
# adds protoscala_frontend, protoscala_compiler, protoscala_runtime and
# protoscala_repl next to it (docs/DESIGN.md §3.1).
# The native stack guard (src/runtime/StackGuard.cpp) lives here too: the
# parser, the desugarer and the compiler check it as well as the VM.
add_library(protoscala_support OBJECT
    src/support/Version.cpp
    src/support/FormatSpec.cpp
    src/support/BuiltinNames.cpp
    src/runtime/StackGuard.cpp
)
target_link_libraries(protoscala_support PUBLIC ${PROTOCORE_LIBRARY} ${PROTOSCALA_THREAD_LIB})
target_compile_options(protoscala_support PRIVATE ${PROTOSCALA_WARNINGS})
set_property(TARGET protoscala_support PROPERTY POSITION_INDEPENDENT_CODE ON)

# --- Frontend: lexer (with offside rule), parser, AST, desugar ------------------
add_library(protoscala_frontend OBJECT
    src/frontend/Lexer.cpp
    src/frontend/Layout.cpp
    src/frontend/AST.cpp
    src/frontend/Parser.cpp
    src/frontend/Desugar.cpp
    src/frontend/Linearizer.cpp
)
target_link_libraries(protoscala_frontend PUBLIC protoscala_support)
target_compile_options(protoscala_frontend PRIVATE ${PROTOSCALA_WARNINGS})
set_property(TARGET protoscala_frontend PROPERTY POSITION_INDEPENDENT_CODE ON)

# --- Compiler: opcodes, bytecode modules, AST -> bytecode ------------------------
add_library(protoscala_compiler OBJECT
    src/compiler/BytecodeModule.cpp
    src/compiler/ClassInfo.cpp
    src/compiler/Compiler.cpp
    src/compiler/CompilePatterns.cpp
    src/compiler/CompileTailRec.cpp
    src/compiler/CompileTemplates.cpp
    src/compiler/CppTables.cpp
)
target_link_libraries(protoscala_compiler PUBLIC protoscala_frontend protoscala_support)
target_compile_options(protoscala_compiler PRIVATE ${PROTOSCALA_WARNINGS})
set_property(TARGET protoscala_compiler PROPERTY POSITION_INDEPENDENT_CODE ON)

# --- The precompiled prelude image (a build product, not a cache) ----------------
# protoscala-precompile compiles lib/prelude.scala on the BUILD host and writes
# generated/PreludeImage.cpp: static tables that src/runtime/PreludeImage.cpp
# walks. The custom command DEPENDS on the prelude, so the image is regenerated
# whenever the source changes and can never be stale -- there is no cache
# directory, no mtime comparison and nothing a user can invalidate.
#
# Cross-compiling cannot run a host tool, so the image is simply absent and the
# binary compiles the embedded source, exactly as 0.5.0 does.
#
# protoscala-precompile is deliberately NOT installed: install(TARGETS) names
# only protoscala, and shipping a build tool would ship a binary no user runs.
if(NOT CMAKE_CROSSCOMPILING)
    add_executable(protoscala-precompile src/tools/PrecompileMain.cpp)
    # Every OBJECT library it needs is named explicitly: CMake adds the object
    # files of a DIRECT object-library dependency, and does not reliably add
    # those of a transitive one, so relying on protoscala_compiler's PUBLIC link
    # to protoscala_frontend leaves the frontend's symbols undefined.
    target_link_libraries(protoscala-precompile PRIVATE protoscala_compiler
        protoscala_frontend protoscala_support)
    target_include_directories(protoscala-precompile PRIVATE src)
    target_compile_options(protoscala-precompile PRIVATE ${PROTOSCALA_WARNINGS})
    set(PROTOSCALA_PRELUDE_IMAGE "${CMAKE_CURRENT_BINARY_DIR}/generated/PreludeImage.cpp")
    add_custom_command(
        OUTPUT  "${PROTOSCALA_PRELUDE_IMAGE}"
        COMMAND protoscala-precompile
                "${CMAKE_CURRENT_SOURCE_DIR}/lib/prelude.scala"
                "${PROTOSCALA_PRELUDE_IMAGE}"
        DEPENDS protoscala-precompile "${CMAKE_CURRENT_SOURCE_DIR}/lib/prelude.scala"
        COMMENT "Precompiling lib/prelude.scala into the prelude image")
else()
    message(STATUS "protoScala: cross-compiling, so the prelude is compiled at start-up")
endif()

# --- Runtime: VM, values, primitives (the stack guard is in support) -----------
add_library(protoscala_runtime OBJECT
    src/runtime/Runtime.cpp
    src/runtime/Values.cpp
    src/runtime/Format.cpp
    src/runtime/ExecutionEngine.cpp
    src/runtime/CallerSlots.cpp
    src/runtime/Debugger.cpp
    src/runtime/Primitives.cpp
    src/runtime/ProductPrimitives.cpp
    src/runtime/CollectionPrimitives.cpp
    src/runtime/ActorPrimitives.cpp
    src/runtime/FilePrimitives.cpp
    src/runtime/IoPrimitives.cpp
    src/runtime/HttpPrimitives.cpp
    src/runtime/ActorScheduler.cpp
    src/runtime/Futures.cpp
    src/runtime/ErrorFactory.cpp
    src/runtime/Mailbox.cpp
    src/runtime/Prelude.cpp
    src/runtime/PreludeImage.cpp
    src/umd/ScalaModuleProvider.cpp
    src/umd/CompiledModuleProvider.cpp
    src/umd/ProviderPlugins.cpp
    src/runtime/GeneratedSupport.cpp
    ${CMAKE_CURRENT_BINARY_DIR}/generated/PreludeSource.cpp
)
target_link_libraries(protoscala_runtime PUBLIC protoscala_compiler protoscala_support
    ${PROTOCORE_LIBRARY} ${PROTOSCALA_THREAD_LIB} protoIO::protoio)
target_compile_options(protoscala_runtime PRIVATE ${PROTOSCALA_WARNINGS})
set_property(TARGET protoscala_runtime PROPERTY POSITION_INDEPENDENT_CODE ON)
# Provider plug-ins are dlopen'd (src/umd/ProviderPlugins.cpp); the installed
# directory is baked in so a relocated install finds its own.
target_link_libraries(protoscala_runtime PUBLIC ${CMAKE_DL_LIBS})
target_compile_definitions(protoscala_runtime
    PRIVATE PROTOSCALA_INSTALL_LIBDIR="${CMAKE_INSTALL_LIBDIR}")
if(NOT CMAKE_CROSSCOMPILING)
    target_sources(protoscala_runtime PRIVATE "${PROTOSCALA_PRELUDE_IMAGE}")
    target_compile_definitions(protoscala_runtime PUBLIC PROTOSCALA_HAVE_PRELUDE_IMAGE)
endif()

# --- Actor mailbox backend (DESIGN §8.2, docs/platform/PMQ-SPEC.md) --------------
# Selected by the protoCore *version*, never by grepping protoCore.h for the
# substring "newMPSCQueue". The old probe read whichever header the discovery
# happened to find first, so which mailbox implementation was compiled in
# depended on the discovery mode: an installed protoCore 2.1 and a sibling
# source tree could disagree, silently. ProtoMPSCQueue arrived in protoCore
# 2.1.0, the version this repository's floor already requires, so with a
# conforming protoCore the queue is always selected; the CAS'd ProtoList seam
# (src/runtime/Mailbox.cpp) stays in place for a build against an older
# protoCore, which only the developer fallback can produce.
if(PROTOCORE_EFFECTIVE_VERSION VERSION_GREATER_EQUAL PROTOSCALA_PMQ_MIN_PROTOCORE)
    message(STATUS "protoScala: actor mailboxes on protoCore ProtoMPSCQueue "
                   "(protoCore ${PROTOCORE_EFFECTIVE_VERSION})")
    target_compile_definitions(protoscala_runtime PUBLIC PROTOSCALA_HAS_PMQ=1)
else()
    message(STATUS "protoScala: protoCore ${PROTOCORE_EFFECTIVE_VERSION} is older "
                   "than ${PROTOSCALA_PMQ_MIN_PROTOCORE} -- actor mailboxes fall "
                   "back to a CAS'd ProtoList")
endif()

# --- REPL and session (script runner + interactive loop share Session) -----------
add_library(protoscala_repl OBJECT
    src/repl/Session.cpp
    src/repl/ModuleTable.cpp
    src/repl/Repl.cpp
)
target_link_libraries(protoscala_repl PUBLIC protoscala_runtime protoscala_compiler
    protoscala_frontend protoscala_support)
target_include_directories(protoscala_repl PRIVATE "${READLINE_INCLUDE_DIR}")
# PUBLIC, not PRIVATE: protoscala_repl is an OBJECT library, and an OBJECT
# library does not propagate a PRIVATE link library to whoever performs the
# final link, so readline would be an undefined symbol in libprotoScala.so.
if(PROTOSCALA_NO_READLINE)
    target_compile_definitions(protoscala_repl PRIVATE PROTOSCALA_NO_READLINE)
else()
    target_link_libraries(protoscala_repl PUBLIC "${READLINE_LIBRARY}")
endif()
target_compile_options(protoscala_repl PRIVATE ${PROTOSCALA_WARNINGS})
set_property(TARGET protoscala_repl PROPERTY POSITION_INDEPENDENT_CODE ON)

# --- The debug adapter (`protoscala --dap`, docs/debugging.md) ------------------
# nlohmann/json frames the Debug Adapter Protocol's messages. Header-only and used
# by these sources alone: its own CMake project is not configured (SOURCE_SUBDIR
# names a directory that does not exist), so nothing of it is built or installed.
include(FetchContent)
FetchContent_Declare(
    nlohmann_json
    URL https://github.com/nlohmann/json/releases/download/v3.11.3/json.tar.xz
    URL_HASH SHA256=d6c65aca6b1ed68e7a182f4757257b107ae403032760ed6ef121c9d55e81757d
    SOURCE_SUBDIR no-cmake-project
)
FetchContent_MakeAvailable(nlohmann_json)
add_library(protoscala_dap OBJECT
    src/dap/DapServer.cpp
    src/dap/DapStdio.cpp
    src/dap/DapTransport.cpp
)
target_include_directories(protoscala_dap PRIVATE "${nlohmann_json_SOURCE_DIR}/single_include")
target_link_libraries(protoscala_dap PUBLIC protoscala_repl)
target_compile_options(protoscala_dap PRIVATE ${PROTOSCALA_WARNINGS})
set_property(TARGET protoscala_dap PROPERTY POSITION_INDEPENDENT_CODE ON)

# --- libprotoScala.so: the runtime a generated module links against -------------
# Phase 7 D3. The five libraries above are OBJECT libraries and are combined into
# ONE shared library, so the internal structure is unchanged and only the final
# link differs. The alternatives were rejected in the plan's Task 0: linking the
# static libraries into every module would give each .so a private prelude image,
# private prototypes and a private ProtoSpace registration -- the host's `List`
# would not be the module's `List`, which is a correctness problem and not a size
# one; and resolving a module's undefined symbols from the host executable would
# leave the ABI as bare C++ mangling with no version marker, loadable only by the
# `protoscala` binary.
add_library(protoScala SHARED
    src/runtime/AbiVersion.cpp
)
target_link_libraries(protoScala
    PRIVATE protoscala_dap protoscala_repl protoscala_runtime protoscala_compiler
            protoscala_frontend protoscala_support
    PUBLIC  ${PROTOCORE_LIBRARY} ${PROTOSCALA_THREAD_LIB} ${CMAKE_DL_LIBS})
target_include_directories(protoScala
    PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
           $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
    PRIVATE src)
# protoIO is linked in statically and stays an implementation detail of the
# library: its symbols are not exported, so they are not part of the ABI a
# generated module sees, and a process that links another copy of protoIO (the
# protoST interop test does) keeps two independent copies instead of silently
# interposing one on the other.
if(UNIX AND NOT APPLE)
    target_link_options(protoScala PRIVATE "LINKER:--exclude-libs,libprotoio.a")
endif()
if(WIN32)
    # No __declspec annotations in the sources: export every symbol, as ELF does.
    set_target_properties(protoScala PROPERTIES WINDOWS_EXPORT_ALL_SYMBOLS ON)
endif()
set_target_properties(protoScala PROPERTIES
    OUTPUT_NAME protoScala
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROTOSCALA_ABI_SOVERSION}
    PUBLIC_HEADER include/protoScala/GeneratedModule.h)
target_compile_options(protoScala PRIVATE ${PROTOSCALA_WARNINGS})

# Windows finds a DLL next to the program that loads it. Copy the DLLs
# protoScala.dll needs -- protoCore, and OpenSSL through protoIO -- into the
# build's bin/, so protoscala and the tests run in place, and install them next
# to protoscala.exe, so an installation or a ZIP runs on a machine that has
# neither protoCore nor OpenSSL.
if(WIN32)
    set(PROTOSCALA_RUNTIME_DLLS "")
    # protoCore's DLL is whatever file its imported target names (protoCore-5.dll
    # since 3.4.0; the name carries the ABI version since 2.9.0), never a
    # spelled-out file name.
    if(TARGET ${PROTOCORE_LIBRARY})
        list(APPEND PROTOSCALA_RUNTIME_DLLS "$<TARGET_FILE:${PROTOCORE_LIBRARY}>")
    endif()
    # OpenSSL's two DLLs, by the names the found version gives them
    # (libcrypto-3-x64.dll and libssl-3-x64.dll for OpenSSL 3 on x64). A glob
    # would silently ship whatever happened to sit in that directory -- another
    # version's DLLs, or nothing -- so a DLL that is not there fails the
    # configuration instead, and the version found is recorded in the package.
    find_package(OpenSSL REQUIRED)
    string(REGEX MATCH "^[0-9]+" _ps_openssl_major "${OPENSSL_VERSION}")
    if(_ps_openssl_major STREQUAL "1")
        set(_ps_openssl_soversion "1_1")
    else()
        set(_ps_openssl_soversion "${_ps_openssl_major}")
    endif()
    if(CMAKE_SYSTEM_PROCESSOR MATCHES "ARM64|arm64|aarch64")
        set(_ps_openssl_arch "-arm64")
    elseif(CMAKE_SIZEOF_VOID_P EQUAL 8)
        set(_ps_openssl_arch "-x64")
    else()
        set(_ps_openssl_arch "")
    endif()
    get_filename_component(_ps_openssl_root "${OPENSSL_INCLUDE_DIR}/.." ABSOLUTE)
    set(PROTOSCALA_OPENSSL_DLLS "")
    foreach(_ps_openssl_lib crypto ssl)
        set(_ps_dll "lib${_ps_openssl_lib}-${_ps_openssl_soversion}${_ps_openssl_arch}.dll")
        unset(_ps_found CACHE)
        find_file(_ps_found "${_ps_dll}" PATHS "${_ps_openssl_root}/bin" "${_ps_openssl_root}"
                  NO_DEFAULT_PATH)
        if(NOT _ps_found)
            message(FATAL_ERROR
                "OpenSSL ${OPENSSL_VERSION} was found at ${_ps_openssl_root}, but its DLL "
                "${_ps_dll} is not in ${_ps_openssl_root}/bin. protoScala.dll loads it at run "
                "time and the package must ship it: point OPENSSL_ROOT_DIR at a complete "
                "OpenSSL installation (headers, import libraries and bin/*.dll of one version).")
        endif()
        list(APPEND PROTOSCALA_OPENSSL_DLLS "${_ps_found}")
        unset(_ps_found CACHE)
    endforeach()
    # OpenSSL's licence travels with its DLLs (Apache-2.0 for OpenSSL 3).
    file(GLOB PROTOSCALA_OPENSSL_LICENSE
        "${_ps_openssl_root}/[Ll][Ii][Cc][Ee][Nn][SsCc][Ee]*"
        "${_ps_openssl_root}/doc/[Ll][Ii][Cc][Ee][Nn][SsCc][Ee]*")
    if(PROTOSCALA_OPENSSL_LICENSE)
        list(GET PROTOSCALA_OPENSSL_LICENSE 0 PROTOSCALA_OPENSSL_LICENSE)
    elseif(DEFINED PROTOSCALA_OPENSSL_LICENSE_FILE AND EXISTS "${PROTOSCALA_OPENSSL_LICENSE_FILE}")
        set(PROTOSCALA_OPENSSL_LICENSE "${PROTOSCALA_OPENSSL_LICENSE_FILE}")
    else()
        message(FATAL_ERROR
            "OpenSSL's licence file was not found in ${_ps_openssl_root}. The package ships "
            "OpenSSL's DLLs and must ship its licence with them: name the file with "
            "-DPROTOSCALA_OPENSSL_LICENSE_FILE=<path>.")
    endif()
    message(STATUS "protoScala: ships OpenSSL ${OPENSSL_VERSION}: ${PROTOSCALA_OPENSSL_DLLS}")
    set(PROTOSCALA_OPENSSL_VERSION "${OPENSSL_VERSION}")
    unset(_ps_openssl_major)
    unset(_ps_openssl_soversion)
    unset(_ps_openssl_arch)
    unset(_ps_openssl_root)
    unset(_ps_dll)
    list(APPEND PROTOSCALA_RUNTIME_DLLS ${PROTOSCALA_OPENSSL_DLLS})
    # A target every library depends on, not a post-build step of protoScala:
    # the unit tests link the object libraries directly, and are run to list
    # their tests as soon as they are linked.
    add_custom_target(protoscala_runtime_dlls
        COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_RUNTIME_OUTPUT_DIRECTORY}"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different ${PROTOSCALA_RUNTIME_DLLS}
                "${CMAKE_RUNTIME_OUTPUT_DIRECTORY}"
        VERBATIM)
    add_dependencies(protoscala_support protoscala_runtime_dlls)
endif()

# --- protoscala binary ----------------------------------------------------------
add_executable(protoscala
    src/main.cpp
)
if(WIN32)
    # UTF-8 process code page: argv, getenv and paths are UTF-8 as elsewhere.
    target_sources(protoscala PRIVATE src/windows/utf8.manifest)
endif()
target_link_libraries(protoscala PRIVATE protoScala)
target_compile_options(protoscala PRIVATE ${PROTOSCALA_WARNINGS})

# --- protoscalac: the transpiler (Phase 7) --------------------------------------
# It links the shared library, creates a Session (D7) and therefore a ProtoSpace,
# which is the one way it differs from protoscala-precompile. Both the build
# tree's toolchain directories and the installation's are baked in, and the
# executable decides between them by comparing its own directory with
# PROTOSCALAC_BUILD_BINDIR, so a relocated prefix keeps working.
# Lists of directories are separated as PATH is: ';' on Windows, where a drive
# letter holds ':', and ':' elsewhere. (A ';'-joined string is also what a CMake
# list already is, so on Windows the JOINs below change nothing.)
if(WIN32)
    set(_psc_sep ";")
else()
    set(_psc_sep ":")
endif()
list(JOIN PROTOCORE_INCLUDE_DIRS "${_psc_sep}" PROTOSCALAC_PROTOCORE_INCLUDES)
set(PROTOSCALAC_BUILD_INCLUDE_DIRS
    "${CMAKE_CURRENT_SOURCE_DIR}/include${_psc_sep}${PROTOSCALAC_PROTOCORE_INCLUDES}")
# A generated module links protoScala and protoCore, so the build tree's list
# names protoCore's library directory as well as its include directory. With the
# sibling developer tree that is PROTOCORE_LIB_DIR; with an installed package it
# is the package's library directory (on Windows the one holding the import
# library protoCore.lib), which a prefix outside the linker's default search path
# (say ~/opt/proto) does not otherwise supply: every transpiled module then
# failed to link with "cannot find -lprotoCore".
if(DEFINED PROTOCORE_LIB_DIR)
    set(_psc_protocore_libdir "${PROTOCORE_LIB_DIR}")
elseif(DEFINED protoCore_LIB_DIR)
    set(_psc_protocore_libdir "${protoCore_LIB_DIR}")
elseif(TARGET protoCore::protoCore)
    get_target_property(_protoCore_location protoCore::protoCore LOCATION)
    get_filename_component(_psc_protocore_libdir "${_protoCore_location}" DIRECTORY)
endif()
# protoScala's own library in the build tree: libprotoScala.so at the top of the
# tree, and on Windows the import library protoScala.lib, which an archive
# output directory pins to the same place for every generator (a generator
# expression in it keeps a multi-configuration generator from appending a
# per-configuration subdirectory).
if(WIN32)
    set_target_properties(protoScala PROPERTIES ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}$<0:>")
endif()
if(_psc_protocore_libdir)
    set(PROTOSCALAC_BUILD_LIBRARY_DIRS "${CMAKE_BINARY_DIR}${_psc_sep}${_psc_protocore_libdir}")
else()
    set(PROTOSCALAC_BUILD_LIBRARY_DIRS "${CMAKE_BINARY_DIR}")
endif()
set(PROTOSCALAC_INSTALL_INCLUDE_DIRS "../${CMAKE_INSTALL_INCLUDEDIR}")
set(PROTOSCALAC_INSTALL_LIBRARY_DIRS "../${CMAKE_INSTALL_LIBDIR}")
# protoscalac decides between the two sets by comparing its own directory with
# this one. On Windows every executable goes to bin/ (CMAKE_RUNTIME_OUTPUT_DIRECTORY).
if(CMAKE_RUNTIME_OUTPUT_DIRECTORY)
    set(PROTOSCALAC_BUILD_BINDIR "${CMAKE_RUNTIME_OUTPUT_DIRECTORY}")
else()
    set(PROTOSCALAC_BUILD_BINDIR "${CMAKE_BINARY_DIR}")
endif()
# The C++ runtime a module must be compiled for: the one protoScala.dll uses.
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    set(PROTOSCALAC_MSVC_RUNTIME "/MDd")
else()
    set(PROTOSCALAC_MSVC_RUNTIME "/MD")
endif()
unset(_psc_sep)
unset(_psc_protocore_libdir)
configure_file(src/compiler/protoscalac_paths.h.in generated/protoscalac_paths.h @ONLY)

add_executable(protoscalac
    src/compiler/TranspilerMain.cpp
    src/compiler/CppEmitter.cpp
)
if(WIN32)
    target_sources(protoscalac PRIVATE src/windows/utf8.manifest)
endif()
target_link_libraries(protoscalac PRIVATE protoScala)
target_include_directories(protoscalac PRIVATE src "${CMAKE_CURRENT_BINARY_DIR}/generated")
target_compile_options(protoscalac PRIVATE ${PROTOSCALA_WARNINGS})
if(UNIX AND NOT APPLE)
    set_target_properties(protoscalac PROPERTIES
        INSTALL_RPATH "\$ORIGIN/../${CMAKE_INSTALL_LIBDIR}")
elseif(APPLE)
    set_target_properties(protoscalac PROPERTIES
        INSTALL_RPATH "@executable_path/../${CMAKE_INSTALL_LIBDIR}")
endif()

# --- Tests ----------------------------------------------------------------------
enable_testing()
add_subdirectory(tests)

message(STATUS "protoScala ${PROJECT_VERSION}")
message(STATUS "protoCore lib: ${PROTOCORE_LIBRARY}")
message(STATUS "protoCore includes: ${PROTOCORE_INCLUDE_DIRS}")
message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")

# --- Installation ---------------------------------------------------------------
# An installed bin/protoscala finds libprotoCore under <prefix>/lib without
# LD_LIBRARY_PATH.
# `protoscalac` needs the same treatment as `protoscala`: it links libprotoScala and
# creates a Session, so an installed one that could not find its own library would fail
# at exec time with a message about a missing .so rather than anything actionable.
if(UNIX)
    if(APPLE)
        set_target_properties(protoscala protoscalac PROPERTIES
            INSTALL_RPATH "@executable_path/../${CMAKE_INSTALL_LIBDIR}")
        set_target_properties(protoScala PROPERTIES INSTALL_RPATH "@loader_path")
    else()
        set_target_properties(protoscala protoscalac PROPERTIES
            INSTALL_RPATH "\$ORIGIN/../${CMAKE_INSTALL_LIBDIR}")
        set_target_properties(protoScala PROPERTIES INSTALL_RPATH "\$ORIGIN")
    endif()
endif()

install(TARGETS protoscala protoscalac
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    COMPONENT protoScala)
# Phase 7 D3: the library and its ONE header are what a module author needs.
#
# COMPONENT is repeated on EVERY artifact clause, and that is not redundancy. In
# `install(TARGETS)` an option after an artifact keyword belongs to THAT artifact group,
# so a single trailing `COMPONENT protoScala` bound only to PUBLIC_HEADER and left
# `libprotoScala.so*` in the Unspecified component -- which meant
# `cmake --install --component protoScala`, the command INSTALLATION.md tells users to
# run and the one CPack uses, installed `protoscalac` and the header but NOT the library
# they link against. Found by Task 14 Step 5's end-to-end check, which is the first thing
# in this repository ever to install and then run the result:
# `protoscalac: error while loading shared libraries: libprotoScala.so.1`.
# On Windows the DLL is a RUNTIME artifact (bin/, next to protoscala.exe) and its
# import library an ARCHIVE one; a shared object on Linux and macOS is neither.
install(TARGETS protoScala
    EXPORT protoScalaTargets
    RUNTIME       DESTINATION ${CMAKE_INSTALL_BINDIR}              COMPONENT protoScala
    ARCHIVE       DESTINATION ${CMAKE_INSTALL_LIBDIR}              COMPONENT protoScala
    LIBRARY       DESTINATION ${CMAKE_INSTALL_LIBDIR}              COMPONENT protoScala
                  NAMELINK_COMPONENT protoScala
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/protoScala COMPONENT protoScala)
# Windows: an installation (and the ZIP made from it) is self-contained, because
# Windows has no package manager to bring a dependency in.
#  - protoCore's DLL and OpenSSL's, next to protoscala.exe, where Windows looks
#    for a program's DLLs. protoIO is linked in statically.
#  - protoCore's header and import library, which protoscalac --build-so compiles
#    and links a module against (lib/ and include/, the directories an installed
#    protoscalac searches).
#  - OpenSSL's licence, beside protoScala's.
#  - the Microsoft C++ runtime DLLs (msvcp140.dll, vcruntime140.dll, ...), through
#    InstallRequiredSystemLibraries, so a machine without the Visual C++
#    Redistributable runs it too (app-local deployment).
if(WIN32)
    install(FILES ${PROTOSCALA_OPENSSL_DLLS}
        DESTINATION ${CMAKE_INSTALL_BINDIR}
        COMPONENT protoScala)
    install(FILES "${PROTOSCALA_OPENSSL_LICENSE}"
        DESTINATION ${CMAKE_INSTALL_DOCDIR}
        RENAME "OpenSSL-${PROTOSCALA_OPENSSL_VERSION}-LICENSE.txt"
        COMPONENT protoScala)
    if(TARGET protoCore::protoCore)
        install(FILES "$<TARGET_FILE:protoCore::protoCore>"
            DESTINATION ${CMAKE_INSTALL_BINDIR}
            COMPONENT protoScala)
        install(FILES "$<TARGET_LINKER_FILE:protoCore::protoCore>"
            DESTINATION ${CMAKE_INSTALL_LIBDIR}
            COMPONENT protoScala)
        install(FILES "${protoCore_INCLUDE_DIR}/protoCore.h"
            DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
            COMPONENT protoScala)
    endif()
    set(CMAKE_INSTALL_SYSTEM_RUNTIME_DESTINATION ${CMAKE_INSTALL_BINDIR})
    set(CMAKE_INSTALL_SYSTEM_RUNTIME_COMPONENT protoScala)
    if(CMAKE_BUILD_TYPE STREQUAL "Debug")
        set(CMAKE_INSTALL_DEBUG_LIBRARIES ON)
        set(CMAKE_INSTALL_DEBUG_LIBRARIES_ONLY ON)
    endif()
    include(InstallRequiredSystemLibraries)
endif()
install(EXPORT protoScalaTargets
    FILE protoScalaTargets.cmake NAMESPACE protoScala::
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/protoScala
    COMPONENT protoScala)
include(CMakePackageConfigHelpers)
configure_package_config_file(cmake/protoScalaConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/protoScalaConfig.cmake"
    INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/protoScala)
write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/protoScalaConfigVersion.cmake"
    VERSION ${PROJECT_VERSION}
    COMPATIBILITY SameMajorVersion)
install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/protoScalaConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/protoScalaConfigVersion.cmake"
    DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/protoScala
    COMPONENT protoScala)
install(FILES LICENSE README.md
    DESTINATION ${CMAKE_INSTALL_DOCDIR}
    COMPONENT protoScala)
# Provider plug-ins are dropped here by whoever ships one; protoScala ships none
# (Phase 6 A0-13). The directory is created so the path `--version` prints
# actually exists on an installed system.
install(DIRECTORY DESTINATION "${CMAKE_INSTALL_LIBDIR}/protoscala/providers"
    COMPONENT protoScala)
# Compiled modules (Phase 7): `CompiledModuleProvider` searches PROTOSCALA_MODULE_PATH
# and then this directory, and `protoscala --version` prints both. The directory is
# created for the same reason `providers` is: a path the runtime prints must exist, or a
# user cannot tell "nothing installed here" from "looking in the wrong place".
install(DIRECTORY DESTINATION "${CMAKE_INSTALL_LIBDIR}/protoscala/modules"
    COMPONENT protoScala)

# --- CPack configuration ---------------------------------------------------
# protoScala ships one executable plus LICENSE and README.md. lib/prelude.scala
# is compiled into the binary (see the Prelude section above), so the package
# carries no runtime data file and there is no build-tree / install-tree path
# that can differ.
set(CPACK_PACKAGE_NAME "protoscala")
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY
    "protoScala - a dynamic Scala 3 dialect on the protoCore runtime")
set(CPACK_PACKAGE_VENDOR "numaes")
set(CPACK_PACKAGE_CONTACT "gamarino@gmail.com")
set(CPACK_RESOURCE_FILE_README  "${CMAKE_CURRENT_SOURCE_DIR}/README.md")
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE")
set(CPACK_COMPONENTS_ALL protoScala)
set(CPACK_PACKAGE_INSTALL_DIRECTORY "protoScala")
set(CPACK_PACKAGE_HOMEPAGE_URL "https://github.com/gamarino/protoScala")

# Platform-specific generators.
if(APPLE)
    # macOS drag-and-drop .dmg.
    # UNVERIFIED: configured and reviewed, never built - no macOS host (D-I6).
    set(CPACK_GENERATOR "DragNDrop")
elseif(UNIX)
    # Enable only the generators whose tools are present: cpack aborts the whole
    # run when one of them is missing, which would take the TGZ down with it.
    # Same pattern as protoCore's own CPack block.
    set(CPACK_GENERATOR "TGZ")
    find_program(PROTOSCALA_DPKG_EXECUTABLE dpkg)
    find_program(PROTOSCALA_RPMBUILD_EXECUTABLE rpmbuild)
    if(PROTOSCALA_DPKG_EXECUTABLE)
        list(APPEND CPACK_GENERATOR "DEB")
        message(STATUS "CPack: DEB generator enabled (dpkg found)")
    else()
        message(STATUS "CPack: DEB generator disabled (dpkg not found)")
    endif()
    if(PROTOSCALA_RPMBUILD_EXECUTABLE)
        list(APPEND CPACK_GENERATOR "RPM")
        message(STATUS "CPack: RPM generator enabled (rpmbuild found)")
    else()
        message(STATUS "CPack: RPM generator disabled (rpmbuild not found)")
    endif()
    # protoscala links libprotoCore. protoCore's package is named "protocore"
    # for DEB and "protoCore" for RPM (both pinned in protoCore/CMakeLists.txt).
    # The floor is PROTOCORE_MIN_VERSION_FULL (3.6.1, the first release with
    # ProtoObject::newClone; the reasons are listed where it is set); the ceiling is the next
    # major.
    set(CPACK_DEBIAN_PACKAGE_NAME "protoscala")
    set(CPACK_DEBIAN_PACKAGE_MAINTAINER "gamarino@gmail.com")
    set(CPACK_DEBIAN_PACKAGE_SECTION "interpreters")
    set(CPACK_DEBIAN_PACKAGE_DEPENDS
        "protocore (>= ${PROTOCORE_MIN_VERSION_FULL}), protocore (<< ${PROTOCORE_NEXT_MAJOR})")
    # RECOMMENDS, not DEPENDS: `protoscalac --emit-cpp` needs neither a compiler nor
    # make, and only `--build-so` runs them. A hard dependency would make every
    # installation of the interpreter pull in a toolchain for a mode most users never
    # reach (Phase 7 Task 14 Step 3).
    set(CPACK_DEBIAN_PACKAGE_RECOMMENDS "g++, make")
    # CPACK_DEBIAN_PACKAGE_SHLIBDEPS is ON: the hand-written protocore version
    # range above is not an ABI check by itself (installers-sep2026 report,
    # F4 -- a protoCore inside the range but built with an older SOVERSION is
    # accepted by dpkg and then fails at load time), and dpkg-shlibdeps was
    # meant to add the missing SONAME-derived dependency. Verified it does
    # NOT: protoCore's own .deb ships no shlibs/symbols control file, so
    # dpkg-shlibdeps has no data to emit for libprotoCore.so.3, and CPack
    # passes --ignore-missing-info by default, so the whole entry is dropped
    # silently rather than failing the build (confirmed by hand-running
    # dpkg-shlibdeps against a rebuilt sibling package). It stays on because
    # it is harmless and does add real transitive deps (libc6, libstdc++6,
    # ...); it does not close F4 on its own -- that needs a shlibs or
    # symbols file in protoCore's own package.
    set(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
    set(CPACK_RPM_PACKAGE_NAME "protoScala")
    set(CPACK_RPM_PACKAGE_LICENSE "MIT")
    set(CPACK_RPM_PACKAGE_GROUP "Development/Languages")
    set(CPACK_RPM_PACKAGE_REQUIRES
        "protoCore >= ${PROTOCORE_MIN_VERSION_FULL}, protoCore < ${PROTOCORE_NEXT_MAJOR}")
elseif(WIN32)
    # A ZIP always (built and unpacked by CI, which runs the unpacked protoscala.exe
    # with no build directory on PATH), and an NSIS installer when makensis is
    # there: cpack aborts the whole run when a generator's tool is missing.
    set(CPACK_GENERATOR "ZIP")
    find_program(PROTOSCALA_MAKENSIS_EXECUTABLE makensis
        HINTS "C:/Program Files (x86)/NSIS" "C:/Program Files/NSIS")
    if(PROTOSCALA_MAKENSIS_EXECUTABLE)
        list(APPEND CPACK_GENERATOR "NSIS")
        message(STATUS "CPack: NSIS generator enabled (makensis found)")
    else()
        message(STATUS "CPack: NSIS generator disabled (makensis not found)")
    endif()
    set(CPACK_NSIS_HELP_LINK      "https://github.com/gamarino/protoScala")
    set(CPACK_NSIS_URL_INFO_ABOUT "https://github.com/gamarino/protoScala")
    set(CPACK_NSIS_PACKAGE_NAME   "protoScala")
endif()

include(CPack)
