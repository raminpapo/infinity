# Keywords Index: syslog_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/syslog_sink.h`
**Total Keywords:** 134

---


## A

### `and`

```
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
    const std::string ident_;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `array`

```

#include <array>
#include <string>
```

[↑ Back to docs](syslog_sink_h_docs.md)


## B

### `base_sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `because`

```
private:
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `bool`

```
public:
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatt...
```

[↑ Back to docs](syslog_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `Create`

```

// Create and register a syslog logger
template <typename Factory = spdlog::synchronous_factory>
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `c_str`

```
        // set ident to be program name if empty
        ::openlog(ident_.empty() ? nullptr : ident_.c_str(), syslog_option, syslog_facility);
    }
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `call`

```
/**
 * Sink that write to syslog using the `syscall()` library call.
 */
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class syslog_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `closelog`

```

    ~syslog_sink() override { ::closelog(); }

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `const`

```

    syslog_sink(const syslog_sink &) = delete;
    syslog_sink &operator=(const syslog_sink &) = delete;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `copy`

```
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
    const std::string ident_;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `create`

```
                                                bool enable_formatting = false) {
    return Factory::template create<sinks::syslog_sink_mt>(logger_na...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `critical`

```
                          /* spdlog::level::err        */ LOG_ERR,
                          /* spdlog::level::critical   */ LOG_CRIT,
               ...
```

[↑ Back to docs](syslog_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `data`

```
            base_sink<Mutex>::formatter_->format(msg, formatted);
            payload = string_view_t(formatted.data(), formatted.size());
        } e...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `debug`

```
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spdlog::level::debug      */ LOG_DEBUG,
            ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `delete`

```

    syslog_sink(const syslog_sink &) = delete;
    syslog_sink &operator=(const syslog_sink &) = delete;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `details`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](syslog_sink_h_docs.md)


## E

### `else`

```
            payload = string_view_t(formatted.data(), formatted.size());
        } else {
            payload = msg.payload;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `empty`

```
          ident_{std::move(ident)} {
        // set ident to be program name if empty
        ::openlog(ident_.empty() ? nullptr : ident_.c_str(), sys...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `enable_formatting`

```
public:
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatt...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `enable_formatting_`

```
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatting},
  ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `err`

```
                          /* spdlog::level::warn       */ LOG_WARNING,
                          /* spdlog::level::err        */ LOG_ERR,
            ...
```

[↑ Back to docs](syslog_sink_h_docs.md)


## F

### `Factory`

```
// Create and register a syslog logger
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> syslog_logger_mt(const...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `false`

```
    void flush_() override {}
    bool enable_formatting_ = false;

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `flush_`

```

    void flush_() override {}
    bool enable_formatting_ = false;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `format`

```
public:
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatt...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `formatted`

```
        string_view_t payload;
        memory_buf_t formatted;
        if (enable_formatting_) {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `formatter_`

```
        if (enable_formatting_) {
            base_sink<Mutex>::formatter_->format(msg, formatted);
            payload = string_view_t(formatted.data...
```

[↑ Back to docs](syslog_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](syslog_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)


## I

### `ident`

```
public:
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatt...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `ident_`

```
                          /* spdlog::level::off        */ LOG_INFO}},
          ident_{std::move(ident)} {
        // set ident to be program name if ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `include`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `info`

```
                          /* spdlog::level::debug      */ LOG_DEBUG,
                          /* spdlog::level::info       */ LOG_INFO,
             ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> syslog_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `int`

```
public:
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatt...
```

[↑ Back to docs](syslog_sink_h_docs.md)


## L

### `LOG_CRIT`

```
                          /* spdlog::level::err        */ LOG_ERR,
                          /* spdlog::level::critical   */ LOG_CRIT,
               ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `LOG_DEBUG`

```
        : enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `LOG_ERR`

```
                          /* spdlog::level::warn       */ LOG_WARNING,
                          /* spdlog::level::err        */ LOG_ERR,
            ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `LOG_INFO`

```
                          /* spdlog::level::debug      */ LOG_DEBUG,
                          /* spdlog::level::info       */ LOG_INFO,
             ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `LOG_USER`

```
                                                int syslog_option = 0,
                                                int syslog_facility = LOG_USER,...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `LOG_WARNING`

```
                          /* spdlog::level::info       */ LOG_INFO,
                          /* spdlog::level::warn       */ LOG_WARNING,
           ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `length`

```

        size_t length = payload.size();
        // limit to max int
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `level`

```
        : enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `levels_array`

```
    virtual int syslog_prio_from_level(const details::log_msg &msg) const {
        return syslog_levels_.at(static_cast<levels_array::size_type>(msg....
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `library`

```
/**
 * Sink that write to syslog using the `syscall()` library call.
 */
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `limit`

```
        size_t length = payload.size();
        // limit to max int
        if (length > static_cast<size_t>(std::numeric_limits<int>::max())) {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        string_view_t payload;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `logger`

```

// Create and register a syslog logger
template <typename Factory = spdlog::synchronous_factory>
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> syslog_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](syslog_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex>
class syslog_sink : public base_sink<Mutex> {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `man`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `maps`

```
    //
    // Simply maps spdlog's log level to syslog priority level.
    //
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `max`

```
        size_t length = payload.size();
        // limit to max int
        if (length > static_cast<size_t>(std::numeric_limits<int>::max())) {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `memory_buf_t`

```
        string_view_t payload;
        memory_buf_t formatted;
        if (enable_formatting_) {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `might`

```
private:
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `move`

```
                          /* spdlog::level::off        */ LOG_INFO}},
          ident_{std::move(ident)} {
        // set ident to be program name if ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        string_view_t payload;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `must`

```
private:
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](syslog_sink_h_docs.md)


## N

### `name`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `not`

```
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
    const std::string ident_;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `null_mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `nullptr`

```
        // set ident to be program name if empty
        ::openlog(ident_.empty() ? nullptr : ident_.c_str(), syslog_option, syslog_facility);
    }
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `numeric_limits`

```
        // limit to max int
        if (length > static_cast<size_t>(std::numeric_limits<int>::max())) {
            length = static_cast<size_t>(std:...
```

[↑ Back to docs](syslog_sink_h_docs.md)


## O

### `off`

```
                          /* spdlog::level::critical   */ LOG_CRIT,
                          /* spdlog::level::off        */ LOG_INFO}},
          id...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `openlog`

```
        // set ident to be program name if empty
        ::openlog(ident_.empty() ? nullptr : ident_.c_str(), syslog_option, syslog_facility);
    }
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `operator`

```
    syslog_sink(const syslog_sink &) = delete;
    syslog_sink &operator=(const syslog_sink &) = delete;

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `override`

```

    ~syslog_sink() override { ::closelog(); }

```

[↑ Back to docs](syslog_sink_h_docs.md)


## P

### `payload`

```
    void sink_it_(const details::log_msg &msg) override {
        string_view_t payload;
        memory_buf_t formatted;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `pointer`

```
private:
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `priority`

```
    //
    // Simply maps spdlog's log level to syslog priority level.
    //
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `private`

```

private:
    // must store the ident because the man says openlog might use the pointer as
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `program`

```
          ident_{std::move(ident)} {
        // set ident to be program name if empty
        ::openlog(ident_.empty() ? nullptr : ident_.c_str(), sys...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class syslog_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](syslog_sink_h_docs.md)


## R

### `register`

```

// Create and register a syslog logger
template <typename Factory = spdlog::synchronous_factory>
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `return`

```
    virtual int syslog_prio_from_level(const details::log_msg &msg) const {
        return syslog_levels_.at(static_cast<levels_array::size_type>(msg....
```

[↑ Back to docs](syslog_sink_h_docs.md)


## S

### `Simply`

```
    //
    // Simply maps spdlog's log level to syslog priority level.
    //
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `Sink`

```
/**
 * Sink that write to syslog using the `syscall()` library call.
 */
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `says`

```
private:
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `set`

```
          ident_{std::move(ident)} {
        // set ident to be program name if empty
        ::openlog(ident_.empty() ? nullptr : ident_.c_str(), sys...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> syslog_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        string_view_t payload;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `size`

```
            base_sink<Mutex>::formatter_->format(msg, formatted);
            payload = string_view_t(formatted.data(), formatted.size());
        } e...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `size_t`

```

        size_t length = payload.size();
        // limit to max int
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `size_type`

```
    virtual int syslog_prio_from_level(const details::log_msg &msg) const {
        return syslog_levels_.at(static_cast<levels_array::size_type>(msg....
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `static_cast`

```
        // limit to max int
        if (length > static_cast<size_t>(std::numeric_limits<int>::max())) {
            length = static_cast<size_t>(std:...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `std`

```
public:
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatt...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `store`

```
private:
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `string`

```
#include <array>
#include <string>
#include <syslog.h>
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `string_view_t`

```
    void sink_it_(const details::log_msg &msg) override {
        string_view_t payload;
        memory_buf_t formatted;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syscall`

```
/**
 * Sink that write to syslog using the `syscall()` library call.
 */
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog`

```
#include <string>
#include <syslog.h>

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_facility`

```
public:
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatt...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_ident`

```
inline std::shared_ptr<logger> syslog_logger_mt(const std::string &logger_name,
                                                const std::string &sys...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_levels_`

```
        : enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> syslog_logger_mt(const std::string &logger_name,
            ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> syslog_logger_st(const std::string &logger_name,
            ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_option`

```
public:
    syslog_sink(std::string ident, int syslog_option, int syslog_facility, bool enable_formatting)
        : enable_formatting_{enable_formatt...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_prio_from_level`

```

        ::syslog(syslog_prio_from_level(msg), "%.*s", static_cast<int>(length), payload.data());
    }
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_sink`

```
template <typename Mutex>
class syslog_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_sink_mt`

```

using syslog_sink_mt = syslog_sink<std::mutex>;
using syslog_sink_st = syslog_sink<details::null_mutex>;
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `syslog_sink_st`

```
using syslog_sink_mt = syslog_sink<std::mutex>;
using syslog_sink_st = syslog_sink<details::null_mutex>;
}  // namespace sinks
```

[↑ Back to docs](syslog_sink_h_docs.md)


## T

### `template`

```
 */
template <typename Mutex>
class syslog_sink : public base_sink<Mutex> {
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `that`

```
/**
 * Sink that write to syslog using the `syscall()` library call.
 */
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `trace`

```
        : enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex>
class syslog_sink : public base_sink<Mutex> {
```

[↑ Back to docs](syslog_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](syslog_sink_h_docs.md)

### `use`

```
private:
    // must store the ident because the man says openlog might use the pointer as
    // is and not a string copy
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `using`

```
/**
 * Sink that write to syslog using the `syscall()` library call.
 */
```

[↑ Back to docs](syslog_sink_h_docs.md)


## V

### `virtual`

```
    //
    virtual int syslog_prio_from_level(const details::log_msg &msg) const {
        return syslog_levels_.at(static_cast<levels_array::size_typ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        string_view_t payload;
```

[↑ Back to docs](syslog_sink_h_docs.md)


## W

### `warn`

```
                          /* spdlog::level::info       */ LOG_INFO,
                          /* spdlog::level::warn       */ LOG_WARNING,
           ...
```

[↑ Back to docs](syslog_sink_h_docs.md)

### `write`

```
/**
 * Sink that write to syslog using the `syscall()` library call.
 */
```

[↑ Back to docs](syslog_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
