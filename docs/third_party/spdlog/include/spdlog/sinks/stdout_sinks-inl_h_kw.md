# Keywords Index: stdout_sinks-inl.h

**Source:** `third_party/spdlog/include/spdlog/sinks/stdout_sinks-inl.h`
**Total Keywords:** 149

---


## A

### `and`

```

    #include <io.h>     // _get_osfhandle(..)
    #include <stdio.h>  // _fileno(..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `attached`

```

    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `auto`

```
    formatter_->format(msg, formatted);
    auto size = static_cast<DWORD>(formatted.size());
    DWORD bytes_written = 0;
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## B

### `binary`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `bool`

```
    DWORD bytes_written = 0;
    bool ok = ::WriteFile(handle_, formatted.data(), size, &bytes_written, nullptr) != 0;
    if (!ok) {
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `bytes_written`

```
    auto size = static_cast<DWORD>(formatted.size());
    DWORD bytes_written = 0;
    bool ok = ::WriteFile(handle_, formatted.data(), size, &bytes_w...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## C

### `ConsoleMutex`

```

template <typename ConsoleMutex>
SPDLOG_INLINE stdout_sink_base<ConsoleMutex>::stdout_sink_base(FILE *file)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `cases`

```

    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `console`

```
#include <memory>
#include <spdlog/details/console_globals.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `console_globals`

```
#include <memory>
#include <spdlog/details/console_globals.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `const`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void stdout_sink_base<ConsoleMutex>::log(const details::log_msg &msg) {
#ifdef _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `create`

```
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name) {
    return Factory::template create<sinks::stdout_sink_mt>(lo...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## D

### `DWORD`

```
    formatter_->format(msg, formatted);
    auto size = static_cast<DWORD>(formatted.size());
    DWORD bytes_written = 0;
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `data`

```
    DWORD bytes_written = 0;
    bool ok = ::WriteFile(handle_, formatted.data(), size, &bytes_written, nullptr) != 0;
    if (!ok) {
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `details`

```
#include <memory>
#include <spdlog/details/console_globals.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `doesn`

```

    #ifndef _USING_V110_SDK71_  // fileapi.h doesn't exist in winxp
        #include <fileapi.h>    // WriteFile (..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `don`

```

    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## E

### `else`

```
    }
#else
    std::lock_guard<mutex_t> lock(mutex_);
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `endif`

```
    #include <spdlog/sinks/stdout_sinks.h>
#endif

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `errno`

```
    if (handle_ == INVALID_HANDLE_VALUE && file != stdout && file != stderr) {
        throw_spdlog_ex("spdlog::stdout_sink_base: _get_osfhandle() fai...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `every`

```
#endif                // _WIN32
    ::fflush(file_);  // flush every line to terminal
}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `exist`

```

    #ifndef _USING_V110_SDK71_  // fileapi.h doesn't exist in winxp
        #include <fileapi.h>    // WriteFile (..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## F

### `FILE`

```
template <typename ConsoleMutex>
SPDLOG_INLINE stdout_sink_base<ConsoleMutex>::stdout_sink_base(FILE *file)
    : mutex_(ConsoleMutex::mutex()),
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `Factory`

```
// factory methods
template <typename Factory>
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name) {
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `FileWrite`

```
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
    #include <spdlog/d...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `factory`

```

// factory methods
template <typename Factory>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `failed`

```
    if (handle_ == INVALID_HANDLE_VALUE && file != stdout && file != stderr) {
        throw_spdlog_ex("spdlog::stdout_sink_base: _get_osfhandle() fai...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `fflush`

```
#endif                // _WIN32
    ::fflush(file_);  // flush every line to terminal
}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `file`

```

    #ifndef _USING_V110_SDK71_  // fileapi.h doesn't exist in winxp
        #include <fileapi.h>    // WriteFile (..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `file_`

```
    : mutex_(ConsoleMutex::mutex()),
      file_(file),
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `fileapi`

```

    #ifndef _USING_V110_SDK71_  // fileapi.h doesn't exist in winxp
        #include <fileapi.h>    // WriteFile (..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `flush`

```
#endif                // _WIN32
    ::fflush(file_);  // flush every line to terminal
}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `format`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/pattern_formatter.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `formatted`

```
    std::lock_guard<mutex_t> lock(mutex_);
    memory_buf_t formatted;
    formatter_->format(msg, formatted);
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `formatter`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/pattern_formatter.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `formatter_`

```
      file_(file),
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
#ifdef _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `from`

```
#ifdef _WIN32
    // get windows handle from the FILE* object

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `fwrite`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `fwrite_bytes`

```
    formatter_->format(msg, formatted);
    details::os::fwrite_bytes(formatted.data(), formatted.size(), file_);
#endif                // _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `GetLastError`

```
    if (!ok) {
        throw_spdlog_ex("stdout_sink_base: WriteFile() failed. GetLastError(): " +
                        std::to_string(::GetLastErro...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `get`

```

    #include <io.h>     // _get_osfhandle(..)
    #include <stdio.h>  // _fileno(..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## H

### `HANDLE`

```

    handle_ = reinterpret_cast<HANDLE>(::_get_osfhandle(::_fileno(file_)));

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `handle`

```

    #include <io.h>     // _get_osfhandle(..)
    #include <stdio.h>  // _fileno(..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `handle_`

```

    handle_ = reinterpret_cast<HANDLE>(::_get_osfhandle(::_fileno(file_)));

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## I

### `INVALID_HANDLE_VALUE`

```
    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
  ...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `ifdef`

```

#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
#endif
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `instead`

```
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
    #include <spdlog/d...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `issue`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `let`

```
    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
  ...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `line`

```
#endif                // _WIN32
    ::fflush(file_);  // flush every line to terminal
}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `lock`

```
    }
    std::lock_guard<mutex_t> lock(mutex_);
    memory_buf_t formatted;
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `lock_guard`

```
    }
    std::lock_guard<mutex_t> lock(mutex_);
    memory_buf_t formatted;
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `log_msg`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void stdout_sink_base<ConsoleMutex>::log(const details::log_msg &msg) {
#ifdef _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `logger`

```
template <typename Factory>
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name) {
    return Factory::template crea...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `logger_name`

```
template <typename Factory>
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name) {
    return Factory::template crea...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `make_unique`

```
      file_(file),
      formatter_(details::make_unique<spdlog::pattern_formatter>()) {
#ifdef _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `memory`

```

#include <memory>
#include <spdlog/details/console_globals.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `memory_buf_t`

```
    std::lock_guard<mutex_t> lock(mutex_);
    memory_buf_t formatted;
    formatter_->format(msg, formatted);
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `method`

```
    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
  ...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `methods`

```

// factory methods
template <typename Factory>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `move`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::move(sink_formatter);
}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `msg`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void stdout_sink_base<ConsoleMutex>::log(const details::log_msg &msg) {
#ifdef _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `mutex`

```
SPDLOG_INLINE stdout_sink_base<ConsoleMutex>::stdout_sink_base(FILE *file)
    : mutex_(ConsoleMutex::mutex()),
      file_(file),
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `mutex_`

```
SPDLOG_INLINE stdout_sink_base<ConsoleMutex>::stdout_sink_base(FILE *file)
    : mutex_(ConsoleMutex::mutex()),
      file_(file),
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `mutex_t`

```
    }
    std::lock_guard<mutex_t> lock(mutex_);
    memory_buf_t formatted;
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `new`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::unique_ptr<spdlog::formatter>(new pattern_formatter(pattern));
}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `non`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `not`

```
    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
  ...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `nothing`

```
    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
  ...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `nullptr`

```
    DWORD bytes_written = 0;
    bool ok = ::WriteFile(handle_, formatted.data(), size, &bytes_written, nullptr) != 0;
    if (!ok) {
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## O

### `object`

```
#ifdef _WIN32
    // get windows handle from the FILE* object

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `only`

```
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
    // throw only if non stdout/stderr target is requested (probably...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## P

### `pattern`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/pattern_formatter.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `pattern_formatter`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/pattern_formatter.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `probably`

```
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
    // throw only if non stdout/stderr target is requested (probably...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## R

### `regular`

```
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
    // throw only if non stdout/stderr target is requested (probably...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `reinterpret_cast`

```

    handle_ = reinterpret_cast<HANDLE>(::_get_osfhandle(::_fileno(file_)));

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `requested`

```
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
    // throw only if non stdout/stderr target is requested (probably...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `results`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `return`

```
    if (handle_ == INVALID_HANDLE_VALUE) {
        return;
    }
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `SPDLOG_INLINE`

```
template <typename ConsoleMutex>
SPDLOG_INLINE stdout_sink_base<ConsoleMutex>::stdout_sink_base(FILE *file)
    : mutex_(ConsoleMutex::mutex()),
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `see`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `set_formatter`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void stdout_sink_base<ConsoleMutex>::set_formatter(
    std::unique_ptr<spdlog::formatter> sink_formatt...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `set_pattern`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void stdout_sink_base<ConsoleMutex>::set_pattern(const std::string &pattern) {
    std::lock_guard<mute...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `shared_ptr`

```
template <typename Factory>
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name) {
    return Factory::template crea...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `sink`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
#endif
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `sink_formatter`

```
SPDLOG_INLINE void stdout_sink_base<ConsoleMutex>::set_formatter(
    std::unique_ptr<spdlog::formatter> sink_formatter) {
    std::lock_guard<mutex_t...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `sinks`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
#endif
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `size`

```
    formatter_->format(msg, formatted);
    auto size = static_cast<DWORD>(formatted.size());
    DWORD bytes_written = 0;
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `static_cast`

```
    formatter_->format(msg, formatted);
    auto size = static_cast<DWORD>(formatted.size());
    DWORD bytes_written = 0;
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `std`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
#endif
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stderr`

```
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
    // throw only if non stdout/stderr target is requested (probably...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stderr_logger_mt`

```
template <typename Factory>
SPDLOG_INLINE std::shared_ptr<logger> stderr_logger_mt(const std::string &logger_name) {
    return Factory::template crea...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stderr_logger_st`

```
template <typename Factory>
SPDLOG_INLINE std::shared_ptr<logger> stderr_logger_st(const std::string &logger_name) {
    return Factory::template crea...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stderr_sink`

```
template <typename ConsoleMutex>
SPDLOG_INLINE stderr_sink<ConsoleMutex>::stderr_sink()
    : stdout_sink_base<ConsoleMutex>(stderr) {}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stderr_sink_mt`

```
SPDLOG_INLINE std::shared_ptr<logger> stderr_logger_mt(const std::string &logger_name) {
    return Factory::template create<sinks::stderr_sink_mt>(lo...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stderr_sink_st`

```
SPDLOG_INLINE std::shared_ptr<logger> stderr_logger_st(const std::string &logger_name) {
    return Factory::template create<sinks::stderr_sink_st>(lo...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdio`

```
    #include <io.h>     // _get_osfhandle(..)
    #include <stdio.h>  // _fileno(..)
#endif                  // _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdout`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
#endif
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdout_logger_mt`

```
template <typename Factory>
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name) {
    return Factory::template crea...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdout_logger_st`

```
template <typename Factory>
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_st(const std::string &logger_name) {
    return Factory::template crea...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdout_sink`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
#endif
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdout_sink_base`

```
template <typename ConsoleMutex>
SPDLOG_INLINE stdout_sink_base<ConsoleMutex>::stdout_sink_base(FILE *file)
    : mutex_(ConsoleMutex::mutex()),
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdout_sink_mt`

```
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name) {
    return Factory::template create<sinks::stdout_sink_mt>(lo...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdout_sink_st`

```
SPDLOG_INLINE std::shared_ptr<logger> stdout_logger_st(const std::string &logger_name) {
    return Factory::template create<sinks::stdout_sink_st>(lo...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stdout_sinks`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/stdout_sinks.h>
#endif
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `stream`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `string`

```
        throw_spdlog_ex("stdout_sink_base: WriteFile() failed. GetLastError(): " +
                        std::to_string(::GetLastError()));
    }
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `support`

```

    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## T

### `target`

```
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
    // throw only if non stdout/stderr target is requested (probably...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `template`

```

template <typename ConsoleMutex>
SPDLOG_INLINE stdout_sink_base<ConsoleMutex>::stdout_sink_base(FILE *file)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `terminal`

```
#endif                // _WIN32
    ::fflush(file_);  // flush every line to terminal
}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `throw`

```

    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `throw_spdlog_ex`

```
    if (handle_ == INVALID_HANDLE_VALUE && file != stdout && file != stderr) {
        throw_spdlog_ex("spdlog::stdout_sink_base: _get_osfhandle() fai...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `to_string`

```
        throw_spdlog_ex("stdout_sink_base: WriteFile() failed. GetLastError(): " +
                        std::to_string(::GetLastError()));
    }
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `typename`

```

template <typename ConsoleMutex>
SPDLOG_INLINE stdout_sink_base<ConsoleMutex>::stdout_sink_base(FILE *file)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `unique_ptr`

```
    std::lock_guard<mutex_t> lock(mutex_);
    formatter_ = std::unique_ptr<spdlog::formatter>(new pattern_formatter(pattern));
}
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `use`

```
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
    #include <spdlog/d...
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `using`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## V

### `void`

```
template <typename ConsoleMutex>
SPDLOG_INLINE void stdout_sink_base<ConsoleMutex>::log(const details::log_msg &msg) {
#ifdef _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## W

### `WriteFile`

```
    #ifndef _USING_V110_SDK71_  // fileapi.h doesn't exist in winxp
        #include <fileapi.h>    // WriteFile (..)
    #endif
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `where`

```

    // don't throw to support cases where no console is attached,
    // and let the log method to do nothing if (handle_ == INVALID_HANDLE_VALUE).
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `windows`

```
#ifdef _WIN32
    // under windows using fwrite to non-binary stream results in \r\r\n (see issue #1675)
    // so instead we use ::FileWrite
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `windows_include`

```
    // so instead we use ::FileWrite
    #include <spdlog/details/windows_include.h>

```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `winxp`

```

    #ifndef _USING_V110_SDK71_  // fileapi.h doesn't exist in winxp
        #include <fileapi.h>    // WriteFile (..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


## _

### `_fileno`

```
    #include <io.h>     // _get_osfhandle(..)
    #include <stdio.h>  // _fileno(..)
#endif                  // _WIN32
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)

### `_get_osfhandle`

```

    #include <io.h>     // _get_osfhandle(..)
    #include <stdio.h>  // _fileno(..)
```

[↑ Back to docs](stdout_sinks-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
