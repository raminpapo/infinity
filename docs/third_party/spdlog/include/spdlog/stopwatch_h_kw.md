# Keywords Index: stopwatch.h

**Source:** `third_party/spdlog/include/spdlog/stopwatch.h`
**Total Keywords:** 78

---


## A

### `and`

```
//
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
```

[↑ Back to docs](stopwatch_h_docs.md)

### `are`

```
//
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
```

[↑ Back to docs](stopwatch_h_docs.md)

### `auto`

```
    template <typename FormatContext>
    auto format(const spdlog::stopwatch &sw, FormatContext &ctx) const -> decltype(ctx.out()) {
        return f...
```

[↑ Back to docs](stopwatch_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stopwatch_h_docs.md)

### `chrono`

```

#include <chrono>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](stopwatch_h_docs.md)

### `class`

```
namespace spdlog {
class stopwatch {
    using clock = std::chrono::steady_clock;
```

[↑ Back to docs](stopwatch_h_docs.md)

### `clock`

```

// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
```

[↑ Back to docs](stopwatch_h_docs.md)

### `const`

```
// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `construction`

```
// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stopwatch_h_docs.md)

### `count`

```
    auto format(const spdlog::stopwatch &sw, FormatContext &ctx) const -> decltype(ctx.out()) {
        return formatter<double>::format(sw.elapsed()....
```

[↑ Back to docs](stopwatch_h_docs.md)

### `ctx`

```
    template <typename FormatContext>
    auto format(const spdlog::stopwatch &sw, FormatContext &ctx) const -> decltype(ctx.out()) {
        return f...
```

[↑ Back to docs](stopwatch_h_docs.md)


## D

### `Displays`

```
// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)

### `debug`

```
// ...
// spdlog::debug("Elapsed: {} seconds", sw);    =>  "Elapsed 0.005116733 seconds"
// spdlog::info("Elapsed: {:.6} seconds", sw);  =>  "Elapsed ...
```

[↑ Back to docs](stopwatch_h_docs.md)

### `decltype`

```
    template <typename FormatContext>
    auto format(const spdlog::stopwatch &sw, FormatContext &ctx) const -> decltype(ctx.out()) {
        return f...
```

[↑ Back to docs](stopwatch_h_docs.md)

### `double`

```
// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `duration`

```
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `duration_cast`

```
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
//
```

[↑ Back to docs](stopwatch_h_docs.md)


## E

### `Elapsed`

```
// ...
// spdlog::debug("Elapsed: {} seconds", sw);    =>  "Elapsed 0.005116733 seconds"
// spdlog::info("Elapsed: {:.6} seconds", sw);  =>  "Elapsed ...
```

[↑ Back to docs](stopwatch_h_docs.md)

### `elapsed`

```
// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `elapsed_ms`

```

    std::chrono::milliseconds elapsed_ms() const {
        return std::chrono::duration_cast<std::chrono::milliseconds>(clock::now() - start_tp_);
```

[↑ Back to docs](stopwatch_h_docs.md)

### `else`

```
    std
#else
    fmt
```

[↑ Back to docs](stopwatch_h_docs.md)

### `endif`

```
    fmt
#endif
{
```

[↑ Back to docs](stopwatch_h_docs.md)


## F

### `FormatContext`

```
struct formatter<spdlog::stopwatch> : formatter<double> {
    template <typename FormatContext>
    auto format(const spdlog::stopwatch &sw, FormatCon...
```

[↑ Back to docs](stopwatch_h_docs.md)

### `fmt`

```
#include <chrono>
#include <spdlog/fmt/fmt.h>

```

[↑ Back to docs](stopwatch_h_docs.md)

### `for`

```

// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
```

[↑ Back to docs](stopwatch_h_docs.md)

### `format`

```

// Support for fmt formatting  (e.g. "{:012.9}" or just "{}")
namespace
```

[↑ Back to docs](stopwatch_h_docs.md)

### `formatter`

```
template <>
struct formatter<spdlog::stopwatch> : formatter<double> {
    template <typename FormatContext>
```

[↑ Back to docs](stopwatch_h_docs.md)

### `formatting`

```

// Support for fmt formatting  (e.g. "{:012.9}" or just "{}")
namespace
```

[↑ Back to docs](stopwatch_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stopwatch_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)


## I

### `ifdef`

```
namespace
#ifdef SPDLOG_USE_STD_FORMAT
    std
```

[↑ Back to docs](stopwatch_h_docs.md)

### `include`

```

#include <chrono>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](stopwatch_h_docs.md)

### `info`

```
// spdlog::debug("Elapsed: {} seconds", sw);    =>  "Elapsed 0.005116733 seconds"
// spdlog::info("Elapsed: {:.6} seconds", sw);  =>  "Elapsed 0.00516...
```

[↑ Back to docs](stopwatch_h_docs.md)

### `instead`

```
//
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
```

[↑ Back to docs](stopwatch_h_docs.md)


## J

### `just`

```

// Support for fmt formatting  (e.g. "{:012.9}" or just "{}")
namespace
```

[↑ Back to docs](stopwatch_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stopwatch_h_docs.md)

### `millis`

```
//
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
```

[↑ Back to docs](stopwatch_h_docs.md)

### `milliseconds`

```
// using std::chrono::duration_cast;
// using std::chrono::milliseconds;
// spdlog::info("Elapsed {}", duration_cast<milliseconds>(sw.elapsed())); => ...
```

[↑ Back to docs](stopwatch_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
class stopwatch {
```

[↑ Back to docs](stopwatch_h_docs.md)

### `needed`

```
//
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
```

[↑ Back to docs](stopwatch_h_docs.md)

### `now`

```
    stopwatch()
        : start_tp_{clock::now()} {}

```

[↑ Back to docs](stopwatch_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](stopwatch_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)

### `other`

```
//
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
```

[↑ Back to docs](stopwatch_h_docs.md)

### `out`

```
    template <typename FormatContext>
    auto format(const spdlog::stopwatch &sw, FormatContext &ctx) const -> decltype(ctx.out()) {
        return f...
```

[↑ Back to docs](stopwatch_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](stopwatch_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stopwatch_h_docs.md)

### `public`

```

public:
    stopwatch()
```

[↑ Back to docs](stopwatch_h_docs.md)


## R

### `reset`

```

    void reset() { start_tp_ = clock::now(); }
};
```

[↑ Back to docs](stopwatch_h_docs.md)

### `return`

```
    std::chrono::duration<double> elapsed() const {
        return std::chrono::duration<double>(clock::now() - start_tp_);
    }
```

[↑ Back to docs](stopwatch_h_docs.md)


## S

### `SPDLOG_USE_STD_FORMAT`

```
namespace
#ifdef SPDLOG_USE_STD_FORMAT
    std
```

[↑ Back to docs](stopwatch_h_docs.md)

### `Stopwatch`

```

// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
```

[↑ Back to docs](stopwatch_h_docs.md)

### `Support`

```

// Support for fmt formatting  (e.g. "{:012.9}" or just "{}")
namespace
```

[↑ Back to docs](stopwatch_h_docs.md)

### `seconds`

```
// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `since`

```
// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stopwatch_h_docs.md)

### `start_tp_`

```
    using clock = std::chrono::steady_clock;
    std::chrono::time_point<clock> start_tp_;

```

[↑ Back to docs](stopwatch_h_docs.md)

### `std`

```

// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
```

[↑ Back to docs](stopwatch_h_docs.md)

### `steady_clock`

```

// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
```

[↑ Back to docs](stopwatch_h_docs.md)

### `stopwatch`

```
//
// spdlog::stopwatch sw;
// ...
```

[↑ Back to docs](stopwatch_h_docs.md)

### `struct`

```
// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `support`

```

// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
```

[↑ Back to docs](stopwatch_h_docs.md)


## T

### `template`

```

template <>
struct formatter<spdlog::stopwatch> : formatter<double> {
```

[↑ Back to docs](stopwatch_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)

### `time_point`

```
    using clock = std::chrono::steady_clock;
    std::chrono::time_point<clock> start_tp_;

```

[↑ Back to docs](stopwatch_h_docs.md)

### `typename`

```
struct formatter<spdlog::stopwatch> : formatter<double> {
    template <typename FormatContext>
    auto format(const spdlog::stopwatch &sw, FormatCon...
```

[↑ Back to docs](stopwatch_h_docs.md)


## U

### `Usage`

```
//
// Usage:
//
```

[↑ Back to docs](stopwatch_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stopwatch_h_docs.md)

### `units`

```
//
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
```

[↑ Back to docs](stopwatch_h_docs.md)

### `use`

```
//
// If other units are needed (e.g. millis instead of double), include "fmt/chrono.h" and use
// "duration_cast<..>(sw.elapsed())":
```

[↑ Back to docs](stopwatch_h_docs.md)

### `using`

```

// Stopwatch support for spdlog  (using std::chrono::steady_clock).
// Displays elapsed seconds since construction as double.
```

[↑ Back to docs](stopwatch_h_docs.md)


## V

### `void`

```

    void reset() { start_tp_ = clock::now(); }
};
```

[↑ Back to docs](stopwatch_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
