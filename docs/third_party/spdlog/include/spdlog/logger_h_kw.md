# Keywords Index: logger.h

**Source:** `third_party/spdlog/include/spdlog/logger.h`
**Total Keywords:** 274

---


## A

### `Args`

```

    template <typename... Args>
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
```

[↑ Back to docs](logger_h_docs.md)

### `after`

```

    // common implementation for after templated public api has been resolved
    template <typename... Args>
```

[↑ Back to docs](logger_h_docs.md)

### `all`

```
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own priv...
```

[↑ Back to docs](logger_h_docs.md)

### `and`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `api`

```

    // common implementation for after templated public api has been resolved
    template <typename... Args>
```

[↑ Back to docs](logger_h_docs.md)

### `appender`

```
#else
            fmt::vformat_to(fmt::appender(buf), fmt, fmt::make_format_args(args...));
#endif
```

[↑ Back to docs](logger_h_docs.md)

### `args`

```
    template <typename... Args>
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, ...
```

[↑ Back to docs](logger_h_docs.md)


## B

### `back_inserter`

```
#ifdef SPDLOG_USE_STD_FORMAT
            fmt_lib::vformat_to(std::back_inserter(buf), fmt, fmt_lib::make_format_args(args...));
#else
```

[↑ Back to docs](logger_h_docs.md)

### `backtrace`

```
#include <spdlog/common.h>
#include <spdlog/details/backtracer.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](logger_h_docs.md)

### `backtracer`

```
#include <spdlog/common.h>
#include <spdlog/details/backtracer.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](logger_h_docs.md)

### `been`

```

    // common implementation for after templated public api has been resolved
    template <typename... Args>
```

[↑ Back to docs](logger_h_docs.md)

### `begin`

```
    template <typename It>
    logger(std::string name, It begin, It end)
        : name_(std::move(name)),
```

[↑ Back to docs](logger_h_docs.md)

### `bool`

```
             string_view_t msg) {
        bool log_enabled = should_log(lvl);
        bool traceback_enabled = tracer_.enabled();
```

[↑ Back to docs](logger_h_docs.md)

### `buf`

```

        memory_buf_t buf;
        details::os::wstr_to_utf8buf(wstring_view_t(msg.data(), msg.size()), buf);
```

[↑ Back to docs](logger_h_docs.md)

### `buffer`

```
    // backtrace support.
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace...
```

[↑ Back to docs](logger_h_docs.md)


## C

### `Call`

```
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own priv...
```

[↑ Back to docs](logger_h_docs.md)

### `Checks`

```
// Upon each log write the logger:
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the jo...
```

[↑ Back to docs](logger_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger_h_docs.md)

### `cache`

```
//
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.
```

[↑ Back to docs](logger_h_docs.md)

### `cannot`

```

    // T cannot be statically converted to format string (including string_view/wstring_view)
    template <class T,
```

[↑ Back to docs](logger_h_docs.md)

### `catch`

```
    #define SPDLOG_LOGGER_CATCH(location)                                                 \
        catch (const std::exception &ex) {                ...
```

[↑ Back to docs](logger_h_docs.md)

### `circular`

```
    // backtrace support.
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace...
```

[↑ Back to docs](logger_h_docs.md)

### `class`

```

class SPDLOG_API logger {
public:
```

[↑ Back to docs](logger_h_docs.md)

### `clone`

```
    // create new logger with same sinks and configuration.
    virtual std::shared_ptr<logger> clone(std::string logger_name);

```

[↑ Back to docs](logger_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/backtracer.h>
```

[↑ Back to docs](logger_h_docs.md)

### `configuration`

```

    // create new logger with same sinks and configuration.
    virtual std::shared_ptr<logger> clone(std::string logger_name);
```

[↑ Back to docs](logger_h_docs.md)

### `const`

```
    #define SPDLOG_LOGGER_CATCH(location)                                                 \
        catch (const std::exception &ex) {                ...
```

[↑ Back to docs](logger_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger_h_docs.md)

### `convert`

```

    // T cannot be statically converted to format string (including string_view/wstring_view)
    template <class T,
```

[↑ Back to docs](logger_h_docs.md)

### `converted`

```

    // T cannot be statically converted to format string (including string_view/wstring_view)
    template <class T,
```

[↑ Back to docs](logger_h_docs.md)

### `copy`

```
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own private copy of a formatter to format the message
// and send to its destin...
```

[↑ Back to docs](logger_h_docs.md)

### `create`

```

    // create new logger with same sinks and configuration.
    virtual std::shared_ptr<logger> clone(std::string logger_name);
```

[↑ Back to docs](logger_h_docs.md)

### `critical`

```
    template <typename... Args>
    void critical(format_string_t<Args...> fmt, Args &&...args) {
        log(level::critical, fmt, std::forward<Args>...
```

[↑ Back to docs](logger_h_docs.md)

### `custom_err_handler_`

```
    spdlog::level_t flush_level_{level::off};
    err_handler custom_err_handler_{nullptr};
    details::backtracer tracer_;
```

[↑ Back to docs](logger_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `data`

```
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.

```

[↑ Back to docs](logger_h_docs.md)

### `debug`

```
    template <typename... Args>
    void debug(format_string_t<Args...> fmt, Args &&...args) {
        log(level::debug, fmt, std::forward<Args>(args)...
```

[↑ Back to docs](logger_h_docs.md)

### `debugging`

```
    // backtrace support.
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace...
```

[↑ Back to docs](logger_h_docs.md)

### `default`

```

    virtual ~logger() = default;

```

[↑ Back to docs](logger_h_docs.md)

### `define`

```
#ifndef SPDLOG_NO_EXCEPTIONS
    #define SPDLOG_LOGGER_CATCH(location)                                                 \
        catch (const std::exc...
```

[↑ Back to docs](logger_h_docs.md)

### `destination`

```
// 3. Each sink use its own private copy of a formatter to format the message
// and send to its destination.
//
```

[↑ Back to docs](logger_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/backtracer.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](logger_h_docs.md)

### `different`

```
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.

```

[↑ Back to docs](logger_h_docs.md)

### `disable_backtrace`

```
    void enable_backtrace(size_t n_messages);
    void disable_backtrace();
    void dump_backtrace();
```

[↑ Back to docs](logger_h_docs.md)

### `dump_backtrace`

```
    void disable_backtrace();
    void dump_backtrace();

```

[↑ Back to docs](logger_h_docs.md)

### `dump_backtrace_`

```
    virtual void flush_();
    void dump_backtrace_();
    bool should_flush_(const details::log_msg &msg);
```

[↑ Back to docs](logger_h_docs.md)

### `during`

```

    // handle errors during logging.
    // default handler prints the error to stderr at max rate of 1 message/sec.
```

[↑ Back to docs](logger_h_docs.md)


## E

### `Each`

```
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own private copy of a formatter to format the message
// and send to its destin...
```

[↑ Back to docs](logger_h_docs.md)

### `Empty`

```
public:
    // Empty logger
    explicit logger(std::string name)
```

[↑ Back to docs](logger_h_docs.md)

### `each`

```
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log write the logger:
// 1. Checks if its log level is enough t...
```

[↑ Back to docs](logger_h_docs.md)

### `efficiently`

```
    // backtrace support.
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace...
```

[↑ Back to docs](logger_h_docs.md)

### `else`

```
                                             location.filename, location.line));          \
            } else {                                      ...
```

[↑ Back to docs](logger_h_docs.md)

### `enable_backtrace`

```
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace(size_t n_messages);
    v...
```

[↑ Back to docs](logger_h_docs.md)

### `enable_if`

```
    template <class T,
              typename std::enable_if<!is_convertible_to_any_format_string<const T &>::value,
                                 ...
```

[↑ Back to docs](logger_h_docs.md)

### `enabled`

```
             string_view_t msg) {
        bool log_enabled = should_log(lvl);
        bool traceback_enabled = tracer_.enabled();
```

[↑ Back to docs](logger_h_docs.md)

### `end`

```
// 3. Each sink use its own private copy of a formatter to format the message
// and send to its destination.
//
```

[↑ Back to docs](logger_h_docs.md)

### `endif`

```
        #error SPDLOG_WCHAR_TO_UTF8_SUPPORT only supported on windows
    #endif
    #include <spdlog/details/os.h>
```

[↑ Back to docs](logger_h_docs.md)

### `enough`

```
// Upon each log write the logger:
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the jo...
```

[↑ Back to docs](logger_h_docs.md)

### `equivalent`

```
    // set formatting for the sinks in this logger.
    // equivalent to
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
```

[↑ Back to docs](logger_h_docs.md)

### `err`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `err_handler`

```
            if (location.filename) {                                                      \
                err_handler_(fmt_lib::format(SPDLOG_FMT_ST...
```

[↑ Back to docs](logger_h_docs.md)

### `err_handler_`

```
            if (location.filename) {                                                      \
                err_handler_(fmt_lib::format(SPDLOG_FMT_ST...
```

[↑ Back to docs](logger_h_docs.md)

### `error`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `errors`

```

    // handle errors during logging.
    // default handler prints the error to stderr at max rate of 1 message/sec.
```

[↑ Back to docs](logger_h_docs.md)

### `except`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `exception`

```
    #define SPDLOG_LOGGER_CATCH(location)                                                 \
        catch (const std::exception &ex) {                ...
```

[↑ Back to docs](logger_h_docs.md)

### `explicit`

```
    // Empty logger
    explicit logger(std::string name)
        : name_(std::move(name)),
```

[↑ Back to docs](logger_h_docs.md)


## F

### `filename`

```
        catch (const std::exception &ex) {                                                \
            if (location.filename) {                      ...
```

[↑ Back to docs](logger_h_docs.md)

### `flush`

```

    // flush functions
    void flush();
```

[↑ Back to docs](logger_h_docs.md)

### `flush_`

```
    void flush();
    void flush_on(level::level_enum log_level);
    level::level_enum flush_level() const;
```

[↑ Back to docs](logger_h_docs.md)

### `flush_level`

```
    void flush_on(level::level_enum log_level);
    level::level_enum flush_level() const;

```

[↑ Back to docs](logger_h_docs.md)

### `flush_level_`

```
    spdlog::level_t level_{level::info};
    spdlog::level_t flush_level_{level::off};
    err_handler custom_err_handler_{nullptr};
```

[↑ Back to docs](logger_h_docs.md)

### `flush_on`

```
    void flush();
    void flush_on(level::level_enum log_level);
    level::level_enum flush_level() const;
```

[↑ Back to docs](logger_h_docs.md)

### `fmt`

```
            if (location.filename) {                                                      \
                err_handler_(fmt_lib::format(SPDLOG_FMT_ST...
```

[↑ Back to docs](logger_h_docs.md)

### `fmt_lib`

```
            if (location.filename) {                                                      \
                err_handler_(fmt_lib::format(SPDLOG_FMT_ST...
```

[↑ Back to docs](logger_h_docs.md)

### `for`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `format`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `format_string_t`

```
    template <typename... Args>
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, ...
```

[↑ Back to docs](logger_h_docs.md)

### `formatted`

```
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.

```

[↑ Back to docs](logger_h_docs.md)

### `formatter`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `formatting`

```

    // set formatting for the sinks in this logger.
    // each sink will get a separate instance of the formatter object.
```

[↑ Back to docs](logger_h_docs.md)

### `forward`

```
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, lvl, details::to_string_view(fmt...
```

[↑ Back to docs](logger_h_docs.md)

### `functions`

```

    // flush functions
    void flush();
```

[↑ Back to docs](logger_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger_h_docs.md)

### `get`

```
    // set formatting for the sinks in this logger.
    // each sink will get a separate instance of the formatter object.
    void set_formatter(std:...
```

[↑ Back to docs](logger_h_docs.md)

### `given`

```

    // return true logging is enabled for the given level.
    bool should_log(level::level_enum msg_level) const {
```

[↑ Back to docs](logger_h_docs.md)


## H

### `Has`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `handle`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `handler`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `has`

```

    // common implementation for after templated public api has been resolved
    template <typename... Args>
```

[↑ Back to docs](logger_h_docs.md)

### `high`

```

    // log the given message (if the given log level is high enough),
    // and save backtrace (if backtrace is enabled).
```

[↑ Back to docs](logger_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_WCHAR_TO_UTF8_SUPPORT
    #ifndef _WIN32
```

[↑ Back to docs](logger_h_docs.md)

### `ifndef`

```
#ifdef SPDLOG_WCHAR_TO_UTF8_SUPPORT
    #ifndef _WIN32
        #error SPDLOG_WCHAR_TO_UTF8_SUPPORT only supported on windows
```

[↑ Back to docs](logger_h_docs.md)

### `implementation`

```

    // common implementation for after templated public api has been resolved
    template <typename... Args>
```

[↑ Back to docs](logger_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/backtracer.h>
```

[↑ Back to docs](logger_h_docs.md)

### `including`

```

    // T cannot be statically converted to format string (including string_view/wstring_view)
    template <class T,
```

[↑ Back to docs](logger_h_docs.md)

### `info`

```
    template <typename... Args>
    void info(format_string_t<Args...> fmt, Args &&...args) {
        log(level::info, fmt, std::forward<Args>(args).....
```

[↑ Back to docs](logger_h_docs.md)

### `init`

```

    // Logger with sinks init list
    logger(std::string name, sinks_init_list sinks)
```

[↑ Back to docs](logger_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "logger-inl.h"
#endif
```

[↑ Back to docs](logger_h_docs.md)

### `instance`

```
    // set formatting for the sinks in this logger.
    // each sink will get a separate instance of the formatter object.
    void set_formatter(std:...
```

[↑ Back to docs](logger_h_docs.md)

### `int`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `is_convertible_to_any_format_string`

```
    template <class T,
              typename std::enable_if<!is_convertible_to_any_format_string<const T &>::value,
                                 ...
```

[↑ Back to docs](logger_h_docs.md)

### `its`

```
// Upon each log write the logger:
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the jo...
```

[↑ Back to docs](logger_h_docs.md)


## J

### `job`

```
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own priv...
```

[↑ Back to docs](logger_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `Logger`

```

    // Logger with range on sinks
    template <typename It>
```

[↑ Back to docs](logger_h_docs.md)

### `level`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `level_`

```
    template <typename... Args>
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, ...
```

[↑ Back to docs](logger_h_docs.md)

### `level_enum`

```
    template <typename... Args>
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, ...
```

[↑ Back to docs](logger_h_docs.md)

### `level_t`

```
    std::vector<sink_ptr> sinks_;
    spdlog::level_t level_{level::info};
    spdlog::level_t flush_level_{level::off};
```

[↑ Back to docs](logger_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `line`

```
                err_handler_(fmt_lib::format(SPDLOG_FMT_STRING("{} [{}({})]"), ex.what(), \
                                             location.file...
```

[↑ Back to docs](logger_h_docs.md)

### `list`

```

    // Logger with sinks init list
    logger(std::string name, sinks_init_list sinks)
```

[↑ Back to docs](logger_h_docs.md)

### `load`

```
    bool should_log(level::level_enum msg_level) const {
        return msg_level >= level_.load(std::memory_order_relaxed);
    }
```

[↑ Back to docs](logger_h_docs.md)

### `loc`

```
#ifndef SPDLOG_NO_EXCEPTIONS
    #define SPDLOG_LOGGER_CATCH(location)                                                 \
        catch (const std::exc...
```

[↑ Back to docs](logger_h_docs.md)

### `local`

```
    // Note: each sink will get a new instance of a formatter object, replacing the old one.
    void set_pattern(std::string pattern, pattern_time_ty...
```

[↑ Back to docs](logger_h_docs.md)

### `location`

```
#ifndef SPDLOG_NO_EXCEPTIONS
    #define SPDLOG_LOGGER_CATCH(location)                                                 \
        catch (const std::exc...
```

[↑ Back to docs](logger_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger_h_docs.md)

### `log_`

```
#include <spdlog/details/backtracer.h>
#include <spdlog/details/log_msg.h>

```

[↑ Back to docs](logger_h_docs.md)

### `log_clock`

```

    void log(log_clock::time_point log_time,
             source_loc loc,
```

[↑ Back to docs](logger_h_docs.md)

### `log_enabled`

```
             string_view_t msg) {
        bool log_enabled = should_log(lvl);
        bool traceback_enabled = tracer_.enabled();
```

[↑ Back to docs](logger_h_docs.md)

### `log_it_`

```
        details::log_msg log_msg(log_time, loc, name_, lvl, msg);
        log_it_(log_msg, log_enabled, traceback_enabled);
    }
```

[↑ Back to docs](logger_h_docs.md)

### `log_level`

```

    void set_level(level::level_enum log_level);

```

[↑ Back to docs](logger_h_docs.md)

### `log_msg`

```
#include <spdlog/details/backtracer.h>
#include <spdlog/details/log_msg.h>

```

[↑ Back to docs](logger_h_docs.md)

### `log_time`

```

    void log(log_clock::time_point log_time,
             source_loc loc,
```

[↑ Back to docs](logger_h_docs.md)

### `logger`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `logger_name`

```
    // create new logger with same sinks and configuration.
    virtual std::shared_ptr<logger> clone(std::string logger_name);

```

[↑ Back to docs](logger_h_docs.md)

### `logging`

```

    // return true logging is enabled for the given level.
    bool should_log(level::level_enum msg_level) const {
```

[↑ Back to docs](logger_h_docs.md)

### `lvl`

```
    template <typename... Args>
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, ...
```

[↑ Back to docs](logger_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger_h_docs.md)

### `make_format_args`

```
#ifdef SPDLOG_USE_STD_FORMAT
            fmt_lib::vformat_to(std::back_inserter(buf), fmt, fmt_lib::make_format_args(args...));
#else
```

[↑ Back to docs](logger_h_docs.md)

### `make_unique`

```
    // equivalent to
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a ...
```

[↑ Back to docs](logger_h_docs.md)

### `max`

```
    // handle errors during logging.
    // default handler prints the error to stderr at max rate of 1 message/sec.
    void err_handler_(const std::...
```

[↑ Back to docs](logger_h_docs.md)

### `memory_buf_t`

```

        memory_buf_t buf;
        details::os::wstr_to_utf8buf(wstring_view_t(msg.data(), msg.size()), buf);
```

[↑ Back to docs](logger_h_docs.md)

### `memory_order_relaxed`

```
    bool should_log(level::level_enum msg_level) const {
        return msg_level >= level_.load(std::memory_order_relaxed);
    }
```

[↑ Back to docs](logger_h_docs.md)

### `message`

```
// Upon each log write the logger:
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the jo...
```

[↑ Back to docs](logger_h_docs.md)

### `messages`

```
    // backtrace support.
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace...
```

[↑ Back to docs](logger_h_docs.md)

### `move`

```
    explicit logger(std::string name)
        : name_(std::move(name)),
          sinks_() {}
```

[↑ Back to docs](logger_h_docs.md)

### `msg`

```
#include <spdlog/details/backtracer.h>
#include <spdlog/details/log_msg.h>

```

[↑ Back to docs](logger_h_docs.md)

### `msg_level`

```
    // return true logging is enabled for the given level.
    bool should_log(level::level_enum msg_level) const {
        return msg_level >= level_...
```

[↑ Back to docs](logger_h_docs.md)


## N

### `Note`

```
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a formatter object, rep...
```

[↑ Back to docs](logger_h_docs.md)

### `n_messages`

```
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace(size_t n_messages);
    v...
```

[↑ Back to docs](logger_h_docs.md)

### `name`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `name_`

```
    explicit logger(std::string name)
        : name_(std::move(name)),
          sinks_() {}
```

[↑ Back to docs](logger_h_docs.md)

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](logger_h_docs.md)

### `needed`

```
    // backtrace support.
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace...
```

[↑ Back to docs](logger_h_docs.md)

### `new`

```
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a formatter object, rep...
```

[↑ Back to docs](logger_h_docs.md)

### `nullptr`

```
    spdlog::level_t flush_level_{level::off};
    err_handler custom_err_handler_{nullptr};
    details::backtracer tracer_;
```

[↑ Back to docs](logger_h_docs.md)


## O

### `object`

```
    // set formatting for the sinks in this logger.
    // each sink will get a separate instance of the formatter object.
    void set_formatter(std:...
```

[↑ Back to docs](logger_h_docs.md)

### `of`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `off`

```
    spdlog::level_t level_{level::info};
    spdlog::level_t flush_level_{level::off};
    err_handler custom_err_handler_{nullptr};
```

[↑ Back to docs](logger_h_docs.md)

### `old`

```
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a formatter object, rep...
```

[↑ Back to docs](logger_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](logger_h_docs.md)

### `one`

```
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a formatter object, rep...
```

[↑ Back to docs](logger_h_docs.md)

### `only`

```
    #ifndef _WIN32
        #error SPDLOG_WCHAR_TO_UTF8_SUPPORT only supported on windows
    #endif
```

[↑ Back to docs](logger_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `operator`

```
    logger(logger &&other) SPDLOG_NOEXCEPT;
    logger &operator=(logger other) SPDLOG_NOEXCEPT;
    void swap(spdlog::logger &other) SPDLOG_NOEXCEPT;
```

[↑ Back to docs](logger_h_docs.md)

### `opportunity`

```
//
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.
```

[↑ Back to docs](logger_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `other`

```

    logger(const logger &other);
    logger(logger &&other) SPDLOG_NOEXCEPT;
```

[↑ Back to docs](logger_h_docs.md)

### `own`

```
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own private copy of a formatter to format the message
// and send to its destin...
```

[↑ Back to docs](logger_h_docs.md)


## P

### `pattern`

```
    // equivalent to
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a ...
```

[↑ Back to docs](logger_h_docs.md)

### `pattern_formatter`

```
    // equivalent to
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a ...
```

[↑ Back to docs](logger_h_docs.md)

### `pattern_time_type`

```
    // Note: each sink will get a new instance of a formatter object, replacing the old one.
    void set_pattern(std::string pattern, pattern_time_ty...
```

[↑ Back to docs](logger_h_docs.md)

### `per`

```
//
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.
```

[↑ Back to docs](logger_h_docs.md)

### `pointers`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](logger_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger_h_docs.md)

### `prints`

```
    // handle errors during logging.
    // default handler prints the error to stderr at max rate of 1 message/sec.
    void err_handler_(const std::...
```

[↑ Back to docs](logger_h_docs.md)

### `private`

```
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own private copy of a formatter to format the message
// and send to its destin...
```

[↑ Back to docs](logger_h_docs.md)

### `protected`

```

protected:
    std::string name_;
```

[↑ Back to docs](logger_h_docs.md)

### `provides`

```
//
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.
```

[↑ Back to docs](logger_h_docs.md)

### `public`

```
class SPDLOG_API logger {
public:
    // Empty logger
```

[↑ Back to docs](logger_h_docs.md)


## R

### `Rethrowing`

```
        catch (...) {                                                                     \
            err_handler_("Rethrowing unknown exception in ...
```

[↑ Back to docs](logger_h_docs.md)

### `range`

```

    // Logger with range on sinks
    template <typename It>
```

[↑ Back to docs](logger_h_docs.md)

### `rate`

```
    // set formatting for the sinks in this logger.
    // each sink will get a separate instance of the formatter object.
    void set_formatter(std:...
```

[↑ Back to docs](logger_h_docs.md)

### `replacing`

```
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a formatter object, rep...
```

[↑ Back to docs](logger_h_docs.md)

### `resolved`

```

    // common implementation for after templated public api has been resolved
    template <typename... Args>
```

[↑ Back to docs](logger_h_docs.md)

### `return`

```
        if (!log_enabled && !traceback_enabled) {
            return;
        }
```

[↑ Back to docs](logger_h_docs.md)


## S

### `SPDLOG_API`

```

class SPDLOG_API logger {
public:
```

[↑ Back to docs](logger_h_docs.md)

### `SPDLOG_FMT_STRING`

```
            if (location.filename) {                                                      \
                err_handler_(fmt_lib::format(SPDLOG_FMT_ST...
```

[↑ Back to docs](logger_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "logger-inl.h"
```

[↑ Back to docs](logger_h_docs.md)

### `SPDLOG_LOGGER_CATCH`

```
#ifndef SPDLOG_NO_EXCEPTIONS
    #define SPDLOG_LOGGER_CATCH(location)                                                 \
        catch (const std::exc...
```

[↑ Back to docs](logger_h_docs.md)

### `SPDLOG_NOEXCEPT`

```
    logger(const logger &other);
    logger(logger &&other) SPDLOG_NOEXCEPT;
    logger &operator=(logger other) SPDLOG_NOEXCEPT;
```

[↑ Back to docs](logger_h_docs.md)

### `SPDLOG_NO_EXCEPTIONS`

```

#ifndef SPDLOG_NO_EXCEPTIONS
    #define SPDLOG_LOGGER_CATCH(location)                                                 \
```

[↑ Back to docs](logger_h_docs.md)

### `SPDLOG_TRY`

```
        }
        SPDLOG_TRY {
            memory_buf_t buf;
```

[↑ Back to docs](logger_h_docs.md)

### `SPDLOG_USE_STD_FORMAT`

```
            memory_buf_t buf;
#ifdef SPDLOG_USE_STD_FORMAT
            fmt_lib::vformat_to(std::back_inserter(buf), fmt, fmt_lib::make_format_args(arg...
```

[↑ Back to docs](logger_h_docs.md)

### `SPDLOG_WCHAR_TO_UTF8_SUPPORT`

```

#ifdef SPDLOG_WCHAR_TO_UTF8_SUPPORT
    #ifndef _WIN32
```

[↑ Back to docs](logger_h_docs.md)

### `safe`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `same`

```

    // create new logger with same sinks and configuration.
    virtual std::shared_ptr<logger> clone(std::string logger_name);
```

[↑ Back to docs](logger_h_docs.md)

### `save`

```
    // log the given message (if the given log level is high enough),
    // and save backtrace (if backtrace is enabled).
    void log_it_(const deta...
```

[↑ Back to docs](logger_h_docs.md)

### `sec`

```
    // handle errors during logging.
    // default handler prints the error to stderr at max rate of 1 message/sec.
    void err_handler_(const std::...
```

[↑ Back to docs](logger_h_docs.md)

### `send`

```
// 3. Each sink use its own private copy of a formatter to format the message
// and send to its destination.
//
```

[↑ Back to docs](logger_h_docs.md)

### `separate`

```
    // set formatting for the sinks in this logger.
    // each sink will get a separate instance of the formatter object.
    void set_formatter(std:...
```

[↑ Back to docs](logger_h_docs.md)

### `set`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `set_error_handler`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `set_formatter`

```
    // each sink will get a separate instance of the formatter object.
    void set_formatter(std::unique_ptr<formatter> f);

```

[↑ Back to docs](logger_h_docs.md)

### `set_level`

```

    void set_level(level::level_enum log_level);

```

[↑ Back to docs](logger_h_docs.md)

### `set_pattern`

```
    // Note: each sink will get a new instance of a formatter object, replacing the old one.
    void set_pattern(std::string pattern, pattern_time_ty...
```

[↑ Back to docs](logger_h_docs.md)

### `shared`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `shared_ptr`

```
    // create new logger with same sinks and configuration.
    virtual std::shared_ptr<logger> clone(std::string logger_name);

```

[↑ Back to docs](logger_h_docs.md)

### `should_backtrace`

```
    // return true if backtrace logging is enabled.
    bool should_backtrace() const { return tracer_.enabled(); }

```

[↑ Back to docs](logger_h_docs.md)

### `should_flush_`

```
    void dump_backtrace_();
    bool should_flush_(const details::log_msg &msg);

```

[↑ Back to docs](logger_h_docs.md)

### `should_log`

```
             string_view_t msg) {
        bool log_enabled = should_log(lvl);
        bool traceback_enabled = tracer_.enabled();
```

[↑ Back to docs](logger_h_docs.md)

### `single`

```

    // Logger with single sink
    logger(std::string name, sink_ptr single_sink)
```

[↑ Back to docs](logger_h_docs.md)

### `single_sink`

```
    // Logger with single sink
    logger(std::string name, sink_ptr single_sink)
        : logger(std::move(name), {std::move(single_sink)}) {}
```

[↑ Back to docs](logger_h_docs.md)

### `sink`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `sink_it_`

```
    void log_it_(const details::log_msg &log_msg, bool log_enabled, bool traceback_enabled);
    virtual void sink_it_(const details::log_msg &msg);
 ...
```

[↑ Back to docs](logger_h_docs.md)

### `sink_ptr`

```
    // Logger with single sink
    logger(std::string name, sink_ptr single_sink)
        : logger(std::move(name), {std::move(single_sink)}) {}
```

[↑ Back to docs](logger_h_docs.md)

### `sinks`

```
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own priv...
```

[↑ Back to docs](logger_h_docs.md)

### `sinks_`

```
        : name_(std::move(name)),
          sinks_() {}

```

[↑ Back to docs](logger_h_docs.md)

### `sinks_init_list`

```
    // Logger with sinks init list
    logger(std::string name, sinks_init_list sinks)
        : logger(std::move(name), sinks.begin(), sinks.end()) {...
```

[↑ Back to docs](logger_h_docs.md)

### `size`

```
        memory_buf_t buf;
        details::os::wstr_to_utf8buf(wstring_view_t(msg.data(), msg.size()), buf);
        details::log_msg log_msg(log_time...
```

[↑ Back to docs](logger_h_docs.md)

### `size_t`

```
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace(size_t n_messages);
    v...
```

[↑ Back to docs](logger_h_docs.md)

### `some`

```
//
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.
```

[↑ Back to docs](logger_h_docs.md)

### `source_loc`

```
    template <typename... Args>
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, ...
```

[↑ Back to docs](logger_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger_h_docs.md)

### `statically`

```

    // T cannot be statically converted to format string (including string_view/wstring_view)
    template <class T,
```

[↑ Back to docs](logger_h_docs.md)

### `std`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `stderr`

```
    // handle errors during logging.
    // default handler prints the error to stderr at max rate of 1 message/sec.
    void err_handler_(const std::...
```

[↑ Back to docs](logger_h_docs.md)

### `store`

```
    // backtrace support.
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace...
```

[↑ Back to docs](logger_h_docs.md)

### `string`

```
    // Empty logger
    explicit logger(std::string name)
        : name_(std::move(name)),
```

[↑ Back to docs](logger_h_docs.md)

### `string_view`

```
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, lvl, details::to_string_view(fmt...
```

[↑ Back to docs](logger_h_docs.md)

### `string_view_t`

```
             level::level_enum lvl,
             string_view_t msg) {
        bool log_enabled = should_log(lvl);
```

[↑ Back to docs](logger_h_docs.md)

### `support`

```
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.

```

[↑ Back to docs](logger_h_docs.md)

### `supported`

```
    #ifndef _WIN32
        #error SPDLOG_WCHAR_TO_UTF8_SUPPORT only supported on windows
    #endif
```

[↑ Back to docs](logger_h_docs.md)

### `swap`

```
    logger &operator=(logger other) SPDLOG_NOEXCEPT;
    void swap(spdlog::logger &other) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](logger_h_docs.md)


## T

### `T`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `The`

```
//
// The use of private formatter per sink provides the opportunity to cache some
// formatted data, and support for different format per sink.
```

[↑ Back to docs](logger_h_docs.md)

### `Thread`

```

// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
```

[↑ Back to docs](logger_h_docs.md)

### `template`

```
    // Logger with range on sinks
    template <typename It>
    logger(std::string name, It begin, It end)
```

[↑ Back to docs](logger_h_docs.md)

### `templated`

```

    // common implementation for after templated public api has been resolved
    template <typename... Args>
```

[↑ Back to docs](logger_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `this`

```

    // set formatting for the sinks in this logger.
    // each sink will get a separate instance of the formatter object.
```

[↑ Back to docs](logger_h_docs.md)

### `throw`

```
        catch (...) {                                                                     \
            err_handler_("Rethrowing unknown exception in ...
```

[↑ Back to docs](logger_h_docs.md)

### `time_point`

```

    void log(log_clock::time_point log_time,
             source_loc loc,
```

[↑ Back to docs](logger_h_docs.md)

### `time_type`

```
    // equivalent to
    //     set_formatter(make_unique<pattern_formatter>(pattern, time_type))
    // Note: each sink will get a new instance of a ...
```

[↑ Back to docs](logger_h_docs.md)

### `to_string_view`

```
    void log(source_loc loc, level::level_enum lvl, format_string_t<Args...> fmt, Args &&...args) {
        log_(loc, lvl, details::to_string_view(fmt...
```

[↑ Back to docs](logger_h_docs.md)

### `trace`

```
#include <spdlog/common.h>
#include <spdlog/details/backtracer.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](logger_h_docs.md)

### `traceback_enabled`

```
        bool log_enabled = should_log(lvl);
        bool traceback_enabled = tracer_.enabled();
        if (!log_enabled && !traceback_enabled) {
```

[↑ Back to docs](logger_h_docs.md)

### `tracer_`

```
        bool log_enabled = should_log(lvl);
        bool traceback_enabled = tracer_.enabled();
        if (!log_enabled && !traceback_enabled) {
```

[↑ Back to docs](logger_h_docs.md)

### `true`

```

    // return true logging is enabled for the given level.
    bool should_log(level::level_enum msg_level) const {
```

[↑ Back to docs](logger_h_docs.md)

### `type`

```
    // Logger with range on sinks
    template <typename It>
    logger(std::string name, It begin, It end)
```

[↑ Back to docs](logger_h_docs.md)

### `typename`

```
    // Logger with range on sinks
    template <typename It>
    logger(std::string name, It begin, It end)
```

[↑ Back to docs](logger_h_docs.md)


## U

### `Upon`

```
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log write the logger:
// 1. Checks if its log level is enough t...
```

[↑ Back to docs](logger_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger_h_docs.md)

### `underlying`

```
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own priv...
```

[↑ Back to docs](logger_h_docs.md)

### `unique_ptr`

```
    // each sink will get a separate instance of the formatter object.
    void set_formatter(std::unique_ptr<formatter> f);

```

[↑ Back to docs](logger_h_docs.md)

### `unknown`

```
        catch (...) {                                                                     \
            err_handler_("Rethrowing unknown exception in ...
```

[↑ Back to docs](logger_h_docs.md)

### `until`

```
    // backtrace support.
    // efficiently store all debug/trace messages in a circular buffer until needed for debugging.
    void enable_backtrace...
```

[↑ Back to docs](logger_h_docs.md)

### `use`

```
// 2. Call the underlying sinks to do the job.
// 3. Each sink use its own private copy of a formatter to format the message
// and send to its destin...
```

[↑ Back to docs](logger_h_docs.md)

### `utf8`

```
        memory_buf_t buf;
        details::os::wstr_to_utf8buf(wstring_view_t(msg.data(), msg.size()), buf);
        details::log_msg log_msg(log_time...
```

[↑ Back to docs](logger_h_docs.md)


## V

### `value`

```
    template <class T,
              typename std::enable_if<!is_convertible_to_any_format_string<const T &>::value,
                                 ...
```

[↑ Back to docs](logger_h_docs.md)

### `vector`

```
// Thread safe logger (except for set_error_handler())
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log writ...
```

[↑ Back to docs](logger_h_docs.md)

### `vformat_to`

```
#ifdef SPDLOG_USE_STD_FORMAT
            fmt_lib::vformat_to(std::back_inserter(buf), fmt, fmt_lib::make_format_args(args...));
#else
```

[↑ Back to docs](logger_h_docs.md)

### `virtual`

```

    virtual ~logger() = default;

```

[↑ Back to docs](logger_h_docs.md)

### `void`

```
    logger &operator=(logger other) SPDLOG_NOEXCEPT;
    void swap(spdlog::logger &other) SPDLOG_NOEXCEPT;

```

[↑ Back to docs](logger_h_docs.md)


## W

### `warn`

```
    template <typename... Args>
    void warn(format_string_t<Args...> fmt, Args &&...args) {
        log(level::warn, fmt, std::forward<Args>(args).....
```

[↑ Back to docs](logger_h_docs.md)

### `wbuf`

```
            // format to wmemory_buffer and convert to utf8
            wmemory_buf_t wbuf;
            fmt_lib::vformat_to(std::back_inserter(wbuf), ...
```

[↑ Back to docs](logger_h_docs.md)

### `wformat_context`

```
            fmt_lib::vformat_to(std::back_inserter(wbuf), fmt,
                                fmt_lib::make_format_args<fmt_lib::wformat_context>(arg...
```

[↑ Back to docs](logger_h_docs.md)

### `wformat_string_t`

```
    template <typename... Args>
    void log(source_loc loc, level::level_enum lvl, wformat_string_t<Args...> fmt, Args &&...args) {
        log_(loc,...
```

[↑ Back to docs](logger_h_docs.md)

### `what`

```
            if (location.filename) {                                                      \
                err_handler_(fmt_lib::format(SPDLOG_FMT_ST...
```

[↑ Back to docs](logger_h_docs.md)

### `will`

```
    // set formatting for the sinks in this logger.
    // each sink will get a separate instance of the formatter object.
    void set_formatter(std:...
```

[↑ Back to docs](logger_h_docs.md)

### `windows`

```
    #ifndef _WIN32
        #error SPDLOG_WCHAR_TO_UTF8_SUPPORT only supported on windows
    #endif
```

[↑ Back to docs](logger_h_docs.md)

### `with`

```

    // Logger with range on sinks
    template <typename It>
```

[↑ Back to docs](logger_h_docs.md)

### `wmemory_buf_t`

```
            // format to wmemory_buffer and convert to utf8
            wmemory_buf_t wbuf;
            fmt_lib::vformat_to(std::back_inserter(wbuf), ...
```

[↑ Back to docs](logger_h_docs.md)

### `wmemory_buffer`

```
        SPDLOG_TRY {
            // format to wmemory_buffer and convert to utf8
            wmemory_buf_t wbuf;
```

[↑ Back to docs](logger_h_docs.md)

### `write`

```
// Has name, log level, vector of std::shared sink pointers and formatter
// Upon each log write the logger:
// 1. Checks if its log level is enough t...
```

[↑ Back to docs](logger_h_docs.md)

### `wstr_to_utf8buf`

```
        memory_buf_t buf;
        details::os::wstr_to_utf8buf(wstring_view_t(msg.data(), msg.size()), buf);
        details::log_msg log_msg(log_time...
```

[↑ Back to docs](logger_h_docs.md)

### `wstring_view`

```

    // T cannot be statically converted to format string (including string_view/wstring_view)
    template <class T,
```

[↑ Back to docs](logger_h_docs.md)

### `wstring_view_t`

```
             level::level_enum lvl,
             wstring_view_t msg) {
        bool log_enabled = should_log(lvl);
```

[↑ Back to docs](logger_h_docs.md)


## Y

### `yes`

```
// Upon each log write the logger:
// 1. Checks if its log level is enough to log the message and if yes:
// 2. Call the underlying sinks to do the jo...
```

[↑ Back to docs](logger_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
