# Keywords Index: fmt_helper.h

**Source:** `third_party/spdlog/include/spdlog/details/fmt_helper.h`
**Total Keywords:** 167

---


## A

### `Alexandrescu`

```
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the talk by Alexand...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `all`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `and`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `append`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `append_int`

```
template <typename T>
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a s...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `append_string_view`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `auto`

```
inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
    dest.append(buf_ptr, buf_ptr + v...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## B

### `BUF_SIZE`

```
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEXPR const auto BUF_SIZE = std::numeric_limits<T>::d...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `Buffer`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `back_inserter`

```
    {
        fmt_lib::format_to(std::back_inserter(dest), SPDLOG_FMT_STRING("{:02}"), n);
    }
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `blob`

```
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/include/fmt/format.h#L...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `buf`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `buf_ptr`

```
inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
    dest.append(buf_ptr, buf_ptr + v...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](fmt_helper_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `case`

```
        dest.push_back(static_cast<char>('0' + n % 10));
    } else  // unlikely, but just in case, let fmt deal with it
    {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `char`

```
#ifdef SPDLOG_USE_STD_FORMAT
    #include <charconv>
    #include <limits>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `charconv`

```
#ifdef SPDLOG_USE_STD_FORMAT
    #include <charconv>
    #include <limits>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `chrono`

```

#include <chrono>
#include <iterator>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `com`

```
#include <iterator>
#include <spdlog/common.h>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `comes`

```
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the talk by Alexand...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `common`

```
#include <iterator>
#include <spdlog/common.h>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `comparison`

```
        // of for every digit. The idea comes from the talk by Alexandrescu
        // "Three Optimization Tips for C++". See speed-test for a compari...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `conditional`

```
    using count_type =
        typename std::conditional<(sizeof(T) > sizeof(uint32_t)), uint64_t, uint32_t>::type;
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `const`

```
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEXPR const auto BUF_SIZE = std::numeric_limits<T>::d...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `count`

```
template <typename T>
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `count_digits`

```
template <typename T>
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `count_digits_fallback`

```
template <typename T>
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `count_type`

```
inline unsigned int count_digits(T n) {
    using count_type =
        typename std::conditional<(sizeof(T) > sizeof(uint32_t)), uint64_t, uint32_t>::...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `data`

```
inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
    dest.append(buf_ptr, buf_ptr + v...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `deal`

```
        dest.push_back(static_cast<char>('0' + n % 10));
    } else  // unlikely, but just in case, let fmt deal with it
    {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `dest`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `detail`

```
namespace spdlog {
namespace details {
namespace fmt_helper {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `details`

```
namespace spdlog {
namespace details {
namespace fmt_helper {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `digit`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `digits`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `digits10`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `division`

```
    for (;;) {
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `duration`

```
inline ToDuration time_fraction(log_clock::time_point tp) {
    using std::chrono::duration_cast;
    using std::chrono::seconds;
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `duration_cast`

```
inline ToDuration time_fraction(log_clock::time_point tp) {
    using std::chrono::duration_cast;
    using std::chrono::seconds;
```

[↑ Back to docs](fmt_helper_h_docs.md)


## E

### `efficiently`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `else`

```
        dest.append(buf, ptr);
    } else {
        throw_spdlog_ex("Failed to format int", static_cast<int>(ec));
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `endif`

```
    #include <limits>
#endif

```

[↑ Back to docs](fmt_helper_h_docs.md)

### `enough`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `errc`

```
    auto [ptr, ec] = std::to_chars(buf, buf + BUF_SIZE, n, 10);
    if (ec == std::errc()) {
        dest.append(buf, ptr);
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `every`

```
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the talk by Alexand...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## F

### `FMT_VERSION`

```
    // See: https://github.com/fmtlib/fmt/issues/1538
    #if FMT_VERSION < 70000
                                         internal
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `Failed`

```
    } else {
        throw_spdlog_ex("Failed to format int", static_cast<int>(ec));
    }
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `fmt`

```
#include <spdlog/common.h>
#include <spdlog/fmt/fmt.h>
#include <type_traits>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `fmt_helper`

```
namespace details {
namespace fmt_helper {

```

[↑ Back to docs](fmt_helper_h_docs.md)

### `fmt_lib`

```
    {
        fmt_lib::format_to(std::back_inserter(dest), SPDLOG_FMT_STRING("{:02}"), n);
    }
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `fmtlib`

```
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/include/fmt/format.h#L...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `for`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `format`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `format_int`

```
inline void append_int(T n, memory_buf_t &dest) {
    fmt::format_int i(n);
    dest.append(i.data(), i.data() + i.size());
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `format_to`

```
    {
        fmt_lib::format_to(std::back_inserter(dest), SPDLOG_FMT_STRING("{:02}"), n);
    }
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `four`

```
    for (;;) {
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `fraction`

```

// return fraction of a second of the given time_point.
// e.g.
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `from`

```
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/include/fmt/format.h#L...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `get`

```
inline void pad_uint(T n, unsigned int width, memory_buf_t &dest) {
    static_assert(std::is_unsigned<T>::value, "pad_uint must get unsigned T");
   ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `github`

```
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/include/fmt/format.h#L...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `given`

```

// return fraction of a second of the given time_point.
// e.g.
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `group`

```
    for (;;) {
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the ...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## H

### `helpers`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `hold`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `https`

```
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/include/fmt/format.h#L...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## I

### `Integer`

```
    for (;;) {
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `idea`

```
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the talk by Alexand...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `ifdef`

```

#ifdef SPDLOG_USE_STD_FORMAT
    #include <charconv>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `include`

```

#include <chrono>
#include <iterator>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `inline`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `instead`

```
    for (;;) {
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `int`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `internal`

```
    return static_cast<unsigned int>(fmt::
    // fmt 7.0.0 renamed the internal namespace to detail.
    // See: https://github.com/fmtlib/fmt/issues...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `ints`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `is_unsigned`

```
inline void pad_uint(T n, unsigned int width, memory_buf_t &dest) {
    static_assert(std::is_unsigned<T>::value, "pad_uint must get unsigned T");
   ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `issues`

```
    // fmt 7.0.0 renamed the internal namespace to detail.
    // See: https://github.com/fmtlib/fmt/issues/1538
    #if FMT_VERSION < 70000
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `iterator`

```
#include <chrono>
#include <iterator>
#include <spdlog/common.h>
```

[↑ Back to docs](fmt_helper_h_docs.md)


## J

### `just`

```
        dest.push_back(static_cast<char>('0' + n % 10));
    } else  // unlikely, but just in case, let fmt deal with it
    {
```

[↑ Back to docs](fmt_helper_h_docs.md)


## L

### `L899`

```
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/include/fmt/format.h#L...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `L912`

```
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/include/fmt/format.h#L...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `large`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `let`

```
        dest.push_back(static_cast<char>('0' + n % 10));
    } else  // unlikely, but just in case, let fmt deal with it
    {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `limits`

```
    #include <charconv>
    #include <limits>
#endif
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `log_clock`

```
template <typename ToDuration>
inline ToDuration time_fraction(log_clock::time_point tp) {
    using std::chrono::duration_cast;
```

[↑ Back to docs](fmt_helper_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `memory_buf_t`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `millis`

```
// e.g.
// fraction<std::milliseconds>(tp) -> will return the millis part of the second
template <typename ToDuration>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `milliseconds`

```
// e.g.
// fraction<std::milliseconds>(tp) -> will return the millis part of the second
template <typename ToDuration>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `must`

```
inline void pad_uint(T n, unsigned int width, memory_buf_t &dest) {
    static_assert(std::is_unsigned<T>::value, "pad_uint must get unsigned T");
   ...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## N

### `namespace`

```
// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
namespace details {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `numeric_limits`

```
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEXPR const auto BUF_SIZE = std::numeric_limits<T>::d...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## O

### `Optimization`

```
        // of for every digit. The idea comes from the talk by Alexandrescu
        // "Three Optimization Tips for C++". See speed-test for a compari...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `once`

```
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma once

```

[↑ Back to docs](fmt_helper_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## P

### `pad`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `pad2`

```

inline void pad2(int n, memory_buf_t &dest) {
    if (n >= 0 && n < 100)  // 0-99
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `pad3`

```
template <typename T>
inline void pad3(T n, memory_buf_t &dest) {
    static_assert(std::is_unsigned<T>::value, "pad3 must get unsigned T");
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `pad6`

```
template <typename T>
inline void pad6(T n, memory_buf_t &dest) {
    pad_uint(n, 6, dest);
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `pad9`

```
template <typename T>
inline void pad9(T n, memory_buf_t &dest) {
    pad_uint(n, 9, dest);
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `pad_uint`

```
template <typename T>
inline void pad_uint(T n, unsigned int width, memory_buf_t &dest) {
    static_assert(std::is_unsigned<T>::value, "pad_uint must...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `part`

```
// e.g.
// fraction<std::milliseconds>(tp) -> will return the millis part of the second
template <typename ToDuration>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `pragma`

```
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma once

```

[↑ Back to docs](fmt_helper_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `ptr`

```
inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
    dest.append(buf_ptr, buf_ptr + v...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `push_back`

```
    {
        dest.push_back(static_cast<char>('0' + n / 10));
        dest.push_back(static_cast<char>('0' + n % 10));
```

[↑ Back to docs](fmt_helper_h_docs.md)


## R

### `renamed`

```
    return static_cast<unsigned int>(fmt::
    // fmt 7.0.0 renamed the internal namespace to detail.
    // See: https://github.com/fmtlib/fmt/issues...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `return`

```
        // "Three Optimization Tips for C++". See speed-test for a comparison.
        if (n < 10) return count;
        if (n < 100) return count + 1...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## S

### `SPDLOG_CONSTEXPR`

```
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEXPR const auto BUF_SIZE = std::numeric_limits<T>::d...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `SPDLOG_CONSTEXPR_FUNC`

```
template <typename T>
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `SPDLOG_FMT_STRING`

```
    {
        fmt_lib::format_to(std::back_inserter(dest), SPDLOG_FMT_STRING("{:02}"), n);
    }
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `SPDLOG_USE_STD_FORMAT`

```

#ifdef SPDLOG_USE_STD_FORMAT
    #include <charconv>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `See`

```
        // of for every digit. The idea comes from the talk by Alexandrescu
        // "Three Optimization Tips for C++". See speed-test for a compari...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `Some`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `second`

```

// return fraction of a second of the given time_point.
// e.g.
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `seconds`

```
// e.g.
// fraction<std::milliseconds>(tp) -> will return the millis part of the second
template <typename ToDuration>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `secs`

```
    auto duration = tp.time_since_epoch();
    auto secs = duration_cast<seconds>(duration);
    return duration_cast<ToDuration>(duration) - duration...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `should`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `sign`

```
inline void append_int(T n, memory_buf_t &dest) {
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEX...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `size`

```
    auto *buf_ptr = view.data();
    dest.append(buf_ptr, buf_ptr + view.size());
}
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `sizeof`

```
    using count_type =
        typename std::conditional<(sizeof(T) > sizeof(uint32_t)), uint64_t, uint32_t>::type;
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `slow`

```
    for (;;) {
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `speed`

```
        // of for every digit. The idea comes from the talk by Alexandrescu
        // "Three Optimization Tips for C++". See speed-test for a compari...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `static_assert`

```
inline void pad_uint(T n, unsigned int width, memory_buf_t &dest) {
    static_assert(std::is_unsigned<T>::value, "pad_uint must get unsigned T");
   ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `static_cast`

```
    } else {
        throw_spdlog_ex("Failed to format int", static_cast<int>(ec));
    }
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `std`

```
    // Buffer should be large enough to hold all digits (digits10 + 1) and a sign
    SPDLOG_CONSTEXPR const auto BUF_SIZE = std::numeric_limits<T>::d...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `string_view_t`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `strings`

```

// Some fmt helpers to efficiently format and pad ints and strings
namespace spdlog {
```

[↑ Back to docs](fmt_helper_h_docs.md)


## T

### `The`

```
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the talk by Alexand...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `Three`

```
        // of for every digit. The idea comes from the talk by Alexandrescu
        // "Three Optimization Tips for C++". See speed-test for a compari...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `Tips`

```
        // of for every digit. The idea comes from the talk by Alexandrescu
        // "Three Optimization Tips for C++". See speed-test for a compari...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `ToDuration`

```
// fraction<std::milliseconds>(tp) -> will return the millis part of the second
template <typename ToDuration>
inline ToDuration time_fraction(log_clo...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `taken`

```
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/include/fmt/format.h#L...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `talk`

```
        // Integer division is slow so do it for a group of four digits instead
        // of for every digit. The idea comes from the talk by Alexand...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `template`

```
#ifdef SPDLOG_USE_STD_FORMAT
template <typename T>
inline void append_int(T n, memory_buf_t &dest) {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `test`

```
        // of for every digit. The idea comes from the talk by Alexandrescu
        // "Three Optimization Tips for C++". See speed-test for a compari...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `throw_spdlog_ex`

```
    } else {
        throw_spdlog_ex("Failed to format int", static_cast<int>(ec));
    }
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `time_fraction`

```
template <typename ToDuration>
inline ToDuration time_fraction(log_clock::time_point tp) {
    using std::chrono::duration_cast;
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `time_point`

```

// return fraction of a second of the given time_point.
// e.g.
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `time_since_epoch`

```
    using std::chrono::seconds;
    auto duration = tp.time_since_epoch();
    auto secs = duration_cast<seconds>(duration);
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `to`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `to_chars`

```

    auto [ptr, ec] = std::to_chars(buf, buf + BUF_SIZE, n, 10);
    if (ec == std::errc()) {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `type`

```
#include <spdlog/fmt/fmt.h>
#include <type_traits>

```

[↑ Back to docs](fmt_helper_h_docs.md)

### `type_traits`

```
#include <spdlog/fmt/fmt.h>
#include <type_traits>

```

[↑ Back to docs](fmt_helper_h_docs.md)

### `typename`

```
#ifdef SPDLOG_USE_STD_FORMAT
template <typename T>
inline void append_int(T n, memory_buf_t &dest) {
```

[↑ Back to docs](fmt_helper_h_docs.md)


## U

### `uint32_t`

```
    using count_type =
        typename std::conditional<(sizeof(T) > sizeof(uint32_t)), uint64_t, uint32_t>::type;
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `uint64_t`

```
    using count_type =
        typename std::conditional<(sizeof(T) > sizeof(uint32_t)), uint64_t, uint32_t>::type;
#ifdef SPDLOG_USE_STD_FORMAT
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
#pragma onc...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `unlikely`

```
        dest.push_back(static_cast<char>('0' + n % 10));
    } else  // unlikely, but just in case, let fmt deal with it
    {
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `unsigned`

```
template <typename T>
SPDLOG_CONSTEXPR_FUNC unsigned int count_digits_fallback(T n) {
    // taken from fmt: https://github.com/fmtlib/fmt/blob/8.0.1/...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `using`

```
inline unsigned int count_digits(T n) {
    using count_type =
        typename std::conditional<(sizeof(T) > sizeof(uint32_t)), uint64_t, uint32_t>::...
```

[↑ Back to docs](fmt_helper_h_docs.md)


## V

### `value`

```
inline void pad_uint(T n, unsigned int width, memory_buf_t &dest) {
    static_assert(std::is_unsigned<T>::value, "pad_uint must get unsigned T");
   ...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `view`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `void`

```

inline void append_string_view(spdlog::string_view_t view, memory_buf_t &dest) {
    auto *buf_ptr = view.data();
```

[↑ Back to docs](fmt_helper_h_docs.md)


## W

### `width`

```
template <typename T>
inline void pad_uint(T n, unsigned int width, memory_buf_t &dest) {
    static_assert(std::is_unsigned<T>::value, "pad_uint must...
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `will`

```
// e.g.
// fraction<std::milliseconds>(tp) -> will return the millis part of the second
template <typename ToDuration>
```

[↑ Back to docs](fmt_helper_h_docs.md)

### `with`

```
        dest.push_back(static_cast<char>('0' + n % 10));
    } else  // unlikely, but just in case, let fmt deal with it
    {
```

[↑ Back to docs](fmt_helper_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
