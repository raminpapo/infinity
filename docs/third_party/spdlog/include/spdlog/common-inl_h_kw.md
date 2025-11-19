# Keywords Index: common-inl.h

**Source:** `third_party/spdlog/include/spdlog/common-inl.h`
**Total Keywords:** 82

---


## A

### `algorithm`

```

#include <algorithm>
#include <iterator>
```

[↑ Back to docs](common-inl_h_docs.md)

### `also`

```

    // check also for "warn" and "err" before giving up..
    if (name == "warn") {
```

[↑ Back to docs](common-inl_h_docs.md)

### `and`

```

    // check also for "warn" and "err" before giving up..
    if (name == "warn") {
```

[↑ Back to docs](common-inl_h_docs.md)

### `auto`

```
SPDLOG_INLINE spdlog::level::level_enum from_str(const std::string &name) SPDLOG_NOEXCEPT {
    auto it = std::find(std::begin(level_string_views), st...
```

[↑ Back to docs](common-inl_h_docs.md)


## B

### `before`

```

    // check also for "warn" and "err" before giving up..
    if (name == "warn") {
```

[↑ Back to docs](common-inl_h_docs.md)

### `begin`

```
SPDLOG_INLINE spdlog::level::level_enum from_str(const std::string &name) SPDLOG_NOEXCEPT {
    auto it = std::find(std::begin(level_string_views), st...
```

[↑ Back to docs](common-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common-inl_h_docs.md)

### `c_str`

```

SPDLOG_INLINE const char *to_short_c_str(spdlog::level::level_enum l) SPDLOG_NOEXCEPT {
    return short_level_names[l];
```

[↑ Back to docs](common-inl_h_docs.md)

### `char`

```

static const char *short_level_names[] SPDLOG_SHORT_LEVEL_NAMES;

```

[↑ Back to docs](common-inl_h_docs.md)

### `check`

```

    // check also for "warn" and "err" before giving up..
    if (name == "warn") {
```

[↑ Back to docs](common-inl_h_docs.md)

### `common`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/common.h>
#endif
```

[↑ Back to docs](common-inl_h_docs.md)

### `const`

```
#if __cplusplus >= 201703L
constexpr
#endif
```

[↑ Back to docs](common-inl_h_docs.md)

### `constexpr`

```
#if __cplusplus >= 201703L
constexpr
#endif
```

[↑ Back to docs](common-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)

### `distance`

```
    if (it != std::end(level_string_views))
        return static_cast<level::level_enum>(std::distance(std::begin(level_string_views), it));

```

[↑ Back to docs](common-inl_h_docs.md)


## E

### `else`

```
    msg_ = std::system_error(std::error_code(last_errno, std::generic_category()), msg).what();
#else
    memory_buf_t outbuf;
```

[↑ Back to docs](common-inl_h_docs.md)

### `end`

```
    #include <spdlog/common.h>
#endif

```

[↑ Back to docs](common-inl_h_docs.md)

### `endif`

```
    #include <spdlog/common.h>
#endif

```

[↑ Back to docs](common-inl_h_docs.md)

### `err`

```

    // check also for "warn" and "err" before giving up..
    if (name == "warn") {
```

[↑ Back to docs](common-inl_h_docs.md)

### `error_code`

```
#ifdef SPDLOG_USE_STD_FORMAT
    msg_ = std::system_error(std::error_code(last_errno, std::generic_category()), msg).what();
#else
```

[↑ Back to docs](common-inl_h_docs.md)


## F

### `find`

```
SPDLOG_INLINE spdlog::level::level_enum from_str(const std::string &name) SPDLOG_NOEXCEPT {
    auto it = std::find(std::begin(level_string_views), st...
```

[↑ Back to docs](common-inl_h_docs.md)

### `fmt`

```
    memory_buf_t outbuf;
    fmt::format_system_error(outbuf, last_errno, msg.c_str());
    msg_ = fmt::to_string(outbuf);
```

[↑ Back to docs](common-inl_h_docs.md)

### `for`

```

    // check also for "warn" and "err" before giving up..
    if (name == "warn") {
```

[↑ Back to docs](common-inl_h_docs.md)

### `format_system_error`

```
    memory_buf_t outbuf;
    fmt::format_system_error(outbuf, last_errno, msg.c_str());
    msg_ = fmt::to_string(outbuf);
```

[↑ Back to docs](common-inl_h_docs.md)

### `from_str`

```

SPDLOG_INLINE spdlog::level::level_enum from_str(const std::string &name) SPDLOG_NOEXCEPT {
    auto it = std::find(std::begin(level_string_views), s...
```

[↑ Back to docs](common-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common-inl_h_docs.md)

### `generic_category`

```
#ifdef SPDLOG_USE_STD_FORMAT
    msg_ = std::system_error(std::error_code(last_errno, std::generic_category()), msg).what();
#else
```

[↑ Back to docs](common-inl_h_docs.md)

### `giving`

```

    // check also for "warn" and "err" before giving up..
    if (name == "warn") {
```

[↑ Back to docs](common-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)


## I

### `ifdef`

```
SPDLOG_INLINE spdlog_ex::spdlog_ex(const std::string &msg, int last_errno) {
#ifdef SPDLOG_USE_STD_FORMAT
    msg_ = std::system_error(std::error_code...
```

[↑ Back to docs](common-inl_h_docs.md)

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/common.h>
```

[↑ Back to docs](common-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/common.h>
#endif
```

[↑ Back to docs](common-inl_h_docs.md)

### `int`

```

SPDLOG_INLINE spdlog_ex::spdlog_ex(const std::string &msg, int last_errno) {
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](common-inl_h_docs.md)

### `iterator`

```
#include <algorithm>
#include <iterator>

```

[↑ Back to docs](common-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)

### `last_errno`

```

SPDLOG_INLINE spdlog_ex::spdlog_ex(const std::string &msg, int last_errno) {
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](common-inl_h_docs.md)

### `level`

```
namespace spdlog {
namespace level {

```

[↑ Back to docs](common-inl_h_docs.md)

### `level_enum`

```

SPDLOG_INLINE const string_view_t &to_string_view(spdlog::level::level_enum l) SPDLOG_NOEXCEPT {
    return level_string_views[l];
```

[↑ Back to docs](common-inl_h_docs.md)

### `level_string_views`

```
#endif
    static string_view_t level_string_views[] SPDLOG_LEVEL_NAMES;

```

[↑ Back to docs](common-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common-inl_h_docs.md)

### `memory_buf_t`

```
#else
    memory_buf_t outbuf;
    fmt::format_system_error(outbuf, last_errno, msg.c_str());
```

[↑ Back to docs](common-inl_h_docs.md)

### `move`

```
SPDLOG_INLINE spdlog_ex::spdlog_ex(std::string msg)
    : msg_(std::move(msg)) {}

```

[↑ Back to docs](common-inl_h_docs.md)

### `msg`

```

SPDLOG_INLINE spdlog_ex::spdlog_ex(std::string msg)
    : msg_(std::move(msg)) {}
```

[↑ Back to docs](common-inl_h_docs.md)

### `msg_`

```
SPDLOG_INLINE spdlog_ex::spdlog_ex(std::string msg)
    : msg_(std::move(msg)) {}

```

[↑ Back to docs](common-inl_h_docs.md)


## N

### `name`

```

namespace spdlog {
namespace level {
```

[↑ Back to docs](common-inl_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace level {
```

[↑ Back to docs](common-inl_h_docs.md)


## O

### `off`

```
    }
    return level::off;
}
```

[↑ Back to docs](common-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](common-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)

### `outbuf`

```
#else
    memory_buf_t outbuf;
    fmt::format_system_error(outbuf, last_errno, msg.c_str());
```

[↑ Back to docs](common-inl_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](common-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common-inl_h_docs.md)


## R

### `return`

```
SPDLOG_INLINE const string_view_t &to_string_view(spdlog::level::level_enum l) SPDLOG_NOEXCEPT {
    return level_string_views[l];
}
```

[↑ Back to docs](common-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/common.h>
```

[↑ Back to docs](common-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE const string_view_t &to_string_view(spdlog::level::level_enum l) SPDLOG_NOEXCEPT {
    return level_string_views[l];
```

[↑ Back to docs](common-inl_h_docs.md)

### `SPDLOG_LEVEL_NAMES`

```
#endif
    static string_view_t level_string_views[] SPDLOG_LEVEL_NAMES;

```

[↑ Back to docs](common-inl_h_docs.md)

### `SPDLOG_NOEXCEPT`

```

SPDLOG_INLINE const string_view_t &to_string_view(spdlog::level::level_enum l) SPDLOG_NOEXCEPT {
    return level_string_views[l];
```

[↑ Back to docs](common-inl_h_docs.md)

### `SPDLOG_SHORT_LEVEL_NAMES`

```

static const char *short_level_names[] SPDLOG_SHORT_LEVEL_NAMES;

```

[↑ Back to docs](common-inl_h_docs.md)

### `SPDLOG_THROW`

```
SPDLOG_INLINE void throw_spdlog_ex(const std::string &msg, int last_errno) {
    SPDLOG_THROW(spdlog_ex(msg, last_errno));
}
```

[↑ Back to docs](common-inl_h_docs.md)

### `SPDLOG_USE_STD_FORMAT`

```
SPDLOG_INLINE spdlog_ex::spdlog_ex(const std::string &msg, int last_errno) {
#ifdef SPDLOG_USE_STD_FORMAT
    msg_ = std::system_error(std::error_code...
```

[↑ Back to docs](common-inl_h_docs.md)

### `short_level_names`

```

static const char *short_level_names[] SPDLOG_SHORT_LEVEL_NAMES;

```

[↑ Back to docs](common-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](common-inl_h_docs.md)

### `spdlog_ex`

```

SPDLOG_INLINE spdlog_ex::spdlog_ex(std::string msg)
    : msg_(std::move(msg)) {}
```

[↑ Back to docs](common-inl_h_docs.md)

### `static`

```
#endif
    static string_view_t level_string_views[] SPDLOG_LEVEL_NAMES;

```

[↑ Back to docs](common-inl_h_docs.md)

### `static_cast`

```
    if (it != std::end(level_string_views))
        return static_cast<level::level_enum>(std::distance(std::begin(level_string_views), it));

```

[↑ Back to docs](common-inl_h_docs.md)

### `std`

```

SPDLOG_INLINE spdlog::level::level_enum from_str(const std::string &name) SPDLOG_NOEXCEPT {
    auto it = std::find(std::begin(level_string_views), s...
```

[↑ Back to docs](common-inl_h_docs.md)

### `string`

```
#endif
    static string_view_t level_string_views[] SPDLOG_LEVEL_NAMES;

```

[↑ Back to docs](common-inl_h_docs.md)

### `string_view_t`

```
#endif
    static string_view_t level_string_views[] SPDLOG_LEVEL_NAMES;

```

[↑ Back to docs](common-inl_h_docs.md)

### `system_error`

```
#ifdef SPDLOG_USE_STD_FORMAT
    msg_ = std::system_error(std::error_code(last_errno, std::generic_category()), msg).what();
#else
```

[↑ Back to docs](common-inl_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)

### `throw_spdlog_ex`

```

SPDLOG_INLINE void throw_spdlog_ex(const std::string &msg, int last_errno) {
    SPDLOG_THROW(spdlog_ex(msg, last_errno));
```

[↑ Back to docs](common-inl_h_docs.md)

### `to_short_c_str`

```

SPDLOG_INLINE const char *to_short_c_str(spdlog::level::level_enum l) SPDLOG_NOEXCEPT {
    return short_level_names[l];
```

[↑ Back to docs](common-inl_h_docs.md)

### `to_string`

```

SPDLOG_INLINE const string_view_t &to_string_view(spdlog::level::level_enum l) SPDLOG_NOEXCEPT {
    return level_string_views[l];
```

[↑ Back to docs](common-inl_h_docs.md)

### `to_string_view`

```

SPDLOG_INLINE const string_view_t &to_string_view(spdlog::level::level_enum l) SPDLOG_NOEXCEPT {
    return level_string_views[l];
```

[↑ Back to docs](common-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](common-inl_h_docs.md)


## V

### `void`

```

SPDLOG_INLINE void throw_spdlog_ex(const std::string &msg, int last_errno) {
    SPDLOG_THROW(spdlog_ex(msg, last_errno));
```

[↑ Back to docs](common-inl_h_docs.md)


## W

### `warn`

```

    // check also for "warn" and "err" before giving up..
    if (name == "warn") {
```

[↑ Back to docs](common-inl_h_docs.md)

### `what`

```
#ifdef SPDLOG_USE_STD_FORMAT
    msg_ = std::system_error(std::error_code(last_errno, std::generic_category()), msg).what();
#else
```

[↑ Back to docs](common-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
