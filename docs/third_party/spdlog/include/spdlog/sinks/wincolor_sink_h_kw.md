# Keywords Index: wincolor_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/wincolor_sink.h`
**Total Keywords:** 123

---


## A

### `and`

```
public:
    wincolor_sink(void *out_handle, color_mode mode);
    ~wincolor_sink() override;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `are`

```

    // in case we are redirected to file (not in console mode)
    void write_to_file_(const memory_buf_t &formatted);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `array`

```

#include <array>
#include <cstdint>
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `attribs`

```
    // set foreground color and return the orig console attributes (for resetting later)
    std::uint16_t set_foreground_color_(std::uint16_t attribs...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `attributes`

```

    // set foreground color and return the orig console attributes (for resetting later)
    std::uint16_t set_foreground_color_(std::uint16_t attrib...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `automatic`

```
public:
    explicit wincolor_stdout_sink(color_mode mode = color_mode::automatic);
};
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## B

### `bool`

```
    mutex_t &mutex_;
    bool should_do_colors_;
    std::unique_ptr<spdlog::formatter> formatter_;
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## C

### `ConsoleMutex`

```
 */
template <typename ConsoleMutex>
class wincolor_sink : public sink {
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `case`

```

    // in case we are redirected to file (not in console mode)
    void write_to_file_(const memory_buf_t &formatted);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `change`

```

    // change the color for the given level
    void set_color(level::level_enum level, std::uint16_t color);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `class`

```
template <typename ConsoleMutex>
class wincolor_sink : public sink {
public:
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `color`

```
/*
 * Windows color console sink. Uses WriteConsoleA to write to the console with
 * colors
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `color_mode`

```
public:
    wincolor_sink(void *out_handle, color_mode mode);
    ~wincolor_sink() override;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `colors`

```
 * Windows color console sink. Uses WriteConsoleA to write to the console with
 * colors
 */
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `colors_`

```
    mutex_t &mutex_;
    bool should_do_colors_;
    std::unique_ptr<spdlog::formatter> formatter_;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/console_globals.h>
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `console`

```
#include <spdlog/common.h>
#include <spdlog/details/console_globals.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `console_globals`

```
#include <spdlog/common.h>
#include <spdlog/details/console_globals.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `console_mutex`

```

using wincolor_stdout_sink_mt = wincolor_stdout_sink<details::console_mutex>;
using wincolor_stdout_sink_st = wincolor_stdout_sink<details::console_n...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `console_nullmutex`

```
using wincolor_stdout_sink_mt = wincolor_stdout_sink<details::console_mutex>;
using wincolor_stdout_sink_st = wincolor_stdout_sink<details::console_nu...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `const`

```

    wincolor_sink(const wincolor_sink &other) = delete;
    wincolor_sink &operator=(const wincolor_sink &other) = delete;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `cstdint`

```
#include <array>
#include <cstdint>
#include <memory>
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `delete`

```

    wincolor_sink(const wincolor_sink &other) = delete;
    wincolor_sink &operator=(const wincolor_sink &other) = delete;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/console_globals.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## E

### `end`

```
    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `endif`

```
    #include "wincolor_sink-inl.h"
#endif

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `explicit`

```
public:
    explicit wincolor_stdout_sink(color_mode mode = color_mode::automatic);
};
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## F

### `file`

```

    // in case we are redirected to file (not in console mode)
    void write_to_file_(const memory_buf_t &formatted);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `final`

```
    void set_color(level::level_enum level, std::uint16_t color);
    void log(const details::log_msg &msg) final override;
    void flush() final ove...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `flush`

```
    void log(const details::log_msg &msg) final override;
    void flush() final override;
    void set_pattern(const std::string &pattern) override f...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `for`

```

    // change the color for the given level
    void set_color(level::level_enum level, std::uint16_t color);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `foreground`

```

    // set foreground color and return the orig console attributes (for resetting later)
    std::uint16_t set_foreground_color_(std::uint16_t attrib...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `formatted`

```

    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `formatter`

```
    void set_pattern(const std::string &pattern) override final;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override fi...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `formatter_`

```
    bool should_do_colors_;
    std::unique_ptr<spdlog::formatter> formatter_;
    std::array<std::uint16_t, level::n_levels> colors_;
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `given`

```

    // change the color for the given level
    void set_color(level::level_enum level, std::uint16_t color);
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "wincolor_sink-inl.h"
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/console_globals.h>
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "wincolor_sink-inl.h"
#endif
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `later`

```

    // set foreground color and return the orig console attributes (for resetting later)
    std::uint16_t set_foreground_color_(std::uint16_t attrib...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `level`

```

    // change the color for the given level
    void set_color(level::level_enum level, std::uint16_t color);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `level_enum`

```
    // change the color for the given level
    void set_color(level::level_enum level, std::uint16_t color);
    void log(const details::log_msg &msg...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `log_msg`

```
    void set_color(level::level_enum level, std::uint16_t color);
    void log(const details::log_msg &msg) final override;
    void flush() final ove...
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `memory`

```
#include <cstdint>
#include <memory>
#include <mutex>
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `memory_buf_t`

```
    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `message`

```

    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `mode`

```
public:
    wincolor_sink(void *out_handle, color_mode mode);
    ~wincolor_sink() override;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `msg`

```
    void set_color(level::level_enum level, std::uint16_t color);
    void log(const details::log_msg &msg) final override;
    void flush() final ove...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `mutex`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `mutex_`

```
protected:
    using mutex_t = typename ConsoleMutex::mutex_t;
    void *out_handle_;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `mutex_t`

```
protected:
    using mutex_t = typename ConsoleMutex::mutex_t;
    void *out_handle_;
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## N

### `n_levels`

```
    std::unique_ptr<spdlog::formatter> formatter_;
    std::array<std::uint16_t, level::n_levels> colors_;

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `not`

```

    // in case we are redirected to file (not in console mode)
    void write_to_file_(const memory_buf_t &formatted);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `operator`

```
    wincolor_sink(const wincolor_sink &other) = delete;
    wincolor_sink &operator=(const wincolor_sink &other) = delete;

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `orig`

```

    // set foreground color and return the orig console attributes (for resetting later)
    std::uint16_t set_foreground_color_(std::uint16_t attrib...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `other`

```

    wincolor_sink(const wincolor_sink &other) = delete;
    wincolor_sink &operator=(const wincolor_sink &other) = delete;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `out_handle`

```
public:
    wincolor_sink(void *out_handle, color_mode mode);
    ~wincolor_sink() override;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `out_handle_`

```
    using mutex_t = typename ConsoleMutex::mutex_t;
    void *out_handle_;
    mutex_t &mutex_;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `override`

```
    wincolor_sink(void *out_handle, color_mode mode);
    ~wincolor_sink() override;

```

[↑ Back to docs](wincolor_sink_h_docs.md)


## P

### `pattern`

```
    void flush() final override;
    void set_pattern(const std::string &pattern) override final;
    void set_formatter(std::unique_ptr<spdlog::forma...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `print`

```

    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `print_range_`

```
    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `protected`

```

protected:
    using mutex_t = typename ConsoleMutex::mutex_t;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `public`

```
template <typename ConsoleMutex>
class wincolor_sink : public sink {
public:
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## R

### `range`

```

    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `redirected`

```

    // in case we are redirected to file (not in console mode)
    void write_to_file_(const memory_buf_t &formatted);
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `resetting`

```

    // set foreground color and return the orig console attributes (for resetting later)
    std::uint16_t set_foreground_color_(std::uint16_t attrib...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `return`

```

    // set foreground color and return the orig console attributes (for resetting later)
    std::uint16_t set_foreground_color_(std::uint16_t attrib...
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "wincolor_sink-inl.h"
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `set`

```
    // change the color for the given level
    void set_color(level::level_enum level, std::uint16_t color);
    void log(const details::log_msg &msg...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `set_color`

```
    // change the color for the given level
    void set_color(level::level_enum level, std::uint16_t color);
    void log(const details::log_msg &msg...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `set_color_mode`

```
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override final;
    void set_color_mode(color_mode mode);

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `set_color_mode_impl`

```

    void set_color_mode_impl(color_mode mode);
};
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `set_foreground_color_`

```
    // set foreground color and return the orig console attributes (for resetting later)
    std::uint16_t set_foreground_color_(std::uint16_t attribs...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `set_formatter`

```
    void set_pattern(const std::string &pattern) override final;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override fi...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `set_pattern`

```
    void flush() final override;
    void set_pattern(const std::string &pattern) override final;
    void set_formatter(std::unique_ptr<spdlog::forma...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `should_do_colors_`

```
    mutex_t &mutex_;
    bool should_do_colors_;
    std::unique_ptr<spdlog::formatter> formatter_;
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `sink_formatter`

```
    void set_pattern(const std::string &pattern) override final;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override fi...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `size_t`

```
    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `start`

```
    // print a range of formatted message to console
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end);

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `std`

```
#include <array>
#include <cstdint>
#include <memory>
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>

```

[↑ Back to docs](wincolor_sink_h_docs.md)


## T

### `template`

```
 */
template <typename ConsoleMutex>
class wincolor_sink : public sink {
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `typename`

```
 */
template <typename ConsoleMutex>
class wincolor_sink : public sink {
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## U

### `Uses`

```
/*
 * Windows color console sink. Uses WriteConsoleA to write to the console with
 * colors
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `uint16_t`

```
    // change the color for the given level
    void set_color(level::level_enum level, std::uint16_t color);
    void log(const details::log_msg &msg...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `unique_ptr`

```
    void set_pattern(const std::string &pattern) override final;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override fi...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `using`

```
protected:
    using mutex_t = typename ConsoleMutex::mutex_t;
    void *out_handle_;
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## V

### `void`

```
public:
    wincolor_sink(void *out_handle, color_mode mode);
    ~wincolor_sink() override;
```

[↑ Back to docs](wincolor_sink_h_docs.md)


## W

### `Windows`

```
/*
 * Windows color console sink. Uses WriteConsoleA to write to the console with
 * colors
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `WriteConsoleA`

```
/*
 * Windows color console sink. Uses WriteConsoleA to write to the console with
 * colors
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `wincolor_sink`

```
template <typename ConsoleMutex>
class wincolor_sink : public sink {
public:
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `wincolor_stderr_sink`

```
template <typename ConsoleMutex>
class wincolor_stderr_sink : public wincolor_sink<ConsoleMutex> {
public:
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `wincolor_stderr_sink_mt`

```

using wincolor_stderr_sink_mt = wincolor_stderr_sink<details::console_mutex>;
using wincolor_stderr_sink_st = wincolor_stderr_sink<details::console_n...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `wincolor_stderr_sink_st`

```
using wincolor_stderr_sink_mt = wincolor_stderr_sink<details::console_mutex>;
using wincolor_stderr_sink_st = wincolor_stderr_sink<details::console_nu...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `wincolor_stdout_sink`

```
template <typename ConsoleMutex>
class wincolor_stdout_sink : public wincolor_sink<ConsoleMutex> {
public:
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `wincolor_stdout_sink_mt`

```

using wincolor_stdout_sink_mt = wincolor_stdout_sink<details::console_mutex>;
using wincolor_stdout_sink_st = wincolor_stdout_sink<details::console_n...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `wincolor_stdout_sink_st`

```
using wincolor_stdout_sink_mt = wincolor_stdout_sink<details::console_mutex>;
using wincolor_stdout_sink_st = wincolor_stdout_sink<details::console_nu...
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `with`

```
/*
 * Windows color console sink. Uses WriteConsoleA to write to the console with
 * colors
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `write`

```
/*
 * Windows color console sink. Uses WriteConsoleA to write to the console with
 * colors
```

[↑ Back to docs](wincolor_sink_h_docs.md)

### `write_to_file_`

```
    // in case we are redirected to file (not in console mode)
    void write_to_file_(const memory_buf_t &formatted);

```

[↑ Back to docs](wincolor_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
