# Keywords Index: ansicolor_sink-inl.h

**Source:** `third_party/spdlog/include/spdlog/sinks/ansicolor_sink-inl.h`
**Total Keywords:** 128

---


## A

### `after`

```
        print_ccode_(reset);
        // after color range
        print_range_(formatted, msg.color_range_end, formatted.size());
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `always`

```
    switch (mode) {
        case color_mode::always:
            should_do_colors_ = true;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `ansicolor_sink`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/ansicolor_sink.h>
#endif
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `ansicolor_stderr_sink`

```

// ansicolor_stderr_sink
template <typename ConsoleMutex>
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `ansicolor_stdout_sink`

```

// ansicolor_stdout_sink
template <typename ConsoleMutex>
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `automatic`

```
            return;
        case color_mode::automatic:
            should_do_colors_ =
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## B

### `before`

```
    if (should_do_colors_ && msg.color_range_end > msg.color_range_start) {
        // before color range
        print_range_(formatted, 0, msg.color...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `bold_on_red`

```
    colors_.at(level::err) = to_string_(red_bold);
    colors_.at(level::critical) = to_string_(bold_on_red);
    colors_.at(level::off) = to_string_(...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `bool`

```
template <typename ConsoleMutex>
SPDLOG_INLINE bool ansicolor_sink<ConsoleMutex>::should_color() const {
    return should_do_colors_;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## C

### `ConsoleMutex`

```

template <typename ConsoleMutex>
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `case`

```
    switch (mode) {
        case color_mode::always:
            should_do_colors_ = true;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `codes`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    // Wrap the originally formatted message in color codes.
    /...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `color`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/ansicolor_sink.h>
#endif
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `color_code`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::print_ccode_(
    const string_view_t &color_code) const {
    details::os::fwrite_bytes(color_code.d...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `color_level`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::set_color(level::level_enum color_level,
                           ...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `color_mode`

```
template <typename ConsoleMutex>
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
    : target_file_(tar...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `color_range_end`

```
    msg.color_range_start = 0;
    msg.color_range_end = 0;
    memory_buf_t formatted;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `color_range_start`

```
    std::lock_guard<mutex_t> lock(mutex_);
    msg.color_range_start = 0;
    msg.color_range_end = 0;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `colors_`

```
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
    colors_.at(level::debug) = to_string_(cyan);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `const`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    // Wrap the originally format...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `critical`

```
    colors_.at(level::err) = to_string_(red_bold);
    colors_.at(level::critical) = to_string_(bold_on_red);
    colors_.at(level::off) = to_string_(...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `cyan`

```
    colors_.at(level::trace) = to_string_(white);
    colors_.at(level::debug) = to_string_(cyan);
    colors_.at(level::info) = to_string_(green);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `data`

```
    const string_view_t &color_code) const {
    details::os::fwrite_bytes(color_code.data(), color_code.size(), target_file_);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `debug`

```
    colors_.at(level::trace) = to_string_(white);
    colors_.at(level::debug) = to_string_(cyan);
    colors_.at(level::info) = to_string_(green);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `default`

```
            return;
        default:
            should_do_colors_ = false;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `details`

```

#include <spdlog/details/os.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## E

### `else`

```
        print_range_(formatted, msg.color_range_end, formatted.size());
    } else  // no color
    {
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `end`

```
    #include <spdlog/sinks/ansicolor_sink.h>
#endif

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `endif`

```
    #include <spdlog/sinks/ansicolor_sink.h>
#endif

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `err`

```
    colors_.at(level::warn) = to_string_(yellow_bold);
    colors_.at(level::err) = to_string_(red_bold);
    colors_.at(level::critical) = to_string_...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## F

### `FILE`

```
template <typename ConsoleMutex>
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
    : target_file_(tar...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `false`

```
        case color_mode::never:
            should_do_colors_ = false;
            return;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `fflush`

```
    }
    fflush(target_file_);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `flush`

```
    }
    fflush(target_file_);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `format`

```
#include <spdlog/details/os.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `formatted`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    // Wrap the originally formatted message in color codes.
    /...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `formatter`

```
#include <spdlog/details/os.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `formatter_`

```
      mutex_(ConsoleMutex::mutex()),
      formatter_(details::make_unique<spdlog::pattern_formatter>())

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `fwrite_bytes`

```
    const string_view_t &color_code) const {
    details::os::fwrite_bytes(color_code.data(), color_code.size(), target_file_);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `green`

```
    colors_.at(level::debug) = to_string_(cyan);
    colors_.at(level::info) = to_string_(green);
    colors_.at(level::warn) = to_string_(yellow_bold...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/ansicolor_sink.h>
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `in_terminal`

```
            should_do_colors_ =
                details::os::in_terminal(target_file_) && details::os::is_color_terminal();
            return;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/ansicolor_sink.h>
#endif
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `info`

```
    colors_.at(level::debug) = to_string_(cyan);
    colors_.at(level::info) = to_string_(green);
    colors_.at(level::warn) = to_string_(yellow_bold...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `instead`

```
    // Wrap the originally formatted message in color codes.
    // If color is not supported in the terminal, log as is instead.
    std::lock_guard<...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `is_color_terminal`

```
            should_do_colors_ =
                details::os::in_terminal(target_file_) && details::os::is_color_terminal();
            return;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `level`

```
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
    colors_.at(level::debug) = to_string_(cyan);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `level_enum`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::set_color(level::level_enum color_level,
                           ...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `lock`

```
                                                           string_view_t color) {
    std::lock_guard<mutex_t> lock(mutex_);
    colors_.at(static_cas...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `lock_guard`

```
                                                           string_view_t color) {
    std::lock_guard<mutex_t> lock(mutex_);
    colors_.at(static_cas...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `log_msg`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    // Wrap the originally format...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `make_unique`

```
      mutex_(ConsoleMutex::mutex()),
      formatter_(details::make_unique<spdlog::pattern_formatter>())

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `memory_buf_t`

```
    msg.color_range_end = 0;
    memory_buf_t formatted;
    formatter_->format(msg, formatted);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `message`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    // Wrap the originally formatted message in color codes.
    /...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `mode`

```
template <typename ConsoleMutex>
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
    : target_file_(tar...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `move`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::move(sink_formatter);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `msg`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    // Wrap the originally format...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `mutex`

```
    : target_file_(target_file),
      mutex_(ConsoleMutex::mutex()),
      formatter_(details::make_unique<spdlog::pattern_formatter>())
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `mutex_`

```
    : target_file_(target_file),
      mutex_(ConsoleMutex::mutex()),
      formatter_(details::make_unique<spdlog::pattern_formatter>())
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `mutex_t`

```
                                                           string_view_t color) {
    std::lock_guard<mutex_t> lock(mutex_);
    colors_.at(static_cas...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `never`

```
            return;
        case color_mode::never:
            should_do_colors_ = false;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `new`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::unique_ptr<spdlog::formatter>(new pattern_formatter(pattern));
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `not`

```
    // Wrap the originally formatted message in color codes.
    // If color is not supported in the terminal, log as is instead.
    std::lock_guard<...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## O

### `off`

```
    colors_.at(level::critical) = to_string_(bold_on_red);
    colors_.at(level::off) = to_string_(reset);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `originally`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    // Wrap the originally formatted message in color codes.
    /...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## P

### `pattern`

```
#include <spdlog/details/os.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `pattern_formatter`

```
#include <spdlog/details/os.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `print_ccode_`

```
        // in color range
        print_ccode_(colors_.at(static_cast<size_t>(msg.level)));
        print_range_(formatted, msg.color_range_start, msg...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `print_range_`

```
        // before color range
        print_range_(formatted, 0, msg.color_range_start);
        // in color range
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## R

### `range`

```
    std::lock_guard<mutex_t> lock(mutex_);
    msg.color_range_start = 0;
    msg.color_range_end = 0;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `red_bold`

```
    colors_.at(level::warn) = to_string_(yellow_bold);
    colors_.at(level::err) = to_string_(red_bold);
    colors_.at(level::critical) = to_string_...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `reset`

```
    colors_.at(level::critical) = to_string_(bold_on_red);
    colors_.at(level::off) = to_string_(reset);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `return`

```
SPDLOG_INLINE bool ansicolor_sink<ConsoleMutex>::should_color() const {
    return should_do_colors_;
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/ansicolor_sink.h>
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `SPDLOG_INLINE`

```
template <typename ConsoleMutex>
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
    : target_file_(tar...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `set_color`

```
{
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `set_color_mode`

```
{
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `set_color_mode_`

```
{
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `set_formatter`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::set_formatter(
    std::unique_ptr<spdlog::formatter> sink_formatter...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `set_pattern`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::set_pattern(const std::string &pattern) {
    std::lock_guard<mutex_...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `should_color`

```
template <typename ConsoleMutex>
SPDLOG_INLINE bool ansicolor_sink<ConsoleMutex>::should_color() const {
    return should_do_colors_;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `should_do_colors_`

```
    formatter_->format(msg, formatted);
    if (should_do_colors_ && msg.color_range_end > msg.color_range_start) {
        // before color range
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `sink_formatter`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::set_formatter(
    std::unique_ptr<spdlog::formatter> sink_formatter) {
    std::lock_guard<mutex_t> ...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `sinks`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/ansicolor_sink.h>
#endif
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `size`

```
    std::lock_guard<mutex_t> lock(mutex_);
    colors_.at(static_cast<size_t>(color_level)) = to_string_(color);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `size_t`

```
    std::lock_guard<mutex_t> lock(mutex_);
    colors_.at(static_cast<size_t>(color_level)) = to_string_(color);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `start`

```
    std::lock_guard<mutex_t> lock(mutex_);
    msg.color_range_start = 0;
    msg.color_range_end = 0;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `static_cast`

```
    std::lock_guard<mutex_t> lock(mutex_);
    colors_.at(static_cast<size_t>(color_level)) = to_string_(color);
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `std`

```
                                                           string_view_t color) {
    std::lock_guard<mutex_t> lock(mutex_);
    colors_.at(static_cas...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `stderr`

```

// ansicolor_stderr_sink
template <typename ConsoleMutex>
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `stdout`

```

// ansicolor_stdout_sink
template <typename ConsoleMutex>
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `string`

```
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
    colors_.at(level::debug) = to_string_(cyan);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `string_view_t`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::set_color(level::level_enum color_level,
                                                           s...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `supported`

```
    // Wrap the originally formatted message in color codes.
    // If color is not supported in the terminal, log as is instead.
    std::lock_guard<...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `switch`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::set_color_mode_(color_mode mode) {
    switch (mode) {
        case color_mode::always:
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## T

### `target_file`

```
template <typename ConsoleMutex>
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
    : target_file_(tar...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `target_file_`

```
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
    : target_file_(target_file),
      mutex_(ConsoleMu...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `template`

```

template <typename ConsoleMutex>
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `terminal`

```
    // Wrap the originally formatted message in color codes.
    // If color is not supported in the terminal, log as is instead.
    std::lock_guard<...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `to_string_`

```
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
    colors_.at(level::debug) = to_string_(cyan);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `trace`

```
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
    colors_.at(level::debug) = to_string_(cyan);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `true`

```
        case color_mode::always:
            should_do_colors_ = true;
            return;
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `typename`

```

template <typename ConsoleMutex>
SPDLOG_INLINE ansicolor_sink<ConsoleMutex>::ansicolor_sink(FILE *target_file, color_mode mode)
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `unique_ptr`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::unique_ptr<spdlog::formatter>(new pattern_formatter(pattern));
}
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## V

### `void`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::set_color(level::level_enum color_level,
                           ...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## W

### `Wrap`

```
SPDLOG_INLINE void ansicolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    // Wrap the originally formatted message in color codes.
    /...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `warn`

```
    colors_.at(level::info) = to_string_(green);
    colors_.at(level::warn) = to_string_(yellow_bold);
    colors_.at(level::err) = to_string_(red_bo...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)

### `white`

```
    set_color_mode_(mode);
    colors_.at(level::trace) = to_string_(white);
    colors_.at(level::debug) = to_string_(cyan);
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


## Y

### `yellow_bold`

```
    colors_.at(level::info) = to_string_(green);
    colors_.at(level::warn) = to_string_(yellow_bold);
    colors_.at(level::err) = to_string_(red_bo...
```

[↑ Back to docs](ansicolor_sink-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
