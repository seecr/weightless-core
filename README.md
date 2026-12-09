# Weightless

Complete Python programs as coroutines, protocol stacks such as HTTP included. Small,
pure Python, fully unit-tested, and fast.

Weightless does with generators what asyncio does with `async` and `await`, and it did
so before Python had either: program decomposition with coroutines, in the spirit of
PEP 380, years before `yield from` arrived. It is the I/O layer of
[Meresco](https://github.com/seecr/meresco-components), Seecr's open-source platform
for search engines, repositories and archives, in production every day.

## Three parts

1. **compose**: a generator "calls" another generator by yielding it, and gets its
   return value back. With clean tracebacks across the whole stack, push-back of data,
   and `local()` for context that travels with a call.
2. **observable**: components wired into a tree, the DNA, with `be()`; messages go to
   one or all observers (`call`, `do`, `any`, `all`, `once`).
3. **I/O**: an epoll `Reactor`, `Suspend` to pause a coroutine until it is resumed, and
   an HTTP server and HTTP client on top of it.

```python
from weightless.core import compose


def readNumber(text):
    return int(text)
    yield


def add(a, b):
    x = yield readNumber(a)
    y = yield readNumber(b)
    yield f"{a} + {b} = {x + y}"


print(list(compose(add("1", "2"))))      # ['1 + 2 = 3']
```

More in [doc/web](doc/web): [compose](doc/web/compose.md),
[observer](doc/web/observer.md), [gio](doc/web/gio.md), [coroutines](doc/web/coroutines.md)
and [background](doc/web/background.md).

## History

Weightless is the innovative work of [Erik Groeneveld](https://github.com/ejgroene), the founder of
[Seecr](https://seecr.nl), and it forms the basis of the Meresco projects. Erik
presented it at EuroPython 2011 ("Beyond Python Enhanced Generators":
tracebacks, flow control, push-back and `local` on top of PEP 342), EuroPython 2010
("A Python's DNA": the observable configuration), and in 2008 at SPA ("Program
Decomposition with Python Generators"), Agile Open, the NLLGG and Python Users
Netherlands.

## Installing

Weightless needs Python 3.13. The easiest way to install it, with the rest of Meresco,
is with Seecr's Debian packages (`python3-weightless-core`), available by subscription.
[Get in touch](https://seecr.nl/en/contact).

From source: run the tests with

```sh
cd test
./alltests.sh
```

## License

GPL-2.0, see [COPYING](COPYING).
