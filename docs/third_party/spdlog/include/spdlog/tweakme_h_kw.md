# Keywords Index: tweakme.h

**Source:** `third_party/spdlog/include/spdlog/tweakme.h`
**Total Keywords:** 198

---


## A

### `accordingly`

```
// In this case spdlog will try to include <fmt/format.h> so set your -I flag
// accordingly.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `accurate`

```
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be used.
// This clock is less accurate - can be off by dozens of millis - depending o...
```

[↑ Back to docs](tweakme_h_docs.md)

### `all`

```
// Uncomment if thread id logging is not needed (i.e. no %t in the log pattern).
// This will prevent spdlog from querying the thread id on each log c...
```

[↑ Back to docs](tweakme_h_docs.md)

### `and`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `atomic`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `avoid`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only ...
```

[↑ Back to docs](tweakme_h_docs.md)


## C

### `CLOCK_REALTIME_COARSE`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)

### `CRITICAL`

```
// #define SPDLOG_LEVEL_NAMES { "MY TRACE", "MY DEBUG", "MY INFO", "MY WARNING", "MY ERROR", "MY
// CRITICAL", "OFF" }
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tweakme_h_docs.md)

### `call`

```
// Uncomment if thread id logging is not needed (i.e. no %t in the log pattern).
// This will prevent spdlog from querying the thread id on each log c...
```

[↑ Back to docs](tweakme_h_docs.md)

### `can`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)

### `case`

```
// Uncomment to use your own copy of the fmt library instead of spdlog's copy.
// In this case spdlog will try to include <fmt/format.h> so set your -...
```

[↑ Back to docs](tweakme_h_docs.md)

### `change`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment (and change if desired) macro to use for function names.
...
```

[↑ Back to docs](tweakme_h_docs.md)

### `character`

```
// Uncomment to override default folder separators ("/" or "\\/" under
// Linux/Windows). Each character in the string is treated as a different
// se...
```

[↑ Back to docs](tweakme_h_docs.md)

### `child`

```
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `children`

```
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `clang`

```
// This is compiler dependent.
// __PRETTY_FUNCTION__ might be nicer in clang/gcc, and __FUNCTION__ in msvc.
// Defaults to __FUNCTION__ (should work ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `clock`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)

### `code`

```
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only if your code never modifies a logger's log levels concurrently by
// different t...
```

[↑ Back to docs](tweakme_h_docs.md)

### `compile`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment and set to compile time level with zero cost (default is ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `compiler`

```
// Uncomment (and change if desired) macro to use for function names.
// This is compiler dependent.
// __PRETTY_FUNCTION__ might be nicer in clang/gc...
```

[↑ Back to docs](tweakme_h_docs.md)

### `compilers`

```
// __PRETTY_FUNCTION__ might be nicer in clang/gcc, and __FUNCTION__ in msvc.
// Defaults to __FUNCTION__ (should work on all compilers) if not define...
```

[↑ Back to docs](tweakme_h_docs.md)

### `concurrently`

```
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only if your code never modifies a logger's log levels concurrently by
// different t...
```

[↑ Back to docs](tweakme_h_docs.md)

### `contains`

```
//
// WARNING: If the log pattern contains thread id (i.e, %t) while this flag is
// on, zero will be logged as thread id.
```

[↑ Back to docs](tweakme_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tweakme_h_docs.md)

### `convert`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to enable wchar_t support (convert to utf8)
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `copy`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to use your own copy of the fmt library instead of spdlog...
```

[↑ Back to docs](tweakme_h_docs.md)

### `cost`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment and set to compile time level with zero cost (default is ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `creation`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to disable default logger creation.
// This might save so...
```

[↑ Back to docs](tweakme_h_docs.md)

### `customize`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)


## D

### `DEBUG`

```
//
// #define SPDLOG_LEVEL_NAMES { "MY TRACE", "MY DEBUG", "MY INFO", "MY WARNING", "MY ERROR", "MY
// CRITICAL", "OFF" }
```

[↑ Back to docs](tweakme_h_docs.md)

### `Defaults`

```
// __PRETTY_FUNCTION__ might be nicer in clang/gcc, and __FUNCTION__ in msvc.
// Defaults to __FUNCTION__ (should work on all compilers) if not define...
```

[↑ Back to docs](tweakme_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `default`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to override default eol ("\n" or "\r\n" under Linux/Windo...
```

[↑ Back to docs](tweakme_h_docs.md)

### `define`

```
//
// #define SPDLOG_CLOCK_COARSE
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `defined`

```
//
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
```

[↑ Back to docs](tweakme_h_docs.md)

### `dependent`

```
// Uncomment (and change if desired) macro to use for function names.
// This is compiler dependent.
// __PRETTY_FUNCTION__ might be nicer in clang/gc...
```

[↑ Back to docs](tweakme_h_docs.md)

### `depending`

```
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be used.
// This clock is less accurate - can be off by dozens of millis - depending o...
```

[↑ Back to docs](tweakme_h_docs.md)

### `descriptors`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to prevent child processes from inheriting log file descr...
```

[↑ Back to docs](tweakme_h_docs.md)

### `desired`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment (and change if desired) macro to use for function names.
...
```

[↑ Back to docs](tweakme_h_docs.md)

### `different`

```
// Use only if your code never modifies a logger's log levels concurrently by
// different threads.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `disable`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to disable default logger creation.
// This might save so...
```

[↑ Back to docs](tweakme_h_docs.md)

### `dozens`

```
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be used.
// This clock is less accurate - can be off by dozens of millis - depending o...
```

[↑ Back to docs](tweakme_h_docs.md)


## E

### `ERROR`

```
//
// #define SPDLOG_LEVEL_NAMES { "MY TRACE", "MY DEBUG", "MY INFO", "MY WARNING", "MY ERROR", "MY
// CRITICAL", "OFF" }
```

[↑ Back to docs](tweakme_h_docs.md)

### `Each`

```
// Uncomment to override default folder separators ("/" or "\\/" under
// Linux/Windows). Each character in the string is treated as a different
// se...
```

[↑ Back to docs](tweakme_h_docs.md)

### `Edit`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `each`

```
// Uncomment if thread id logging is not needed (i.e. no %t in the log pattern).
// This will prevent spdlog from querying the thread id on each log c...
```

[↑ Back to docs](tweakme_h_docs.md)

### `else`

```
// # define SPDLOG_FUNCTION __PRETTY_FUNCTION__
// #else
// # define SPDLOG_FUNCTION __FUNCTION__
```

[↑ Back to docs](tweakme_h_docs.md)

### `empty`

```
// Uncomment and set to compile time level with zero cost (default is INFO).
// Macros like SPDLOG_DEBUG(..), SPDLOG_INFO(..)  will expand to empty st...
```

[↑ Back to docs](tweakme_h_docs.md)

### `enable`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to enable usage of wchar_t for file names on Windows.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `enabled`

```
// Uncomment and set to compile time level with zero cost (default is INFO).
// Macros like SPDLOG_DEBUG(..), SPDLOG_INFO(..)  will expand to empty st...
```

[↑ Back to docs](tweakme_h_docs.md)

### `endif`

```
// # define SPDLOG_FUNCTION __FUNCTION__
// #endif
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `eol`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to override default eol ("\n" or "\r\n" under Linux/Windo...
```

[↑ Back to docs](tweakme_h_docs.md)

### `expand`

```
// Uncomment and set to compile time level with zero cost (default is INFO).
// Macros like SPDLOG_DEBUG(..), SPDLOG_INFO(..)  will expand to empty st...
```

[↑ Back to docs](tweakme_h_docs.md)


## F

### `For`

```
//
// For C++17 use string_view_literals:
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `faster`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)

### `features`

```
// Edit this file to squeeze more performance, and to customize supported
// features
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `file`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `flag`

```
//
// WARNING: If the log pattern contains thread id (i.e, %t) while this flag is
// on, zero will be logged as thread id.
```

[↑ Back to docs](tweakme_h_docs.md)

### `fmt`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to use your own copy of the fmt library instead of spdlog...
```

[↑ Back to docs](tweakme_h_docs.md)

### `folder`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to override default folder separators ("/" or "\\/" under...
```

[↑ Back to docs](tweakme_h_docs.md)

### `for`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `forks`

```
//
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
```

[↑ Back to docs](tweakme_h_docs.md)

### `format`

```
// Uncomment to use your own copy of the fmt library instead of spdlog's copy.
// In this case spdlog will try to include <fmt/format.h> so set your -...
```

[↑ Back to docs](tweakme_h_docs.md)

### `from`

```
// Uncomment if source location logging is not needed.
// This will prevent spdlog from using __FILE__, __LINE__ and SPDLOG_FUNCTION
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `function`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment (and change if desired) macro to use for function names.
...
```

[↑ Back to docs](tweakme_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tweakme_h_docs.md)

### `gcc`

```
// This is compiler dependent.
// __PRETTY_FUNCTION__ might be nicer in clang/gcc, and __FUNCTION__ in msvc.
// Defaults to __FUNCTION__ (should work ...
```

[↑ Back to docs](tweakme_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)


## I

### `INFO`

```
//
// #define SPDLOG_LEVEL_NAMES { "MY TRACE", "MY DEBUG", "MY INFO", "MY WARNING", "MY ERROR", "MY
// CRITICAL", "OFF" }
```

[↑ Back to docs](tweakme_h_docs.md)

### `ids`

```
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `ifdef`

```
//
// #ifdef __PRETTY_FUNCTION__
// # define SPDLOG_FUNCTION __PRETTY_FUNCTION__
```

[↑ Back to docs](tweakme_h_docs.md)

### `include`

```
// Uncomment to use your own copy of the fmt library instead of spdlog's copy.
// In this case spdlog will try to include <fmt/format.h> so set your -...
```

[↑ Back to docs](tweakme_h_docs.md)

### `inheriting`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to prevent child processes from inheriting log file descr...
```

[↑ Back to docs](tweakme_h_docs.md)

### `initialization`

```
// Uncomment to disable default logger creation.
// This might save some (very) small initialization time if no default logger is needed.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `instead`

```
// the kernel HZ.
// Uncomment to use it instead of the regular clock.
//
```

[↑ Back to docs](tweakme_h_docs.md)


## K

### `kernel`

```
// This clock is less accurate - can be off by dozens of millis - depending on
// the kernel HZ.
// Uncomment to use it instead of the regular clock.
```

[↑ Back to docs](tweakme_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `Linux`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)

### `less`

```
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be used.
// This clock is less accurate - can be off by dozens of millis - depending o...
```

[↑ Back to docs](tweakme_h_docs.md)

### `level`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `levels`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `library`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to use your own copy of the fmt library instead of spdlog...
```

[↑ Back to docs](tweakme_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `like`

```
// Uncomment and set to compile time level with zero cost (default is INFO).
// Macros like SPDLOG_DEBUG(..), SPDLOG_INFO(..)  will expand to empty st...
```

[↑ Back to docs](tweakme_h_docs.md)

### `local`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to prevent spdlog from using thread local storage.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `location`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment if source location logging is not needed.
// This will pr...
```

[↑ Back to docs](tweakme_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tweakme_h_docs.md)

### `logged`

```
// WARNING: If the log pattern contains thread id (i.e, %t) while this flag is
// on, zero will be logged as thread id.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `logger`

```
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only if your code never modifies a logger's log levels concurrently by
// different t...
```

[↑ Back to docs](tweakme_h_docs.md)

### `logging`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment if source location logging is not needed.
// This will pr...
```

[↑ Back to docs](tweakme_h_docs.md)

### `logs`

```
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `longer`

```
// Uncomment to customize short level names (e.g. "MT")
// These can be longer than one character.
//
```

[↑ Back to docs](tweakme_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `Macros`

```
// Uncomment and set to compile time level with zero cost (default is INFO).
// Macros like SPDLOG_DEBUG(..), SPDLOG_INFO(..)  will expand to empty st...
```

[↑ Back to docs](tweakme_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tweakme_h_docs.md)

### `macro`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment (and change if desired) macro to use for function names.
...
```

[↑ Back to docs](tweakme_h_docs.md)

### `might`

```
// Uncomment to disable default logger creation.
// This might save some (very) small initialization time if no default logger is needed.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `millis`

```
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be used.
// This clock is less accurate - can be off by dozens of millis - depending o...
```

[↑ Back to docs](tweakme_h_docs.md)

### `modifies`

```
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only if your code never modifies a logger's log levels concurrently by
// different t...
```

[↑ Back to docs](tweakme_h_docs.md)

### `more`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `msvc`

```
// This is compiler dependent.
// __PRETTY_FUNCTION__ might be nicer in clang/gcc, and __FUNCTION__ in msvc.
// Defaults to __FUNCTION__ (should work ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `much`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)


## N

### `names`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to enable usage of wchar_t for file names on Windows.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `namespace`

```
// #include <string_view>
// using namespace std::string_view_literals;
// #define SPDLOG_LEVEL_NAMES { "MY TRACE"sv, "MY DEBUG"sv, "MY INFO"sv, "MY W...
```

[↑ Back to docs](tweakme_h_docs.md)

### `needed`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment if source location logging is not needed.
// This will pr...
```

[↑ Back to docs](tweakme_h_docs.md)

### `never`

```
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only if your code never modifies a logger's log levels concurrently by
// different t...
```

[↑ Back to docs](tweakme_h_docs.md)

### `nicer`

```
// This is compiler dependent.
// __PRETTY_FUNCTION__ might be nicer in clang/gcc, and __FUNCTION__ in msvc.
// Defaults to __FUNCTION__ (should work ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `not`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment if source location logging is not needed.
// This will pr...
```

[↑ Back to docs](tweakme_h_docs.md)


## O

### `OFF`

```
// #define SPDLOG_LEVEL_NAMES { "MY TRACE", "MY DEBUG", "MY INFO", "MY WARNING", "MY ERROR", "MY
// CRITICAL", "OFF" }
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `off`

```
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be used.
// This clock is less accurate - can be off by dozens of millis - depending o...
```

[↑ Back to docs](tweakme_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](tweakme_h_docs.md)

### `one`

```
// Uncomment to customize short level names (e.g. "MT")
// These can be longer than one character.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `only`

```
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only if your code never modifies a logger's log levels concurrently by
// different t...
```

[↑ Back to docs](tweakme_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `override`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to override default eol ("\n" or "\r\n" under Linux/Windo...
```

[↑ Back to docs](tweakme_h_docs.md)

### `own`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to use your own copy of the fmt library instead of spdlog...
```

[↑ Back to docs](tweakme_h_docs.md)


## P

### `pattern`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment if thread id logging is not needed (i.e. no %t in the log...
```

[↑ Back to docs](tweakme_h_docs.md)

### `performance`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](tweakme_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tweakme_h_docs.md)

### `prevent`

```
// Uncomment if source location logging is not needed.
// This will prevent spdlog from using __FILE__, __LINE__ and SPDLOG_FUNCTION
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `processes`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to prevent child processes from inheriting log file descr...
```

[↑ Back to docs](tweakme_h_docs.md)

### `program`

```
//
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
```

[↑ Back to docs](tweakme_h_docs.md)


## Q

### `querying`

```
// Uncomment if thread id logging is not needed (i.e. no %t in the log pattern).
// This will prevent spdlog from querying the thread id on each log c...
```

[↑ Back to docs](tweakme_h_docs.md)


## R

### `regular`

```
// the kernel HZ.
// Uncomment to use it instead of the regular clock.
//
```

[↑ Back to docs](tweakme_h_docs.md)


## S

### `SPDLOG_ACTIVE_LEVEL`

```
//
// #define SPDLOG_ACTIVE_LEVEL SPDLOG_LEVEL_INFO
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_CLOCK_COARSE`

```
//
// #define SPDLOG_CLOCK_COARSE
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_DEBUG`

```
// Uncomment and set to compile time level with zero cost (default is INFO).
// Macros like SPDLOG_DEBUG(..), SPDLOG_INFO(..)  will expand to empty st...
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_DISABLE_DEFAULT_LOGGER`

```
//
// #define SPDLOG_DISABLE_DEFAULT_LOGGER
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_EOL`

```
//
// #define SPDLOG_EOL ";-)\n"
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_FMT_EXTERNAL`

```
//
// #define SPDLOG_FMT_EXTERNAL
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_FOLDER_SEPS`

```
//
// #define SPDLOG_FOLDER_SEPS "\\"
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_FUNCTION`

```
// Uncomment if source location logging is not needed.
// This will prevent spdlog from using __FILE__, __LINE__ and SPDLOG_FUNCTION
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_INFO`

```
// Uncomment and set to compile time level with zero cost (default is INFO).
// Macros like SPDLOG_DEBUG(..), SPDLOG_INFO(..)  will expand to empty st...
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_LEVEL_INFO`

```
//
// #define SPDLOG_ACTIVE_LEVEL SPDLOG_LEVEL_INFO
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_LEVEL_NAMES`

```
//
// #define SPDLOG_LEVEL_NAMES { "MY TRACE", "MY DEBUG", "MY INFO", "MY WARNING", "MY ERROR", "MY
// CRITICAL", "OFF" }
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_NO_ATOMIC_LEVELS`

```
//
// #define SPDLOG_NO_ATOMIC_LEVELS
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_NO_SOURCE_LOC`

```
//
// #define SPDLOG_NO_SOURCE_LOC
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_NO_THREAD_ID`

```
//
// #define SPDLOG_NO_THREAD_ID
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_NO_TLS`

```
//
// #define SPDLOG_NO_TLS
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_PREVENT_CHILD_FD`

```
//
// #define SPDLOG_PREVENT_CHILD_FD
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_SHORT_LEVEL_NAMES`

```
//
// #define SPDLOG_SHORT_LEVEL_NAMES { "T", "D", "I", "W", "E", "C", "O" }
/////////////////////////////////////////////////////////////////////////...
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_USE_STD_FORMAT`

```
//
// #define SPDLOG_USE_STD_FORMAT
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_WCHAR_FILENAMES`

```
//
// #define SPDLOG_WCHAR_FILENAMES
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `SPDLOG_WCHAR_TO_UTF8_SUPPORT`

```
//
// #define SPDLOG_WCHAR_TO_UTF8_SUPPORT
///////////////////////////////////////////////////////////////////////////////
```

[↑ Back to docs](tweakme_h_docs.md)

### `save`

```
// Uncomment to disable default logger creation.
// This might save some (very) small initialization time if no default logger is needed.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `separator`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to override default folder separators ("/" or "\\/" under...
```

[↑ Back to docs](tweakme_h_docs.md)

### `separators`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to override default folder separators ("/" or "\\/" under...
```

[↑ Back to docs](tweakme_h_docs.md)

### `set`

```
// Uncomment to use your own copy of the fmt library instead of spdlog's copy.
// In this case spdlog will try to include <fmt/format.h> so set your -...
```

[↑ Back to docs](tweakme_h_docs.md)

### `short`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to customize short level names (e.g. "MT")
// These can b...
```

[↑ Back to docs](tweakme_h_docs.md)

### `should`

```
// __PRETTY_FUNCTION__ might be nicer in clang/gcc, and __FUNCTION__ in msvc.
// Defaults to __FUNCTION__ (should work on all compilers) if not define...
```

[↑ Back to docs](tweakme_h_docs.md)

### `small`

```
// Uncomment to disable default logger creation.
// This might save some (very) small initialization time if no default logger is needed.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `some`

```
// Uncomment to disable default logger creation.
// This might save some (very) small initialization time if no default logger is needed.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `source`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](tweakme_h_docs.md)

### `squeeze`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `statements`

```
// Uncomment and set to compile time level with zero cost (default is INFO).
// Macros like SPDLOG_DEBUG(..), SPDLOG_INFO(..)  will expand to empty st...
```

[↑ Back to docs](tweakme_h_docs.md)

### `std`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to use C++20 std::format instead of fmt.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `storage`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to prevent spdlog from using thread local storage.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `string`

```
// Uncomment to override default folder separators ("/" or "\\/" under
// Linux/Windows). Each character in the string is treated as a different
// se...
```

[↑ Back to docs](tweakme_h_docs.md)

### `string_view`

```
//
// For C++17 use string_view_literals:
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `string_view_literals`

```
//
// For C++17 use string_view_literals:
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `support`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `supported`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)


## T

### `TRACE`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to customize level names (e.g. "MY TRACE")
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `These`

```
// Uncomment to customize short level names (e.g. "MT")
// These can be longer than one character.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `This`

```
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be used.
// This clock is less accurate - can be off by dozens of millis - depending o...
```

[↑ Back to docs](tweakme_h_docs.md)

### `than`

```
// Uncomment to customize short level names (e.g. "MT")
// These can be longer than one character.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `this`

```
//
// Edit this file to squeeze more performance, and to customize supported
// features
```

[↑ Back to docs](tweakme_h_docs.md)

### `thread`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment if thread id logging is not needed (i.e. no %t in the log...
```

[↑ Back to docs](tweakme_h_docs.md)

### `threads`

```
// Use only if your code never modifies a logger's log levels concurrently by
// different threads.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `time`

```
// Uncomment to disable default logger creation.
// This might save some (very) small initialization time if no default logger is needed.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `treated`

```
// Uncomment to override default folder separators ("/" or "\\/" under
// Linux/Windows). Each character in the string is treated as a different
// se...
```

[↑ Back to docs](tweakme_h_docs.md)

### `try`

```
// Uncomment to use your own copy of the fmt library instead of spdlog's copy.
// In this case spdlog will try to include <fmt/format.h> so set your -...
```

[↑ Back to docs](tweakme_h_docs.md)


## U

### `UNCOMMENT`

```
//
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
```

[↑ Back to docs](tweakme_h_docs.md)

### `Uncomment`

```
// the kernel HZ.
// Uncomment to use it instead of the regular clock.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `Under`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)

### `Use`

```
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only if your code never modifies a logger's log levels concurrently by
// different t...
```

[↑ Back to docs](tweakme_h_docs.md)

### `undefined`

```
//
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
```

[↑ Back to docs](tweakme_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](tweakme_h_docs.md)

### `usage`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to avoid spdlog's usage of atomic log levels
// Use only ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `use`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)

### `used`

```
///////////////////////////////////////////////////////////////////////////////
// Under Linux, the much faster CLOCK_REALTIME_COARSE clock can be use...
```

[↑ Back to docs](tweakme_h_docs.md)

### `using`

```
// Uncomment if source location logging is not needed.
// This will prevent spdlog from using __FILE__, __LINE__ and SPDLOG_FUNCTION
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `utf8`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to enable wchar_t support (convert to utf8)
//
```

[↑ Back to docs](tweakme_h_docs.md)


## V

### `very`

```
// Uncomment to disable default logger creation.
// This might save some (very) small initialization time if no default logger is needed.
//
```

[↑ Back to docs](tweakme_h_docs.md)


## W

### `WARNING`

```
//
// WARNING: If the log pattern contains thread id (i.e, %t) while this flag is
// on, zero will be logged as thread id.
```

[↑ Back to docs](tweakme_h_docs.md)

### `Windows`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to enable usage of wchar_t for file names on Windows.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `wchar_t`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment to enable usage of wchar_t for file names on Windows.
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `while`

```
//
// WARNING: If the log pattern contains thread id (i.e, %t) while this flag is
// on, zero will be logged as thread id.
```

[↑ Back to docs](tweakme_h_docs.md)

### `will`

```
// Uncomment if source location logging is not needed.
// This will prevent spdlog from using __FILE__, __LINE__ and SPDLOG_FUNCTION
//
```

[↑ Back to docs](tweakme_h_docs.md)

### `with`

```
///////////////////////////////////////////////////////////////////////////////
// Uncomment and set to compile time level with zero cost (default is ...
```

[↑ Back to docs](tweakme_h_docs.md)

### `work`

```
// __PRETTY_FUNCTION__ might be nicer in clang/gcc, and __FUNCTION__ in msvc.
// Defaults to __FUNCTION__ (should work on all compilers) if not define...
```

[↑ Back to docs](tweakme_h_docs.md)


## Y

### `your`

```
//
// WARNING: if your program forks, UNCOMMENT this flag to prevent undefined
// thread ids in the children logs.
```

[↑ Back to docs](tweakme_h_docs.md)


## Z

### `zero`

```
// WARNING: If the log pattern contains thread id (i.e, %t) while this flag is
// on, zero will be logged as thread id.
//
```

[↑ Back to docs](tweakme_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
