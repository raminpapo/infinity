# Keywords Index: systemd_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/systemd_sink.h`
**Total Keywords:** 143

---


## A

### `Alexander`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `and`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `array`

```

#include <array>
#ifndef SD_JOURNAL_SUPPRESS_LOCATION
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `available`

```

        // Do not send source location if not available
        if (msg.source.empty()) {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `avoid`

```
        if (msg.source.empty()) {
            // Note: function call inside '()' to avoid macro expansion
            err = (sd_journal_send)("MESSAGE...
```

[↑ Back to docs](systemd_sink_h_docs.md)


## B

### `base_sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `bool`

```
public:
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
```

[↑ Back to docs](systemd_sink_h_docs.md)


## C

### `CODE_FILE`

```
                                    static_cast<int>(syslog_identifier.size()),
                                    syslog_identifier.data(), "CODE_FI...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `CODE_FUNC`

```
                                    syslog_identifier.data(), "CODE_FILE=%s", msg.source.filename,
                                    "CODE_LINE=%d",...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `CODE_LINE`

```
                                    syslog_identifier.data(), "CODE_FILE=%s", msg.source.filename,
                                    "CODE_LINE=%d",...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `Copyright`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `Create`

```

// Create and register a syslog logger
template <typename Factory = spdlog::synchronous_factory>
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `call`

```
/**
 * Sink that write to systemd journal using the `sd_journal_send()` library call.
 */
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class systemd_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `com`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `const`

```

    systemd_sink(const systemd_sink &) = delete;
    systemd_sink &operator=(const systemd_sink &) = delete;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `create`

```
                                                 bool enable_formatting = false) {
    return Factory::template create<sinks::systemd_sink_mt>(logger_...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `critical`

```
                          /* spdlog::level::err        */ LOG_ERR,
                          /* spdlog::level::critical   */ LOG_CRIT,
               ...
```

[↑ Back to docs](systemd_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `data`

```
            base_sink<Mutex>::formatter_->format(msg, formatted);
            payload = string_view_t(formatted.data(), formatted.size());
        } e...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `debug`

```
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spdlog::level::debug      */ LOG_DEBUG,
            ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `define`

```
#ifndef SD_JOURNAL_SUPPRESS_LOCATION
    #define SD_JOURNAL_SUPPRESS_LOCATION
#endif
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `delete`

```

    systemd_sink(const systemd_sink &) = delete;
    systemd_sink &operator=(const systemd_sink &) = delete;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `details`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](systemd_sink_h_docs.md)


## E

### `else`

```
            payload = string_view_t(formatted.data(), formatted.size());
        } else {
            payload = msg.payload;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `empty`

```

        const string_view_t syslog_identifier = ident_.empty() ? msg.logger_name : ident_;

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `enable_formatting`

```
public:
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `enable_formatting_`

```
        : ident_{std::move(ident)},
          enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEB...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `endif`

```
    #define SD_JOURNAL_SUPPRESS_LOCATION
#endif
#include <systemd/sd-journal.h>
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `err`

```
                          /* spdlog::level::warn       */ LOG_WARNING,
                          /* spdlog::level::err        */ LOG_ERR,
            ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `errno`

```
        if (err) {
            throw_spdlog_ex("Failed writing to systemd", errno);
        }
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `expansion`

```
        if (msg.source.empty()) {
            // Note: function call inside '()' to avoid macro expansion
            err = (sd_journal_send)("MESSAGE...
```

[↑ Back to docs](systemd_sink_h_docs.md)


## F

### `Factory`

```
// Create and register a syslog logger
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> systemd_logger_mt(cons...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `Failed`

```
        if (err) {
            throw_spdlog_ex("Failed writing to systemd", errno);
        }
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `false`

```
public:
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `filename`

```
                                    static_cast<int>(syslog_identifier.size()),
                                    syslog_identifier.data(), "CODE_FI...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `flush_`

```

    void flush_() override {}
};
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `format`

```
public:
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `formatted`

```
        string_view_t payload;
        memory_buf_t formatted;
        if (enable_formatting_) {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `formatter_`

```
        if (enable_formatting_) {
            base_sink<Mutex>::formatter_->format(msg, formatted);
            payload = string_view_t(formatted.data...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `funcname`

```
                                    "CODE_LINE=%d", msg.source.line, "CODE_FUNC=%s",
                                    msg.source.funcname, nullptr)...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `function`

```
        if (msg.source.empty()) {
            // Note: function call inside '()' to avoid macro expansion
            err = (sd_journal_send)("MESSAGE...
```

[↑ Back to docs](systemd_sink_h_docs.md)


## G

### `gmail`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](systemd_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)


## I

### `ident`

```
public:
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `ident_`

```
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
          enable_formatting_{enable_forma...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `ifndef`

```
#include <array>
#ifndef SD_JOURNAL_SUPPRESS_LOCATION
    #define SD_JOURNAL_SUPPRESS_LOCATION
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `include`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `info`

```
                          /* spdlog::level::debug      */ LOG_DEBUG,
                          /* spdlog::level::info       */ LOG_INFO,
             ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> systemd_logger_mt(const std::string &logger_name,
           ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `inside`

```
        if (msg.source.empty()) {
            // Note: function call inside '()' to avoid macro expansion
            err = (sd_journal_send)("MESSAGE...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `int`

```
    bool enable_formatting_ = false;
    using levels_array = std::array<int, 7>;
    levels_array syslog_levels_;
```

[↑ Back to docs](systemd_sink_h_docs.md)


## J

### `journal`

```
#endif
#include <systemd/sd-journal.h>

```

[↑ Back to docs](systemd_sink_h_docs.md)


## L

### `LOG_CRIT`

```
                          /* spdlog::level::err        */ LOG_ERR,
                          /* spdlog::level::critical   */ LOG_CRIT,
               ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `LOG_DEBUG`

```
          enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `LOG_ERR`

```
                          /* spdlog::level::warn       */ LOG_WARNING,
                          /* spdlog::level::err        */ LOG_ERR,
            ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `LOG_INFO`

```
                          /* spdlog::level::debug      */ LOG_DEBUG,
                          /* spdlog::level::info       */ LOG_INFO,
             ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `LOG_WARNING`

```
                          /* spdlog::level::info       */ LOG_INFO,
                          /* spdlog::level::warn       */ LOG_WARNING,
           ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `License`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `length`

```

        size_t length = payload.size();
        // limit to max int
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `level`

```
          enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `level_enum`

```

    int syslog_level(level::level_enum l) {
        return syslog_levels_.at(static_cast<levels_array::size_type>(l));
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `levels_array`

```
    bool enable_formatting_ = false;
    using levels_array = std::array<int, 7>;
    levels_array syslog_levels_;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `library`

```
/**
 * Sink that write to systemd journal using the `sd_journal_send()` library call.
 */
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `limit`

```
        size_t length = payload.size();
        // limit to max int
        if (length > static_cast<size_t>(std::numeric_limits<int>::max())) {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `line`

```
                                    syslog_identifier.data(), "CODE_FILE=%s", msg.source.filename,
                                    "CODE_LINE=%d",...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `location`

```

        // Do not send source location if not available
        if (msg.source.empty()) {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `log_msg`

```

    void sink_it_(const details::log_msg &msg) override {
        int err;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `logger`

```

        const string_view_t syslog_identifier = ident_.empty() ? msg.logger_name : ident_;

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `logger_name`

```

        const string_view_t syslog_identifier = ident_.empty() ? msg.logger_name : ident_;

```

[↑ Back to docs](systemd_sink_h_docs.md)


## M

### `MESSAGE`

```
            // Note: function call inside '()' to avoid macro expansion
            err = (sd_journal_send)("MESSAGE=%.*s", static_cast<int>(length), ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `MIT`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex>
class systemd_sink : public base_sink<Mutex> {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `macro`

```
        if (msg.source.empty()) {
            // Note: function call inside '()' to avoid macro expansion
            err = (sd_journal_send)("MESSAGE...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `max`

```
        size_t length = payload.size();
        // limit to max int
        if (length > static_cast<size_t>(std::numeric_limits<int>::max())) {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `memory_buf_t`

```
        string_view_t payload;
        memory_buf_t formatted;
        if (enable_formatting_) {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `move`

```
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
          enable_formatting_{enable_forma...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `msg`

```

    void sink_it_(const details::log_msg &msg) override {
        int err;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](systemd_sink_h_docs.md)


## N

### `Note`

```
        if (msg.source.empty()) {
            // Note: function call inside '()' to avoid macro expansion
            err = (sd_journal_send)("MESSAGE...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `not`

```

        // Do not send source location if not available
        if (msg.source.empty()) {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `null_mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `nullptr`

```
                                    static_cast<int>(syslog_identifier.size()),
                                    syslog_identifier.data(), nullptr)...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `numeric_limits`

```
        // limit to max int
        if (length > static_cast<size_t>(std::numeric_limits<int>::max())) {
            length = static_cast<size_t>(std:...
```

[↑ Back to docs](systemd_sink_h_docs.md)


## O

### `off`

```
                          /* spdlog::level::critical   */ LOG_CRIT,
                          /* spdlog::level::off        */ LOG_INFO}} {}

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `operator`

```
    systemd_sink(const systemd_sink &) = delete;
    systemd_sink &operator=(const systemd_sink &) = delete;

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `org`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `override`

```

    ~systemd_sink() override {}

```

[↑ Back to docs](systemd_sink_h_docs.md)


## P

### `PRIORITY`

```
            err = (sd_journal_send)("MESSAGE=%.*s", static_cast<int>(length), payload.data(),
                                    "PRIORITY=%d", syslo...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `payload`

```
        int err;
        string_view_t payload;
        memory_buf_t formatted;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `protected`

```

protected:
    const std::string ident_;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class systemd_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](systemd_sink_h_docs.md)


## R

### `register`

```

// Create and register a syslog logger
template <typename Factory = spdlog::synchronous_factory>
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `return`

```
    int syslog_level(level::level_enum l) {
        return syslog_levels_.at(static_cast<levels_array::size_type>(l));
    }
```

[↑ Back to docs](systemd_sink_h_docs.md)


## S

### `SD_JOURNAL_SUPPRESS_LOCATION`

```
#include <array>
#ifndef SD_JOURNAL_SUPPRESS_LOCATION
    #define SD_JOURNAL_SUPPRESS_LOCATION
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `SPDLOG_NO_THREAD_ID`

```
                                    "PRIORITY=%d", syslog_level(msg.level),
#ifndef SPDLOG_NO_THREAD_ID
                                    "TID=%zu",...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `SYSLOG_IDENTIFIER`

```
#endif
                                    "SYSLOG_IDENTIFIER=%.*s",
                                    static_cast<int>(syslog_identifier.size()),
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `Sink`

```
/**
 * Sink that write to systemd journal using the `sd_journal_send()` library call.
 */
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `sd_journal_send`

```
/**
 * Sink that write to systemd journal using the `sd_journal_send()` library call.
 */
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `send`

```
/**
 * Sink that write to systemd journal using the `sd_journal_send()` library call.
 */
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> systemd_logger_mt(const std::string &logger_name,
           ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `sink_it_`

```

    void sink_it_(const details::log_msg &msg) override {
        int err;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `size`

```
            base_sink<Mutex>::formatter_->format(msg, formatted);
            payload = string_view_t(formatted.data(), formatted.size());
        } e...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `size_t`

```

        size_t length = payload.size();
        // limit to max int
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `size_type`

```
    int syslog_level(level::level_enum l) {
        return syslog_levels_.at(static_cast<levels_array::size_type>(l));
    }
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `source`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `spdlog`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `static_cast`

```
        // limit to max int
        if (length > static_cast<size_t>(std::numeric_limits<int>::max())) {
            length = static_cast<size_t>(std:...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `std`

```
public:
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `string`

```
public:
    systemd_sink(std::string ident = "", bool enable_formatting = false)
        : ident_{std::move(ident)},
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `string_view_t`

```
        int err;
        string_view_t payload;
        memory_buf_t formatted;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/os.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `syslog`

```
          enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `syslog_identifier`

```

        const string_view_t syslog_identifier = ident_.empty() ? msg.logger_name : ident_;

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `syslog_level`

```
          enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `syslog_levels_`

```
          enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `systemd`

```
#endif
#include <systemd/sd-journal.h>

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `systemd_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> systemd_logger_mt(const std::string &logger_name,
           ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `systemd_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> systemd_logger_st(const std::string &logger_name,
           ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `systemd_sink`

```
template <typename Mutex>
class systemd_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `systemd_sink_mt`

```

using systemd_sink_mt = systemd_sink<std::mutex>;
using systemd_sink_st = systemd_sink<details::null_mutex>;
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `systemd_sink_st`

```
using systemd_sink_mt = systemd_sink<std::mutex>;
using systemd_sink_st = systemd_sink<details::null_mutex>;
}  // namespace sinks
```

[↑ Back to docs](systemd_sink_h_docs.md)


## T

### `TID`

```
#ifndef SPDLOG_NO_THREAD_ID
                                    "TID=%zu", msg.thread_id,
#endif
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `template`

```
 */
template <typename Mutex>
class systemd_sink : public base_sink<Mutex> {
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `that`

```
/**
 * Sink that write to systemd journal using the `sd_journal_send()` library call.
 */
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `the`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `thread_id`

```
#ifndef SPDLOG_NO_THREAD_ID
                                    "TID=%zu", msg.thread_id,
#endif
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `throw_spdlog_ex`

```
        if (err) {
            throw_spdlog_ex("Failed writing to systemd", errno);
        }
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `trace`

```
          enable_formatting_{enable_formatting},
          syslog_levels_{{/* spdlog::level::trace      */ LOG_DEBUG,
                          /* spd...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex>
class systemd_sink : public base_sink<Mutex> {
```

[↑ Back to docs](systemd_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](systemd_sink_h_docs.md)

### `using`

```
/**
 * Sink that write to systemd journal using the `sd_journal_send()` library call.
 */
```

[↑ Back to docs](systemd_sink_h_docs.md)


## V

### `void`

```

    void sink_it_(const details::log_msg &msg) override {
        int err;
```

[↑ Back to docs](systemd_sink_h_docs.md)


## W

### `warn`

```
                          /* spdlog::level::info       */ LOG_INFO,
                          /* spdlog::level::warn       */ LOG_WARNING,
           ...
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `write`

```
/**
 * Sink that write to systemd journal using the `sd_journal_send()` library call.
 */
```

[↑ Back to docs](systemd_sink_h_docs.md)

### `writing`

```
        if (err) {
            throw_spdlog_ex("Failed writing to systemd", errno);
        }
```

[↑ Back to docs](systemd_sink_h_docs.md)


## Z

### `ZVYAGIN`

```
// Copyright(c) 2019 ZVYAGIN.Alexander@gmail.com
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](systemd_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
