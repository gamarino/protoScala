# Changelog

All notable changes to protoScala are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- **The protoIO floor is 0.8.0** (`PROTOSCALA_PROTOIO_MIN_VERSION`,
  `docs/INSTALLATION.md`), and CI pins protoIO v0.8.0 (`3f8cf6b3`) and protoST
  v0.18.0 (`1cca2bc7`, which requires protoIO 0.8.x; 0.12.0 refuses it).
  protoScala calls none of protoIO 0.8.0's new API; protoIO's CMake package
  accepts only the same minor. The floor is for the next ecosystem release
  (protoST 0.18.0, protoIO 0.8.0); protoScala is not released with this change
  (`docs/DECISIONS-LOG.md`, 2026-12-23).
- **The protoCore floor is 3.6.1** (`find_package(protoCore 3.6.1)`, DEB
  `Depends: protocore (>= 3.6.1)`, RPM `Requires: protoCore >= 3.6.1`), and CI pins
  protoCore `v3.6.1` (`00a90df3`) in `ci.yml` and `cross-platform.yml`, the floor job
  included. The class instance templates clone with `ProtoObject::newClone`, which
  protoCore first releases in 3.6.1 (SOVERSION still 5); against 3.6.0 the build
  fails on the undeclared member. The CMake minimum already said 3.6.0 and the docs
  3.4.0; they now agree.
- **protoCore's public API only: no hand-copied pointer tags.** The value-kind
  tests of `src/runtime/Values.h` copied protoCore's internal tag values (`(p & 0x3F)
  == 15` for a Double, `0x3FF == 0x081` for a Char, tags 2/25 for a list, tag 0 for
  an object cell). They are now compositions of `headers/protoCore.h` alone:
  `isDouble`, `isInteger` with `isSmallInt`, `getPrototype` against the ProtoSpace kind
  prototypes (`listPrototype`, `unicodeCharPrototype`), `getFirstParent` and
  `isCellPointer` for "a plain object cell", and `asLong` for a Char's code point. The
  helpers now take the `ProtoContext`. protoCore aliases several kinds' ProtoSpace
  prototypes to `objectPrototype` (LargeIntegers, doubles, methods, byte buffers,
  threads, external pointers), so a parentless cell whose prototype is
  `objectPrototype` is an object only when none of the public tag-only predicates
  (`isDouble`, `isInteger`, `isMethod`, `isByteBuffer`, `asThread`, `asExternalPointer`,
  `asExternalBuffer`) claims it; the unit test `Values.KindTestsUsePublicApiExactly`
  pins this. No behaviour changes: the full suite gives the same result as before
  (2527 of 2527, now 2529 with the two new tests). The new CTest case
  `source/no-protocore-internals` (`tests/cli/no-protocore-internals.sh`) fails if
  `src/` or `include/` includes `proto_internal.h`, names a `POINTER_TAG_*` /
  `EMBEDDED_TYPE_*` constant or masks a pointer with `0x3F` / `0x3FF`.
  **Measured cost** (interleaved A/B, `perf stat -r 3` cycles, medians of 7 rounds,
  every run's printed result verified, protoCore master `eced46bd`, shared machine at
  load average 6): `case_copy` +5.5 %, `map_build` +3.7 %, `attr_lookup` +3.5 %,
  `object_tree` +1.3 %; the other nine `benchmarks/comparable` workloads (fib, fib30,
  tak, sum_loop, int_sum_loop, range_iterate, list_ops, str_concat, factorial_100)
  between -2.7 % and +1.4 %, within the run-to-run noise. The cost is the out-of-line
  `getPrototype` / `getFirstParent` calls that replace a one-instruction tag test.
  Exact reorderings keep it there: `scalaHash` and `valuesEqual` test the inline
  string predicate before the out-of-line numeric ones, `widenChar` tests
  `isSmallInt` before the Char test, and prototype-identity checks against
  runtime-built prototypes (`isRangeFast`, `isVectorFast`, `isMapFast`, `isSetFast`,
  lazy vals) no longer carry a redundant object-cell guard.

- **No "is this an object cell?" question.** `isObjectCellFast` and its exclusion list
  `isAliasedCellKind` are gone, with all 12 call sites. protoCore answers
  `getAttribute`, `hasAttribute` and `isInstanceOf` for every value through its
  prototype, and the Runtime rebinds the Int, Double, Boolean, Char, String, List and
  function prototypes to Scala classes under `Any`, so every language question is a
  class question: a Scala instance has a class name on its chain; a foreign object
  (D134) is a value not under `Any`, no Scala instance, no function, not null; an
  actor or a future is a value carrying its state; `__isInstanceOf` asks protoCore's
  `isInstanceOf` for any type value; Smalltalk entries, case-class lookups and
  `isInstanceOf[C]` read the class of any value. `seqViewOf` decides List, Vector and
  Range with one prototype read. `isSmallInt` and `isStringTagFast` stay as inline
  shortcuts where the answer for Int and String is fixed.
  **Behaviour changes** (pinned by `Values.TypeQuestionsAcrossValueKinds` and the
  fixtures `20-exceptions/throwability-across-value-kinds.scala` and
  `13-actors/thread-start-refuses-values-without-apply.scala`): a module value that
  protoCore does not hold as an object (a byte buffer, an external pointer, a thread) is
  now a foreign object like a module's objects, so `Throwable` and `Exception` select it
  and `throw` re-raises it; and `Thread.start`, `Future.apply` and `Actor.spawn` accept a
  List or a String, whose classes answer `apply`, as they already accepted a Map, a Set
  and a Vector. Every other value answers as before.

- **Class and tuple prototype templates (`__template__`) with `ProtoObject::newClone`.**
  `MAKE_CLASS` (`ExecutionEngine::makeClass`) and `Runtime::Runtime` (`Tuple2`..`Tuple22`)
  now build an immutable template instance (`__template__`) per non-trait class whose
  `ProtoShape` is pre-populated with all own and inherited instance field keys (slots
  left unset via `removeAttribute` so `hasOwnAttribute` answers `PROTO_FALSE` until
  the constructor assigns each field, preserving `STORE_FIELD_IF_NEW` / `STORE_FIELDS_IF_NEW`
  override semantics). `ExecutionEngine::instantiate`, `makeTuple`, and `tuple_apply`
  derive every new instance from this template via `ProtoObject::newClone` (or direct
  `setAttributes` when `kClassFieldsOnlyInit` holds), so all instances of a class share
  a single `ParentLink` and a single `ProtoShape` chain across the per-thread shape cache.
  Measured on `benchmarks/run_benchmarks.py` (Release): `object_tree` improves from
  `331.2 ms` to `226.5 ms` (**1.46× faster**, −31.6%), `map_build` from `258.3 ms` to
  `202.4–207.2 ms` (**1.25×–1.28× faster**, −21.6%), `case_copy` from `628.8 ms` to
  `539.4 ms` (**1.17× faster**, −14.2%), and overall geomean vs CPython from `0.91×`
  to `0.82×`.
- Require `protoCore >= 3.6.0` with `ProtoObject::newClone`.

## [0.6.6] - 2026-11-14

**Built and tested against protoCore 3.6.0, protoST 0.12.0 and protoIO 0.7.0.**
protoCore is unchanged from 0.6.5 (SOVERSION 5; the declared minimum for a
build from source stays **3.4.0**, which CI's floor entry builds); the `.deb`
is built against the 3.6.0 package, so it depends on `protocore (>= 3.6.0)`
through protoCore's shlibs file, besides the declared
`protocore (>= 3.4.0), protocore (<< 4.0.0)`. protoST 0.10.0 changed how a
protoST primitive is represented and the layout of `STRuntime`, so the protoST
interop test needs protoST 0.10.0 or later and must be recompiled against it,
not relinked.

### Changed

- **protoST primitives are called as the protoCore method cells they are.**
  protoST 0.10.0 binds each primitive as a `proto::ProtoMethod` cell instead of
  an integer marker, and runs a call from outside its own dispatch behind the
  `__st_send__` boundary. The member classification no longer tests for the
  marker (a large integer): a member read with no argument list is sent to
  protoST only when it is a protoST method object. With a protoST before 0.10.0
  such a read would answer the marker integer, so `umd/protost-interop` needs
  protoST 0.10.0 or later.
- **protoIO 0.7.0 is required** (was 0.2.3). protoScala calls no protoIO API
  newer than 0.2.3, but protoIO's CMake package accepts only a request for its
  own minor version, so `find_package(protoIO 0.2.3)` refused every protoIO
  since 0.3.0 and the build fell back to compiling the sibling source; protoST
  0.12.0, which the interop test links into the same executable, requires
  0.7.x. The three `protoio::Error::Kind` values added since 0.2.3
  (`Internal`, `Conflict`, `DepthLimit`) are mapped to `IOException`, the
  fallback they already reached; protoScala calls none of the operations that
  raise them (docs/DECISIONS-LOG.md, 2026-11-14).
- CI pins protoST tag `v0.12.0` (`b7e206a0`, was 0.8.1) and protoIO tag
  `v0.7.0` (`a4274c43`, was 0.2.3 at `7920332`) on Linux, and protoIO
  `v0.7.0` on macOS and Windows; protoCore stays at tag `v3.6.0`, and the floor
  entry keeps building protoCore 3.4.0 (with protoST 0.12.0, whose floor is
  also 3.4.0).

## [0.6.5] - 2026-11-13

**Built, tested and released against protoCore 3.6.0** (SOVERSION 5, unchanged
since 3.4.0; `protoCore.h` changed only in comments). The declared minimum for
a build from source stays **protoCore 3.4.0**, which CI's floor entry still
builds; the `.deb` is built against the 3.6.0 package, so it depends on
`protocore (>= 3.6.0)` through protoCore's shlibs file, besides the declared
`protocore (>= 3.4.0), protocore (<< 4.0.0)`. This release is a rebuild with
no source change.

protoCore 3.6.0 changes the representation of `ProtoList`, which backs Scala
`List` and `Vector`: every list of more than 5 elements is now a relaxed radix
balanced (RRB) tree instead of a persistent AVL tree. Every operation stays
persistent and O(log n). The effect on protoScala programs runs in both
directions. Indexed access, appending at the end, `updated`, removing the last
element and iteration are faster (protoCore measured, at 100,000 elements:
random access 586 ns to 36 ns, append 777 ns to 30 ns, iteration 80 ns to
41 ns per element). Prepending is slower, and that includes `::` and `+:`
(276 ns to 471 ns at 100,000 elements), as are insertion in the middle,
slicing (`take`, `drop`, `splitAt`, `init`), concatenation (`++`,
protoCore's `extend`: 283 ns to 754 ns, up to 4.5x slower at 1,000 elements)
and removal at arbitrary positions, by 1.2x to 2.7x at 100,000 elements.
Measured interleaved against protoCore 3.5.2, median of 5 runs, the 3.6.0
code takes 29 % less time on `benchmarks/comparable/list_ops`; the other
comparable benchmarks are within 4 % either way.

### Changed

- CI pins protoCore tag `v3.6.0` (`799d7615`) on Linux, macOS and Windows; the
  floor entry keeps building 3.4.0. The interop test still builds protoST 0.8.1
  (tag `v0.8.1`).

## [0.6.4] - 2026-10-31

**Built and tested against protoCore 3.5.0** (SOVERSION 5, unchanged from
3.4.0). The declared minimum for a build from source stays **protoCore 3.4.0**,
which CI's floor entry still builds; the `.deb` is built against the 3.5.0
package, so it depends on `protocore (>= 3.5.0)` through protoCore's shlibs
file, besides the declared `protocore (>= 3.4.0), protocore (<< 4.0.0)`.

protoCore 3.5.0 changed `ProtoSet` and `ProtoMultiset` (collision buckets,
pointer-identity equality, a multiset iterator that returns elements).
protoScala uses neither, so this release is a rebuild with no source change.

### Changed

- CI pins protoCore tag `v3.5.0` on Linux, macOS and Windows; the floor entry
  keeps building 3.4.0. The interop test builds protoST 0.8.1 (tag `v0.8.1`),
  the protoST release built against protoCore 3.5.0.

## [0.6.3] - 2026-10-31

**Requires protoCore 3.4.0** (SOVERSION 5), the declared minimum for a build from
source; the `.deb` depends on `protocore (>= 3.4.0), protocore (<< 4.0.0)`.
protoCore 3.4.0 removed `ProtoContext::pendingRoot`, which changed
`ProtoContext`'s layout: protoScala needs a rebuild and no source change, but a
binary built against 3.4.0 does not load with an older libprotoCore, nor the
reverse. CI pins protoCore tag `v3.4.0` (`f63adc08`) on every job; the
floor job builds 3.4.0 too, since no older release has SOVERSION 5. protoIO
**0.2.3** is required.

This release brings native methods running in their caller's context (a
`ProtoContext` only per method activation), `@tailrec`, a Debug Adapter Protocol
server (`protoscala --dap`) with a VS Code extension, `docs/VM.md`, buffered line
reads that stay in the collector's quorum, and the interop tests hosting protoST in
protoScala's own ProtoSpace.

### Changed
- **A buffered line is read without leaving the collector's quorum.**
  `getLines()` on `Source.fromFile` and `Source.stdin`, and `StdIn.readLine`,
  take a line their source's 64 KiB read-ahead already holds under a
  try-locked source mutex, with no `UnmanagedScope` and no worker-pool
  accounting; only a line that needs a `read(2)` enters the bracket.
  `Socket.readLine` does the same through protoIO's `readBufferedLine`.
  Semantics are unchanged (D100's terminators, a CR at the end of the
  buffer still waits for the next byte, standard output is still flushed
  before every read of standard input). protoIO's floor rises to **0.2.3**
  (`7920332`) in CMakeLists.txt and both CI workflows (from `1611ff9`), and
  CI builds against **protoCore 3.3.1** (tag `v3.3.1`, `5a8cd7c7`; the floor
  job stays on 3.0.0). Measured on a 115 MB, 1,446,319-line log with a
  grep-shaped script (counts verified on every run): `UnmanagedScope` entries
  per 25,078 lines fell from 25,079 to 32 (gdb hit count), but wall time did
  not move — medians of 5 interleaved rounds, stdin 7.24 -> 7.67 s, file
  7.15 -> 7.25 s, within the rounds' spread — and `perf stat -r 3` shows
  +1.1 % instructions, -4.2 % cycles: protoCore 3.3.1 already made the
  scope's entry cheap. The comparable suite shows no regression (11-run
  recheck of the noisiest workloads within ±4 %). New tests:
  `30-io/source-lines-across-refills` (20,000 lines across refills with
  LF, CRLF and CR, a CRLF and a lone CR on the last byte of the first
  read, a line longer than the buffer, no final terminator),
  `30-io/tcp-buffered-lines`, and two cases in `cli/io-stdin` (200,000
  lines; `StdIn.readLine`, `getLines()` and `mkString` interleaved).
  2,524 of 2,524 tests pass, also with `PROTOCORE_GC_CONTEXT_THRESHOLD=200`.
- **Native methods run in their caller's context (the maintainer's context
  rule).** A `ProtoContext` is now created only when a method, an interpreted
  or transpiled body with locals of its own, is activated. Before, every
  native call created one (`callNative`), a Smalltalk message two, and bound
  methods, `send`, keyword and spread calls, constructors, class and tuple
  creation, lazy members, the transpiled-block entry and about a hundred
  scopes inside primitives (sixty in `CollectionPrimitives.cpp`, some per
  element) created more. A native now roots what it holds with
  `CallerSlots` (`src/runtime/CallerSlots.h`, adapted from protoClojure):
  traced spare slots every frame keeps above its operand stack, and a loop
  that calls back into Scala hands the frame's garbage to the collector under
  a `SafepointPermit`. Host-level contexts (REPL evaluations, debugger
  evaluations, actor turns and messages) remain and are listed with their
  reasons in `docs/VM.md` section 5. New check
  `cli/native-callbacks-survive-gc` (run under a 300,000-cell ceiling, at
  which spare slots left untraced crash). The innermost frame's spare slots
  are published through a thread-local local to `ExecutionEngine.cpp`, with
  the initial-exec TLS model on ELF, to keep the per-activation save and
  restore cheap (the commit messages of `7e876cff` and `aef12f84` give the
  interleaved measurements).
- **CI:** the macOS job runs on `macos-15` (GitHub retires the macOS 14
  images on 2026-11-02), and the interop test builds against protoST
  `97372a1`, whose live registry keys entries by interned symbols
  (gamarino/protoST#7).

### Removed
- **`NOP` (opcode 0).** It was never emitted; value 0 is now not an opcode,
  and a zeroed code word raises `unknown opcode 0`.

### Fixed
- **Docs and comments:** the STATUS.md opcode table lists
  `STORE_FIELD_IF_NEW` (81) and marks only 83..95 reserved; `CALL_KW`'s
  named arguments are described as protoCore's `ProtoKeywordArguments`
  pairs, not a `ProtoSparseList`, in `Opcodes.h`, STATUS.md, DESIGN.md §5.2,
  `ExecutionEngine.cpp` and above `prim_kwprobe_call`; `OpcodeOps.h`'s class
  list includes `STORE_FIELDS_IF_NEW`; the comment of
  `test_prelude_image.cpp` says what `disassemble()` prints.

### Added
- **`@tailrec` is honoured** (`src/compiler/CompileTailRec.cpp`). A
  self-call in tail position of a method annotated `@tailrec` (any
  qualification) rebinds the parameters and jumps back to the start of the
  body with `JUMP_BACK`, so `count(1000000, 0)` no longer raises
  `StackOverflowError`. Works for top-level, local, object, private, final and
  extension methods, `this.f(...)`, several parameter lists, overloads, named
  and default arguments, by-name and repeated parameters; closures created in
  an earlier iteration keep that iteration's values. No opcode was added; the
  internal native `__varargs` rebuilds a repeated parameter. A method that is
  not tail-recursive, has no recursive call, or can be overridden is rejected
  with scalac 3.9's messages. Deviation D137 (a tail call on another receiver
  stays a send). An extension member's annotation may now be qualified
  (`@annotation.tailrec`), as on any other definition. Tests: `06-recursion/tailrec-*.scala` (16 fixtures), unit
  tests in `test_compiler.cpp`; VM.md example 06 regenerated.
- **`docs/VM.md`: the bytecode VM for contributors.** A reading order through
  the source (parser, desugarer, compiler, `BytecodeModule`, VM, primitives),
  the instruction encoding, the frame layout (one `ProtoContext` per
  activation), function values and classes, the calling conventions,
  safepoints, exceptions and the transpiler as the second consumer; all 61
  opcodes with operand, stack effect, semantics, errors and the construct
  that emits them; 20 worked examples; how to add an opcode and a primitive
  (and where the VM creates a context for something that is not a method
  activation today); the oddities found on the way. Every listing is real
  `protoscala --disassemble` output: the sources and golden listings live in
  `docs/vm-examples/`, and the ctest `docs/vm-examples` runs each example and
  fails when a listing, or VM.md's copy of it, drifts. `--disassemble` now
  prints where each capture comes from (`captures: slot 1 <- parent slot 0`)
  and decodes `CALL_KW`'s site. README links VM.md.
- **VS Code extension 0.4.1: integration tests, and two launch fixes they
  found.** `editor-integration/vscode/test/` runs the extension in a real VS
  Code Extension Development Host (`npm install && npm test`; the extension
  README's "Testing the extension"): a local launch with a breakpoint, stack,
  a local and stdout; F5 without a launch.json; the executable lookup; a
  remote launch through WSL with pathMappings; the refusal without them; the
  `raised` exception filter; the launch schema and snippets. CI runs the
  local ones on Linux under xvfb. Fixed: a refused launch (no `program`, a
  bad `remote`, `remote` without `pathMappings`) waited for the user to close
  the error notification, so the launch stayed pending as long as it was not
  dismissed; it now ends at once. A `protoscala.path` naming a file that does
  not exist is refused with a message naming the setting, instead of a bare
  spawn error.
- **Debugging in VS Code** (`docs/debugging.md`). `protoscala --dap` serves the
  Debug Adapter Protocol on stdin/stdout and runs the script under an
  interpreter hook (`src/runtime/Debugger.{h,cpp}`, `src/dap/`): line
  breakpoints in the script and its imported modules, continue / step over /
  step in / step out / pause, the call stack, Locals and Globals, evaluation in
  a frame, `stopOnEntry`, the script's stdout and stderr as `output` events.
  Interpreted code only. The compiler now records each frame slot's source
  name. `editor-integration/vscode/` is the extension: the `protoscala` debug
  type and a Scala TextMate grammar and language configuration (`.scala`,
  `.sc`). Tests: `cli/dap-session`, `cli/dap-output`. The adapter uses
  nlohmann/json 3.11.3, fetched at configure time (header-only, not installed).
- **Exception breakpoints and multi-thread debugging** in `protoscala --dap`
  (`docs/debugging.md`). Filters *All Exceptions* (`raised`) and *Uncaught
  Exceptions* (`userUnhandled`, on by default), `exceptionInfo`: the thread
  stops at the throwing line before anything unwinds, once per exception (a
  re-raising `catch` or `finally` does not stop again); "uncaught" searches
  the thread's handler tables with a per-`catch` summary the compiler now
  records (`BytecodeModule::CatchFilter`) and stops at native boundaries
  (`Try`, a Future body and its callbacks count as caught; thread, actor and
  script tops and `onComplete` callbacks as uncaught). Threads: every thread
  that runs interpreted code is listed (`main`, `Thread-N`, `actor worker N`
  with the actor or future it runs) with `thread` events; only the thread
  that stops is stopped, several may be stopped at once, and continue, steps,
  pause and inspection act on the thread named. Tests: `cli/dap-exceptions`,
  `cli/dap-threads`. The VS Code extension is 0.2.0 (documentation only; 0.3.0 with the next entry).
- **Conditional breakpoints, hit counts, logpoints and exception filter
  conditions** in `protoscala --dap` (`docs/debugging.md`): `condition`
  (evaluated in the frame), `hitCondition` (`N`, `== N`, `>= N`, `> N`, `< N`,
  `<= N`, `% N`; counted per breakpoint over the hits whose condition held;
  an invalid one is unverified), `logMessage` (`{expr}` interpolation, `{{`
  `}}` literal), and `filterOptions` conditions with the exception bound as
  `e`. A condition that fails stops and reports the failure (stop description
  and stderr; a syntax error also when it is set). Evaluation runs on the
  hitting thread with stops suppressed. The debugger's compiled expressions are
  cached per expression and frame names (`Session::debugEvaluate`), and their
  compilation is serialised for concurrent threads. Test: `cli/dap-conditions`.

- **Sources without a file, pathMappings, remote debugging** in
  `protoscala --dap` (`docs/debugging.md`): the prelude's frames show its
  embedded source (by `sourceReference`, served by the `source` request),
  take breakpoints and can be stepped into (`justMyCode` keeps steps out);
  `loadedSources` and `loadedSource` events; `pathMappings` translated by the
  adapter in both directions, with files outside every mapping served by
  reference. The VS Code extension (0.4.0) gains `remote: {command, path}`
  (ssh / wsl / docker exec), "Launch over SSH" / "Launch in WSL" snippets and
  `extensionKind: workspace`. JetBrains (LSP4IJ) instructions. Test:
  `cli/dap-sources`; a manual end-to-end session from Windows into WSL.

### Fixed
- **Top-level `val (a, b) = e` no longer declares a hidden global `<t0>`.**
  The temporary holding the matched values is now a slot of the top-level
  frame; as a global it appeared in the debugger's Globals list and kept the
  value alive for the whole session. Test:
  `03-definitions/top-level-pattern-val.scala`, a unit test; VM.md example 09
  regenerated.
- **`PROTOSCALA_PATH` on Windows**: the module search path was split on `:` on
  every platform, so an absolute `C:\...` entry broke. It is now separated as
  `PATH` is (`;` on Windows, `:` elsewhere), like `PROTOSCALA_MODULE_PATH`,
  `PROTOSCALA_PROVIDERS` and `PROTOSCALAC_INCLUDE_DIRS` already were. Test:
  `cli/module-path-list` (two absolute entries, the module in the first).
- **`Thread-N` is the N-th `Thread.start`.** The number was taken when the
  new OS thread began running, so two `Thread.start` calls could come out as
  `Thread-2` and `Thread-1`; it is now taken by `Thread.start` on the calling
  thread (this made `cli/dap-threads` fail on CI's Windows runner).
- `protoscala --dap`: what a stopped thread evaluates is now a child of its
  innermost live context (an exception stop raised inside the prelude used the
  context of the frame it showed, which could leave the frames below it out of
  the root scan while other threads collected).

### Changed
- **protoST runs in protoScala's ProtoSpace in the interop tests** (one
  ProtoSpace per process, protoCore's recommended model). The tests and the
  tutorial host (`tests/unit/protost_interop.cpp`, `protost_host.cpp`) build
  the `Session` first and then `protoST::STRuntime st(session.space())`, a guest
  in protoScala's space (protoST a76f11b). `AForeignValueIsTheSameObjectOnBothSides`
  now asserts one space (`ProtoSpace::liveSpaceCount() == 1`, protoCore 3.1.0).
  The two tests that asserted a refusal from another thread
  (`ACrossRuntimeImportFromAnotherThreadIsRefused`,
  `ASendFromAnotherThreadIsRefused`) became
  `AnImportFromAnotherThreadOfTheSpaceIsServed` and
  `ASendFromAnotherThreadOfTheSpaceIsServed`: in one space a protoCore thread
  of the space imports and sends through its own context; the refusal remains
  protoST's rule for a caller in another space (its own tests). CI pins
  protoCore 3.1.0 (master, 267b9fc9) and protoST a76f11b; the declared minimum
  stays protoCore 3.0.0.

## [0.6.2] - 2026-10-22

**Requires protoCore 3.0.0** (SOVERSION 4), the declared minimum for a build from source; the `.deb` depends on `protocore (>= 3.0.0)`. CI pins protoCore tag `v3.0.0` on every job, and builds protoST 0.7.0
(`422a73c`) for the interop tests.

### Added — calling protoST objects, and exceptions between the two runtimes, 2026-10-21

- **A Scala call on a protoST object sends the Smalltalk message** (D135), through
  `__st_send__`, the one protoCore method protoST now installs on its `Object`.
  The name is mapped by rule: `c.increment()` sends `increment`, `d.at_put(k, v)`
  sends `at:put:`, `c.add(x)` sends `add:`, and a backtick name is the selector
  itself (``d.`at:put:`(k, v)``). Instances are made with ``Counter.`new`()``.
  Scala's `Any` members (`eq`, `==`, `hashCode`, `toString`, …) keep their Scala
  meaning. Values cross unchanged both ways. Sends run on the thread that
  constructed the protoST runtime only; named arguments, protoST actors and
  protoST call-form methods are not supported (INTEROP §4.1, §6).
- **protoST calls Scala functions** with its call form, `f apply(x)`: the native
  `apply` of a function value re-enters protoScala's own space when another
  runtime calls it, and leaves as a `ProtoException` only.
- **Exceptions cross both ways, selected by prototype** (INTEROP §9.1): a Smalltalk
  Error is caught in Scala by the imported class (`case e: CounterOverflow`), by
  `Throwable` and by `Exception`, and not by an unrelated class or
  `RuntimeException`; a Scala exception is caught in Smalltalk by
  `on: Exception do:`; the value is the same object; `ensure:` and `finally` both
  run during the unwind; a `ScalaThrow` keeps its line across protoST (E3). Tests:
  seven new cases in `umd/protost-interop`, protoST's `test_cross_runtime_send.cpp`,
  and the tutorial fixture `15-modules-calling-smalltalk.scala`, run under a
  test-only host that links protoST.
- **`e.getMessage` on a foreign exception** (D136, decided by the maintainer):
  Smalltalk's `messageText` on a protoST exception, the `message` attribute on
  any other foreign value (a module's error), where it used to be a
  `NoSuchMethodError`.
- **Cost.** A member read without an argument list probes its receiver for
  `__st_send__` only after the session has met a protoST object; measured on 5M
  field reads against `4a295c70`: +1.6 % instructions (`Int` field) and +2.5 %
  (field holding an object) in a program that never touches protoST; the
  maintainer kept this behaviour and accepted that cost (DECISIONS-LOG).

### Changed — protoCore 3.0.0: one exception type, selected by prototype, 2026-10-21

- **A Scala exception is a `proto::ProtoException`.** `ScalaThrow` derives from
  protoCore's one exception type and keeps only its source line; protoCore pins
  the value in flight, so the per-frame re-rooting is gone. Every handler (the
  interpreter's and the transpiled frame's, `Try`, futures, actors, threads, the
  session) catches the base type, so an error raised by protoCore, by a C++
  module or by another runtime is caught like a Scala one.
- **protoCore's errors arrive as Scala classes**, through an error factory each
  session installs: a division by zero or an overflow as `ArithmeticException`,
  a malformed integer as `NumberFormatException`, a type mismatch as
  `ClassCastException`, an arity error as `IllegalArgumentException`. They used to
  arrive as `RuntimeException` (a `std::runtime_error` from protoCore) or as the
  class the `std::` exception's type implied.
- **A module's error type is caught by name** (D133): `case e: g.NegativeRadius`
  after `import example.geometry as g`, or after a member import. The pattern tests
  protoCore's prototype chain. `case e: Throwable` and `case e: Exception` catch
  it as well, and any value another language raises, as on the JVM; more specific
  classes and `Error` do not. `throw e` re-raises a caught one (D134, decided by
  the maintainer).
- **Nothing but a `ProtoException` leaves protoScala.** A provider entry, a
  transpiled module's initialiser and a transpiled function entered from another
  runtime materialise protoScala's internal `ScalaError` first; a foreign caller of
  a transpiled function that raised used to receive a `std::runtime_error`.
- **An unprefixed import reaches the space's resolution chain** after the `.scala`
  and compiled-module lookups, as INTEROP §3 documented, so a provider an embedder
  or a plug-in adds is importable: `import example.geometry as g`.
- **An exception no handler selects leaves unchanged** (protoCore rule E3): a
  non-matching `catch`, a `finally` and `throw e` rethrow the original C++
  exception, interpreted and transpiled, so another runtime's subclass keeps its
  own state. A foreign `ProtoException` is never wrapped.
- An uncaught module error is reported as `file: error: <name>: <message>` from
  its attributes (no line: it passed through protoScala unchanged).
- Conformance rule 14: `catchForeignError` and `escapeLanguageError` are
  implemented; the four `exception.*` cases pass.
- Tests: `25-interop/geometry-module-errors.scala` and the tutorial's §11.9 run
  against protoCore's example geometry module through a test-only provider
  plug-in; `ErrorFactory.*`, `ForeignTypes.*` and the reworked `ScalaThrowShape` /
  `ForeignBoundary` unit tests; `protoscala-foreign-caller` now requires a
  `ProtoException`.

### Changed — protoCore 3.0.0: natives read their arguments in place, 2026-10-20

- **Built against protoCore 3.0.0** (SOVERSION 4), now the declared minimum
  on every platform: natives receive protoCore's `ProtoArguments` /
  `ProtoKeywordArguments` descriptors (protoCore
  `docs/CALLING_CONVENTION.md`), and the transpiler's generated entry points
  take them too.
- **A call to a native no longer builds a `ProtoList`.**  `callMember`,
  `callWithReceiver` and a call site's native pass a descriptor over the
  arguments where they sit, in the operand stack; `callNative` and a
  transpiled native entry copy them into the call scope's slots (the
  thread's slot stack, no allocation), since their caller may hold them in a
  C++ array.
- **A call with named arguments no longer builds a `ProtoSparseList`.**
  `SiteKeywords` lays the (interned name, value) pairs over the values the
  site left on the operand stack; the engine reads them as a
  `ProtoKeywordArguments`.
- Interleaved A/B against main on protoCore 2.14.8, three rounds with A/A,
  cycles: `copy` probes -39 % and -42 %, `case_copy` -35 %, `map_build`
  -15 %, `fib30` -12 %, `object_tree` -12 %, `list_ops` -8 %, the call probe
  -5 %, `attr_lookup` -3 %; every case faster.

### Fixed — a clean build under GCC 13, 2026-10-17

- **The AST dump prints `type` definitions**, as `(type Pair [A B] = (A, B))`
  or `(type M)` for an abstract member; it printed nothing for them. Test:
  `ParserDefs.TypeDefShapes`.
- **No compiler warnings with GCC 13** (`-Wall -Wextra -Wpedantic`), which
  reported six in the 0.6.1 package build: the switch above, an unused
  parameter of `widenDoubleParams`, and four `GlobalBinding` initializers
  that left `overloads` implicit.

## [0.6.1] - 2026-10-17

A patch release of everything below, up to the 0.6.0 entry: `#!` scripts,
Windows (MSVC), input and output, and the protoCore updates. The minor version
still names the phase (0.6 = Phase 6). The `.deb` is built in a clean Ubuntu
24.04 container with GCC 13 against protoCore 2.14.6 and declares
`protocore (>= 2.14.6)`.

### Added — scripts run as commands through a `#!` line, 2026-10-17

- **An interpreter line is skipped**, as Scala 3 skips it: when `#!` are the
  first two characters of a file (after the byte-order mark protoScala
  already drops, which scalac rejects), the lexer starts
  at the end of that line and keeps its newline, so positions in errors are
  unchanged. A script starting with `#!/usr/bin/env protoscala` and made
  executable runs as a command and chains in pipelines. Before, it failed
  with `error: Not found: #!/`. Elsewhere `#!` stays an operator identifier,
  as in scalac 3.9.0 (verified).
- **Examples:** `examples/column.scala` (the N-th field of each line, usage
  error with status 2) and `examples/sum.scala` (the total of the integers
  read, status 1 on a bad line), both executable.
- **Tests:** the lexer unit test `Lexer.SkipsLeadingShebangLineOnly`;
  fixtures `01-lexical/shebang-line.scala` and
  `01-lexical/shebang-not-first.scala` (both also through `protoscalac`) and
  `tutorial/18-io-script-as-command.scala`; `cli/shebang`, which runs the two
  examples as commands through `env` in real pipelines (results, exit
  statuses 1 and 2, an early `head`) and checks the line of an error after
  the `#!` line; `cli/examples` runs the two filters too. Both fixture
  runners read the directive from line 2 when line 1 is `#!`.
- **Docs:** LANGUAGE.md §1, tutorial §18.2 ("Scripts as commands") and §14.5,
  examples/README.md, README "Usage", STATUS.md, DECISIONS-LOG.md.

### Changed — protoCore 2.14.5 in CI, 2026-10-11

- **CI builds protoCore 2.14.5** (tag `v2.14.5`, `063c6d5`) on Linux, macOS
  and Windows instead of 2.14.2, and protoST at its new main (`4876884`, its
  own 2.14.5 pin) for the interop test: the controller's out-of-memory rule
  uses the live set and the collector's registries outlive static
  destruction (2.14.4); an embedder exits LeakSanitizer-clean (2.14.5). The
  floor job stays on 2.11.0 and protoIO on 0.2.2. No source change was
  needed: the suite passes 2438/2438 locally against 2.14.5 in CI's sibling
  layout (ldd-verified).

### Changed — protoCore's adaptive heap controller by default; protoCore 2.14.2 in CI, 2026-10-10

- **Every `Session` runs protoCore's adaptive heap controller.** The
  constructor calls `ProtoSpace::enableAdaptiveHeap` on the session's space
  (guarded by `PROTOCORE_HAS_ADAPTIVE_HEAP`; every protoCore from the 2.11.0
  floor has it), so `protoscala`, the REPL and `protoscalac`'s loader collect
  under heap pressure. Before, protoScala set no limit: protoCore never
  started a collection by itself and a program grew its heap with every
  allocation (`tests/cli/adaptive-heap-garbage.scala` with 100000 rounds:
  3.1 GB peak RSS; protoCore's re-measurement saw `tree_alloc` with six
  tasks killed at 16 GB). The heap budget is 75 % of the smaller of physical
  memory and the process memory limit (cgroup on Linux, job object on
  Windows); a soft limit inside it grows only while the program waits for
  the collector; **memory is not returned to the operating system**.
  `PROTOCORE_HEAP_LIMIT_CELLS` sets the budget, `PROTOCORE_ADAPTIVE_HEAP=0`
  turns the controller off (the budget becomes a fixed hard limit). README,
  "Memory". Approved by the maintainer (protoCore's final re-measurement,
  section 7: "adopt"); recorded in docs/DECISIONS-LOG.md.
  - Tests: `cli/adaptive-heap-on-by-default` (the controller's per-cycle
    trace appears with nothing in the environment),
    `cli/adaptive-heap-off-by-env` (only fixed-limit cycles with
    `PROTOCORE_ADAPTIVE_HEAP=0`) and `cli/adaptive-heap-bounded-memory` (a
    1 M-cell budget, 100000 rounds -- about 50 times the budget in garbage --,
    at least 10 cycles, peak RSS at most 160 MB; measured 75 MB), driven by
    `tests/cli/adaptive_heap_check.py`, which measures the child's peak RSS on
    Linux, macOS and Windows and needs Python 3 (not registered without it).
    The first and third fail against the previous build (no controller line;
    with the variable set, fixed-limit cycles); the second passes there too,
    because `PROTOCORE_HEAP_LIMIT_CELLS` alone already applied a fixed limit,
    so it guards the switch, not the adoption.
  - Measured (DEV12 notebook, synthetic; before and after builds of the same
    tree against protoCore 2.14.2; medians of 3, interleaved; wall s / peak
    RSS MB): `tree_alloc` one task 12.83 / 2856 -> 13.13 / 166 (+2.4 %,
    -94 %); `adaptive-heap-garbage.scala` 100000 rounds 4.26 / 3056 ->
    4.31 / 146; `list_ops` 0.48 / 321 -> 0.56 / 238 (**+15.6 % wall**,
    median of 11: the one regression above 10 %; protoCore's re-measurement
    saw +12 %); `map_build` 0.42 / 184 -> 0.41 / 151; `object_tree`,
    `fib30`, `tak`, `sum_loop`, `str_concat`, `attr_lookup`, `int_sum_loop`,
    `range_iterate`, `factorial_100` and `actor-saturation-32` run no cycle
    and are within -13 to +6 % (sub-second times, run-to-run noise; peak
    RSS +1 MB).
- **CI builds protoCore 2.14.2** (tag `v2.14.2`, `17bc118`) on Linux, macOS
  and Windows instead of 2.14.1 (the collector adjustments, including the
  controller's live-set floor), and protoST at `5f7d8dd` (its own 2.14.2
  pin) for the interop test. The floor job stays on 2.11.0 and protoIO on
  0.2.2. The full suite passes locally against 2.14.2 (2438/2438, 7 skipped
  by design, ldd-verified; the interop test linked protoST's libraries as
  built on 2026-10-03 against 2.14.1 -- CI builds protoST at the pin). CI is
  green on the branch: Linux 2435 run of 2438 on 2.14.2 and on the 2.11.0
  floor (CI 38103313571), macOS and Windows 2434 run of 2437
  (cross-platform 38103315113).

### Changed — protoCore 2.14.1 in CI, 2026-10-04

- **CI builds protoCore 2.14.1** (tag `v2.14.1`, `9495155`) on Linux, macOS
  and Windows instead of 2.12.0: the collector's control law (2.13.0), the
  sweep's helper threads (2.14.0) and the thread-exit quorum fix (2.14.1);
  and protoST at `0d9ed15` (its own 2.14.1 pin) for the interop test. The
  floor job stays on 2.11.0 and protoIO on 0.2.2. No source change was
  needed: the full suite passes locally against 2.14.1 (2435/2435, 7 skipped
  by design, ldd-verified, the interop test linking protoST built against
  2.14.1). CI is green on the branch (CI 37170790272: 2432 on 2.14.1 and on
  the 2.11.0 floor; cross-platform 37170791972: 2431 on Windows and macOS).
  protoScala does not enable protoCore's adaptive heap.

### Changed — constructor parameter fields as one write group; protoCore 2.11.0, 2026-10-03

- **A constructor stores its parameter fields as one write group.** Two or
  more parameter fields were stored by one `STORE_FIELD_IF_NEW` each, and each
  built a new immutable `this` (or, for a class with a `var`, published a new
  version of the mutable one). The compiler now emits one
  `STORE_FIELDS_IF_NEW` (opcode 82, operand a Names constant): the VM skips the
  keys a more-derived constructor already stored, exactly as the per-field form
  did, and writes the rest with one `ProtoObject::setAttributes`
  (protoCore 2.11.0), which builds the attribute tree once. The values are the
  parameters themselves, so nothing runs between the stores and no run-time
  guard is needed: the group is the per-field sequence. Initialisation order is
  unchanged (parameter fields, then the superclass and trait initialisers, then
  the body). `PROTOSCALA_FIELD_GROUPS=off` restores the per-field stores.
  - *Measured* (`case class P5(id: Int, name: String, qty: Int, price: Int,
    flag: Boolean)`, 50,000 constructions, no collection during the
    measurement; Release, protoCore 2.12.0): 46 cells per construction per
    field, 24 grouped.
  - *Not grouped, with the evidence*: body `val`s (8 runs of two or more in
    the 881 conformance, example and benchmark files, against 78
    parameter-field runs) and `var` assignments, which call the overridable
    setter `x_=` one field at a time. No concurrency test: parameter fields
    are stored before `this` can reach another thread.
  - *Transpiled modules*: `protoscalac` emits `gen::storeFieldsIfNew`, an
    addition to `GeneratedModule.h` (the ABI does not move;
    `docs/PROTOSCALAC_SPECIFICATION.md` §6).
  - *Tests*: `FieldGroups.*` in `protoscala_unit_tests` -- the group is
    emitted for two or more parameters; case classes, an overriding parameter
    read through `this` by the ancestor's initialiser (fails when the group
    ignores the keys already stored), a superclass initialiser that sees the
    parameter fields, and a mutable instance answer the same with the groups
    on and off; and the cells per construction.
- **protoCore 2.11.0 is the floor on every platform** (was 2.7.0, 2.9.0 on
  Windows). A `../protoCore` developer tree without `setAttributes` is refused
  at configure time. CI builds protoCore 2.12.0 (tag `v2.12.0`, `f969d15`) on
  Linux, macOS and Windows and 2.11.0 (`69b56af`) in the floor job, and
  protoST at `36ed1ae` for the interop test. protoScala does not enable
  protoCore's adaptive heap.

### Changed — protoCore 2.10.2 in CI, 2026-10-03

- **CI builds protoCore 2.10.2** (tag `v2.10.2`, `b7f6d82`) on Linux, macOS
  and Windows instead of 2.9.4, and protoST at `5badd33` (its own 2.10.2 pin)
  for the interop test; the floor job stays on 2.7.0 and protoIO on 0.2.2. No
  source change was needed: the full suite passes locally against 2.10.2
  (2429/2429, 8 skipped by design). protoScala does not enable protoCore's
  adaptive heap.

### Changed — protoCore 2.9.4 in CI, 2026-10-02

- **CI builds protoCore 2.9.4** (tag `v2.9.4`, `9cb0ef5`) on Linux, macOS and
  Windows, the informational conformance-isolate job included; it built 2.7.0
  on Linux and 2.9.0 on macOS and Windows. The declared minimum, 2.7.0, is
  tested by one job only, the floor entry of `ci.yml`'s `test` job (Linux).
  protoIO stays pinned to 0.2.2 (`1611ff9`); protoST, built for the interop
  test, is pinned to its current `main`.
- The conformance host never dereferences `joinBlockingThread`'s release flag
  (protoScala code cannot observe a C++ flag), so protoCore 2.9.4's
  `releaseFlagRaised()` has no read to replace here; the host's comment now
  says so.
- **`embedder-conformance/isolate.join.parks` is no longer red on CI.** The
  conformance host's thread ran a fixed 300,000 iterations, which finish in
  under 150 ms on a GitHub runner, before the case demands its collection;
  the case then reported a rule-2b failure that was not protoScala's join
  (docs/CONFORMANCE.md). The thread now works for two seconds of wall clock.

### Changed — the Windows review, 2026-10-02

- **`protoscalac` builds modules on Windows.** `--emit-make` writes an NMake
  `Makefile` there (`cl /O2 /std:c++20 /EHsc /MD`, `link /DLL` against
  `protoScala.lib protoCore.lib`, every path quoted) and `--build-so` runs
  `nmake`, from a Developer Command Prompt or through the environment `vswhere`
  finds, producing `module.dll`. Directory lists are `;`-separated on Windows.
  The entry points of a generated module carry `PROTOSCALA_MODULE_EXPORT`
  (new in `<protoScala/GeneratedModule.h>`: `__declspec(dllexport)` on Windows,
  default visibility elsewhere; an addition, so `PROTOSCALA_ABI_SOVERSION`
  stays 1). Strings longer than 4096 bytes are emitted as byte arrays rather
  than literals, on every platform, because MSVC caps a string literal at
  16380 bytes. Every `transpiled/*` case and the four transpiler CLI checks now
  run on Windows CI; `tests/transpile-exclude-windows.txt` lists none.
- **Worker threads get the evaluator's 32 MiB stack on every platform.** The
  actor workers, which run every actor and `Future` body, are sized through
  protoCore's `ProtoSpace::setThreadStackBytes`, which protoCore 2.9.0 honours
  on Linux, macOS and Windows; on Windows they had the 1 MiB default, so a
  recursion inside an actor overflowed about 30 times sooner than in the main
  program. **The protoCore floor on Windows is now 2.9.0.**
- **protoIO 0.2.2 is required** (`find_package(protoIO 0.2.2)`; the sibling
  tree is checked against the same floor).
- **Relative library paths load.** `protoscala --run-module module.so`, a
  relative `PROTOSCALA_MODULE_PATH` entry and a relative provider path are made
  absolute before they are loaded: POSIX `dlopen` searches the library path, not
  the working directory, for a name with no slash, and Windows refused every
  relative path. The Windows `dlerror` stand-in now reports an error once, as
  POSIX's does, and a plug-in's `.DLL` suffix is matched without regard to case.
- **The Windows ZIP is self-contained**: protoCore's DLL (whatever file its
  imported target names, `protoCore-3.dll` since 2.9.0), OpenSSL's two DLLs by
  the names its found version gives them (configuration fails when they are
  missing, instead of globbing), OpenSSL's licence, the Visual C++ runtime
  (`InstallRequiredSystemLibraries`), and protoCore's header and import library
  for `protoscalac`. NSIS is generated only when `makensis` is found. CI unpacks
  the ZIP into an empty directory and runs it with only Windows' directories on
  `PATH`.
- **Debug and Release no longer mix silently on Windows**: configuration stops
  when protoCore's package holds no build with the C++ runtime this build uses.
- **MSVC warnings**: protoScala's own targets build warning-free at `/W3`
  (`gnu::` attributes behind a macro, the prelude's bytes as `unsigned char`,
  a size truncation in a file write, `_CRT_SECURE_NO_WARNINGS` for the
  standard C functions), and Windows CI builds them with `/WX`
  (`-DPROTOSCALA_MSVC_WARNINGS_AS_ERRORS=ON`).
- **Tests no longer excluded on Windows**: `cli/io-stdin` streams through a
  coprocess's pipes instead of named FIFOs, and `cli/io-program` and
  `cli/version` no longer put POSIX paths in the environment, which Git for
  Windows' `bash` rewrites.
- **Test counts now** (CI, 2026-10-02): Windows and macOS register 2428 tests
  and run 2425, all passing (7 skipped); Linux registers 2429 (with
  `umd/protost-interop`) and runs 2426, all passing. A local sequential run on
  Linux against protoCore 2.9.0 passes 2428/2428.
- `printf` formats in the protoST interop test use `%llu` with a cast for
  `proto_ulong`; `NOMINMAX` is defined only when it is not already.

### Added — Windows (MSVC), 2026-10-01

- **Native Windows build.** protoScala, protoCore and protoIO build with Visual
  Studio 2022; `protoscala` runs scripts and the REPL natively and installs
  with `cmake --install` (or `cpack -G ZIP`). At the time 1413 of 1416 tests
  passed on Windows 11, the three left failing in the Git Bash harness, and the
  transpiler's module build was not ported; both are closed by the review
  above. The Windows-only code is behind `WIN32` / `_MSC_VER`, with one
  exception that applies everywhere: the VM re-throws an exception after its
  catch clause (`std::rethrow_exception`) instead of inside it (see "Fixed"
  below); on Linux the suite passed 2409/2409 as before. See
  docs/INSTALLATION.md, "Windows (MSVC)".
- `.gitattributes` keeps `*.scala` LF on every platform: a multi-line string
  literal keeps its line endings, so a CRLF checkout changed what programs
  meant.

### Fixed

- **`protoscalac` could not link a module against an installed protoCore in
  a non-default prefix.** In the build tree it named protoCore's include
  directory but not its library directory, so every generated module failed
  with `cannot find -lprotoCore` (all `transpiled/*` tests and the transpiler
  CLI checks, 770 on Linux) unless `LIBRARY_PATH` was set. The library
  directory of the imported `protoCore::protoCore` target is now passed too;
  the suite passes 2409/2409 without it.
- **A StackOverflowError raised deep in a recursion could crash the process
  under MSVC.** Exceptions passing through a VM frame (`runLoop`, `runFrame`,
  `callNative`) are now re-thrown with `std::rethrow_exception` after the catch
  clause instead of `throw;` inside it. The two are equivalent under the
  Itanium ABI (Linux, macOS); under MSVC a catch clause runs before the stack
  below it is released, so each re-throw cost several KiB more and the native
  stack overflowed while the error propagated. The change is unconditional, on
  every platform. Since the Windows review the clauses that TRANSLATE an
  exception (`std::invalid_argument`, `out_of_range`, `overflow_error`,
  `bad_alloc`, `runtime_error`, a native's non-standard exception, an `await`
  that cannot suspend) capture the translated `ScalaError` and throw it after
  the catch as well, instead of inside it.

### Added — input and output (the I/O track, 2026-09-30)

- **I/O on protoIO**, the POSIX layer protoST, protoScala and protoClojure share
  (files, processes, TCP, UDP, TLS, HTTP/1.1), linked statically; the package
  gains a dependency on OpenSSL only. Scala's names wherever Scala has the thing,
  as prelude globals (LANGUAGE §4.5, tutorial chapter 18, deviations D124–D132):
  - **Standard input:** `StdIn.readLine()` (null at the end), `readInt`,
    `readLong`, `readDouble`, `readBoolean`; `Source.stdin`.
  - **The program:** `sys.env`, `sys.props`, `sys.exit`, `sys.error`,
    `Console.err`.
  - **Files:** `FileIO.readBytes`/`writeBytes` on a new immutable `Bytes` value,
    `list`, `mkdirs`, `move`, `copy`, `isDirectory`, `isFile`, `size`,
    `lastModified`, `deleteRecursively`; `"s".getBytes`.
  - **Other programs:** `Process(List(...))` / `Process("cmd")` with `!`, `!!`,
    `#<` and `run()` (`exitValue()`, `destroy()`), and `"cmd".!` / `"cmd".!!`.
  - **Sockets:** `Socket`, `ServerSocket` (`accept`, `tryAccept(ms)`),
    `DatagramSocket`, `startTls`, `setSoTimeout`.
  - **HTTP:** a requests-scala-shaped client (`Requests.get/post/put/patch/
    delete/head/send`, also as `requests`) and `HttpServer(port) { req =>
    Response(...) }` served on actors, with protoIO's request limits
    (400/414/431/413) and header validation.
  - **Exceptions:** `EOFException`, `FileAlreadyExistsException`,
    `InterruptedIOException`, `SocketTimeoutException`, `SocketException`,
    `ConnectException`, `UnknownHostException`.
- **The actor pool grows while workers block in I/O** (up to 256 workers), so an
  actor waiting on I/O another actor must answer cannot starve the pool.
- 44 conformance fixtures (`tests/conformance/30-io/`) and three CLI checks
  (`io-stdin`, `io-program`, `io-blocking-pool`).

### Changed

- **`getLines()` answers a streaming `Iterator[String]`, and a `Source` is
  consumed as it is read, as in Scala.** It used to answer a `List[String]` and
  read the file whole when it was opened (D100 narrowed, D101 retired). Code
  that read a source twice, or indexed `getLines()`, writes `.toList` — as the
  same code must on the JVM.
- **protoCore 2.6.1 or newer is required** (was 2.2.0): the actor pool now
  creates threads from worker threads.
- **protoIO is a build requirement** (an installed `protoio-dev` package or a
  sibling `../protoIO`), and with it OpenSSL's development files.
- Conformance programs run with `/dev/null` as standard input.

### Fixed

- **`obj.p(args)` applies the result of a member written without a parameter
  list**, as Scala does (`sys.env("HOME")`); it raised "wrong number of
  arguments" unless the argument list was empty.
- **`String.split` drops trailing empty strings**, as Java's `split` does, so a
  line-terminated text splits into its lines: `"a\nb\n".split("\n")` was
  `List(a, b, )` and is `List(a, b)` (verified against scalac 3.9.0).

### Known issues

- **Cold start regressed by about 5 ms** (a larger prelude, and OpenSSL loaded at
  start-up), so DESIGN §1's 25 ms budget is no longer met; the options are
  recorded in DECISIONS-LOG for the maintainer.

### Build

- **`umd/protost-interop` links OpenSSL.** protoST 0.5.0's runtime has sockets
  and https, so its static libraries need `OpenSSL::SSL`/`OpenSSL::Crypto`;
  without them the interop test did not link and CTest reported it "Not Run".
  Since protoST moved onto protoIO the test links `protoIO::protoio`, which
  brings OpenSSL with it.

### Fixed

- **The actor scheduler no longer uses `std::counting_semaphore`.** libstdc++ 13's
  implementation can lose a wakeup: `_M_release` notifies only when the count was 0,
  so a waiter that lost the compare-and-swap for a permit can sleep on a stale
  non-zero count and miss every later release. In protoST (S19) this left a worker
  parked with a permit available and the runtime waiting on its join, about once
  per 1,000 launches under load. The scheduler's `work_` is now
  `runtime/Semaphore.h`, which sleeps only on 0 and notifies on every release.
  No hang was observed in protoScala; the hazard was the same code path.
  Tests: `Semaphore.*` in the unit suite.

### Tests

- **`ProtoSTInterop.AForeignObjectsStateIsReadThroughTheCallersContext`**: a
  protoST class read through protoScala's context answers its own
  `__class_name__`, and a write through protoScala's context is seen through
  protoST's. It fails with protoCore 2.5.0, where each space had its own table
  of mutable states (protoST K4), and passes with the process-global table
  merged into protoCore after 2.5.0. `docs/INTEROP.md` states the requirement.

### Added

- **The cross-runtime call, demonstrated rather than argued.** `proto_module_init` now
  returns a **module object** carrying one `proto::ProtoMethod` cell per exported
  top-level function, so another runtime on the same object kernel calls into a
  transpiled protoScala module with three protoCore calls and no protoScala anything:
  `createSymbol`, `getAttribute`, `asMethod`. `tests/interop/foreign_caller.cpp` is that
  caller — it includes `protoCore.h` and one shim header whose only `#include` is
  `protoCore.h`, and the harness **greps** it for the name `protoScala` and fails if it
  appears, so its independence is checked and not described. The host side is
  `Session::withModule`, which closes its guards **before** handing the object over: a
  caller that needed a protoScala guard must fail rather than pass for the wrong reason,
  and `gen::enterMethod` installs the linking host itself for the duration of each call.

  The exported cells are a *second* view of the same block, not a replacement — the
  function objects the module's own top level binds still carry the arity, method-ness
  and capture slots that nineteen places inside the runtime read. Only a `def` that
  captures nothing is exported, because a bare cell is called with no `self` and a
  capturing block reads its captures from `self`; a top-level `def` captures nothing by
  construction. Four calls are checked end to end — two `Int` returns, a `String`, and
  one that raises and crosses the boundary as a catchable C++ exception — against the
  values the **interpreter** produces from the same source, and four mutations
  (`tests/mutations/apply.py X1`–`X4`) each turn the case red.

  Two limits are on the record rather than left to be discovered. Exported cells mean
  **one `Session` per process**: a cell is a bare function pointer with nowhere to carry
  its host, so `gen::linkModule` refuses a second host instead of choosing between two
  preludes. And no *other runtime* has taken the call up yet — protoPython, protoJS and
  protoST would each need a change in their own repository. What is proven is the claim
  the phase set out to prove: the call needs protoCore and nothing else.
  ([`docs/INTEROP.md`](docs/INTEROP.md) §8)

- **`try` / `catch` / `finally` transpiles (D120): the frame has its retry loop.** One
  loop per **block**, not per `try`, with the resume `switch` inside the `try` — C++
  forbids jumping *into* a try block and permits jumping within one — so the handler body
  is re-protected by the same table, exactly as `ExecutionEngine::runFrame`'s `continue`
  re-protects it. That is what lets a frame catch a **second** exception: one raised by
  its own handler body, by a non-matching cascade's `RETHROW`, or by a `finally`.
  `20-exceptions/nested-try.scala` is that case and it runs transpiled; the deviation
  entry had measured the alternative at 11 fixtures red.

  The classification lives once, in `gen::handleCaught`, which re-raises the in-flight
  exception with a bare `throw;` and reproduces what `runLoop` and `runFrame` do together.
  So a generated file writes exactly **one** `catch (...)` — and a block with no protected
  region writes **none**, which `tests/cli/transpiler-cli.sh` checks in both directions.
  The `std::logic_error` arm that keeps D74 sits **after** `std::invalid_argument` and
  `std::out_of_range`, which derive from it and *are* translated by the interpreter;
  putting it first would make them escape as defects, which is mutation `R1`. The handler
  search runs **before** `materialise`, so the uncaught path allocates nothing, as an
  interpreted frame's does not. `pc` is assigned before every instruction that can raise
  and nowhere else, because the search reads it and a stale `pc` finds the wrong region.

  Fixtures: **704** of 922 now run transpiled (was 626), 157 excluded (was 235). Corpus:
  **176** of the 191 the interpreter passes (was 158), **95** checkfile-verified (was 91),
  still **0** divergences. What remains is 9 corpus tests for named arguments and defaults
  (D121) and 6 for imports (D123).

  One arithmetic note, because the numbers do not move monotonically: each reason code
  names the **first** refusal found, so closing D120 raised **D113 from 31 to 39** — eight
  of the 86 are `await` inside a `try`. The harness found them by failing, naming each one
  as "refused and not on the exclusion list", which is the bidirectional guard doing
  exactly its job.

- **A compiled module is importable: `CompiledModuleProvider` (alias `compiled`, GUID
  `protoScala-compiled-v1`).** `import util.Strings` finds `util/Strings.so` under
  `PROTOSCALA_MODULE_PATH` and then `<prefix>/<libdir>/protoscala/modules`, and
  `protoscala --version` prints the list it searched, because that list is the whole
  surface and without it a missing module and a mis-set path look the same.

  It is installed **after** `provider:scala`, so a `.scala` beside a `.so` still wins and
  installing a compiled module cannot change the meaning of an import that already
  resolved. It loads any conforming `.so`, generated or hand-written — only
  `proto_module_init` is required, the version accessor is optional — and refuses one that
  exports `proto_module_main`, because a script is not a module (D8), with the wording D91
  already uses on the source path. Under P3 its own GUID makes a compiled `util.Strings`
  and a source `util.Strings` two modules rather than two names for one.

  Two things it needed that the plan did not foresee. `proto_module_init` reaches
  `gen::currentContext`, which needs an active protoScala call context, and a compiled
  module is loaded from two places that have none — the **compiler**, while resolving an
  `import`, and protoCore's own resolver, when another runtime asks. The provider
  therefore carries its host's engine and layout and installs them for the initializer,
  which is the same handover `gen::enterMethod` makes for a foreign call and carries the
  same consequence: one protoScala Session per process while compiled modules are in use.
  And the handles are never `dlclose`d, because a module object published under P3 is
  rooted for the life of the process and its methods are code inside those libraries.

  **What it binds is a foreign module: late binding.** The `ExportsRec` tables that would
  carry a `ClassInfo` across and keep early type binding are **not built**, so a pattern
  match or a `new` against a compiled module's class does not compile. That is the one
  respect in which a compiled module is less than a source module, and it is in
  `PROTOSCALAC_SPECIFICATION` §8 rather than left to be discovered.

  Six behaviours in `cli/compiled-provider`, five in `unit/Provider.*`, and four
  mutations (`apply.py P1`–`P4`). One of the four is on the record because it found a
  hole: reversing the chain order left the shell test green, since `Session::load`
  consults the source loader itself and reaches the chain only on a miss — so the order,
  which decides for every *other* runtime, was untested until
  `Provider.CompiledComesAfterSourceInTheChain` asserted it on the chain's contents.

- **Classes, traits, objects, case classes and enums transpile (D118), and `super`
  with them (D122).** `gen::constFrom` rebuilds a `ClassSpec` from the generated static
  tables and the interpreter's own `makeClass`, `instantiate` and `superSend` do the
  work, so "one implementation, two consumers" still holds — nothing about class
  semantics is written twice. `object Main extends App` is supported through
  `gen::runApp`: for such a unit the program **is** the object's initialisation (D104),
  and calling an `@main` that does not exist had made four fixtures run their top level
  and print nothing.

  The effect on the two differentials is the reason this was the next task and not one
  of several. Fixtures: **626** of 922 now transpile, compile and run (was 360), with
  235 excluded (was 500). Corpus: of the 191 in-scope Scala 3 `tests/run` tests the
  interpreter passes, **158** pass transpiled (was 5) and **91** of those are verified
  against the corpus's own checkfile (was 1) — with **zero** divergences, in either
  direction, before and after. One change moved the fixture count 1.7× and the corpus
  count 31×, which is the clearest statement available that a fixture-only differential
  measures the fixtures.

- **`protoscalac`, a transpiler from protoScala to C++, and `libprotoScala.so` for
  it to link against (Phase 7, first cut — NOT the whole phase; see *Known
  limitations* below).** `protoscalac foo.scala --build-so` runs protoScala's own
  lexer, parser, desugarer and compiler and then emits C++ from the resulting
  `BytecodeModule` tree instead of running it; `make` builds it into a `module.so`;
  `protoscala --run-module module.so` loads and runs it. `ldd` names
  `libprotoScala.so.1` and `libprotoCore.so.3`, which is the honest statement of what
  loading such a module costs.

  **What it is for, so it is not mis-read.** A transpiled module's functions are
  `proto::ProtoMethod`s, and a `proto::ProtoMethod` is callable by any runtime in the
  family; protoScala bytecode is not. Track Y had already proved that *values* cross a
  runtime boundary without copying and that a foreign runtime **cannot call** a
  bytecode method. Cross-runtime *calls* are the capability this adds. It is **not** a
  performance feature — the generated C++ calls the runtime dynamically, so it removes
  the front end and the dispatch loop's `switch` and removes neither dynamic dispatch
  nor the cost of a send — and it is **not** justified by start-up, where the prelude
  image already took parse + desugar + compile (82 %).

  **One semantics, two consumers.** Every opcode body lives once, in
  `src/runtime/OpcodeOps.h`, and both `ExecutionEngine::runLoop` and the generated C++
  call it. The transpiler cannot drift from the interpreter because there is nothing to
  drift from, and a second implementation inside the emitter would be a defect
  regardless of whether it were correct.

  **P1 is structural here, not remembered.** The emitter tracks the operand-stack depth
  at emit time, so every stack access is a constant index into the frame's traced
  automatic locals and there is **no expression-temporary mechanism at all**;
  `tests/cli/transpiler-cli.sh` greps the generated output for a C++ local holding a
  value, and for a `catch`, and finds neither. `JUMP_BACK` emits `gen::safepoint(C)`,
  without which a generated loop reclaims nothing while looking healthy (P4 rule 1).
  `#line` directives point at the `.scala` file, so g++, GDB and LLDB report Scala
  lines.

  **The decision that made a correct first cut possible came from four measured wrong
  answers, not from reasoning.** A transpiled function object the runtime cannot
  recognise is a wrong answer with **no error**: `Try.apply` refused it; a `Map`'s
  arity-deciding `map` read its arity through `compiledModuleOf` and defaulted to 1, so
  `map { (k, v) => … }` was called with one argument; a by-name parameter was never
  forced, so a `Function` reached arithmetic; and eta-expansion reads `arity()` too.
  The fix is not a second callable shape: **a transpiled block IS a `BytecodeModule`**,
  one with no code words, carrying the real arity, variadic, method, paramless and
  capture-slot metadata, whose `nativeEntry()` is the block's `proto::ProtoMethod` and
  which `ExecutionEngine::execute` calls in one added branch. All nineteen
  `compiledModuleOf` call sites are then correct **unchanged**, because the metadata is
  where all nineteen already look.

  **Two harnesses, and the second exists because the first has a blind spot.** The
  fixture differential runs every one of the **921** registered conformance fixtures
  through transpile → `make` → `--run-module` and judges it against the fixture's own
  first-line directive: **921 pass, 0 fail**, of which **360** transpiled, compiled and
  ran, **61** were correctly rejected at compile time, and **500** are excluded as
  refusals with a reason code. Its three anti-rot guards are that a C++ compile failure
  is always a FAIL, that a refusal is a FAIL unless the fixture is listed, and that a
  **listed fixture which now works is a FAIL naming itself**.

  The corpus differential runs the Scala 3 `tests/run` corpus down both paths, because
  the fixture differential proves the transpiler agrees with the **interpreter**, not
  with Scala. Over the 601 in-scope tests the interpreter passes **191 (31.8 %)**, and
  of those the transpiler **refuses 186**, runs **5** — one checkfile-verified — and
  **diverges on none**, in either direction. **Zero divergences and almost no
  coverage**: the rule is satisfied vacuously, because a `tests/run` test *is*
  `object X { def main … }` and a class is exactly what the first cut refuses. So
  **the 360 is what our fixtures are made of, not a third of Scala** — which is the
  finding the fixture harness could not have produced.

  `docs/PROTOSCALAC_SPECIFICATION.md` is the specification of record. The build gains
  one shared library with `SOVERSION 1` and exactly **one** installed header,
  `include/protoScala/GeneratedModule.h`, which is the whole published surface.

- **`import Obj.*` works again (Track X), and that was a regression we made.**
  Phase 6 turned `import` into a module-loading form and, without recording it
  anywhere, removed plain Scala's member import with it: `enum Color: case Red,
  Green` followed by `import Color.*; println(Red)` failed with
  `ImportError: no module found for 'Color'`. `docs/LANGUAGE.md` §3.2 documented
  `import` only as file-modules and never said the ordinary form had gone. It is
  idiomatic Scala, it is what a first user hits in their first file, and it is
  back — with `import Obj.{a, b}`, `import Obj.a as b` and `import Obj as O`, on
  an `object`, a companion object or an `enum` as the prefix.

  **The rule that tells the two kinds of `import` apart:** the longest dotted
  prefix of the path that names something already **in scope** wins, and the
  import reads its members; if no prefix does, the path is a module to load,
  exactly as in Phase 6; a family prefix (`py.`, `js.`, `st.`, `clj.`) wins over
  both. Scala's own resolution has the same shape — a definition in scope shadows
  a package of that name — so a file that defines `object util` and writes
  `import util.Shapes` gets its own object in either language, and says
  `ImportError: util has no member named 'Shapes'` rather than silently reading
  the file. "In scope" means a term whose class the compiler knows: a wildcard has
  to enumerate the prefix's members, and a `val` has no static type to enumerate
  (D4), so `import someVal.*` is not a member import and falls through to the
  loader and its message. A prefix that is neither still gets Phase 6's
  `ImportError`, naming every path it tried (**D105**).

  Two things the implementation turns on. An `enum`'s cases and a template nested
  in an object are lifted to top-level definitions with **dotted** names
  (`Color.Red`), so they are not members of the companion and a wildcard that only
  walked the companion's member map would bind nothing — `import Color.*` reads
  both the members and the lifted names. And with no selector list the **last**
  path segment is the name being imported, so the prefix search leaves it:
  `import B1.B2` binds `B2`, not the unspellable `B1.B2`. That second one was a
  real bug in the first version of this change, found by writing the fixture for
  it: `import Holder.Even` bound nothing at all, and an `unapply` reached that way
  could not be used as a pattern.

  Verified against **scalac 3.9.0** by running the same program under both: the
  wildcard, named, renamed, `enum` and companion cases print byte-identical lines.
  17 conformance fixtures in `tests/conformance/28-member-imports/` plus one
  tutorial fixture, with 12 named mutations built and run and every fixture turned
  red by at least one. In-scope corpus rate **178/601 → 183/601 = 30.4 %**, and
  zero regressions anywhere in the 1654-file corpus. Two gaps this exposed are
  recorded rather than fixed, both pre-existing and both in STATUS.md: an imported
  member cannot be an **assignment target** (the module form has always had this),
  and `import someVal.*` is refused where Scala accepts it.

  **Cold start.** Track X adds four prelude declarations, ~240 µs at the recorded
  60 µs/class, and the measurement cannot see them: three interleaved rounds
  against a binary built from `b7f6afd` put the Track X binary 0.69 ms *faster* on
  the script median and 0.32 ms faster on the REPL median, against a within-binary
  spread of 1.2–2.5 ms. What must be said plainly is that the **25 ms budget was
  not re-certified**: `benchmarks/cold-start.sh` exits 1 for both binaries on this
  host, including the unmodified tree the recorded 23.73 ms came from, because a
  second agent was building throughout at load average 5.5–6.5 against 2.97 for
  the 0.6.0 measurement. Neither confirmed nor refuted, and Track X is not what
  would have broken it. STATUS.md carries the table.

  **Settled since: the budget is MET**, re-certified at 0.55 busy CPUs, and this
  entry's "not re-certified" was the right call on the host it had. See the
  *Changed* entry below.

- **The Predef surface (Track X): `assert`, `assume`, `require`, `???` and
  `App`.** None of them existed. Every Scala program that checks an invariant or
  leaves a body unwritten failed at the first line with `Not found: assert`, and
  nothing in this repository said so — the gap was found by running the Scala 3
  compiler's own `tests/run` corpus (1654 single-file programs, dotty
  `a68b419c`), not by our own tests — every one of which was written here and
  therefore encodes the same blind spot. (The count is deliberately not quoted:
  the argument is that *all* of them share our authorship, and the total moves
  with every fixture added. `ctest --test-dir build_release -N | tail -1`.)

  Exception types and message texts were verified against **scalac 3.9.0** and
  match it exactly, including the two details a shim gets wrong: a call with **no**
  message gets the bare prefix (`assertion failed`, never
  `assertion failed: assertion failed`), and a message of `null` is still a message
  and is reported as `null`. `assert`/`assume` raise `AssertionError`, `require`
  raises `IllegalArgumentException`, `???` raises
  `NotImplementedError("an implementation is missing")`; the two new exception
  classes extend `Error`, as Scala's do, so `catch case e: Exception` does not
  swallow a failed assertion. The message is by-name, so an assertion that holds
  never builds it. Scala's `assert` is a macro that `-Xdisable-assertions` can
  elide; these are methods, and nothing elides them (**D103**).

  `object Main extends App` now runs the object's body as the program, the way
  Scala's `App` does, rather than being a marker trait that silently does nothing.
  It is deprecated in Scala 3 in favour of `@main` — which protoScala already
  supported — and is kept because it is what a decade of Scala teaching material
  writes. Three restrictions Scala does not have, each a compile error naming both
  candidates: one App object per file, not an App object *and* an `@main` in the
  same file, and none in a module (**D104**).

  All of it is written in `lib/prelude.scala`, in protoScala, on no new natives:
  an assertion is a condition test and a `throw`, so there is nothing below the
  language to reach for, and the decisions that matter — which exception, which
  text — are then readable where a reader looks for them, which is the same
  argument Track F used for `Source` and `FileIO`.

  **What it bought, measured on the same instrument before and after:** the
  in-scope corpus rate went from **75/601 = 12.5 %** to **178/601 = 29.6 %**.
  15 conformance fixtures in `tests/conformance/27-predef/`, and each one was shown
  to be capable of failing: 11 named mutations of the implementation were built and
  run, and every fixture is turned red by at least one of them.

- **File input and output (Track F): a program can read its own input.**
  Reading is `scala.io.Source` under Scala's own names — `Source.fromFile(path)`,
  `Source.fromFile(path, enc)`, `Source.fromString(s)`, and `mkString`,
  `getLines()`, `close()`, `isOpen`. Writing is `FileIO.write` / `append` /
  `exists` / `delete`: four operations, one call each, and deliberately **not** a
  simulated `java.io.PrintWriter`, because there is no Java interop to build one on
  and imitating one would mean inventing a `Writer`, a stream hierarchy, a `flush`
  and a buffering policy (D102).

  Every behaviour of the reading half that can be checked was checked against
  **scalac 3.9.0** rather than assumed: which exception class each failure raises,
  the `<path> (<reason>)` shape of its message, and every rule for splitting lines
  — on `\n`, `\r\n` and a lone `\r`, the terminator stripped, a trailing terminator
  adding no final empty line, and an empty file answering no lines rather than one
  empty one. Two divergences are deliberate and documented: `getLines()` answers a
  `List[String]` because there is no `Iterator` (D100), and a source may be read
  again because the file is read when it is opened, where Scala's is consumed as it
  is read (D101).

  Errors were the point of the exercise. Every syscall's result is checked,
  including `close` on the write path, where some filesystems report a failed write
  for the first time; a short `write` loops rather than being mistaken for a whole
  one. Every failure raises a prelude `Throwable` a Scala programmer would think to
  catch, with a message naming the path and saying what went wrong:
  `IOException`, `FileNotFoundException`, `CharacterCodingException` and
  `MalformedInputException` join the hierarchy in the JVM's own shape, with
  `IOException` under `Exception` and not `RuntimeException` (D97). The reason in a
  message is spelled in English from an errno table rather than taken from the
  localised `strerror` (D98). UTF-8 decoding is strict as the JVM's is — an overlong
  form, a surrogate, a value above U+10FFFF and a sequence truncated at end of input
  are all refused rather than turned into replacement characters (D99). A path
  holding a NUL byte is refused rather than silently truncated at the NUL, which
  would have operated on a different file than the program named.

  44 conformance fixtures, and each one was shown to be capable of failing: 22
  mutations of the implementation were built and run, and every fixture is turned
  red by at least one of them.

- **Tutorial chapter 16, "Reading and writing files"**, dual-audience, with a
  conformance fixture for every runnable snippet and a check that each snippet is
  verbatim its fixture's body. For the Python and JavaScript reader it puts reading
  a file beside `open()` and `fs.readFileSync`, with the four things that do not
  carry over, and a table of the writing operations in all three languages.

### Known limitations

- **Phase 7 is incomplete, and what it does not do is still a list.** `protoscalac`
  refuses three things at transpile time, each with a named message and a source
  position, and never mistranslates: `import` (**D123**, 87 excluded fixtures and 6 corpus
  tests), `await` (**D113**, 39) and named arguments and default values (**D121**, 31
  fixtures and 9 corpus tests). The first cut also refused classes (**D118**), `super`
  (**D122**) and `try`/`catch`/`finally` (**D120**); all three are now supported.

  **D121 is the most valuable thing left**, and not because of its 31 fixtures: the
  corpus differential's `full`-shim row reads **0** solely because the harness's own
  Predef shim declares `def assert(cond: Boolean, msg: Any = "assertion failed")`.

  Two parts of the phase are **not built**: the `ExportsRec` tables that would let a
  compiled module be imported with **early type binding** rather than as a foreign
  module, and the measurement task. The exports tables were deprioritised on a measured
  basis and the basis is stated: no fixture and no corpus test depends on them, where the
  retry loop (D120) is 86 fixtures and 18 corpus tests. The version is deliberately **not** bumped to
  0.7.0: the phase has not shipped.

### Changed

- **The cold-start verdict is MET, and the `MISSED` correction published earlier
  the same day is withdrawn as a load artefact.** Two corrections in one day is not
  a good look, so the mechanism is on the record rather than glossed: the `MISSED`
  reading gated on a load **average** of 1.84 while its own `mpstat` never put the
  foreign load below **2.3 of 12 busy CPUs**. Re-measured at **0.55 busy CPUs**
  (`mpstat` idle ~95 %), three interleaved rounds, 21 runs per cell, **378 runs all
  verified**, `benchmarks/cold-start.sh` exiting **0 in 24 of 24 cells**: shipped
  `Release` **21.63 ms** (script) / **22.32 ms** (repl), `RelWithDebInfo`
  indistinguishable at 21.73 / 22.20 (0.10–0.12 ms apart against 1.5–12.7 ms
  within-cell spreads).

  **The control that settles it is the same binary at two loads**, not a rebuild:
  `build_rwdi/protoscala`, untouched since the loaded window, read **28.37 / 27.97 ms**
  there and **22.16 / 22.02 ms** here. Load was the variable, and 0.6.0's 23.73 /
  23.89 ms both reproduces and is beaten.

  **The durable lesson, which outlasts the number: a cold-start claim states
  MEASURED IDLE, never a load average.** A load average counts runnable *and*
  uninterruptible tasks and lags by design. The two verdicts differ by nothing but
  the host, and the wrong one gated on the wrong metric.

  Two operands stay, and one shrank. The harness's own floor is **4.67 ms** and is
  **not simply additive** — 42 bare runs average **19.5 ms** against the harness's
  21.6 ms median, so only about **2 ms** of it shows and the ~5 ms must **not** be
  subtracted to claim 16.6 ms. It remains **stated, not deducted**: the done-when is
  the script's exit status. Start-up is still **kernel-bound**, 0.172 s user against
  0.669 s sys, sys 3.9× user — a direction, not a defect. **E5's headroom corollary
  is restored with its arithmetic corrected:** about **3.4 ms** of margin on the
  script case, not the 1.3 ms the 0.6.0 entry claimed, so a protoCore space image is
  open on its merits rather than as a blocker. Full write-up:
  `benchmarks/reports/2026-09-26-quiet-window.md` §1.

- **The worked example (`examples/log-report/`) opens `sample.log`.** It was
  written around the absence of file I/O and carried the log twice, once as the real
  file and once as a triple-quoted string in `report/Sample.scala`, with a diff in
  `tests/cli/examples.sh` keeping the two in step. All of that is gone.
  `report/Sample.scala` is three lines. The log's path is the program's first
  argument, defaulting to `"sample.log"`, and the fan width moves to the second;
  the documented invocation becomes `cd examples/log-report && protoscala
  Main.scala`, because a data path is resolved against the working directory here
  exactly as on the JVM. The diff that guarded the duplication is replaced by a
  check of the property that matters: the program is run against an edited copy of
  the log and must produce a **different** report.

- The conformance runner honours `PROTOSCALA_RUN_CWD`, so a fixture that
  demonstrates file I/O can name its files the way a reader would (`"notes.txt"`)
  and still never write into the source tree. Unset, nothing changes.

### Fixed

- **`cmake --install --component protoScala` did not install `libprotoScala.so`.** In
  `install(TARGETS)` an option after an artifact keyword belongs to that artifact group,
  so the single trailing `COMPONENT protoScala` bound only to `PUBLIC_HEADER` and the
  library landed in the `Unspecified` component. The command `docs/INSTALLATION.md` tells
  users to run — and the one CPack uses per component — therefore installed `protoscalac`
  and the header but not the library they link, and an installed `protoscalac` died with
  `error while loading shared libraries: libprotoScala.so.1`. Broken since the shared
  library was added, and invisible because nothing in this repository had ever installed
  and then run the result. `COMPONENT` is now on every artifact clause, with
  `NAMELINK_COMPONENT` for the development symlink.

- **`protoscalac` could compile a module against a stale `protoCore.h` and produce one
  that linked, loaded and crashed.** The generated `Makefile`'s `-I<prefix>/include`
  *adds* to the compiler's default search path rather than replacing it, so on a prefix
  with no protoCore headers `#include <protoCore.h>` resolved to
  `/usr/local/include/protoCore.h` — a February copy of a different protoCore. The module
  built and linked cleanly and then segfaulted in `ProtoObject::newChild`, called from
  `gen::makeFn`, with no diagnostic. It now **refuses** when `protoCore.h` or
  `protoScala/GeneratedModule.h` is not on its own include path, prints the directories it
  searched, and names `PROTOSCALAC_INCLUDE_DIRS`. This is the include-path twin of the
  standing `ldd` rule about `/usr/local`'s stale library: the same hazard one step
  earlier, and it produces a crash instead of a link error.

  Both were found by Task 14 Step 5, which installs into a scratch prefix and runs what
  it installed. The step is the whole reason they are not still there.

- **The actor scheduler's second data race is fixed: `finishTurn` no longer reads
  shared per-actor state after releasing the claim.** Its non-suspended path used to
  CAS `sched` 1→0 and *then* call `hasWork`/`highestPendingBand`, which read
  `ActorState::pendingIdx` and walk the actor's `__pend<n>__` list — while the worker
  that claimed the actor next was writing both. The single-method invariant was never
  broken (no two workers in one turn; protoClojure's session-19 hole is absent); the
  narrower guarantee that `ActorState` is touched only by the claim holder was. It now
  decides **under** the claim, and on the work-known path keeps the claim and hands the
  actor straight back, exactly as the `s == 2` branch already did.

  **`pendingIdx` deliberately stays a plain `unsigned`.** Making it atomic was the
  obvious change and the wrong one: it would have silenced the single line TSan could
  see and left both real hazards — the `__pend<n>__` attribute race and a P1 hazard —
  exactly as they were. The P1 half is the one that mattered: `hasWork` held that list
  in a bare C++ local across `asList(ctx)->getSize(ctx)` while the new owner replaced
  the attribute, leaving it reachable from no root, no attribute and no automatic
  local — the shape `Mailbox.cpp:50-54` documents as a crash under a small heap. It was
  **not observed to crash** in 6 runs under ceilings of 20,000–500,000 cells, and that
  is recorded as *not demonstrated* rather than as absent.

  **Two things had to be got right before the evidence meant anything, and both were
  wrong at the first attempt.** The workload: the 8 × 25,000-send stress case that
  produced the original report almost never reaches the window, because with senders
  hammering one actor `sched` is 2 at the end of nearly every turn and the re-check
  happens under the claim — 0 firings at 4, 8 and 16 workers. Six sender threads
  trickling one message at a time over 64 actors enter it ~18,000 times a run. The
  detector: a temporary `inTurn` mark sampled at *entry* to `hasWork` reported 0
  overlaps in ~20,000 window entries, every run; `hasWork` loops over three bands and a
  second worker can claim part way through, so widening it to span the whole read
  produced **2 firings in 6 runs** — and its "two workers in one turn" branch never
  fired, which is what confirmed the invariant. ~20,000 entries with zero overlaps is
  the shape a too-narrow detector produces, not a clean bill.

  The proof is therefore a **differential on a workload that reproduces the race**,
  because the original report appeared once in four runs and its absence would prove
  nothing. Under TSan at 12 workers: **pre-fix 4 and 4** reports, all
  `ActorScheduler.cpp:237 in nextMessage` (`pendingIdx[band] = 1`, the sibling write to
  the `:227` first reported); **post-fix 0, 0, 0**; both printing the verified total.
  The stress case is also 0 protoScala-sited in three runs, printing `200000`.

  The `SparseListAlgorithms.h` population **survives**, as predicted in writing before
  the run, because a control of 8 plain threads touching no actor already produced 13
  of them — so this fix reassigns nothing to or from protoCore. New fixture:
  `tests/conformance/13-actors/concurrent-sends-no-race.scala`, which **has no mutation
  that turns it red and says so in its header** — the pre-fix code printed the correct
  total every run, because the cursor half is benign. All instrumentation was removed;
  `ActorScheduler.h` is byte-identical to its pre-experiment state.

- **The `Thread.start` data race ThreadSanitizer found is gone, and the global it
  lived in is gone with it.** `ActiveCallContext g_threadBlueprint` was a plain
  non-atomic global: the spawning thread wrote it, the spawned thread read it, no
  happens-before edge, and one global shared by every `Thread.start`. The engine
  and the layout now travel in the spawned thread's own argument list as two
  tagged `SmallInteger` addresses beside the handle — the mechanism
  `ActorScheduler::ensureStarted` already uses for its workers. They are written
  before `ProtoSpace::newThread`, so **thread creation is the happens-before
  edge**, and each spawn carries **its own** pair, so two spawns with different
  engines or layouts are each correct. Making the global's fields atomic would
  have silenced the report and still installed whichever value was written last;
  that is why it was not the fix. `Thread.start` now raises
  `IllegalStateException` rather than publish a null blueprint if no runtime is
  active.

  The proof is the sanitizer differential, not a fixture, and the reason is
  stated rather than skipped: R5 gives a process one engine and one layout, so no
  Scala program can distinguish the two designs, and a fixture that cannot fail
  without its fix is not evidence. Under `-DPROTOSCALA_SANITIZER=thread` against
  an instrumented protoCore, on the 8 × 25,000-send stress case — **before**: 3
  reports whose site is under `protoScala/src` (`ActorPrimitives.cpp:431` twice,
  `ActorScheduler.cpp:227` once) out of 989; **after**: **0** in each of three
  runs, out of 727, 770 and 805 — every remaining report has a protoCore site —
  and all four runs printed `200000`.

  *Correction, later the same day:* those three are the **stress log alone**, which
  that sentence did not say. Across all five logs there are **5** protoScala-sited
  reports and **2** distinct races: the plain-threads control run reports the same
  `g_threadBlueprint` global twice more, summarised at `ActorPrimitives.cpp:407`
  (the read side) rather than `:431` (the write side), which each report's own
  `Location is global … g_threadBlueprint of size 16` line settles. **The fix covers
  all four.** The control run was not repeated after the fix, so its zero is
  reasoned from the mechanism being gone rather than measured — stated rather than
  claimed.

  Two records corrected while doing it: the earlier claim that exactly **one**
  race named a protoScala site, and the claim that the actor scheduler produced
  no race of its own. Both were wrong; the missed report is
  `ActorScheduler::nextMessage` writing `ActorState::pendingIdx[band]` against
  another worker's read. It reproduced once in one run and in none of the three
  post-fix runs, is **not** diagnosed, and is **not** claimed fixed.

- **A cross-runtime import works: `import st.<module>` loads a protoST module,
  binds its members and shares its values with no copy at the boundary.** Phase 6
  measured this as a miss and concluded it needed a change to protoCore's UMD
  contract. It did not, and protoCore is untouched: a `ModuleProvider` is an object
  with its own state, so a provider takes its runtime from that state instead of
  from the caller's `ctx->space` — which is a space it does not own when the caller
  is another runtime — and uses `ctx` only to allocate the result in the caller's
  context. The provider change is protoST `e82682b`.

  Two per-space facts came out of it. A provider must run a module's top level in
  its OWN space, or the module's literals intern in the caller's symbol table and
  the provider's own later lookups miss. And it must rebuild the module namespace
  with keys interned in the CALLER's space, because an attribute key is an interned
  symbol's address and protoCore interns per `ProtoSpace`: a short name matched
  across spaces by accident (protoCore embeds it in the pointer word) and a 7-byte
  one missed silently. Only the mapping is rebuilt; the values are the protoST
  objects themselves.

  `umd/protost-interop` prints both addresses of the same class read from both
  runtimes, with the same `getHash` from either side, and asserts that it survives
  a forced collection in each space with the cycle counters checked. It also
  asserts what is refused: an import from another thread, and a process holding
  two protoST runtimes. `PROTOSCALA_PROTOST_INTEROP` now defaults to ON, so the
  test runs whenever protoST is found beside this tree.

  Unchanged, and stated in `docs/INTEROP.md` §6: a cross-runtime **call** does not
  work (a protoST method is `__bc_ptr__` plus protoST's engine, not a
  `proto::ProtoMethod`); `py`, `js` and `clj` still have no provider, and §6.1
  records the four measured reasons `py` could not follow `st`, including that
  protoPython ships no numpy. Both `py` fixtures stay `XFAIL`.

### Changed

- **`Future` takes its body by name** — `Future(expr)` and `Future { … }`, as in
  Scala, instead of `Future(() => expr)`. The maintainer overturned D47 on
  2026-09-23 on the ground of least surprise for the Scala programmer.
- **An actor handler may return a bare `newState`** as well as
  `(newState, reply)`. With no reply the ask's future completes with `()`, so `?`
  on such an actor is a `Future[Unit]`. A `Tuple2` result is still read as the
  pair form. The maintainer overturned D45 on 2026-09-23, same ground: a handler
  that only updates state should not have to invent a reply.

### Added

- **By-name parameters** (`x: => T`) on a `def` (any parameter list, including a
  curried one), a method, and a plain constructor parameter. The call site
  compiles the argument into a thunk and the body forces it on every read, so an
  argument used twice evaluates twice and one never used never evaluates —
  verified against scalac 3.9.0. New opcode `FORCE_THUNK` (38).
- **D53**: a by-name parameter is honoured only where the compiler resolves the
  call site to the declaration. A method reached through a dynamic send, and a
  `def` taken as a function value, evaluate the argument once at the call.
  Scala resolves all of these from static types.

## [0.6.0] - 2026-09-24

Phase 6: modules, UMD, the precompiled prelude and packaging. Built against
protoCore `983bbf98` (2.1.0) — **Phase 6 needed nothing new from protoCore**
(P3), and the one place it might have is recorded as an escalation rather than
patched.

### Added

- **`import` is a binding form.** It resolves at **compile time**, through a
  `ModuleLoader` seam the compiler holds a pointer to, which is what makes an
  imported class usable as a **type**: `new Point(1, 2)`, `case p: Point` and
  `case Point(x, y)` all compile. No `ProtoObject*` crosses that seam, so the AST
  and the compiler still hold no protoCore pointer (DESIGN §3.3).
- **A module is a `.scala` file reached by its path**, desugared into a synthetic
  `object` named after the file (D91), so Phase 4's nested-template lifting gives
  its classes their qualified names and their companions with no new mechanism.
  Its top level runs **when it is imported** (D90), once per canonical absolute
  path, with cycle detection and a failed load deliberately not cached.
- **All five import forms**, with `as` and `=>` both accepted as renames and `*`
  and `_` both as wildcards; `given` selectors parsed and ignored (D93). Modules
  are searched in the importing file's directory, then `PROTOSCALA_PATH`, then the
  working directory, and a miss names every path it tried.
- **`ScalaModuleProvider`** — alias `scala`, GUID `protoScala-source-v1` — so
  protoCore's resolution chain and another runtime can load a protoScala module.
  Registered once per process; its session is found through a `ProtoSpace`-keyed
  registry, never a thread-local, which would answer "module not found" on every
  actor worker. `provider:scala` is **prepended** to the chain, never substituted
  for it.
- **Prefix routing** for `py.`, `js.`, `st.` and `clj.`, from a closed four-name
  list. A prefixed import calls the named provider's `tryLoad` directly and does
  not go through `getImportModule`, because protoCore's `SharedModuleCache` is
  keyed by logical path with no `ProtoSpace` component.
- **Provider plug-ins**, `dlopen`'d from `PROTOSCALA_PROVIDERS` and from
  `<prefix>/lib/protoscala/providers`, with a two-symbol C ABI. protoScala ships
  none; `--version` reports what it found and where it looked.
- **The mandatory boundary catch shape** (`src/umd/ForeignBoundary.h`): six
  clauses in ROADMAP's order plus `catch (const std::logic_error&) { throw; }`
  before the `std::exception` arm, which ROADMAP's list omits and D74 requires —
  without it this template would have retired D74 silently. One unit test per
  clause.
- **`ImportError`**, one new prelude class. Within protoScala an import failure is
  a compile error; the class is what a caller in *another* runtime receives.
- **The prelude is compiled at build time.** `protoscala-precompile` emits static
  tables that a hand-written reconstruction walks, with no lexer, parser,
  desugarer or compiler in the start-up path. It is a **build product** with a
  CMake `DEPENDS` on `lib/prelude.scala`, not a cache, so it cannot go stale; a
  format version and an FNV-1a-64 of the source guard a hand-copied file and fall
  back to the source rather than failing. `PROTOSCALA_PRELUDE_NO_IMAGE=1` takes
  the source path, so both live in one binary.
- Tutorial chapter 15, the worked example, and two "protoScala in 10 minutes"
  sections in the README — one per audience, every snippet a fixture.

### Fixed

- **A native from a provider plug-in that threw a non-`std::exception` terminated
  the process.** `ExecutionEngine::callNative` gained the last-resort clause;
  `std::logic_error` still passes through untouched, so D74 survives.
- `GlobalTable::bind` and `aliasType` now seed the key counters. A name installed
  from the prelude image or from an import never goes through `declare`, so a REPL
  redefinition of a prelude name would have been handed the prelude's own key and
  **silently overwritten it**.
- A module could not import another module: `desugarModule` moved the import
  inside the synthetic object, where a template body *skips* `Import` nodes. A
  template-level import is now compiled rather than skipped, which was correct
  while `import` was parsed-and-ignored and is a silent trap now.
- `import M.given` swallowed the following line: `given` was missing from the
  layout pass's `canEndStatement`.
- Forcing a module's singleton segfaulted when its top level called a native: it
  is forced from the compiler, not from `run()`, so nothing had installed the
  thread's active call context.

### Packaging

The installer phase (merged 2026-09-23) delivered the CPack block, the DEB
generator, `install(TARGETS)`, the `INSTALL_RPATH $ORIGIN/../lib` that removes the
need for `LD_LIBRARY_PATH`, and `docs/INSTALLATION.md`. **The changelog never
recorded any of it; this entry is where that gap is closed**, not backdated into
0.3.0, because it landed after 0.3.0 was cut and a changelog that rewrites history
is worse than one with a gap.

0.6.0 adds what the installer phase left: the `.tar.gz` half was configured and
**never built**; the only artefact was at version 0.3.0; and `build_pkg/` was
untracked and unignored. Both artefacts now exist at 0.6.0, and both were
*extracted and run* under `env -u LD_LIBRARY_PATH`, with `ldd` confirming
libprotoCore resolved from inside the package rather than from a system copy.
The package also creates `lib/protoscala/providers`, so the path `--version`
prints exists on an installed system. `tests/cli/package.sh` re-runs that smoke
test on demand and skips, visibly, when there is no archive to test.

RPM, macOS DragNDrop and Windows NSIS/ZIP remain configured but never built,
which the installer phase recorded as its own deliberate gap.

### Known limitations

- **No runtime in the family registers a `py`, `js` or `clj` provider.**
  protoScala routes all four family prefixes and reports
  `ImportError: no provider registered for '<alias>'`; protoPython registers
  `native`, `python_stdlib`, `compiled` and `hpy`, and protoJS and protoClojure
  register none. `tests/conformance/23-named-arguments/foreign-python-*.scala`
  stay `XFAIL` with their recorded output and a directive that now names the real
  blocker. ROADMAP's **Track Y** is the cross-repository work. The keyword
  convention itself *is* now exercised across a real provider boundary.
- **A provider serves only callers that share its `ProtoSpace`.** Two runtimes
  were made co-resident in one process and both providers stayed reachable — R5's
  first real evidence since Phase 0 — but a cross-runtime import misses, because
  `ModuleProvider::tryLoad` receives the caller's context. This is the UMD
  contract, not a defect in either runtime.
- **A wildcard import of a foreign module is refused** (D92), and **imports are
  hoisted to their unit rather than scoped lexically** (D96), which is the same
  question as scoping extension methods (D82) and is decided with it.
- Nothing outstanding on DESIGN §1's cold-start budget: it is **met** at 0.6.0
  (script 23.73 ms, REPL 23.89 ms, against a target of 25 ms), which 0.5.0 missed
  by about 1 ms. **[Confirmed 2026-09-26: this claim stands. On a quiet host (0.55 busy CPUs) the
  script median is 21.63 ms and `cold-start.sh` exits 0 in 24 of 24 cells, so the
  23.73 ms both reproduces and is beaten. A `MISSED` reading published in between was
  a load artefact and is withdrawn; see the Unreleased *Changed* entry.]** Three rounds interleaved in one window, 21 verified runs per
  case; `PROTOSCALA_PRELUDE_NO_IMAGE=1` still measures 25.65 / 26.01 ms, which is
  what proves the image and not the release moved the number. What no protoScala
  change can remove is `linkSymbols` and *running* the compiled prelude
  (342 µs + 177 µs); that would need a protoCore space image, which does not
  exist. See `benchmarks/RESULTS.md`.

## [0.5.0] - 2026-09-24

Phase 4: exceptions, `super[T]`, enums, named and default arguments, extension
methods and templates nested in an `object`. Built against protoCore `983bbf98`
(2.1.0) — the same commit 0.4.0 was built against; **Phase 4 needed nothing new
from protoCore** (P3). Phase 5 shipped out of order as 0.3.0 and Phase 3 as
0.4.0, so Phase 4 is 0.5.0.

### Added

- **`try` / `catch` / `finally` / `throw`, with pattern-matched handlers.** A
  `catch` body is `compileMatch`'s own cascade with `RETHROW` instead of
  `MATCH_ERROR`, so a handler may use constructor patterns, guards and type
  patterns, and an exception no clause matches continues outward rather than
  being replaced. `try` is an expression. Both syntaxes.
- **The `Throwable` hierarchy** in `lib/prelude.scala`: twenty ordinary
  protoScala classes, the JVM's names without the `java.lang.` prefix (D73), so
  `case e: ArithmeticException` is the same per-class marker test as
  `case p: Point`.
- **Native error translation.** Every failure the runtime raises becomes a real
  exception value of the class its name means, materialised lazily so the uncaught
  path allocates nothing. A compiler or VM defect (`std::logic_error`) is
  deliberately **not** catchable (D74).
- **Exceptions across an actor turn and a suspended `await`.** A handler exception
  fails that message with the exception value itself and leaves the actor alive;
  a resumed frame runs with its handler table active; no `finally` runs on a
  suspension (D75); and a failed `await` raises **at its call site**, so
  `try { f.await } catch { … }` works across a cooperative suspension.
- **`super[T].m`**, which probes `T` itself first and then continues after it
  (D76).
- **`enum` and sealed hierarchies**, lowered entirely in the frontend to a sealed
  abstract class, one `case object` or `case class` per case, and a companion with
  `values` / `valueOf` / `fromOrdinal` — whose messages are scalac's own, byte for
  byte. `ordinal` is a `val` and `toString` is Product's, so `enum` needs no
  native method and no new opcode (D77, D79).
- **Named and default arguments** for Scala-defined methods, constructors,
  case-class `apply`/`copy`, function values and local functions, bound in the
  **callee** through protoCore's `keywordParameters` keyed by the address of the
  interned parameter-name symbol — the same convention a foreign callee will
  receive them by, documented in `docs/INTEROP.md` §7 (D81, D88, D89).
- **Extension methods**, installed as attributes of the receiver type's prototype
  so dispatch is the ordinary prototype walk (D6), global for the session (D82,
  D83) — and with them **custom string interpolators**, over a new prelude
  `StringContext`.
- **Templates nested in an `object`**, lifted to the top level with a qualified
  name and resolvable unqualified inside the object (D80 keeps `class`-nested,
  local and anonymous classes out).
- **Multiple constructor parameter lists**, concatenated into one flat list (D84).
- New opcodes: `CALL_KW` (80), `THROW` (96), `RETHROW` (97).
- Tutorial chapters 11 (Exceptions) and 12 (Enums and sealed hierarchies), plus
  new sections in chapters 2, 5, 6, 10 and 13; a conformance fixture for every
  runnable snippet.

### Changed

- **`Failure` carries a `Throwable`.** `RuntimeError` and `__mkRuntimeError` are
  gone from the prelude, and `Try`'s `recover`/`recoverWith` take a `Throwable`,
  so a failed `Future` and a `Try` both carry a value a `catch` clause can match.
  **D44 retired.**
- **`Priority` is a real `enum`** whose ordinals are the scheduler's own band
  indices; a plain `Int` band is still accepted. **D52 retired.**
- **A custom string interpolator** is an extension method on `StringContext`; an
  undefined one is a run-time `NoSuchMethodError` naming the member it looked for
  rather than a compile error. **D56 retired.**
- **Class prototypes are mutable.** An extension is installed after the class
  exists and every instance already created must see it. Measured cost:
  `object_tree` +2.8 % cycles, `attr_lookup` inside its error bars — both within
  the phase's 3 % gate, and class *creation* is cheaper.
- `Throwable.getClass` answers the class's simple name as a `String` (D86); the
  internal global `__classNameOf` supplies it, and `__installExtension` installs
  an extension on a prototype the compiler cannot name.

### Fixed

- A parameter **default** may read an enclosing local. It previously did so only
  when the body happened to read the same local — a local `def` is hoisted, so a
  default that captured an unboxed slot read `null`. The capture analysis now
  walks the defaults and a discarded pre-pass forces the callee's captures through
  the ordinary resolver, so the same program no longer works or fails for an
  unrelated reason.
- Phase 3's two `XFAIL` fixtures waiting on `enum` are flipped and verified
  against scalac; the prose of `map-enum-case-keys.scala` is corrected — a
  singleton `enum` case is a case object, so it is a **value** key, not an
  identity key. The two are indistinguishable at run time (a case object has one
  instance), which is why only the white-box test can tell.

### Performance

- No workload regression. The wall-clock suite could not answer the question on a
  host whose own CPython reference moved by 8-23 % between runs, so the two
  mechanisms this phase puts in hot paths were measured directly with
  `perf stat -r 3`: the **per-frame retry loop is free** (`fib30` -3.9 % cycles,
  `attr_lookup` -5.2 %, `tak` +3.1 %, all inside the noise) and **mutable class
  prototypes cost `object_tree` +2.8 % cycles / +1.4 % instructions**, inside the
  phase's 3 % gate and recorded rather than hidden.
- The **actor suite re-run on 0.5.0** (nine modes x six worker counts, 5
  interleaved samples, 450/450 verified, nothing killed) shows the two Phase 4
  mechanisms cost the scheduler nothing: `Priority`-as-`enum` leaves the High-band
  ask p50 at 27.2 µs (w=1) to 40.4 µs (w=16), against 26.7-41.9 µs when `Priority`
  was three integers on an object; `saturation-8` / `saturation-32` peak at 3.32x
  and 3.48x, at or above the previous `ProtoMPSCQueue` series, on a busier host.
  Report: `benchmarks/reports/2026-09-24-phase4-actors.md`.

### Known issues

- **Cold start is above the < 25 ms budget** by about 1 ms, and the cause is
  measured, not guessed: 0.4.0 and 0.5.0 interleaved in one window over three
  rounds of 21 verified runs give 23.91 ms against 25.22 ms (script) and 24.46
  against 25.58 ms (REPL), and a probe build with twenty *more* prelude exception
  classes costs a further +1.19 ms -- monotone in all three rounds. At roughly
  60 us per prelude class, the prelude's growth from 156 to 200 lines (twenty
  exception classes, `StringContext` and the `Priority` enum, all compiled at
  every start-up) accounts for the whole regression, which rules out the engine's
  exception machinery as the cause. Not claimed as met; a precompiled prelude is
  a Phase 6 decision.
- **The foreign half of named arguments is unexercised**: UMD is Phase 6, so
  `tests/conformance/23-named-arguments/foreign-python-*.scala` are `XFAIL` with
  their expected output recorded.
- `Mailbox.EightProducersLoseNothingAndDuplicateNothing` still aborts under
  `PROTOCORE_HEAP_LIMIT_CELLS=20000`, pre-existing on `bca0352`.

## [0.4.0] - 2026-09-23

Phase 3: fast paths, collections, the prelude and string interpolation. Built
against protoCore `983bbf98` (2.1.0), which supplies `ProtoMap` and the
hashed-collection helper. Phase 5 shipped out of order as 0.3.0, so Phase 3 is
0.4.0 and Phase 4 will be 0.5.0.

### Added

- **String interpolation executes.** `s"…"` and `raw"…"` compile to the new
  `CONCAT` opcode (39), which converts each piece with `toScalaString` and joins
  them with `ProtoString::appendLast` — an O(log n) rope join that copies
  neither side, so `s"$a$b"` on two strings allocates one node. `f"…"` compiles
  to a call of the native `__fmt` with every specifier a compile-time constant,
  so a malformed one is a *compile* error at the interpolation's position, as
  scalac reports it. A hole is parsed by the same Lexer/Layout/Parser pipeline
  as the file, so it may hold any expression, nested interpolations included.
- **`Vector`, `Range`, `Map` and `Set`.** `Map` and `Set` are built on
  protoCore's `ProtoMap` and are read and written only through
  `proto::hashedPut`/`hashedGet`/`hashedRemove`/`hashedForEach` with one
  `KeySemantics` whose callbacks are protoScala's own `scalaHash` and
  `valuesEqual` — so a `Map` can never disagree with `==`, and Scala's
  cooperative numeric equality makes `1`, `1L` and `1.0` one key. `Range` is
  arithmetic: `length`, `apply`, `head`, `last`, `sum` and `contains` are O(1)
  and it is never materialised except by an explicit conversion.
- **The full `List` surface**, and `Vector` sharing *one* implementation with it
  installed on both prototypes, so the two cannot drift; a result is of the
  receiver's own kind. `sorted`/`sortBy`/`sortWith` are a stable merge sort;
  `foldLeft`/`foldRight` accept both `xs.foldLeft(z)(f)` and `xs.foldLeft(z, f)`.
- **Cross-kind `Seq` equality and hashing**: `List(1,2) == Vector(1,2) ==
  (1 to 2)`, all three hash alike, and a `Map` keyed by one is found by another.
  Decided once, in `valuesEqual` and `scalaHash`, over one allocation-free
  `SeqView`, so `==` and `.equals` cannot split and
  `(0 until 1000000000) == List(1)` is O(1).
- **`Either`/`Left`/`Right`**, an extended `Option` (`fold`, `toRight`,
  `toLeft`, `orNull`, `forall`, `count`, `zip`, `iterator`, `toSeq`) and an
  extended `Try` (`map`, `flatMap`, `foreach`, `recover`, `recoverWith`,
  `orElse`, `toEither`), with `Try { … }` taking its body by name.
- **The `String` surface**: `split`, `replace`, `stripMargin`, `stripPrefix`,
  `stripSuffix`, `lastIndexOf`, `capitalize`, `equalsIgnoreCase`, `compareTo`,
  `toBoolean`, `format` (through the same formatter as the `f` interpolator) and
  the collection-like `toList`, `head`, `last`, `init`, `take`, `drop`,
  `takeWhile`, `dropWhile`, `map`, `filter`, `foreach`, `mkString`.
- **`->` on `Any`**, so `k -> v` is the `Tuple2` `(k, v)` — a case-class
  instance, never a `ProtoTuple`.
- **Benchmark suite v1** completed with `list_ops` and `map_build`, both printing
  the work they did and verified by the runner before any rate is computed;
  recorded in `benchmarks/RESULTS.md` with the machine, both commits and the
  load average.
- **Tutorial chapters 8 and 10**, with a conformance fixture per runnable
  snippet, and the two bridge chapters extended.
- **Deviations D54–D71** (D57, D60 and D64 unused — the divergences they were
  reserved for were removed by the rulings of 2026-09-23 and by by-name
  parameters landing). D71 is new and was not foreseen by the plan.

### Fixed

- The dispatch loop interned `unary_-`, `unary_!` and every binary operator
  symbol on **every execution**. All three families now read their interned
  names from `RuntimeLayout`: 1.630 → 1.466 Gcycles on a 200000-iteration
  operator-overload loop (`perf stat -r 3`), 10.0 % fewer.
- A name read inside an interpolation hole was never boxed as a capture, so
  `var v = 1; val f = () => s"$v"` would have read a stale value.
- The lexer scanned `$name` with the full identifier rule, in which `$` is a
  legal character, so `s"$a$b"` lexed as one hole named `a$b`; scalac reads it
  as two, which is what the parser now does.
- The 22 `-Wmissing-field-initializers` warnings the by-name work left behind,
  so the tree builds warning-free again.

### Changed

- `O(args)` on an object honours `apply`'s by-name parameters, as
  `O.apply(args)` already did. Without it `Try { … }` would have evaluated its
  block on the caller while `Try.apply { … }` would not, and DESIGN §5.1 makes
  the two the same call.
- `Map`/`Set` iteration is ascending-hash (D58) — deterministic for a given key
  set, unrelated to insertion order or to Scala's. Every fixture that prints
  more than one entry sorts first.

### Not done, deliberately

- A SmallInteger fast path on the `EQ`/`NE` opcodes. It was written, measured
  and backed out: `valuesEqual` already fast-paths two SmallIntegers, so it won
  nothing on its own workload (inside the error bars) and cost 8 % of
  `sum_loop`'s cycles through code layout in the hottest function. The
  measurement is recorded at the opcode.
- `Failure`'s payload still carries `RuntimeError`; Phase 4 re-points it and
  closes D44 and D50 with it.

## [0.3.0] - 2026-09-23

Phase 5: actors, priority bands and cooperative futures. Built against
protoCore `bf972d3f` (2.0.0). Phase 5 was implemented before Phases 3 and 4,
so the minor version goes from 0.2.0 straight to 0.3.0.

### Added

- **Actors** (DESIGN §8.1, §8.2): `Actor.spawn(state)(handler)` where a handler
  returns `(newState, reply)` (D45; a bare `newState` is accepted since the
  ruling of 2026-09-23, see [Unreleased]); `a ! msg`, `a ? msg`,
  `a.send(msg, priority)`, `a.ask(msg, priority)`, `a.value`,
  `Actor.isActor`, `Actor.stats`, the printed form `Actor(<state>)`.
- **Three priority bands** per actor (`Priority.High`/`Medium`/`Low`, D52),
  drained in strict priority order, eight messages per turn.
- **A GIL-free worker pool** of protoCore threads (`PROTOSCALA_ACTOR_WORKERS`,
  default `max(2, cores − 2)` capped at 16) over three lock-free ready stacks
  with ABA-tagged heads and a type-stable node pool, with spin-before-park
  inside a `ProtoContext::UnmanagedScope`. The pool starts on the first
  `Actor.spawn`, so a script that uses no actor pays nothing at start-up.
- **The single-method invariant**: one atomic per actor across claim, wake and
  suspension, so an actor never runs twice at once however many threads send
  to it. Checked by 8 threads × 25 000 sends at 1, 2, 8 and 16 workers.
- **Futures** (DESIGN §8.3): `await`, `isCompleted`, `value: Option[Try[T]]`,
  `map`, `flatMap`, `recover`, `onComplete`, `Future(() => e)` (D47; taken by
  name since the ruling of 2026-09-23, see [Unreleased]),
  `Future.successful`, `Future.failed`. Continuations run on the thread that
  completes the future (D48).
- **Cooperative `await` inside an actor**: the handler's call chain is
  snapshotted frame by frame during unwinding and rebuilt on resume, so the
  worker is released while the actor waits and the `await` workloads complete
  with a single worker. An `await` whose chain cannot be snapshotted is
  refused instead of corrupting the frame (D43).
- `Try`/`Success`/`Failure` and `RuntimeError(className, message)` in the
  prelude, moved up from Phase 3 (D44).
- `Thread.start(() => …)`, `t.join()`, `System.nanoTime()`,
  `System.currentTimeMillis()`, `System.getenv(name)` (D49).
- The seven actor benchmark modes of DESIGN §8.5
  (`benchmarks/actor-bench.sh`), each self-reporting the work it did and
  verified by the runner before any rate is computed, with a protoClojure
  comparison measured on the same machine and day.
- Tutorial chapter 13, "Actors and futures", with every snippet as a fixture.

### Changed

- `protoscala --version` now names the actor mailbox backend, so a benchmark
  report cannot misattribute its numbers:
  `protoScala 0.3.0 (actor mailboxes: CAS list)`.
- `~Session` joins every actor worker before the `ProtoSpace` is destroyed, on
  every exit path.
- `ExecutionEngine::execute` is split into a prologue and `runLoop`, and every
  re-entrant opcode records the in-flight call's base slot. No new opcodes: the
  128..159 range stays reserved (plan Task 0 A0-11).

### Known limitations

- The actor mailbox is the **CAS'd `ProtoList` fallback**, not protoCore's
  `ProtoMPSCQueue`: protoCore 2.0.0 does not carry `newMPSCQueue` yet. The
  `Mailbox` seam switches to it in one file once Phase P2 merges.
- No supervision trees, no `ExecutionContext`, no actor timeouts and no
  `Await.result(f, duration)`: an `await` waits forever, and the shutdown
  reports any actor still parked on a future that never completed.
- An actor lives as long as the session (D46), and `Future.apply` creates one
  actor per call.
- D43–D52 are recorded in `docs/STATUS.md` as provisional, pending the
  maintainer's review.

## [0.2.0] - 2026-09-23

Phase 2: object model, apply, for, match. Built against protoCore `e43fa2e4`.

### Added

- Classes: `val`/`var`/plain constructor parameters, fields, methods, auxiliary
  constructors, `extends`/`with`, abstract members, `override`, `final`,
  `sealed`; `private` enforced as a lookup restriction (D5).
- Traits with Scala's linearization, installed as protoCore parent chains
  (DESIGN §4.3), trait parameters, `super` calls including stackable traits
  (DESIGN §4.4).
- Objects (lazy singletons), companions, case classes and case objects with
  `apply`, `unapply`, `equals`, `hashCode` (equal to the JVM's), `toString`,
  `copy` (positional and named), `canEqual`, `productArity`, `productElement`,
  `productPrefix`, `_1`..`_N`.
- Tuples `Tuple2`..`Tuple22` as case classes (never protoCore tuples,
  DESIGN §4.6).
- The universal `apply` rule, `update`, setters, method values.
- Pattern matching: literals, wildcards, variables, typed patterns,
  constructor and tuple patterns, `::`, `List(a, rest*)`, alternatives,
  binders, stable identifiers, custom extractors, guards, `MatchError`;
  pattern `val`s; `{ case ... }` literals; `isInstanceOf`/`asInstanceOf`.
- For-comprehensions (generators, guards, value definitions, patterns; `yield`
  and `do`) over `List`, `Option` and any class with
  `map`/`flatMap`/`withFilter`/`foreach`; lazy `withFilter`.
- Placeholder syntax (`_ + 1`).
- The prelude (`lib/prelude.scala`): `Option`, `Some`, `None`.
- `List(...)`, `Nil`, `::`, `map`, `flatMap`, `filter`, `withFilter`,
  `foreach`, `length`, `tail`, `drop`, `mkString`.
- REPL: class, trait, object and case-class definitions, redefinition by
  shadowing.
- Benchmarks: `attr_lookup` (twin of protoPython/protoST) and `object_tree`
  (a deep immutable object graph); GC-pressure checks for object graphs.
- Tutorial chapters 6, 7 and 9; chapters 2, 3, 5 and 14 extended.
- Conformance fixtures for the object model, case classes, `apply`, lists,
  pattern matching and for-comprehensions (`tests/conformance/07-*` to
  `12-*`), each in a braces and an indentation variant.
- Benchmark suite: `benchmarks/comparable/*.scala`, Scala 3 twins (same
  algorithm and N) of the protoPython/protoST core workloads (`int_sum_loop`,
  `fib`, `str_concat`, `range_iterate`) and of protoClojure's (`tak`, `fib30`,
  `sum_loop`, `factorial_100`), each self-checking through an `// EXPECT:`
  line and valid for `scalac` unchanged. `benchmarks/bench.sh` /
  `run_benchmarks.py` run them interleaved against Scala on the JVM, CPython,
  protopy, protost and protoclj, verify every run's result, include
  `cold-start.sh`, and write dated reports to `benchmarks/reports/`. First
  results in the README "Performance" section. Every comparable file is also
  a CTest case (`benchmarks/<file>`).

### Fixed

Fixes from the final Phase 1 review, which had not been released yet:


- REPL: an indented construct typed line by line (`while i < 3 do`, then
  its body lines) is read to its end instead of running after its first
  body line; the input ends on a blank line or when a line returns to the
  first column without continuing the construct (`else`, `end`, ...).
- REPL redefinitions shadow as in the Scala REPL: earlier code keeps the
  binding it saw (per-definition global keys), a change of kind never breaks
  it, and an input that fails defines nothing (D25).
- Value discarding: a method declared `: Unit` (also `return e` in it, the
  innermost body of a curried one), `val v: Unit = e` and `(e: Unit)` yield
  `()`; `if` without `else` yields `()` when the condition is true (D26 for
  expected types from function types).
- Forward references follow Scala's block rule ("forward reference to value
  y extends over the definition of value x"); lazy vals are hoisted, so legal
  forward references to them work.
- `return` inside a method with several parameter lists.
- `@main` rejects non-String repeated parameters and curried methods; typed
  parameters are rejected as D27.
- Deeply nested source raises `StackOverflowError` instead of crashing; the
  lambda look-ahead is linear.
- `Char` supports `*`, `/`, `%`, `max`, `min`, bitwise, shift and unary
  operators like `Int`; string literals keep an embedded NUL.
- REPL: failed and Unit-valued inputs no longer use up a `resN`; String
  results are echoed in quotes; a UTF-8 byte-order mark is accepted.
- `benchmarks/cold-start.sh` formats numbers in the C locale.

### Changed

- The `ProtoSparseListObject` platform type is now called `ProtoMap`
  (`docs/platform/PROTOMAP-SPEC.md`).
- D1 also covers integer literals (no range limit).
- The cold-start target is now < 25 ms (was < 20 ms): the embedded Scala
  prelude adds about 1.2 ms to every start and the standard library will keep
  growing (maintainer decision, DESIGN §1).
- Companion objects are linked at compile time instead of through a runtime
  `__companion__` attribute, so class prototypes stay immutable (DESIGN §4.2).
- Class and trait membership is tested with a per-class marker attribute
  rather than protoCore's `isInstanceOf`, whose traversal caps give false
  negatives on flattened chains (DESIGN §5.3, `docs/platform/ISINSTANCEOF-FIX.md`).

### Deviations (provisional, pending maintainer review)

- D28–D42 ([docs/STATUS.md](docs/STATUS.md)); D5 and D10 extended.

## [0.1.0] - 2026-09-22

### Added

- **Lexer** for Scala 3 lexical syntax: alphanumeric, operator, mixed and
  backquoted identifiers; hard and soft keywords; decimal, hex and binary
  integers with `_` and `L`; floating-point literals; characters and strings
  with escapes; triple-quoted strings; interpolated strings as structured
  tokens; nested comments.
- **Significant indentation** (Scala 3 offside rule) and braces, mixable;
  `end` markers.
- **Parser and compiler** for `val`, `var`, `lazy val`, `def` (multiple
  parameter lists, varargs, `@main`), `if`/`then`/`else`, `while`/`do`,
  blocks, lambdas, closures with per-activation captures, `return` in
  methods, imports (parsed).
- **Bytecode VM** on protoCore with SmallInteger fast paths and
  arbitrary-precision promotion (D1), Java-style double printing,
  `StackOverflowError` instead of crashes.
- **Standard surface:** `println`, `print`, methods of Int, Double, Boolean,
  Char, String, List (varargs) and functions.
- **REPL** with readline history, multi-line continuation, `:help`, `:quit`,
  `:load`.
- **Tooling:** `--disassemble`; conformance, unit and CLI test suites;
  tutorial chapters 1–5 and 14.
- Design specification (`docs/DESIGN.md`), language reference
  (`docs/LANGUAGE.md`), roadmap, status tracker and interop design.
- Platform specifications for protoCore: `ProtoMap`
  (`docs/platform/PROTOMAP-SPEC.md`) and `ProtoMPSCQueue`
  (`docs/platform/PMQ-SPEC.md`).
- Actor model on protoClojure's design with the `actor-bench.sh` suite
  (DESIGN §8).
- Implementation plans for Phase P1 and Phase 1 (`docs/plans/`).
- Phase 0 skeleton: CMake build against protoCore, `protoscala --version` /
  `--help`, GoogleTest unit harness, conformance runner with `// EXPECT:`
  directives, CLI tests.
