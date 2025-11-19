# Keywords Index: spdlog-inl.h

**Source:** `third_party/spdlog/include/spdlog/spdlog-inl.h`
**Total Keywords:** 78

---


## A

### `apply_all`

```

SPDLOG_INLINE void apply_all(const std::function<void(std::shared_ptr<logger>)> &fun) {
    details::registry::instance().apply_all(fun);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `apply_logger_env_levels`

```

SPDLOG_INLINE void apply_logger_env_levels(std::shared_ptr<logger> logger) {
    details::registry::instance().apply_logger_env_levels(std::move(logg...
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `automatic_registration`

```

SPDLOG_INLINE void set_automatic_registration(bool automatic_registration) {
    details::registry::instance().set_automatic_registration(automatic_r...
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## B

### `bool`

```

SPDLOG_INLINE bool should_log(level::level_enum log_level) {
    return default_logger_raw()->should_log(log_level);
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `const`

```

SPDLOG_INLINE std::shared_ptr<logger> get(const std::string &name) {
    return details::registry::instance().get(name);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `default_logger`

```

SPDLOG_INLINE void dump_backtrace() { default_logger_raw()->dump_backtrace(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `default_logger_raw`

```

SPDLOG_INLINE void dump_backtrace() { default_logger_raw()->dump_backtrace(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `details`

```
SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
}
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `disable_backtrace`

```

SPDLOG_INLINE void disable_backtrace() { details::registry::instance().disable_backtrace(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `drop`

```

SPDLOG_INLINE void drop(const std::string &name) { details::registry::instance().drop(name); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `drop_all`

```

SPDLOG_INLINE void drop_all() { details::registry::instance().drop_all(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `dump_backtrace`

```

SPDLOG_INLINE void dump_backtrace() { default_logger_raw()->dump_backtrace(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)


## E

### `enable_backtrace`

```

SPDLOG_INLINE void enable_backtrace(size_t n_messages) {
    details::registry::instance().enable_backtrace(n_messages);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `endif`

```
    #include <spdlog/spdlog.h>
#endif

```

[↑ Back to docs](spdlog-inl_h_docs.md)


## F

### `flush_on`

```

SPDLOG_INLINE void flush_on(level::level_enum log_level) {
    details::registry::instance().flush_on(log_level);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `formatter`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `fun`

```

SPDLOG_INLINE void apply_all(const std::function<void(std::shared_ptr<logger>)> &fun) {
    details::registry::instance().apply_all(fun);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `function`

```

SPDLOG_INLINE void apply_all(const std::function<void(std::shared_ptr<logger>)> &fun) {
    details::registry::instance().apply_all(fun);
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `get`

```

SPDLOG_INLINE std::shared_ptr<logger> get(const std::string &name) {
    return details::registry::instance().get(name);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `get_default_raw`

```
SPDLOG_INLINE spdlog::logger *default_logger_raw() {
    return details::registry::instance().get_default_raw();
}
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `get_level`

```

SPDLOG_INLINE level::level_enum get_level() { return default_logger_raw()->level(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)


## H

### `handler`

```

SPDLOG_INLINE void set_error_handler(void (*handler)(const std::string &msg)) {
    details::registry::instance().set_error_handler(handler);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/spdlog.h>
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/spdlog.h>
#endif
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `initialize_logger`

```

SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `instance`

```
SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
}
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `level`

```

SPDLOG_INLINE level::level_enum get_level() { return default_logger_raw()->level(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `level_enum`

```

SPDLOG_INLINE level::level_enum get_level() { return default_logger_raw()->level(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `log_level`

```

SPDLOG_INLINE bool should_log(level::level_enum log_level) {
    return default_logger_raw()->should_log(log_level);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `logger`

```

SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `move`

```
SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
}
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `msg`

```

SPDLOG_INLINE void set_error_handler(void (*handler)(const std::string &msg)) {
    details::registry::instance().set_error_handler(handler);
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## N

### `n_messages`

```

SPDLOG_INLINE void enable_backtrace(size_t n_messages) {
    details::registry::instance().enable_backtrace(n_messages);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `name`

```

namespace spdlog {

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `new`

```
    set_formatter(
        std::unique_ptr<spdlog::formatter>(new pattern_formatter(std::move(pattern), time_type)));
}
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)


## P

### `pattern`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `pattern_formatter`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `pattern_time_type`

```

SPDLOG_INLINE void set_pattern(std::string pattern, pattern_time_type time_type) {
    set_formatter(
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## R

### `register_logger`

```

SPDLOG_INLINE void register_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().register_logger(std::move(logger));
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `register_or_replace`

```

SPDLOG_INLINE void register_or_replace(std::shared_ptr<logger> logger) {
    details::registry::instance().register_or_replace(std::move(logger));
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `registry`

```
SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
}
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `return`

```
SPDLOG_INLINE std::shared_ptr<logger> get(const std::string &name) {
    return details::registry::instance().get(name);
}
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/spdlog.h>
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `set_automatic_registration`

```

SPDLOG_INLINE void set_automatic_registration(bool automatic_registration) {
    details::registry::instance().set_automatic_registration(automatic_r...
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `set_default_logger`

```

SPDLOG_INLINE void set_default_logger(std::shared_ptr<spdlog::logger> default_logger) {
    details::registry::instance().set_default_logger(std::mov...
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `set_error_handler`

```

SPDLOG_INLINE void set_error_handler(void (*handler)(const std::string &msg)) {
    details::registry::instance().set_error_handler(handler);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `set_formatter`

```

SPDLOG_INLINE void set_formatter(std::unique_ptr<spdlog::formatter> formatter) {
    details::registry::instance().set_formatter(std::move(formatter)...
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `set_level`

```

SPDLOG_INLINE void set_level(level::level_enum log_level) {
    details::registry::instance().set_level(log_level);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `set_pattern`

```

SPDLOG_INLINE void set_pattern(std::string pattern, pattern_time_type time_type) {
    set_formatter(
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `shared_ptr`

```

SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `should_log`

```

SPDLOG_INLINE bool should_log(level::level_enum log_level) {
    return default_logger_raw()->should_log(log_level);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `shutdown`

```

SPDLOG_INLINE void shutdown() { details::registry::instance().shutdown(); }

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `size_t`

```

SPDLOG_INLINE void enable_backtrace(size_t n_messages) {
    details::registry::instance().enable_backtrace(n_messages);
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `std`

```

SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `string`

```

SPDLOG_INLINE std::shared_ptr<logger> get(const std::string &name) {
    return details::registry::instance().get(name);
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `time_type`

```

SPDLOG_INLINE void set_pattern(std::string pattern, pattern_time_type time_type) {
    set_formatter(
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog-inl_h_docs.md)

### `unique_ptr`

```

SPDLOG_INLINE void set_formatter(std::unique_ptr<spdlog::formatter> formatter) {
    details::registry::instance().set_formatter(std::move(formatter)...
```

[↑ Back to docs](spdlog-inl_h_docs.md)


## V

### `void`

```

SPDLOG_INLINE void initialize_logger(std::shared_ptr<logger> logger) {
    details::registry::instance().initialize_logger(std::move(logger));
```

[↑ Back to docs](spdlog-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
