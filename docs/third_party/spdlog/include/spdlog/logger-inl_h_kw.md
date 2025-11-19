# Keywords Index: logger-inl.h

**Source:** `third_party/spdlog/include/spdlog/logger-inl.h`
**Total Keywords:** 182

---


## A

### `all`

```

// create new backtrace sink and move to it all our child sinks
SPDLOG_INLINE void logger::enable_backtrace(size_t n_messages) { tracer_.enable(n_mes...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `and`

```
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_handler_(other.custom_err_handler_),
      tracer_(other.trac...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `auto`

```
    // swap level_
    auto other_level = other.level_.load();
    auto my_level = level_.exchange(other_level);
```

[↑ Back to docs](logger-inl_h_docs.md)


## B

### `Backtrace`

```
        sink_it_(
            log_msg{name(), level::info, "****************** Backtrace Start ******************"});
        tracer_.foreach_pop([thi...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `backtrace`

```

#include <spdlog/details/backtracer.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `backtracer`

```

#include <spdlog/details/backtracer.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `begin`

```
SPDLOG_INLINE void logger::set_formatter(std::unique_ptr<formatter> f) {
    for (auto it = sinks_.begin(); it != sinks_.end(); ++it) {
        if (st...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `bool`

```
SPDLOG_INLINE void logger::log_it_(const spdlog::details::log_msg &log_msg,
                                   bool log_enabled,
                     ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `break`

```
            (*it)->set_formatter(std::move(f));
            break;  // to prevent clang-tidy warning
        } else {
```

[↑ Back to docs](logger-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `c_str`

```
#if defined(USING_R) && defined(R_R_H)  // if in R environment
        REprintf("[*** LOG ERROR #%04zu ***] [%s] [%s] %s\n", err_counter, date_buf, na...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `can`

```
        if (std::next(it) == sinks_.end()) {
            // last element - we can be move it.
            (*it)->set_formatter(std::move(f));
```

[↑ Back to docs](logger-inl_h_docs.md)

### `char`

```
        auto tm_time = details::os::localtime(system_clock::to_time_t(now));
        char date_buf[64];
        std::strftime(date_buf, sizeof(date_bu...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `child`

```

// create new backtrace sink and move to it all our child sinks
SPDLOG_INLINE void logger::enable_backtrace(size_t n_messages) { tracer_.enable(n_mes...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `chrono`

```
    } else {
        using std::chrono::system_clock;
        static std::mutex mutex;
```

[↑ Back to docs](logger-inl_h_docs.md)

### `clang`

```
            (*it)->set_formatter(std::move(f));
            break;  // to prevent clang-tidy warning
        } else {
```

[↑ Back to docs](logger-inl_h_docs.md)

### `clone`

```
        } else {
            (*it)->set_formatter(f->clone());
        }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `cloned`

```
SPDLOG_INLINE std::shared_ptr<logger> logger::clone(std::string logger_name) {
    auto cloned = std::make_shared<logger>(*this);
    cloned->name_ = ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `configuration`

```

// create new logger with same sinks and configuration.
SPDLOG_INLINE std::shared_ptr<logger> logger::clone(std::string logger_name) {
```

[↑ Back to docs](logger-inl_h_docs.md)

### `const`

```
// public methods
SPDLOG_INLINE logger::logger(const logger &other)
    : name_(other.name_),
```

[↑ Back to docs](logger-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `create`

```

// create new backtrace sink and move to it all our child sinks
SPDLOG_INLINE void logger::enable_backtrace(size_t n_messages) { tracer_.enable(n_mes...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `cstdio`

```

#include <cstdio>

```

[↑ Back to docs](logger-inl_h_docs.md)

### `custom_err_handler_`

```
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_handler_(other.custom_err_handler_),
      tracer_(other.trac...
```

[↑ Back to docs](logger-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `date_buf`

```
        auto tm_time = details::os::localtime(system_clock::to_time_t(now));
        char date_buf[64];
        std::strftime(date_buf, sizeof(date_bu...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `defined`

```
        std::strftime(date_buf, sizeof(date_buf), "%Y-%m-%d %H:%M:%S", &tm_time);
#if defined(USING_R) && defined(R_R_H)  // if in R environment
     ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `delete`

```

// restore orig sinks and level and delete the backtrace sink
SPDLOG_INLINE void logger::disable_backtrace() { tracer_.disable(); }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `details`

```

#include <spdlog/details/backtracer.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `disable`

```
// restore orig sinks and level and delete the backtrace sink
SPDLOG_INLINE void logger::disable_backtrace() { tracer_.disable(); }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `disable_backtrace`

```
// restore orig sinks and level and delete the backtrace sink
SPDLOG_INLINE void logger::disable_backtrace() { tracer_.disable(); }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `dump_backtrace`

```

SPDLOG_INLINE void logger::dump_backtrace() { dump_backtrace_(); }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `dump_backtrace_`

```

SPDLOG_INLINE void logger::dump_backtrace() { dump_backtrace_(); }

```

[↑ Back to docs](logger-inl_h_docs.md)


## E

### `ERROR`

```
#if defined(USING_R) && defined(R_R_H)  // if in R environment
        REprintf("[*** LOG ERROR #%04zu ***] [%s] [%s] %s\n", err_counter, date_buf, na...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `End`

```
        sink_it_(
            log_msg{name(), level::info, "****************** Backtrace End ********************"});
    }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `each`

```
// set formatting for the sinks in this logger.
// each sink will get a separate instance of the formatter object.
SPDLOG_INLINE void logger::set_form...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `element`

```
        if (std::next(it) == sinks_.end()) {
            // last element - we can be move it.
            (*it)->set_formatter(std::move(f));
```

[↑ Back to docs](logger-inl_h_docs.md)

### `else`

```
            break;  // to prevent clang-tidy warning
        } else {
            (*it)->set_formatter(f->clone());
```

[↑ Back to docs](logger-inl_h_docs.md)

### `empty`

```
    using details::log_msg;
    if (tracer_.enabled() && !tracer_.empty()) {
        sink_it_(
```

[↑ Back to docs](logger-inl_h_docs.md)

### `enable`

```
// create new backtrace sink and move to it all our child sinks
SPDLOG_INLINE void logger::enable_backtrace(size_t n_messages) { tracer_.enable(n_mess...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `enable_backtrace`

```
// create new backtrace sink and move to it all our child sinks
SPDLOG_INLINE void logger::enable_backtrace(size_t n_messages) { tracer_.enable(n_mess...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `enabled`

```
SPDLOG_INLINE void logger::log_it_(const spdlog::details::log_msg &log_msg,
                                   bool log_enabled,
                     ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `end`

```
    #include <spdlog/logger.h>
#endif

```

[↑ Back to docs](logger-inl_h_docs.md)

### `endif`

```
    #include <spdlog/logger.h>
#endif

```

[↑ Back to docs](logger-inl_h_docs.md)

### `environment`

```
        std::strftime(date_buf, sizeof(date_buf), "%Y-%m-%d %H:%M:%S", &tm_time);
#if defined(USING_R) && defined(R_R_H)  // if in R environment
     ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `err_counter`

```
        static std::chrono::system_clock::time_point last_report_time;
        static size_t err_counter = 0;
        std::lock_guard<std::mutex> lk{m...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `err_handler`

```
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_handler_(other.custom_err_handler_),
      tracer_(other.trac...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `err_handler_`

```
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_handler_(other.custom_err_handler_),
      tracer_(other.trac...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `error`

```

// error handler
SPDLOG_INLINE void logger::set_error_handler(err_handler handler) {
```

[↑ Back to docs](logger-inl_h_docs.md)

### `exchange`

```
    auto other_level = other.level_.load();
    auto my_level = level_.exchange(other_level);
    other.level_.store(my_level);
```

[↑ Back to docs](logger-inl_h_docs.md)


## F

### `flush`

```
      level_(other.level_.load(std::memory_order_relaxed)),
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_h...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `flush_`

```
      level_(other.level_.load(std::memory_order_relaxed)),
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_h...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `flush_level`

```
      level_(other.level_.load(std::memory_order_relaxed)),
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_h...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `flush_level_`

```
      level_(other.level_.load(std::memory_order_relaxed)),
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_h...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `flush_on`

```

SPDLOG_INLINE void logger::flush_on(level::level_enum log_level) { flush_level_.store(log_level); }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `for`

```
#include <spdlog/details/backtracer.h>
#include <spdlog/pattern_formatter.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `foreach_pop`

```
            log_msg{name(), level::info, "****************** Backtrace Start ******************"});
        tracer_.foreach_pop([this](const log_msg &...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `formatter`

```
#include <spdlog/details/backtracer.h>
#include <spdlog/pattern_formatter.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `formatting`

```

// set formatting for the sinks in this logger.
// each sink will get a separate instance of the formatter object.
```

[↑ Back to docs](logger-inl_h_docs.md)

### `fprintf`

```
#else
        std::fprintf(stderr, "[*** LOG ERROR #%04zu ***] [%s] [%s] %s\n", err_counter, date_buf,
                     name().c_str(), msg.c_str(...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `functions`

```

// flush functions
SPDLOG_INLINE void logger::flush() { flush_(); }
```

[↑ Back to docs](logger-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `get`

```
// set formatting for the sinks in this logger.
// each sink will get a separate instance of the formatter object.
SPDLOG_INLINE void logger::set_form...
```

[↑ Back to docs](logger-inl_h_docs.md)


## H

### `handler`

```
      flush_level_(other.flush_level_.load(std::memory_order_relaxed)),
      custom_err_handler_(other.custom_err_handler_),
      tracer_(other.trac...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/logger.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/logger.h>
#endif
```

[↑ Back to docs](logger-inl_h_docs.md)

### `info`

```
        sink_it_(
            log_msg{name(), level::info, "****************** Backtrace Start ******************"});
        tracer_.foreach_pop([thi...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `instance`

```
// set formatting for the sinks in this logger.
// each sink will get a separate instance of the formatter object.
SPDLOG_INLINE void logger::set_form...
```

[↑ Back to docs](logger-inl_h_docs.md)


## L

### `LOG`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/logger.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `last`

```
        if (std::next(it) == sinks_.end()) {
            // last element - we can be move it.
            (*it)->set_formatter(std::move(f));
```

[↑ Back to docs](logger-inl_h_docs.md)

### `last_report_time`

```
        static std::mutex mutex;
        static std::chrono::system_clock::time_point last_report_time;
        static size_t err_counter = 0;
```

[↑ Back to docs](logger-inl_h_docs.md)

### `level`

```
      sinks_(other.sinks_),
      level_(other.level_.load(std::memory_order_relaxed)),
      flush_level_(other.flush_level_.load(std::memory_order_r...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `level_`

```
      sinks_(other.sinks_),
      level_(other.level_.load(std::memory_order_relaxed)),
      flush_level_(other.flush_level_.load(std::memory_order_r...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `level_enum`

```

SPDLOG_INLINE void logger::set_level(level::level_enum log_level) { level_.store(log_level); }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `load`

```
      sinks_(other.sinks_),
      level_(other.level_.load(std::memory_order_relaxed)),
      flush_level_(other.flush_level_.load(std::memory_order_r...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `localtime`

```
        last_report_time = now;
        auto tm_time = details::os::localtime(system_clock::to_time_t(now));
        char date_buf[64];
```

[↑ Back to docs](logger-inl_h_docs.md)

### `lock_guard`

```
        static size_t err_counter = 0;
        std::lock_guard<std::mutex> lk{mutex};
        auto now = system_clock::now();
```

[↑ Back to docs](logger-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `log_enabled`

```
SPDLOG_INLINE void logger::log_it_(const spdlog::details::log_msg &log_msg,
                                   bool log_enabled,
                     ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `log_it_`

```
// protected methods
SPDLOG_INLINE void logger::log_it_(const spdlog::details::log_msg &log_msg,
                                   bool log_enabled,
```

[↑ Back to docs](logger-inl_h_docs.md)

### `log_level`

```

SPDLOG_INLINE void logger::set_level(level::level_enum log_level) { level_.store(log_level); }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `log_msg`

```
// protected methods
SPDLOG_INLINE void logger::log_it_(const spdlog::details::log_msg &log_msg,
                                   bool log_enabled,
```

[↑ Back to docs](logger-inl_h_docs.md)

### `logger`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/logger.h>
#endif
```

[↑ Back to docs](logger-inl_h_docs.md)

### `logger_name`

```
// create new logger with same sinks and configuration.
SPDLOG_INLINE std::shared_ptr<logger> logger::clone(std::string logger_name) {
    auto cloned...
```

[↑ Back to docs](logger-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `make_shared`

```
SPDLOG_INLINE std::shared_ptr<logger> logger::clone(std::string logger_name) {
    auto cloned = std::make_shared<logger>(*this);
    cloned->name_ = ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `make_unique`

```
SPDLOG_INLINE void logger::set_pattern(std::string pattern, pattern_time_type time_type) {
    auto new_formatter = details::make_unique<pattern_forma...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `memory_order_relaxed`

```
      sinks_(other.sinks_),
      level_(other.level_.load(std::memory_order_relaxed)),
      flush_level_(other.flush_level_.load(std::memory_order_r...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `methods`

```

// public methods
SPDLOG_INLINE logger::logger(const logger &other)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `move`

```
SPDLOG_INLINE logger::logger(logger &&other) SPDLOG_NOEXCEPT
    : name_(std::move(other.name_)),
      sinks_(std::move(other.sinks_)),
```

[↑ Back to docs](logger-inl_h_docs.md)

### `msg`

```
// protected methods
SPDLOG_INLINE void logger::log_it_(const spdlog::details::log_msg &log_msg,
                                   bool log_enabled,
```

[↑ Back to docs](logger-inl_h_docs.md)

### `mutex`

```
        using std::chrono::system_clock;
        static std::mutex mutex;
        static std::chrono::system_clock::time_point last_report_time;
```

[↑ Back to docs](logger-inl_h_docs.md)

### `my_level`

```
    auto other_level = other.level_.load();
    auto my_level = level_.exchange(other_level);
    other.level_.store(my_level);
```

[↑ Back to docs](logger-inl_h_docs.md)


## N

### `n_messages`

```
// create new backtrace sink and move to it all our child sinks
SPDLOG_INLINE void logger::enable_backtrace(size_t n_messages) { tracer_.enable(n_mess...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `name`

```

namespace spdlog {

```

[↑ Back to docs](logger-inl_h_docs.md)

### `name_`

```
SPDLOG_INLINE logger::logger(const logger &other)
    : name_(other.name_),
      sinks_(other.sinks_),
```

[↑ Back to docs](logger-inl_h_docs.md)

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](logger-inl_h_docs.md)

### `new`

```
SPDLOG_INLINE void logger::set_pattern(std::string pattern, pattern_time_type time_type) {
    auto new_formatter = details::make_unique<pattern_forma...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `new_formatter`

```
SPDLOG_INLINE void logger::set_pattern(std::string pattern, pattern_time_type time_type) {
    auto new_formatter = details::make_unique<pattern_forma...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `next`

```
    for (auto it = sinks_.begin(); it != sinks_.end(); ++it) {
        if (std::next(it) == sinks_.end()) {
            // last element - we can be mo...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `now`

```
        std::lock_guard<std::mutex> lk{mutex};
        auto now = system_clock::now();
        err_counter++;
```

[↑ Back to docs](logger-inl_h_docs.md)


## O

### `object`

```
// set formatting for the sinks in this logger.
// each sink will get a separate instance of the formatter object.
SPDLOG_INLINE void logger::set_form...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `off`

```
    auto flush_level = flush_level_.load(std::memory_order_relaxed);
    return (msg.level >= flush_level) && (msg.level != level::off);
}
```

[↑ Back to docs](logger-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](logger-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `operator`

```

SPDLOG_INLINE logger &logger::operator=(logger other) SPDLOG_NOEXCEPT {
    this->swap(other);
```

[↑ Back to docs](logger-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `orig`

```

// restore orig sinks and level and delete the backtrace sink
SPDLOG_INLINE void logger::disable_backtrace() { tracer_.disable(); }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `other`

```
// public methods
SPDLOG_INLINE logger::logger(const logger &other)
    : name_(other.name_),
```

[↑ Back to docs](logger-inl_h_docs.md)

### `other_level`

```
    // swap level_
    auto other_level = other.level_.load();
    auto my_level = level_.exchange(other_level);
```

[↑ Back to docs](logger-inl_h_docs.md)

### `our`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)


## P

### `pattern`

```
#include <spdlog/details/backtracer.h>
#include <spdlog/pattern_formatter.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `pattern_formatter`

```
#include <spdlog/details/backtracer.h>
#include <spdlog/pattern_formatter.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `pattern_time_type`

```

SPDLOG_INLINE void logger::set_pattern(std::string pattern, pattern_time_type time_type) {
    auto new_formatter = details::make_unique<pattern_form...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](logger-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `prevent`

```
            (*it)->set_formatter(std::move(f));
            break;  // to prevent clang-tidy warning
        } else {
```

[↑ Back to docs](logger-inl_h_docs.md)

### `protected`

```

// protected methods
SPDLOG_INLINE void logger::log_it_(const spdlog::details::log_msg &log_msg,
```

[↑ Back to docs](logger-inl_h_docs.md)

### `public`

```

// public methods
SPDLOG_INLINE logger::logger(const logger &other)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `push_back`

```
    if (traceback_enabled) {
        tracer_.push_back(log_msg);
    }
```

[↑ Back to docs](logger-inl_h_docs.md)


## R

### `REprintf`

```
#if defined(USING_R) && defined(R_R_H)  // if in R environment
        REprintf("[*** LOG ERROR #%04zu ***] [%s] [%s] %s\n", err_counter, date_buf, na...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `R_R_H`

```
        std::strftime(date_buf, sizeof(date_buf), "%Y-%m-%d %H:%M:%S", &tm_time);
#if defined(USING_R) && defined(R_R_H)  // if in R environment
     ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `restore`

```

// restore orig sinks and level and delete the backtrace sink
SPDLOG_INLINE void logger::disable_backtrace() { tracer_.disable(); }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `return`

```
    this->swap(other);
    return *this;
}
```

[↑ Back to docs](logger-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/logger.h>
```

[↑ Back to docs](logger-inl_h_docs.md)

### `SPDLOG_INLINE`

```
// public methods
SPDLOG_INLINE logger::logger(const logger &other)
    : name_(other.name_),
```

[↑ Back to docs](logger-inl_h_docs.md)

### `SPDLOG_LOGGER_CATCH`

```
            SPDLOG_TRY { sink->log(msg); }
            SPDLOG_LOGGER_CATCH(msg.source)
        }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `SPDLOG_NOEXCEPT`

```

SPDLOG_INLINE logger::logger(logger &&other) SPDLOG_NOEXCEPT
    : name_(std::move(other.name_)),
```

[↑ Back to docs](logger-inl_h_docs.md)

### `SPDLOG_TRY`

```
        if (sink->should_log(msg.level)) {
            SPDLOG_TRY { sink->log(msg); }
            SPDLOG_LOGGER_CATCH(msg.source)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `Start`

```
        sink_it_(
            log_msg{name(), level::info, "****************** Backtrace Start ******************"});
        tracer_.foreach_pop([thi...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `same`

```

// create new logger with same sinks and configuration.
SPDLOG_INLINE std::shared_ptr<logger> logger::clone(std::string logger_name) {
```

[↑ Back to docs](logger-inl_h_docs.md)

### `seconds`

```
        err_counter++;
        if (now - last_report_time < std::chrono::seconds(1)) {
            return;
```

[↑ Back to docs](logger-inl_h_docs.md)

### `separate`

```
// set formatting for the sinks in this logger.
// each sink will get a separate instance of the formatter object.
SPDLOG_INLINE void logger::set_form...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `set`

```

SPDLOG_INLINE void logger::set_level(level::level_enum log_level) { level_.store(log_level); }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `set_error_handler`

```
// error handler
SPDLOG_INLINE void logger::set_error_handler(err_handler handler) {
    custom_err_handler_ = std::move(handler);
```

[↑ Back to docs](logger-inl_h_docs.md)

### `set_formatter`

```
// each sink will get a separate instance of the formatter object.
SPDLOG_INLINE void logger::set_formatter(std::unique_ptr<formatter> f) {
    for (a...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `set_level`

```

SPDLOG_INLINE void logger::set_level(level::level_enum log_level) { level_.store(log_level); }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `set_pattern`

```

SPDLOG_INLINE void logger::set_pattern(std::string pattern, pattern_time_type time_type) {
    auto new_formatter = details::make_unique<pattern_form...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `shared_ptr`

```
// create new logger with same sinks and configuration.
SPDLOG_INLINE std::shared_ptr<logger> logger::clone(std::string logger_name) {
    auto cloned...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `should_flush_`

```

    if (should_flush_(msg)) {
        flush_();
```

[↑ Back to docs](logger-inl_h_docs.md)

### `should_log`

```
    for (auto &sink : sinks_) {
        if (sink->should_log(msg.level)) {
            SPDLOG_TRY { sink->log(msg); }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `sink`

```
#include <spdlog/pattern_formatter.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](logger-inl_h_docs.md)

### `sink_it_`

```
    if (log_enabled) {
        sink_it_(log_msg);
    }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `sink_ptr`

```
// sinks
SPDLOG_INLINE const std::vector<sink_ptr> &logger::sinks() const { return sinks_; }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `sinks`

```
#include <spdlog/pattern_formatter.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](logger-inl_h_docs.md)

### `sinks_`

```
    : name_(other.name_),
      sinks_(other.sinks_),
      level_(other.level_.load(std::memory_order_relaxed)),
```

[↑ Back to docs](logger-inl_h_docs.md)

### `size_t`

```
// create new backtrace sink and move to it all our child sinks
SPDLOG_INLINE void logger::enable_backtrace(size_t n_messages) { tracer_.enable(n_mess...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `sizeof`

```
        char date_buf[64];
        std::strftime(date_buf, sizeof(date_buf), "%Y-%m-%d %H:%M:%S", &tm_time);
#if defined(USING_R) && defined(R_R_H)  /...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `source`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `source_loc`

```
        SPDLOG_TRY { sink->flush(); }
        SPDLOG_LOGGER_CATCH(source_loc())
    }
```

[↑ Back to docs](logger-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](logger-inl_h_docs.md)

### `static`

```
SPDLOG_INLINE level::level_enum logger::level() const {
    return static_cast<level::level_enum>(level_.load(std::memory_order_relaxed));
}
```

[↑ Back to docs](logger-inl_h_docs.md)

### `static_cast`

```
SPDLOG_INLINE level::level_enum logger::level() const {
    return static_cast<level::level_enum>(level_.load(std::memory_order_relaxed));
}
```

[↑ Back to docs](logger-inl_h_docs.md)

### `std`

```

#include <cstdio>

```

[↑ Back to docs](logger-inl_h_docs.md)

### `stderr`

```
#else
        std::fprintf(stderr, "[*** LOG ERROR #%04zu ***] [%s] [%s] %s\n", err_counter, date_buf,
                     name().c_str(), msg.c_str(...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `store`

```
    auto my_level = level_.exchange(other_level);
    other.level_.store(my_level);

```

[↑ Back to docs](logger-inl_h_docs.md)

### `strftime`

```
        char date_buf[64];
        std::strftime(date_buf, sizeof(date_buf), "%Y-%m-%d %H:%M:%S", &tm_time);
#if defined(USING_R) && defined(R_R_H)  /...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `string`

```

SPDLOG_INLINE const std::string &logger::name() const { return name_; }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `swap`

```
SPDLOG_INLINE logger &logger::operator=(logger other) SPDLOG_NOEXCEPT {
    this->swap(other);
    return *this;
```

[↑ Back to docs](logger-inl_h_docs.md)

### `system_clock`

```
    } else {
        using std::chrono::system_clock;
        static std::mutex mutex;
```

[↑ Back to docs](logger-inl_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `this`

```
SPDLOG_INLINE logger &logger::operator=(logger other) SPDLOG_NOEXCEPT {
    this->swap(other);
    return *this;
```

[↑ Back to docs](logger-inl_h_docs.md)

### `tidy`

```
            (*it)->set_formatter(std::move(f));
            break;  // to prevent clang-tidy warning
        } else {
```

[↑ Back to docs](logger-inl_h_docs.md)

### `time_point`

```
        static std::mutex mutex;
        static std::chrono::system_clock::time_point last_report_time;
        static size_t err_counter = 0;
```

[↑ Back to docs](logger-inl_h_docs.md)

### `time_type`

```

SPDLOG_INLINE void logger::set_pattern(std::string pattern, pattern_time_type time_type) {
    auto new_formatter = details::make_unique<pattern_form...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `tm_time`

```
        last_report_time = now;
        auto tm_time = details::os::localtime(system_clock::to_time_t(now));
        char date_buf[64];
```

[↑ Back to docs](logger-inl_h_docs.md)

### `to_time_t`

```
        last_report_time = now;
        auto tm_time = details::os::localtime(system_clock::to_time_t(now));
        char date_buf[64];
```

[↑ Back to docs](logger-inl_h_docs.md)

### `traceback_enabled`

```
                                   bool log_enabled,
                                   bool traceback_enabled) {
    if (log_enabled) {
```

[↑ Back to docs](logger-inl_h_docs.md)

### `tracer_`

```
      custom_err_handler_(other.custom_err_handler_),
      tracer_(other.tracer_) {}

```

[↑ Back to docs](logger-inl_h_docs.md)


## U

### `USING_R`

```
        std::strftime(date_buf, sizeof(date_buf), "%Y-%m-%d %H:%M:%S", &tm_time);
#if defined(USING_R) && defined(R_R_H)  // if in R environment
     ...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](logger-inl_h_docs.md)

### `unique_ptr`

```
// each sink will get a separate instance of the formatter object.
SPDLOG_INLINE void logger::set_formatter(std::unique_ptr<formatter> f) {
    for (a...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `using`

```
SPDLOG_INLINE void logger::dump_backtrace_() {
    using details::log_msg;
    if (tracer_.enabled() && !tracer_.empty()) {
```

[↑ Back to docs](logger-inl_h_docs.md)


## V

### `vector`

```
// sinks
SPDLOG_INLINE const std::vector<sink_ptr> &logger::sinks() const { return sinks_; }

```

[↑ Back to docs](logger-inl_h_docs.md)

### `void`

```

SPDLOG_INLINE void logger::swap(spdlog::logger &other) SPDLOG_NOEXCEPT {
    name_.swap(other.name_);
```

[↑ Back to docs](logger-inl_h_docs.md)


## W

### `warning`

```
            (*it)->set_formatter(std::move(f));
            break;  // to prevent clang-tidy warning
        } else {
```

[↑ Back to docs](logger-inl_h_docs.md)

### `will`

```
// set formatting for the sinks in this logger.
// each sink will get a separate instance of the formatter object.
SPDLOG_INLINE void logger::set_form...
```

[↑ Back to docs](logger-inl_h_docs.md)

### `with`

```

// create new logger with same sinks and configuration.
SPDLOG_INLINE std::shared_ptr<logger> logger::clone(std::string logger_name) {
```

[↑ Back to docs](logger-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
