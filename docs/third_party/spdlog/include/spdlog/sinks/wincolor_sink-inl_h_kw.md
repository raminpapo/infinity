# Keywords Index: wincolor_sink-inl.h

**Source:** `third_party/spdlog/include/spdlog/sinks/wincolor_sink-inl.h`
**Total Keywords:** 173

---


## A

### `actual`

```
    if (mode == color_mode::automatic) {
        // should do colors only if out_handle_  points to actual console.
        DWORD console_mode;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `always`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::flush() {
    // windows console always flushed?
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `and`

```
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
    : out_handle_(out_han...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `attribs`

```
        // in color range
        auto orig_attribs =
            static_cast<WORD>(set_foreground_color_(colors_[static_cast<size_t>(msg.level)]));
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `attributes`

```

// set foreground color and return the orig console attributes (for resetting later)
template <typename ConsoleMutex>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `auto`

```
        // in color range
        auto orig_attribs =
            static_cast<WORD>(set_foreground_color_(colors_[static_cast<size_t>(msg.level)]));
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `automatic`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::set_color_mode_impl(color_mode mode) {
    if (mode == color_mode::automatic) {
        // should do c...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## B

### `BACKGROUND_RED`

```
    colors_[level::err] = FOREGROUND_RED | FOREGROUND_INTENSITY;   // intense red
    colors_[level::critical] = BACKGROUND_RED | FOREGROUND_RED | FOR...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `background`

```
                               FOREGROUND_BLUE |
                               FOREGROUND_INTENSITY;  // intense white on red background
    colors_[...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `before`

```
    if (should_do_colors_ && msg.color_range_end > msg.color_range_start) {
        // before color range
        print_range_(formatted, 0, msg.color...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `bits`

```

    // change only the foreground bits (lowest 4 bits)
    auto new_attribs = static_cast<WORD>(attribs) | (orig_buffer_info.wAttributes & 0xfff0);
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `bool`

```
        DWORD console_mode;
        bool in_console = ::GetConsoleMode(static_cast<HANDLE>(out_handle_), &console_mode) != 0;
        should_do_colors...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `bytes_written`

```
    auto size = static_cast<DWORD>(formatted.size());
    DWORD bytes_written = 0;
    auto ignored = ::WriteFile(static_cast<HANDLE>(out_handle_), fo...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## C

### `CONSOLE_SCREEN_BUFFER_INFO`

```
wincolor_sink<ConsoleMutex>::set_foreground_color_(std::uint16_t attribs) {
    CONSOLE_SCREEN_BUFFER_INFO orig_buffer_info;
    if (!::GetConsoleScre...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `ConsoleMutex`

```
namespace sinks {
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `change`

```

// change the color for the given level
template <typename ConsoleMutex>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `color`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/wincolor_sink.h>
#endif
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `color_mode`

```
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
    : out_handle_(out_han...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `color_range_end`

```
    msg.color_range_start = 0;
    msg.color_range_end = 0;
    memory_buf_t formatted;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `color_range_start`

```
    std::lock_guard<mutex_t> lock(mutex_);
    msg.color_range_start = 0;
    msg.color_range_end = 0;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `colors`

```
    set_color_mode_impl(mode);
    // set level colors
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `colors_`

```
    // set level colors
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
    colors_[level::debug] = FOREGRO...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `console`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::flush() {
    // windows console always flushed?
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `console_mode`

```
        // should do colors only if out_handle_  points to actual console.
        DWORD console_mode;
        bool in_console = ::GetConsoleMode(stat...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `const`

```
template <typename ConsoleMutex>
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    if (out_handle_ == nullptr || ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `critical`

```
    colors_[level::err] = FOREGROUND_RED | FOREGROUND_INTENSITY;   // intense red
    colors_[level::critical] = BACKGROUND_RED | FOREGROUND_RED | FOR...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `cyan`

```
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
    colors_[level::debug] = FOREGROUND_GREEN | FOREGROUND_B...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## D

### `DWORD`

```
        // should do colors only if out_handle_  points to actual console.
        DWORD console_mode;
        bool in_console = ::GetConsoleMode(stat...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `data`

```
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data() + start, end - start),
                         ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `debug`

```
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
    colors_[level::debug] = FOREGROUND_GREEN | FOREGROUND_B...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `defined`

```
    if (end > start) {
#if defined(SPDLOG_UTF8_TO_WCHAR_CONSOLE)
        wmemory_buf_t wformatted;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `details`

```

#include <spdlog/details/windows_include.h>
#include <wincon.h>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `disabled`

```
        print_range_(formatted, msg.color_range_end, formatted.size());
    } else  // print without colors if color range is invalid (or color is dis...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## E

### `else`

```
        print_range_(formatted, msg.color_range_end, formatted.size());
    } else  // print without colors if color range is invalid (or color is dis...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `end`

```
    #include <spdlog/sinks/wincolor_sink.h>
#endif

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `endif`

```
    #include <spdlog/sinks/wincolor_sink.h>
#endif

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `err`

```
        FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_INTENSITY;  // intense yellow
    colors_[level::err] = FOREGROUND_RED | FOREGROUND_INTENSITY; ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## F

### `FOREGROUND_BLUE`

```
    // set level colors
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
    colors_[level::debug] = FOREGRO...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `FOREGROUND_GREEN`

```
    // set level colors
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
    colors_[level::debug] = FOREGRO...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `FOREGROUND_INTENSITY`

```
    colors_[level::warn] =
        FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_INTENSITY;  // intense yellow
    colors_[level::err] = FOREGROUND_R...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `FOREGROUND_RED`

```
    // set level colors
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
    colors_[level::debug] = FOREGRO...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `failed`

```
    if (!::GetConsoleScreenBufferInfo(static_cast<HANDLE>(out_handle_), &orig_buffer_info)) {
        // just return white if failed getting console i...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `false`

```
    } else {
        should_do_colors_ = mode == color_mode::always ? true : false;
    }
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `flush`

```
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::~wincolor_sink() {
    this->flush();
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `flushed`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::flush() {
    // windows console always flushed?
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `for`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `foreground`

```
        auto orig_attribs =
            static_cast<WORD>(set_foreground_color_(colors_[static_cast<size_t>(msg.level)]));
        print_range_(format...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `format`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `formatted`

```
    msg.color_range_end = 0;
    memory_buf_t formatted;
    formatter_->format(msg, formatted);
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `formatter`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `formatter_`

```
      mutex_(ConsoleMutex::mutex()),
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
    set_color_mode_impl(mode);
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `GetConsoleMode`

```
        DWORD console_mode;
        bool in_console = ::GetConsoleMode(static_cast<HANDLE>(out_handle_), &console_mode) != 0;
        should_do_colors...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `GetConsoleScreenBufferInfo`

```
    CONSOLE_SCREEN_BUFFER_INFO orig_buffer_info;
    if (!::GetConsoleScreenBufferInfo(static_cast<HANDLE>(out_handle_), &orig_buffer_info)) {
       ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `GetStdHandle`

```
SPDLOG_INLINE wincolor_stdout_sink<ConsoleMutex>::wincolor_stdout_sink(color_mode mode)
    : wincolor_sink<ConsoleMutex>(::GetStdHandle(STD_OUTPUT_HA...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `getting`

```
    if (!::GetConsoleScreenBufferInfo(static_cast<HANDLE>(out_handle_), &orig_buffer_info)) {
        // just return white if failed getting console i...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `given`

```

// change the color for the given level
template <typename ConsoleMutex>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `green`

```
    colors_[level::debug] = FOREGROUND_GREEN | FOREGROUND_BLUE;                   // cyan
    colors_[level::info] = FOREGROUND_GREEN;                ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## H

### `HANDLE`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    if (out_handle_ == nullptr || out_handle_ == INVALID_HANDLE_VAL...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    if (out_handle_ == nullptr || out_handle_ == INVALID_HANDLE_VAL...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/wincolor_sink.h>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `ignored`

```
    auto new_attribs = static_cast<WORD>(attribs) | (orig_buffer_info.wAttributes & 0xfff0);
    auto ignored =
        ::SetConsoleTextAttribute(stat...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `in_console`

```
        DWORD console_mode;
        bool in_console = ::GetConsoleMode(static_cast<HANDLE>(out_handle_), &console_mode) != 0;
        should_do_colors...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/wincolor_sink.h>
#endif
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `info`

```
    colors_[level::debug] = FOREGROUND_GREEN | FOREGROUND_BLUE;                   // cyan
    colors_[level::info] = FOREGROUND_GREEN;                ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `intense`

```
    colors_[level::warn] =
        FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_INTENSITY;  // intense yellow
    colors_[level::err] = FOREGROUND_R...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `invalid`

```
        print_range_(formatted, msg.color_range_end, formatted.size());
    } else  // print without colors if color range is invalid (or color is dis...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## J

### `just`

```
    if (!::GetConsoleScreenBufferInfo(static_cast<HANDLE>(out_handle_), &orig_buffer_info)) {
        // just return white if failed getting console i...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `later`

```

// set foreground color and return the orig console attributes (for resetting later)
template <typename ConsoleMutex>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `level`

```
    set_color_mode_impl(mode);
    // set level colors
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `level_enum`

```
template <typename ConsoleMutex>
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::set_color(level::level_enum level,
                                  ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `lock`

```
                                                          std::uint16_t color) {
    std::lock_guard<mutex_t> lock(mutex_);
    colors_[static_cast<si...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `lock_guard`

```
                                                          std::uint16_t color) {
    std::lock_guard<mutex_t> lock(mutex_);
    colors_[static_cast<si...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `log_msg`

```
template <typename ConsoleMutex>
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    if (out_handle_ == nullptr || ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `lowest`

```

    // change only the foreground bits (lowest 4 bits)
    auto new_attribs = static_cast<WORD>(attribs) | (orig_buffer_info.wAttributes & 0xfff0);
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `make_unique`

```
      mutex_(ConsoleMutex::mutex()),
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
    set_color_mode_impl(mode);
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `memory_buf_t`

```
    msg.color_range_end = 0;
    memory_buf_t formatted;
    formatter_->format(msg, formatted);
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `message`

```

// print a range of formatted message to console
template <typename ConsoleMutex>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `mode`

```
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
    : out_handle_(out_han...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `move`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::move(sink_formatter);
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `msg`

```
template <typename ConsoleMutex>
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    if (out_handle_ == nullptr || ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `mutex`

```
    : out_handle_(out_handle),
      mutex_(ConsoleMutex::mutex()),
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `mutex_`

```
    : out_handle_(out_handle),
      mutex_(ConsoleMutex::mutex()),
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `mutex_t`

```
                                                          std::uint16_t color) {
    std::lock_guard<mutex_t> lock(mutex_);
    colors_[static_cast<si...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `new`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::unique_ptr<spdlog::formatter>(new pattern_formatter(pattern));
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `new_attribs`

```
    // change only the foreground bits (lowest 4 bits)
    auto new_attribs = static_cast<WORD>(attribs) | (orig_buffer_info.wAttributes & 0xfff0);
  ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `nullptr`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::log(const details::log_msg &msg) {
    if (out_handle_ == nullptr || out_handle_ == INVALID_HANDLE_VAL...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## O

### `off`

```
                               FOREGROUND_INTENSITY;  // intense white on red background
    colors_[level::off] = 0;
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `only`

```
    if (mode == color_mode::automatic) {
        // should do colors only if out_handle_  points to actual console.
        DWORD console_mode;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `orig`

```
        // in color range
        auto orig_attribs =
            static_cast<WORD>(set_foreground_color_(colors_[static_cast<size_t>(msg.level)]));
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `orig_attribs`

```
        // in color range
        auto orig_attribs =
            static_cast<WORD>(set_foreground_color_(colors_[static_cast<size_t>(msg.level)]));
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `orig_buffer_info`

```
wincolor_sink<ConsoleMutex>::set_foreground_color_(std::uint16_t attribs) {
    CONSOLE_SCREEN_BUFFER_INFO orig_buffer_info;
    if (!::GetConsoleScre...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `out_handle`

```
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
    : out_handle_(out_han...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `out_handle_`

```
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
    : out_handle_(out_handle),
      mutex_(ConsoleMutex::...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## P

### `pattern`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `pattern_formatter`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `points`

```
    if (mode == color_mode::automatic) {
        // should do colors only if out_handle_  points to actual console.
        DWORD console_mode;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `print`

```
        // before color range
        print_range_(formatted, 0, msg.color_range_start);
        // in color range
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `print_range_`

```
        // before color range
        print_range_(formatted, 0, msg.color_range_start);
        // in color range
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## R

### `range`

```
    std::lock_guard<mutex_t> lock(mutex_);
    msg.color_range_start = 0;
    msg.color_range_end = 0;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `red`

```
        FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_INTENSITY;  // intense yellow
    colors_[level::err] = FOREGROUND_RED | FOREGROUND_INTENSITY; ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `reset`

```
        print_range_(formatted, msg.color_range_start, msg.color_range_end);
        // reset to orig colors
        ::SetConsoleTextAttribute(static_...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `resetting`

```

// set foreground color and return the orig console attributes (for resetting later)
template <typename ConsoleMutex>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `return`

```
    if (out_handle_ == nullptr || out_handle_ == INVALID_HANDLE_VALUE) {
        return;
    }
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/wincolor_sink.h>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `SPDLOG_INLINE`

```
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
    : out_handle_(out_han...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `SPDLOG_UTF8_TO_WCHAR_CONSOLE`

```
    if (end > start) {
#if defined(SPDLOG_UTF8_TO_WCHAR_CONSOLE)
        wmemory_buf_t wformatted;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `STD_ERROR_HANDLE`

```
SPDLOG_INLINE wincolor_stderr_sink<ConsoleMutex>::wincolor_stderr_sink(color_mode mode)
    : wincolor_sink<ConsoleMutex>(::GetStdHandle(STD_ERROR_HAN...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `STD_OUTPUT_HANDLE`

```
SPDLOG_INLINE wincolor_stdout_sink<ConsoleMutex>::wincolor_stdout_sink(color_mode mode)
    : wincolor_sink<ConsoleMutex>(::GetStdHandle(STD_OUTPUT_HA...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `SetConsoleTextAttribute`

```
        // reset to orig colors
        ::SetConsoleTextAttribute(static_cast<HANDLE>(out_handle_), orig_attribs);
        print_range_(formatted, msg...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `set`

```
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
    set_color_mode_impl(mode);
    // set level colors
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `set_color`

```
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
    set_color_mode_impl(mode);
    // set level colors
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `set_color_mode`

```
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
    set_color_mode_impl(mode);
    // set level colors
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `set_color_mode_impl`

```
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
    set_color_mode_impl(mode);
    // set level colors
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `set_foreground_color_`

```
        auto orig_attribs =
            static_cast<WORD>(set_foreground_color_(colors_[static_cast<size_t>(msg.level)]));
        print_range_(format...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `set_formatter`

```
void SPDLOG_INLINE
wincolor_sink<ConsoleMutex>::set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) {
    std::lock_guard<mutex_t> lock(m...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `set_pattern`

```
template <typename ConsoleMutex>
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::set_pattern(const std::string &pattern) {
    std::lock_guard<mutex_t...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `should`

```
    formatter_->format(msg, formatted);
    if (should_do_colors_ && msg.color_range_end > msg.color_range_start) {
        // before color range
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `should_do_colors_`

```
    formatter_->format(msg, formatted);
    if (should_do_colors_ && msg.color_range_end > msg.color_range_start) {
        // before color range
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `sink_formatter`

```
void SPDLOG_INLINE
wincolor_sink<ConsoleMutex>::set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) {
    std::lock_guard<mutex_t> lock(m...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `sinks`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/wincolor_sink.h>
#endif
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `size`

```
    std::lock_guard<mutex_t> lock(mutex_);
    colors_[static_cast<size_t>(level)] = color;
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `size_t`

```
    std::lock_guard<mutex_t> lock(mutex_);
    colors_[static_cast<size_t>(level)] = color;
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `start`

```
    std::lock_guard<mutex_t> lock(mutex_);
    msg.color_range_start = 0;
    msg.color_range_end = 0;
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `static_cast`

```
    std::lock_guard<mutex_t> lock(mutex_);
    colors_[static_cast<size_t>(level)] = color;
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `std`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::set_color(level::level_enum level,
                                                          std::uint...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `string`

```
template <typename ConsoleMutex>
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::set_pattern(const std::string &pattern) {
    std::lock_guard<mutex_t...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `string_view_t`

```
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data() + start, end - start),
                         ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## T

### `template`

```
namespace sinks {
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `this`

```
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::~wincolor_sink() {
    this->flush();
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `trace`

```
    // set level colors
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
    colors_[level::debug] = FOREGRO...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `true`

```
    } else {
        should_do_colors_ = mode == color_mode::always ? true : false;
    }
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `typename`

```
namespace sinks {
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## U

### `uint16_t`

```
void SPDLOG_INLINE wincolor_sink<ConsoleMutex>::set_color(level::level_enum level,
                                                          std::uint...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `unique_ptr`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::unique_ptr<spdlog::formatter>(new pattern_formatter(pattern));
}
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `utf8_to_wstrbuf`

```
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data() + start, end - start),
                         ...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## V

### `void`

```
template <typename ConsoleMutex>
SPDLOG_INLINE wincolor_sink<ConsoleMutex>::wincolor_sink(void *out_handle, color_mode mode)
    : out_handle_(out_han...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## W

### `WORD`

```
        auto orig_attribs =
            static_cast<WORD>(set_foreground_color_(colors_[static_cast<size_t>(msg.level)]));
        print_range_(format...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `WriteConsoleA`

```
        auto size = static_cast<DWORD>(end - start);
        auto ignored = ::WriteConsoleA(static_cast<HANDLE>(out_handle_), formatted.data() + start...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `WriteConsoleW`

```
        auto size = static_cast<DWORD>(wformatted.size());
        auto ignored = ::WriteConsoleW(static_cast<HANDLE>(out_handle_), wformatted.data(),...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `WriteFile`

```
    DWORD bytes_written = 0;
    auto ignored = ::WriteFile(static_cast<HANDLE>(out_handle_), formatted.data(), size,
                               &...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `warn`

```
    colors_[level::info] = FOREGROUND_GREEN;                                      // green
    colors_[level::warn] =
        FOREGROUND_RED | FOREGRO...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `wformatted`

```
#if defined(SPDLOG_UTF8_TO_WCHAR_CONSOLE)
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data() + star...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `white`

```
    // set level colors
    colors_[level::trace] = FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_BLUE;  // white
    colors_[level::debug] = FOREGRO...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `wincolor_sink`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/wincolor_sink.h>
#endif
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `wincolor_stderr_sink`

```

// wincolor_stderr_sink
template <typename ConsoleMutex>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `wincolor_stdout_sink`

```

// wincolor_stdout_sink
template <typename ConsoleMutex>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `wincon`

```
#include <spdlog/details/windows_include.h>
#include <wincon.h>

```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `windows`

```

#include <spdlog/details/windows_include.h>
#include <wincon.h>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `windows_include`

```

#include <spdlog/details/windows_include.h>
#include <wincon.h>
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `without`

```
        print_range_(formatted, msg.color_range_end, formatted.size());
    } else  // print without colors if color range is invalid (or color is dis...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `wmemory_buf_t`

```
#if defined(SPDLOG_UTF8_TO_WCHAR_CONSOLE)
        wmemory_buf_t wformatted;
        details::os::utf8_to_wstrbuf(string_view_t(formatted.data() + star...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)

### `write_to_file_`

```
    {
        write_to_file_(formatted);
    }
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


## Y

### `yellow`

```
    colors_[level::warn] =
        FOREGROUND_RED | FOREGROUND_GREEN | FOREGROUND_INTENSITY;  // intense yellow
    colors_[level::err] = FOREGROUND_R...
```

[↑ Back to docs](wincolor_sink-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
