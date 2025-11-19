# Keywords Index: bin_to_hex.h

**Source:** `third_party/spdlog/include/spdlog/fmt/bin_to_hex.h`
**Total Keywords:** 164

---


## A

### `ASCII`

```
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `add`

```
        }
        if (show_ascii)  // add ascii to last line
        {
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `and`

```

    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `any`

```
// Support for logging binary data as hex
// format flags, any combination of the following:
// {:X} - print in uppercase.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `ascii`

```
    bool put_positions = true;  // position on start of each line
    bool show_ascii = false;

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `auto`

```
    template <typename ParseContext>
    SPDLOG_CONSTEXPR_FUNC auto parse(ParseContext &ctx) -> decltype(ctx.begin()) {
        auto it = ctx.begin();
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `avoid`

```

    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## B

### `begin`

```
// char buf[128];
// logger->info("Some buffer {:X}", spdlog::to_hex(std::begin(buf), std::end(buf)));
// logger->info("Some buffer {:X}", spdlog::to_...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `begin_`

```
    dump_info(It range_begin, It range_end, size_t size_per_line)
        : begin_(range_begin),
          end_(range_end),
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `binary`

```
//
// Support for logging binary data as hex
// format flags, any combination of the following:
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `blank_num`

```
            if (the_range.get_end() - the_range.get_begin() > size_per_line) {
                auto blank_num = size_per_line - (the_range.get_end() -...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `bool`

```
    char delimiter = ' ';
    bool put_newlines = true;
    bool put_delimiters = true;
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `break`

```
                    use_uppercase = true;
                    break;
                case 's':
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `buf`

```
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
// char buf[128];
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `buffer`

```
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
// char buf[128];
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `byte`

```
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `bytes`

```

    // format the given bytes range as hex
    template <typename FormatContext, typename Container>
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## C

### `Container`

```
// create a dump_info that wraps the given container
template <typename Container>
inline details::dump_info<typename Container::const_iterator> to_he...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `Copyright`

```
//
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `case`

```
// format flags, any combination of the following:
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `cctype`

```

#include <cctype>
#include <spdlog/common.h>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `char`

```
//
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `class`

```
template <typename It>
class dump_info {
public:
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `collision`

```

    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `combination`

```
// Support for logging binary data as hex
// format flags, any combination of the following:
// {:X} - print in uppercase.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `common`

```
#include <cctype>
#include <spdlog/common.h>

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `const`

```
    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
    It get_end() const { return end...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `const_iterator`

```
template <typename Container>
inline details::dump_info<typename Container::const_iterator> to_hex(const Container &container,
                       ...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `container`

```

// create a dump_info that wraps the given container
template <typename Container>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `continue`

```
                start_of_line = i;
                continue;
            }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `create`

```

// create a dump_info that wraps the given container
template <typename Container>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `ctx`

```
    template <typename ParseContext>
    SPDLOG_CONSTEXPR_FUNC auto parse(ParseContext &ctx) -> decltype(ctx.begin()) {
        auto it = ctx.begin();
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `data`

```
//
// Support for logging binary data as hex
// format flags, any combination of the following:
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `decltype`

```
    template <typename ParseContext>
    SPDLOG_CONSTEXPR_FUNC auto parse(ParseContext &ctx) -> decltype(ctx.begin()) {
        auto it = ctx.begin();
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `defined`

```

#if defined(__has_include)
    #if __has_include(<version>)
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `delimiter`

```
struct formatter<spdlog::details::dump_info<T>, char> {
    char delimiter = ' ';
    bool put_newlines = true;
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `details`

```
namespace spdlog {
namespace details {

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `don`

```
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `dump_info`

```
template <typename It>
class dump_info {
public:
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## E

### `Examples`

```
//
// Examples:
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `Extent`

```

template <typename Value, size_t Extent>
inline details::dump_info<typename std::span<Value, Extent>::iterator> to_hex(
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `each`

```
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `else`

```
    std
#else
    fmt
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `end`

```
        #include <version>
    #endif
#endif
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `end_`

```
        : begin_(range_begin),
          end_(range_end),
          size_per_line_(size_per_line) {}
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `endif`

```
        #include <version>
    #endif
#endif
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## F

### `FMT_VERSION`

```

#if !defined(SPDLOG_USE_STD_FORMAT) && FMT_VERSION < 60000
        auto inserter = ctx.begin();
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `FormatContext`

```
    // format the given bytes range as hex
    template <typename FormatContext, typename Container>
    auto format(const spdlog::details::dump_info<...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `false`

```
    bool put_delimiters = true;
    bool use_uppercase = false;
    bool put_positions = true;  // position on start of each line
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `first`

```

                // put first byte without delimiter in front of it
                *inserter++ = hex_chars[(ch >> 4) & 0x0f];
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `flags`

```
// Support for logging binary data as hex
// format flags, any combination of the following:
// {:X} - print in uppercase.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `fmt`

```

    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `fmt_lib`

```
        if (put_positions) {
            spdlog::fmt_lib::format_to(inserter, SPDLOG_FMT_STRING("{:04X}: "), pos);
        }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `following`

```
// Support for logging binary data as hex
// format flags, any combination of the following:
// {:X} - print in uppercase.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `for`

```
//
// Support for logging binary data as hex
// format flags, any combination of the following:
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `format`

```
// Support for logging binary data as hex
// format flags, any combination of the following:
// {:X} - print in uppercase.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `format_to`

```
        if (put_positions) {
            spdlog::fmt_lib::format_to(inserter, SPDLOG_FMT_STRING("{:04X}: "), pos);
        }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `formatter`

```
template <typename T>
struct formatter<spdlog::details::dump_info<T>, char> {
    char delimiter = ' ';
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `from`

```

// create dump_info from ranges
template <typename It>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `front`

```

                // put first byte without delimiter in front of it
                *inserter++ = hex_chars[(ch >> 4) & 0x0f];
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## G

### `Gabi`

```
//
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `get_begin`

```
    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
    It get_end() const { return end...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `get_end`

```
    It get_begin() const { return begin_; }
    It get_end() const { return end_; }
    size_t size_per_line() const { return size_per_line_; }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `given`

```

// create a dump_info that wraps the given container
template <typename Container>
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## H

### `header`

```

    // put newline(and position header)
    template <typename It>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `hex`

```
//
// Support for logging binary data as hex
// format flags, any combination of the following:
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `hex_chars`

```
        SPDLOG_CONSTEXPR const char *hex_lower = "0123456789abcdef";
        const char *hex_chars = use_uppercase ? hex_upper : hex_lower;

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `hex_lower`

```
        SPDLOG_CONSTEXPR const char *hex_upper = "0123456789ABCDEF";
        SPDLOG_CONSTEXPR const char *hex_lower = "0123456789abcdef";
        cons...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `hex_upper`

```
                FormatContext &ctx) const -> decltype(ctx.out()) {
        SPDLOG_CONSTEXPR const char *hex_upper = "0123456789ABCDEF";
        SPDLOG...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `http`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## I

### `It`

```

template <typename It>
class dump_info {
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `Iter`

```
                  "sizeof(Container::value_type) != 1");
    using Iter = typename Container::const_iterator;
    return details::dump_info<Iter>(std:...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `ifdef`

```
namespace
#ifdef SPDLOG_USE_STD_FORMAT
    std
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `include`

```

#include <cctype>
#include <spdlog/common.h>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `info`

```
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
// char buf[128];
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `inline`

```
template <typename Container>
inline details::dump_info<typename Container::const_iterator> to_hex(const Container &container,
                       ...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `inserter`

```
#if !defined(SPDLOG_USE_STD_FORMAT) && FMT_VERSION < 60000
        auto inserter = ctx.begin();
#else
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `int`

```
// format flags, any combination of the following:
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `isprint`

```
                        auto pc = static_cast<unsigned char>(*j);
                        *inserter++ = std::isprint(pc) ? static_cast<char>(*j) : '.'...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `iterator`

```
template <typename Container>
inline details::dump_info<typename Container::const_iterator> to_hex(const Container &container,
                       ...
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `last`

```
        }
        if (show_ascii)  // add ascii to last line
        {
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `licenses`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `line`

```
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `lines`

```
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `logger`

```
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
// char buf[128];
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `logging`

```
//
// Support for logging binary data as hex
// format flags, any combination of the following:
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `Melman`

```
//
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `newline`

```
    char delimiter = ' ';
    bool put_newlines = true;
    bool put_delimiters = true;
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `not`

```
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set

```

[↑ Back to docs](bin_to_hex_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `opensource`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `org`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `out`

```
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `output`

```
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## P

### `ParseContext`

```
    // parse the format string flags
    template <typename ParseContext>
    SPDLOG_CONSTEXPR_FUNC auto parse(ParseContext &ctx) -> decltype(ctx.begi...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `parse`

```

    // parse the format string flags
    template <typename ParseContext>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `pos`

```
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `position`

```
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `print`

```
// format flags, any combination of the following:
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `private`

```

private:
    It begin_, end_;
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `public`

```
class dump_info {
public:
    dump_info(It range_begin, It range_end, size_t size_per_line)
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `put`

```
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `put_delimiters`

```
    bool put_newlines = true;
    bool put_delimiters = true;
    bool use_uppercase = false;
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `put_newline`

```
    char delimiter = ' ';
    bool put_newlines = true;
    bool put_delimiters = true;
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `put_newlines`

```
    char delimiter = ' ';
    bool put_newlines = true;
    bool put_delimiters = true;
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `put_positions`

```
    bool use_uppercase = false;
    bool put_positions = true;  // position on start of each line
    bool show_ascii = false;
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## R

### `range`

```
public:
    dump_info(It range_begin, It range_end, size_t size_per_line)
        : begin_(range_begin),
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `range_begin`

```
public:
    dump_info(It range_begin, It range_end, size_t size_per_line)
        : begin_(range_begin),
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `range_end`

```
public:
    dump_info(It range_begin, It range_end, size_t size_per_line)
        : begin_(range_begin),
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `ranges`

```

    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `return`

```
    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
    It get_end() const { return end...
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## S

### `SPDLOG_CONSTEXPR`

```
    template <typename ParseContext>
    SPDLOG_CONSTEXPR_FUNC auto parse(ParseContext &ctx) -> decltype(ctx.begin()) {
        auto it = ctx.begin();
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `SPDLOG_CONSTEXPR_FUNC`

```
    template <typename ParseContext>
    SPDLOG_CONSTEXPR_FUNC auto parse(ParseContext &ctx) -> decltype(ctx.begin()) {
        auto it = ctx.begin();
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `SPDLOG_FMT_STRING`

```
        if (put_positions) {
            spdlog::fmt_lib::format_to(inserter, SPDLOG_FMT_STRING("{:04X}: "), pos);
        }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `SPDLOG_USE_STD_FORMAT`

```
namespace
#ifdef SPDLOG_USE_STD_FORMAT
    std
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `Some`

```
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
// char buf[128];
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `Support`

```
//
// Support for logging binary data as hex
// format flags, any combination of the following:
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `separate`

```
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `set`

```
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `show`

```
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `show_ascii`

```
    bool put_positions = true;  // position on start of each line
    bool show_ascii = false;

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `size_per_line`

```
public:
    dump_info(It range_begin, It range_end, size_t size_per_line)
        : begin_(range_begin),
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `size_per_line_`

```
          end_(range_end),
          size_per_line_(size_per_line) {}

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `size_t`

```
public:
    dump_info(It range_begin, It range_end, size_t size_per_line)
        : begin_(range_begin),
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `sizeof`

```
                                                                     size_t size_per_line = 32) {
    static_assert(sizeof(typename Container::value_t...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `space`

```
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `span`

```

#if __cpp_lib_span >= 202002L
    #include <span>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `spdlog`

```
#include <cctype>
#include <spdlog/common.h>

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `split`

```
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
// {:a} - show ASCII if :n is not set
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `start`

```
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
// {:n} - don't split the output to lines.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `start_of_line`

```
        int size_per_line = static_cast<int>(the_range.size_per_line());
        auto start_of_line = the_range.get_begin();
        for (auto i = the...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `static_assert`

```
                                                                     size_t size_per_line = 32) {
    static_assert(sizeof(typename Container::value_t...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `static_cast`

```

        int size_per_line = static_cast<int>(the_range.size_per_line());
        auto start_of_line = the_range.get_begin();
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `std`

```
//
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `string`

```

    // parse the format string flags
    template <typename ParseContext>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `struct`

```
template <typename T>
struct formatter<spdlog::details::dump_info<T>, char> {
    char delimiter = ' ';
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `switch`

```
        while (it != ctx.end() && *it != '}') {
            switch (*it) {
                case 'X':
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## T

### `template`

```

template <typename It>
class dump_info {
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `that`

```

// create a dump_info that wraps the given container
template <typename Container>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `the`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `the_range`

```
    template <typename FormatContext, typename Container>
    auto format(const spdlog::details::dump_info<Container> &the_range,
                Form...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `to_hex`

```
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
// char buf[128];
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `true`

```
    char delimiter = ' ';
    bool put_newlines = true;
    bool put_delimiters = true;
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `typename`

```

template <typename It>
class dump_info {
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015 Gabi Melman.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
//
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `unsigned`

```
        for (auto i = the_range.get_begin(); i != the_range.get_end(); i++) {
            auto ch = static_cast<unsigned char>(*i);

```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `uppercase`

```
// format flags, any combination of the following:
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `use`

```

    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `use_uppercase`

```
    bool put_delimiters = true;
    bool use_uppercase = false;
    bool put_positions = true;  // position on start of each line
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `using`

```
                  "sizeof(Container::value_type) != 1");
    using Iter = typename Container::const_iterator;
    return details::dump_info<Iter>(std:...
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## V

### `Value`

```

template <typename Value, size_t Extent>
inline details::dump_info<typename std::span<Value, Extent>::iterator> to_hex(
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `value_type`

```
                                                                     size_t size_per_line = 32) {
    static_assert(sizeof(typename Container::value_t...
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `vector`

```
//
// std::vector<char> v(200, 0x0b);
// logger->info("Some buffer {}", spdlog::to_hex(v));
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `version`

```
#if defined(__has_include)
    #if __has_include(<version>)
        #include <version>
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `void`

```

    // do not use begin() and end() to avoid collision with fmt/ranges
    It get_begin() const { return begin_; }
```

[↑ Back to docs](bin_to_hex_h_docs.md)


## W

### `while`

```
        auto it = ctx.begin();
        while (it != ctx.end() && *it != '}') {
            switch (*it) {
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `with`

```
// {:X} - print in uppercase.
// {:s} - don't separate each byte with space.
// {:p} - don't print the position on each line start.
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `without`

```

                // put first byte without delimiter in front of it
                *inserter++ = hex_chars[(ch >> 4) & 0x0f];
```

[↑ Back to docs](bin_to_hex_h_docs.md)

### `wraps`

```

// create a dump_info that wraps the given container
template <typename Container>
```

[↑ Back to docs](bin_to_hex_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
