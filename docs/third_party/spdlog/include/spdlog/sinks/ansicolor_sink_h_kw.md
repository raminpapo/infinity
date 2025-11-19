# Keywords Index: ansicolor_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/ansicolor_sink.h`
**Total Keywords:** 147

---


## A

### `ANSI`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `ansicolor_sink`

```
template <typename ConsoleMutex>
class ansicolor_sink : public sink {
public:
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `ansicolor_stderr_sink`

```
template <typename ConsoleMutex>
class ansicolor_stderr_sink : public ansicolor_sink<ConsoleMutex> {
public:
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `ansicolor_stderr_sink_mt`

```

using ansicolor_stderr_sink_mt = ansicolor_stderr_sink<details::console_mutex>;
using ansicolor_stderr_sink_st = ansicolor_stderr_sink<details::conso...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `ansicolor_stderr_sink_st`

```
using ansicolor_stderr_sink_mt = ansicolor_stderr_sink<details::console_mutex>;
using ansicolor_stderr_sink_st = ansicolor_stderr_sink<details::consol...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `ansicolor_stdout_sink`

```
template <typename ConsoleMutex>
class ansicolor_stdout_sink : public ansicolor_sink<ConsoleMutex> {
public:
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `ansicolor_stdout_sink_mt`

```

using ansicolor_stdout_sink_mt = ansicolor_stdout_sink<details::console_mutex>;
using ansicolor_stdout_sink_st = ansicolor_stdout_sink<details::conso...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `ansicolor_stdout_sink_st`

```
using ansicolor_stdout_sink_mt = ansicolor_stdout_sink<details::console_mutex>;
using ansicolor_stdout_sink_st = ansicolor_stdout_sink<details::consol...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `array`

```

#include <array>
#include <memory>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `automatic`

```
public:
    explicit ansicolor_stdout_sink(color_mode mode = color_mode::automatic);
};
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## B

### `Background`

```

    /// Background colors
    const string_view_t on_black = "\033[40m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `Bold`

```

    /// Bold colors
    const string_view_t yellow_bold = "\033[33m\033[1m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `black`

```
    // Foreground colors
    const string_view_t black = "\033[30m";
    const string_view_t red = "\033[31m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `blink`

```
    const string_view_t underline = "\033[4m";
    const string_view_t blink = "\033[5m";
    const string_view_t reverse = "\033[7m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `blue`

```
    const string_view_t yellow = "\033[33m";
    const string_view_t blue = "\033[34m";
    const string_view_t magenta = "\033[35m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `bold`

```
    const string_view_t reset = "\033[m";
    const string_view_t bold = "\033[1m";
    const string_view_t dark = "\033[2m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `bold_on_red`

```
    const string_view_t red_bold = "\033[31m\033[1m";
    const string_view_t bold_on_red = "\033[1m\033[41m";

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `bool`

```
    void set_color_mode(color_mode mode);
    bool should_color() const;

```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## C

### `ConsoleMutex`

```

template <typename ConsoleMutex>
class ansicolor_sink : public sink {
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `class`

```
template <typename ConsoleMutex>
class ansicolor_sink : public sink {
public:
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `clear_line`

```
    const string_view_t concealed = "\033[8m";
    const string_view_t clear_line = "\033[K";

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `code`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `codes`

```
 * of the message.
 * If no color terminal detected, omit the escape codes.
 */
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `color`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `color_code`

```
    void set_color_mode_(color_mode mode);
    void print_ccode_(const string_view_t &color_code) const;
    void print_range_(const memory_buf_t &for...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `color_level`

```

    void set_color(level::level_enum color_level, string_view_t color);
    void set_color_mode(color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `color_mode`

```
    using mutex_t = typename ConsoleMutex::mutex_t;
    ansicolor_sink(FILE *target_file, color_mode mode);
    ~ansicolor_sink() override = default;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `colors`

```

    // Foreground colors
    const string_view_t black = "\033[30m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `colors_`

```
    mutex_t &mutex_;
    bool should_do_colors_;
    std::unique_ptr<spdlog::formatter> formatter_;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `concealed`

```
    const string_view_t reverse = "\033[7m";
    const string_view_t concealed = "\033[8m";
    const string_view_t clear_line = "\033[K";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `console_globals`

```
#include <mutex>
#include <spdlog/details/console_globals.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `console_mutex`

```

using ansicolor_stdout_sink_mt = ansicolor_stdout_sink<details::console_mutex>;
using ansicolor_stdout_sink_st = ansicolor_stdout_sink<details::conso...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `console_nullmutex`

```
using ansicolor_stdout_sink_mt = ansicolor_stdout_sink<details::console_mutex>;
using ansicolor_stdout_sink_st = ansicolor_stdout_sink<details::consol...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `const`

```

    ansicolor_sink(const ansicolor_sink &other) = delete;
    ansicolor_sink(ansicolor_sink &&other) = delete;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `cyan`

```
    const string_view_t magenta = "\033[35m";
    const string_view_t cyan = "\033[36m";
    const string_view_t white = "\033[37m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `dark`

```
    const string_view_t bold = "\033[1m";
    const string_view_t dark = "\033[2m";
    const string_view_t underline = "\033[4m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `default`

```
    ansicolor_sink(FILE *target_file, color_mode mode);
    ~ansicolor_sink() override = default;

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `delete`

```

    ansicolor_sink(const ansicolor_sink &other) = delete;
    ansicolor_sink(ansicolor_sink &&other) = delete;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `depending`

```
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
 * of the message.
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `details`

```
#include <mutex>
#include <spdlog/details/console_globals.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `detected`

```
 * of the message.
 * If no color terminal detected, omit the escape codes.
 */
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## E

### `end`

```
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
 * of the message.
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `endif`

```
    #include "ansicolor_sink-inl.h"
#endif

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `escape`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `explicit`

```
public:
    explicit ansicolor_stdout_sink(color_mode mode = color_mode::automatic);
};
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## F

### `FILE`

```
    using mutex_t = typename ConsoleMutex::mutex_t;
    ansicolor_sink(FILE *target_file, color_mode mode);
    ~ansicolor_sink() override = default;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `Foreground`

```

    // Foreground colors
    const string_view_t black = "\033[30m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `Formatting`

```

    // Formatting codes
    const string_view_t reset = "\033[m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `final`

```
    void flush() override;
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `flush`

```
    void log(const details::log_msg &msg) override;
    void flush() override;
    void set_pattern(const std::string &pattern) final override;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `formatted`

```
    void print_ccode_(const string_view_t &color_code) const;
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end) const;
  ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `formatter`

```
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override;

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `formatter_`

```
    bool should_do_colors_;
    std::unique_ptr<spdlog::formatter> formatter_;
    std::array<std::string, level::n_levels> colors_;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `green`

```
    const string_view_t red = "\033[31m";
    const string_view_t green = "\033[32m";
    const string_view_t yellow = "\033[33m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "ansicolor_sink-inl.h"
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `include`

```

#include <array>
#include <memory>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "ansicolor_sink-inl.h"
#endif
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `level`

```

    void set_color(level::level_enum color_level, string_view_t color);
    void set_color_mode(color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `level_enum`

```

    void set_color(level::level_enum color_level, string_view_t color);
    void set_color_mode(color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `log_msg`

```

    void log(const details::log_msg &msg) override;
    void flush() override;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `magenta`

```
    const string_view_t blue = "\033[34m";
    const string_view_t magenta = "\033[35m";
    const string_view_t cyan = "\033[36m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `memory`

```
#include <array>
#include <memory>
#include <mutex>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `memory_buf_t`

```
    void print_ccode_(const string_view_t &color_code) const;
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end) const;
  ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `message`

```
 * depending on the severity
 * of the message.
 * If no color terminal detected, omit the escape codes.
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `mode`

```
    using mutex_t = typename ConsoleMutex::mutex_t;
    ansicolor_sink(FILE *target_file, color_mode mode);
    ~ansicolor_sink() override = default;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `msg`

```

    void log(const details::log_msg &msg) override;
    void flush() override;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `mutex`

```
#include <memory>
#include <mutex>
#include <spdlog/details/console_globals.h>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `mutex_`

```
public:
    using mutex_t = typename ConsoleMutex::mutex_t;
    ansicolor_sink(FILE *target_file, color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `mutex_t`

```
public:
    using mutex_t = typename ConsoleMutex::mutex_t;
    ansicolor_sink(FILE *target_file, color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## N

### `n_levels`

```
    std::unique_ptr<spdlog::formatter> formatter_;
    std::array<std::string, level::n_levels> colors_;
    void set_color_mode_(color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## O

### `omit`

```
 * of the message.
 * If no color terminal detected, omit the escape codes.
 */
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `on_black`

```
    /// Background colors
    const string_view_t on_black = "\033[40m";
    const string_view_t on_red = "\033[41m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `on_blue`

```
    const string_view_t on_yellow = "\033[43m";
    const string_view_t on_blue = "\033[44m";
    const string_view_t on_magenta = "\033[45m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `on_cyan`

```
    const string_view_t on_magenta = "\033[45m";
    const string_view_t on_cyan = "\033[46m";
    const string_view_t on_white = "\033[47m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `on_green`

```
    const string_view_t on_red = "\033[41m";
    const string_view_t on_green = "\033[42m";
    const string_view_t on_yellow = "\033[43m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `on_magenta`

```
    const string_view_t on_blue = "\033[44m";
    const string_view_t on_magenta = "\033[45m";
    const string_view_t on_cyan = "\033[46m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `on_red`

```
    const string_view_t on_black = "\033[40m";
    const string_view_t on_red = "\033[41m";
    const string_view_t on_green = "\033[42m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `on_white`

```
    const string_view_t on_cyan = "\033[46m";
    const string_view_t on_white = "\033[47m";

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `on_yellow`

```
    const string_view_t on_green = "\033[42m";
    const string_view_t on_yellow = "\033[43m";
    const string_view_t on_blue = "\033[44m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `operator`

```

    ansicolor_sink &operator=(const ansicolor_sink &other) = delete;
    ansicolor_sink &operator=(ansicolor_sink &&other) = delete;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `other`

```

    ansicolor_sink(const ansicolor_sink &other) = delete;
    ansicolor_sink(ansicolor_sink &&other) = delete;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `output`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `override`

```
    ansicolor_sink(FILE *target_file, color_mode mode);
    ~ansicolor_sink() override = default;

```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## P

### `pattern`

```
    void flush() override;
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `prefixes`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `print_ccode_`

```
    void set_color_mode_(color_mode mode);
    void print_ccode_(const string_view_t &color_code) const;
    void print_range_(const memory_buf_t &for...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `print_range_`

```
    void print_ccode_(const string_view_t &color_code) const;
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end) const;
  ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `private`

```

private:
    FILE *target_file_;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `public`

```
template <typename ConsoleMutex>
class ansicolor_sink : public sink {
public:
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## R

### `red`

```
    const string_view_t black = "\033[30m";
    const string_view_t red = "\033[31m";
    const string_view_t green = "\033[32m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `red_bold`

```
    const string_view_t yellow_bold = "\033[33m\033[1m";
    const string_view_t red_bold = "\033[31m\033[1m";
    const string_view_t bold_on_red = "...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `reset`

```
    // Formatting codes
    const string_view_t reset = "\033[m";
    const string_view_t bold = "\033[1m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `reverse`

```
    const string_view_t blink = "\033[5m";
    const string_view_t reverse = "\033[7m";
    const string_view_t concealed = "\033[8m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "ansicolor_sink-inl.h"
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `sequence`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `set_color`

```

    void set_color(level::level_enum color_level, string_view_t color);
    void set_color_mode(color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `set_color_mode`

```
    void set_color(level::level_enum color_level, string_view_t color);
    void set_color_mode(color_mode mode);
    bool should_color() const;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `set_color_mode_`

```
    std::array<std::string, level::n_levels> colors_;
    void set_color_mode_(color_mode mode);
    void print_ccode_(const string_view_t &color_code...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `set_formatter`

```
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override;

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `set_pattern`

```
    void flush() override;
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `severity`

```
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
 * of the message.
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `should_color`

```
    void set_color_mode(color_mode mode);
    bool should_color() const;

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `should_do_colors_`

```
    mutex_t &mutex_;
    bool should_do_colors_;
    std::unique_ptr<spdlog::formatter> formatter_;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/sink.h>
#include <string>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `sink_formatter`

```
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override;

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/sink.h>
#include <string>
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `size_t`

```
    void print_ccode_(const string_view_t &color_code) const;
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end) const;
  ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `start`

```
    void print_ccode_(const string_view_t &color_code) const;
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end) const;
  ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `static`

```
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end) const;
    static std::string to_string_(const string_view_t &sv);
};
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `std`

```
    void flush() override;
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> ...
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `string`

```
#include <spdlog/sinks/sink.h>
#include <string>

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `string_view_t`

```

    void set_color(level::level_enum color_level, string_view_t color);
    void set_color_mode(color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## T

### `This`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `target_file`

```
    using mutex_t = typename ConsoleMutex::mutex_t;
    ansicolor_sink(FILE *target_file, color_mode mode);
    ~ansicolor_sink() override = default;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `target_file_`

```
private:
    FILE *target_file_;
    mutex_t &mutex_;
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `template`

```

template <typename ConsoleMutex>
class ansicolor_sink : public sink {
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `terminal`

```
 * of the message.
 * If no color terminal detected, omit the escape codes.
 */
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `to_string_`

```
    void print_range_(const memory_buf_t &formatted, size_t start, size_t end) const;
    static std::string to_string_(const string_view_t &sv);
};
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `typename`

```

template <typename ConsoleMutex>
class ansicolor_sink : public sink {
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `underline`

```
    const string_view_t dark = "\033[2m";
    const string_view_t underline = "\033[4m";
    const string_view_t blink = "\033[5m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `unique_ptr`

```
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override;

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `using`

```
public:
    using mutex_t = typename ConsoleMutex::mutex_t;
    ansicolor_sink(FILE *target_file, color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## V

### `void`

```

    void set_color(level::level_enum color_level, string_view_t color);
    void set_color_mode(color_mode mode);
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## W

### `white`

```
    const string_view_t cyan = "\033[36m";
    const string_view_t white = "\033[37m";

```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `with`

```
/**
 * This sink prefixes the output with an ANSI escape sequence color code
 * depending on the severity
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


## Y

### `yellow`

```
    const string_view_t green = "\033[32m";
    const string_view_t yellow = "\033[33m";
    const string_view_t blue = "\033[34m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)

### `yellow_bold`

```
    /// Bold colors
    const string_view_t yellow_bold = "\033[33m\033[1m";
    const string_view_t red_bold = "\033[31m\033[1m";
```

[↑ Back to docs](ansicolor_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
