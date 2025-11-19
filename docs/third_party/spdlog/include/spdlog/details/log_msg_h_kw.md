# Keywords Index: log_msg.h

**Source:** `third_party/spdlog/include/spdlog/details/log_msg.h`
**Total Keywords:** 60

---


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_h_docs.md)

### `color`

```

    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
```

[↑ Back to docs](log_msg_h_docs.md)

### `color_range_end`

```
    mutable size_t color_range_start{0};
    mutable size_t color_range_end{0};

```

[↑ Back to docs](log_msg_h_docs.md)

### `color_range_start`

```
    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
    mutable size_t color_range_...
```

[↑ Back to docs](log_msg_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <string>
```

[↑ Back to docs](log_msg_h_docs.md)

### `const`

```
    log_msg(string_view_t logger_name, level::level_enum lvl, string_view_t msg);
    log_msg(const log_msg &other) = default;
    log_msg &operator=(...
```

[↑ Back to docs](log_msg_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `default`

```
struct SPDLOG_API log_msg {
    log_msg() = default;
    log_msg(log_clock::time_point log_time,
```

[↑ Back to docs](log_msg_h_docs.md)

### `details`

```
namespace spdlog {
namespace details {
struct SPDLOG_API log_msg {
```

[↑ Back to docs](log_msg_h_docs.md)


## E

### `endif`

```
    #include "log_msg-inl.h"
#endif

```

[↑ Back to docs](log_msg_h_docs.md)


## F

### `formatted`

```

    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
```

[↑ Back to docs](log_msg_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "log_msg-inl.h"
```

[↑ Back to docs](log_msg_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <string>
```

[↑ Back to docs](log_msg_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "log_msg-inl.h"
#endif
```

[↑ Back to docs](log_msg_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `level`

```
            string_view_t logger_name,
            level::level_enum lvl,
            string_view_t msg);
```

[↑ Back to docs](log_msg_h_docs.md)

### `level_enum`

```
            string_view_t logger_name,
            level::level_enum lvl,
            string_view_t msg);
```

[↑ Back to docs](log_msg_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `loc`

```
    log_msg() = default;
    log_msg(log_clock::time_point log_time,
            source_loc loc,
```

[↑ Back to docs](log_msg_h_docs.md)

### `log_clock`

```
    log_msg() = default;
    log_msg(log_clock::time_point log_time,
            source_loc loc,
```

[↑ Back to docs](log_msg_h_docs.md)

### `log_msg`

```
namespace details {
struct SPDLOG_API log_msg {
    log_msg() = default;
```

[↑ Back to docs](log_msg_h_docs.md)

### `log_time`

```
    log_msg() = default;
    log_msg(log_clock::time_point log_time,
            source_loc loc,
```

[↑ Back to docs](log_msg_h_docs.md)

### `logger_name`

```
            source_loc loc,
            string_view_t logger_name,
            level::level_enum lvl,
```

[↑ Back to docs](log_msg_h_docs.md)

### `lvl`

```
            string_view_t logger_name,
            level::level_enum lvl,
            string_view_t msg);
```

[↑ Back to docs](log_msg_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_h_docs.md)

### `msg`

```
namespace details {
struct SPDLOG_API log_msg {
    log_msg() = default;
```

[↑ Back to docs](log_msg_h_docs.md)

### `mutable`

```
    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
    mutable size_t color_range_...
```

[↑ Back to docs](log_msg_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](log_msg_h_docs.md)


## O

### `off`

```
    string_view_t logger_name;
    level::level_enum level{level::off};
    log_clock::time_point time;
```

[↑ Back to docs](log_msg_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](log_msg_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `operator`

```
    log_msg(const log_msg &other) = default;
    log_msg &operator=(const log_msg &other) = default;

```

[↑ Back to docs](log_msg_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `other`

```
    log_msg(string_view_t logger_name, level::level_enum lvl, string_view_t msg);
    log_msg(const log_msg &other) = default;
    log_msg &operator=(...
```

[↑ Back to docs](log_msg_h_docs.md)


## P

### `pattern_formatter`

```

    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
```

[↑ Back to docs](log_msg_h_docs.md)

### `payload`

```
    source_loc source;
    string_view_t payload;
};
```

[↑ Back to docs](log_msg_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](log_msg_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_h_docs.md)


## S

### `SPDLOG_API`

```
namespace details {
struct SPDLOG_API log_msg {
    log_msg() = default;
```

[↑ Back to docs](log_msg_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "log_msg-inl.h"
```

[↑ Back to docs](log_msg_h_docs.md)

### `size_t`

```
    log_clock::time_point time;
    size_t thread_id{0};

```

[↑ Back to docs](log_msg_h_docs.md)

### `source`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `source_loc`

```
    log_msg(log_clock::time_point log_time,
            source_loc loc,
            string_view_t logger_name,
```

[↑ Back to docs](log_msg_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](log_msg_h_docs.md)

### `string`

```
#include <spdlog/common.h>
#include <string>

```

[↑ Back to docs](log_msg_h_docs.md)

### `string_view_t`

```
            source_loc loc,
            string_view_t logger_name,
            level::level_enum lvl,
```

[↑ Back to docs](log_msg_h_docs.md)

### `struct`

```
namespace details {
struct SPDLOG_API log_msg {
    log_msg() = default;
```

[↑ Back to docs](log_msg_h_docs.md)


## T

### `text`

```

    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
```

[↑ Back to docs](log_msg_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `thread_id`

```
    log_clock::time_point time;
    size_t thread_id{0};

```

[↑ Back to docs](log_msg_h_docs.md)

### `time`

```
    log_msg() = default;
    log_msg(log_clock::time_point log_time,
            source_loc loc,
```

[↑ Back to docs](log_msg_h_docs.md)

### `time_point`

```
    log_msg() = default;
    log_msg(log_clock::time_point log_time,
            source_loc loc,
```

[↑ Back to docs](log_msg_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](log_msg_h_docs.md)

### `updated`

```

    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
```

[↑ Back to docs](log_msg_h_docs.md)


## W

### `with`

```

    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
```

[↑ Back to docs](log_msg_h_docs.md)

### `wrapping`

```

    // wrapping the formatted text with color (updated by pattern_formatter).
    mutable size_t color_range_start{0};
```

[↑ Back to docs](log_msg_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
