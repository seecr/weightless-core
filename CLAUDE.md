# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Weightless (`weightless-core`, by Seecr) is a small library for writing complete Python programs, including network protocol stacks such as HTTP, as generator-based coroutines. It is pure Python. The old C extension was dropped in commit "JJ: python only", and its `.c`/`.h` sources have since been removed from the repository. Target runtime is Python 3.13 (`deps.txt`: `>= 3.13.5, << 3.14`, Debian Trixie).

## Tests

Tests use plain `unittest` and must be run from inside `test/`, because paths are relative (`..` is put on `sys.path`, `lib/*` adds the vendored `seecr-test`, `../deps.d/*` adds local dependencies):

```sh
cd test
./alltests.sh                                   # full suite (~10 s)
./alltests.sh LocalTest                         # one TestCase class
./alltests.sh ObservableTest.testSomething      # one test method
```

- A new test module is only run once its TestCase is imported explicitly in `test/_alltests.py`. There is no discovery.
- Tests refuse to run as root.
- `./testsetup.sh` installs the package into `tmp/` and runs the suite against that installed copy. It also strips the `#DO_NOT_DISTRIBUTE` lines and fills in the version, the same way packaging does.
- Tests that use the reactor should subclass `test/weightlesstestcase.py:WeightlessTestCase`. Its `tearDown` asserts that the reactor has no fds, processes, suspended handles or timers left over, and it runs `gc.collect()` so that unclosed sockets show up as `ResourceWarning` (`PYTHONWARNINGS=default`) in the test that leaked them.
- Some tests compare tracebacks against literal file paths such as `../weightless/core/_compose_py.py` together with line numbers. Moving code in `_compose_py.py` can therefore break `composeschedulingtest.py` and `composetest.py`.

## Packaging conventions

- Version strings are written as `'$Version: x.y.z$'` and are filled in with `sed` by `testsetup.sh` and `uploadToPyPI.sh`. Keep that format.
- Lines that end in `#DO_NOT_DISTRIBUTE` are removed when packaging. Use the marker for development-only code paths, as in `test/_alltests.py`.
- Every source file has a GPLv2 license header that is maintained with seecr-license (`doc/license.conf`).

## Architecture

The package has three layers. Each builds on the one below it.

1. **`weightless.core`: composition**
   - `compose()` (`_compose_py.py`) is a trampoline that runs nested generators. A generator can `yield` a sub-generator to "call" it, similar to `yield from`. On top of that it supports `Yield` (forcing a value to pass up through the stack), push-back of data, and cleaned-up tracebacks across the generator stack.
   - The generator stack is kept in a frame local called `__callstack__`.
   - `local(name)` (`_local_py.py`) walks the caller frames and, through `__callstack__`, the frames of composed generators to find a variable by name. This is how dynamic context gets passed along. For example, `weightless.io.reactor()` is simply `local('__reactor__')`.
   - `utils` provides helpers for driving composed generators: `retval`, `consume`, `asList`, `asString`, `asBytes`, `return_`, `autostart`, `identify`.
2. **`weightless.core._observable`: configuration ("DNA")**
   - Components subclass `Observable` and are wired into a tree with `be((root, (child, (grandchild,)), ...))`.
   - Messages go to the observers through `self.call.x()` (first responder, synchronous), `self.any.x()` (first responder, generator), `self.all.x()` (every observer, generator) and `self.do.x()` (every observer, no result).
   - An observer that cannot handle a message raises `DeclineMessage`. `*_unknown` methods catch messages generically, and `Transparent` forwards everything.
3. **`weightless.io`, `weightless.http`, `weightless.udp`: I/O**
   - `Reactor` (`io/_reactor.py`) is an epoll loop. It manages readers and writers (callbacks on sockets), processes (callbacks that run on every loop iteration), timers, and `suspend()`/`resume*` handles. `Suspend` lets a composed generator pause until it is resumed.
   - `Gio` connects file descriptors to a composed generator.
   - `asProcess` (`io/utils/asprocess.py`) runs a generator to completion on its own reactor. It is the usual way to drive async code in tests and scripts.
   - `weightless.http` builds the HTTP server (`Acceptor`, `HttpServer`, `HttpReader`) and HTTP clients (`httprequest`/`httpget`/... and `HttpRequest1_1` with `SocketPool`) on top of the reactor and observables.

Design background and API explanations are in `doc/web/*.md` (compose, observer, gio, coroutines, background).
