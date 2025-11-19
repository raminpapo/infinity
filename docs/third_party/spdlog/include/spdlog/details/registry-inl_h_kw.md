# Keywords Index: registry-inl.h

**Source:** `third_party/spdlog/include/spdlog/details/registry-inl.h`
**Total Keywords:** 192

---


## A

### `API`

```
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but cannot be used concurrently with set_def...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `according`

```

    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
```

[↑ Back to docs](registry-inl_h_docs.md)

### `all`

```
// This make the default API faster, but cannot be used concurrently with set_default_logger().
// e.g do not call set_default_logger() from one threa...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `already`

```
    if (loggers_.find(logger_name) != loggers_.end()) {
        throw_spdlog_ex("logger with name '" + logger_name + "' already exists");
    }
```

[↑ Back to docs](registry-inl_h_docs.md)

### `and`

```

    if (err_handler_) {
        new_logger->set_error_handler(err_handler_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `another`

```
// This make the default API faster, but cannot be used concurrently with set_default_logger().
// e.g do not call set_default_logger() from one threa...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `ansicolor_sink`

```
    #else
        #include <spdlog/sinks/ansicolor_sink.h>
    #endif
```

[↑ Back to docs](registry-inl_h_docs.md)

### `ansicolor_stdout_sink_mt`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // create default logger (ansicolor_stdout_sink_mt or wincolor_stdout_sink_mt in windows).
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)

### `api`

```
// Return raw ptr to the default logger.
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `apply_all`

```

SPDLOG_INLINE void registry::apply_all(
    const std::function<void(const std::shared_ptr<logger>)> &fun) {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `apply_logger_env_levels`

```

SPDLOG_INLINE void registry::apply_logger_env_levels(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `auto`

```
    #ifdef _WIN32
    auto color_sink = std::make_shared<sinks::wincolor_stdout_sink_mt>();
    #else
```

[↑ Back to docs](registry-inl_h_docs.md)

### `automatic_registration`

```

    if (automatic_registration_) {
        register_logger_(std::move(new_logger));
```

[↑ Back to docs](registry-inl_h_docs.md)

### `automatic_registration_`

```

    if (automatic_registration_) {
        register_logger_(std::move(new_logger));
```

[↑ Back to docs](registry-inl_h_docs.md)


## B

### `backtrace_n_messages_`

```

    if (backtrace_n_messages_ > 0) {
        new_logger->enable_backtrace(backtrace_n_messages_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `bool`

```

SPDLOG_INLINE void registry::set_automatic_registration(bool automatic_registration) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry-inl_h_docs.md)

### `call`

```
// This make the default API faster, but cannot be used concurrently with set_default_logger().
// e.g do not call set_default_logger() from one threa...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `calling`

```
// This make the default API faster, but cannot be used concurrently with set_default_logger().
// e.g do not call set_default_logger() from one threa...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `cannot`

```
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but cannot be used concurrently with set_def...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `char`

```

    const char *default_logger_name = "";
    default_logger_ = std::make_shared<spdlog::logger>(default_logger_name, std::move(color_sink));
```

[↑ Back to docs](registry-inl_h_docs.md)

### `chrono`

```

#include <chrono>
#include <functional>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `clean`

```

// clean all resources and threads started by the registry
SPDLOG_INLINE void registry::shutdown() {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `clear`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    loggers_.clear();
    default_logger_.reset();
```

[↑ Back to docs](registry-inl_h_docs.md)

### `clone`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    new_logger->set_formatter(formatter_->clone());

```

[↑ Back to docs](registry-inl_h_docs.md)

### `color`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // support for the default stdout color logger
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)

### `color_sink`

```
    #ifdef _WIN32
        #include <spdlog/sinks/wincolor_sink.h>
    #else
```

[↑ Back to docs](registry-inl_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/periodic_worker.h>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `concurrently`

```
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but cannot be used concurrently with set_def...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `configured`

```

    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
```

[↑ Back to docs](registry-inl_h_docs.md)

### `const`

```

    const char *default_logger_name = "";
    default_logger_ = std::make_shared<spdlog::logger>(default_logger_name, std::move(color_sink));
```

[↑ Back to docs](registry-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry-inl_h_docs.md)

### `create`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // create default logger (ansicolor_stdout_sink_mt or wincolor_stdout_sink_mt in windows).
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)

### `default`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // support for the default stdout color logger
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)

### `default_logger`

```

    const char *default_logger_name = "";
    default_logger_ = std::make_shared<spdlog::logger>(default_logger_name, std::move(color_sink));
```

[↑ Back to docs](registry-inl_h_docs.md)

### `default_logger_`

```

    const char *default_logger_name = "";
    default_logger_ = std::make_shared<spdlog::logger>(default_logger_name, std::move(color_sink));
```

[↑ Back to docs](registry-inl_h_docs.md)

### `default_logger_name`

```

    const char *default_logger_name = "";
    default_logger_ = std::make_shared<spdlog::logger>(default_logger_name, std::move(color_sink));
```

[↑ Back to docs](registry-inl_h_docs.md)

### `details`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/registry.h>
#endif
```

[↑ Back to docs](registry-inl_h_docs.md)

### `directly`

```
// Return raw ptr to the default logger.
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `disable_backtrace`

```

SPDLOG_INLINE void registry::disable_backtrace() {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `drop`

```

SPDLOG_INLINE void registry::drop(const std::string &logger_name) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `drop_all`

```

SPDLOG_INLINE void registry::drop_all() {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)


## E

### `Each`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_INLINE void registry::set_formatter(std::unique_ptr<formatte...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `each`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_INLINE void registry::set_formatter(std::unique_ptr<formatte...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `else`

```
        #include <spdlog/sinks/wincolor_sink.h>
    #else
        #include <spdlog/sinks/ansicolor_sink.h>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `enable_backtrace`

```
    if (backtrace_n_messages_ > 0) {
        new_logger->enable_backtrace(backtrace_n_messages_);
    }
```

[↑ Back to docs](registry-inl_h_docs.md)

### `end`

```
    #include <spdlog/details/registry.h>
#endif

```

[↑ Back to docs](registry-inl_h_docs.md)

### `endif`

```
    #include <spdlog/details/registry.h>
#endif

```

[↑ Back to docs](registry-inl_h_docs.md)

### `erase`

```
    auto is_default_logger = default_logger_ && default_logger_->name() == logger_name;
    loggers_.erase(logger_name);
    if (is_default_logger) {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `err_handler`

```

    if (err_handler_) {
        new_logger->set_error_handler(err_handler_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `err_handler_`

```

    if (err_handler_) {
        new_logger->set_error_handler(err_handler_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `exists`

```

SPDLOG_INLINE void registry::throw_if_exists_(const std::string &logger_name) {
    if (loggers_.find(logger_name) != loggers_.end()) {
```

[↑ Back to docs](registry-inl_h_docs.md)


## F

### `faster`

```
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but cannot be used concurrently with set_def...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `find`

```
    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
    auto new_level ...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `first`

```
    for (auto &logger : loggers_) {
        auto logger_entry = log_levels_.find(logger.first);
        if (logger_entry != log_levels_.end()) {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `flush`

```

    new_logger->flush_on(flush_level_);

```

[↑ Back to docs](registry-inl_h_docs.md)

### `flush_all`

```

SPDLOG_INLINE void registry::flush_all() {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `flush_level_`

```

    new_logger->flush_on(flush_level_);

```

[↑ Back to docs](registry-inl_h_docs.md)

### `flush_on`

```

    new_logger->flush_on(flush_level_);

```

[↑ Back to docs](registry-inl_h_docs.md)

### `flusher_mutex_`

```
    {
        std::lock_guard<std::mutex> lock(flusher_mutex_);
        periodic_flusher_.reset();
```

[↑ Back to docs](registry-inl_h_docs.md)

### `for`

```
#include <spdlog/logger.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](registry-inl_h_docs.md)

### `formatter`

```
#include <spdlog/logger.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](registry-inl_h_docs.md)

### `formatter_`

```
SPDLOG_INLINE registry::registry()
    : formatter_(new pattern_formatter()) {
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
```

[↑ Back to docs](registry-inl_h_docs.md)

### `found`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    auto found = loggers_.find(logger_name);
    return found == loggers_.end() ? nullptr : f...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `from`

```
// This make the default API faster, but cannot be used concurrently with set_default_logger().
// e.g do not call set_default_logger() from one threa...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `fun`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `function`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `functional`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](registry-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry-inl_h_docs.md)

### `get`

```

SPDLOG_INLINE std::shared_ptr<logger> registry::get(const std::string &logger_name) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `get_default_raw`

```
// e.g do not call set_default_logger() from one thread while calling spdlog::info() from another.
SPDLOG_INLINE logger *registry::get_default_raw() {...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `get_tp`

```

SPDLOG_INLINE std::shared_ptr<thread_pool> registry::get_tp() {
    std::lock_guard<std::recursive_mutex> lock(tp_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `global`

```
    auto it = log_levels_.find(new_logger->name());
    auto new_level = it != log_levels_.end() ? it->second : global_log_level_;
    new_logger->set...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `global_level`

```

SPDLOG_INLINE void registry::set_levels(log_levels levels, level::level_enum *global_level) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_)...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `global_level_requested`

```
    log_levels_ = std::move(levels);
    auto global_level_requested = global_level != nullptr;
    global_log_level_ = global_level_requested ? *glob...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `global_log_level_`

```
    auto it = log_levels_.find(new_logger->name());
    auto new_level = it != log_levels_.end() ? it->second : global_log_level_;
    new_logger->set...
```

[↑ Back to docs](registry-inl_h_docs.md)


## H

### `handler`

```

    if (err_handler_) {
        new_logger->set_error_handler(err_handler_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)


## I

### `ifdef`

```
    // support for the default stdout color logger
    #ifdef _WIN32
        #include <spdlog/sinks/wincolor_sink.h>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/registry.h>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/registry.h>
#endif
```

[↑ Back to docs](registry-inl_h_docs.md)

### `info`

```
// Return raw ptr to the default logger.
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `initialize_logger`

```

SPDLOG_INLINE void registry::initialize_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `instance`

```

SPDLOG_INLINE registry &registry::instance() {
    static registry s_instance;
```

[↑ Back to docs](registry-inl_h_docs.md)

### `is_default_logger`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    auto is_default_logger = default_logger_ && default_logger_->name() == logger_name;
    l...
```

[↑ Back to docs](registry-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)

### `level`

```

    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
```

[↑ Back to docs](registry-inl_h_docs.md)

### `level_enum`

```

SPDLOG_INLINE void registry::set_level(level::level_enum log_level) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `levels`

```
    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
    auto new_level ...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)

### `lock`

```
SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    regist...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `lock_guard`

```
SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    regist...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `log_level`

```
    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
    auto new_level ...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `log_levels`

```
    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
    auto new_level ...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `log_levels_`

```
    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
    auto new_level ...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `logger`

```
#include <spdlog/details/periodic_worker.h>
#include <spdlog/logger.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `logger_entry`

```
    for (auto &logger : loggers_) {
        auto logger_entry = log_levels_.find(logger.first);
        if (logger_entry != log_levels_.end()) {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `logger_map_mutex_`

```
SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    regist...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `logger_name`

```

    const char *default_logger_name = "";
    default_logger_ = std::make_shared<spdlog::logger>(default_logger_name, std::move(color_sink));
```

[↑ Back to docs](registry-inl_h_docs.md)

### `loggers_`

```
    default_logger_ = std::make_shared<spdlog::logger>(default_logger_name, std::move(color_sink));
    loggers_[default_logger_name] = default_logger...
```

[↑ Back to docs](registry-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry-inl_h_docs.md)

### `make`

```
    #ifdef _WIN32
    auto color_sink = std::make_shared<sinks::wincolor_stdout_sink_mt>();
    #else
```

[↑ Back to docs](registry-inl_h_docs.md)

### `make_shared`

```
    #ifdef _WIN32
    auto color_sink = std::make_shared<sinks::wincolor_stdout_sink_mt>();
    #else
```

[↑ Back to docs](registry-inl_h_docs.md)

### `map`

```
#include <string>
#include <unordered_map>

```

[↑ Back to docs](registry-inl_h_docs.md)

### `memory`

```
#include <functional>
#include <memory>
#include <string>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `move`

```
    const char *default_logger_name = "";
    default_logger_ = std::make_shared<spdlog::logger>(default_logger_name, std::move(color_sink));
    logg...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `mutex`

```
SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    regist...
```

[↑ Back to docs](registry-inl_h_docs.md)


## N

### `n_messages`

```

    if (backtrace_n_messages_ > 0) {
        new_logger->enable_backtrace(backtrace_n_messages_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `name`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `new`

```
SPDLOG_INLINE registry::registry()
    : formatter_(new pattern_formatter()) {
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
```

[↑ Back to docs](registry-inl_h_docs.md)

### `new_default_logger`

```
// default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
SPDLOG_INLINE void registry::set_default_logger(std::sh...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `new_level`

```
    auto it = log_levels_.find(new_logger->name());
    auto new_level = it != log_levels_.end() ? it->second : global_log_level_;
    new_logger->set...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `new_logger`

```

SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `not`

```
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but cannot be used concurrently with set_def...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `nullptr`

```
    auto found = loggers_.find(logger_name);
    return found == loggers_.end() ? nullptr : found->second;
}
```

[↑ Back to docs](registry-inl_h_docs.md)


## O

### `object`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_INLINE void registry::set_formatter(std::unique_ptr<formatte...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](registry-inl_h_docs.md)

### `one`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    new_logger->set_formatter(formatter_->clone());

```

[↑ Back to docs](registry-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)


## P

### `pattern_formatter`

```
#include <spdlog/logger.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](registry-inl_h_docs.md)

### `periodic_flusher_`

```
        std::lock_guard<std::mutex> lock(flusher_mutex_);
        periodic_flusher_.reset();
    }
```

[↑ Back to docs](registry-inl_h_docs.md)

### `periodic_worker`

```
#include <spdlog/common.h>
#include <spdlog/details/periodic_worker.h>
#include <spdlog/logger.h>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](registry-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry-inl_h_docs.md)

### `previously`

```

    // set new level according to previously configured level or default level
    auto it = log_levels_.find(new_logger->name());
```

[↑ Back to docs](registry-inl_h_docs.md)

### `ptr`

```

SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)


## R

### `Return`

```

// Return raw ptr to the default logger.
// To be used directly by the spdlog default api (e.g. spdlog::info)
```

[↑ Back to docs](registry-inl_h_docs.md)

### `raw`

```

// Return raw ptr to the default logger.
// To be used directly by the spdlog default api (e.g. spdlog::info)
```

[↑ Back to docs](registry-inl_h_docs.md)

### `recursive_mutex`

```
SPDLOG_INLINE void registry::set_tp(std::shared_ptr<thread_pool> tp) {
    std::lock_guard<std::recursive_mutex> lock(tp_mutex_);
    tp_ = std::move(...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `register_logger`

```

SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `register_logger_`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    register_logger_(std::move(new_logger));
}
```

[↑ Back to docs](registry-inl_h_docs.md)

### `register_or_replace`

```

SPDLOG_INLINE void registry::register_or_replace(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `register_or_replace_`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    register_or_replace_(std::move(new_logger));
}
```

[↑ Back to docs](registry-inl_h_docs.md)

### `registry`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/registry.h>
#endif
```

[↑ Back to docs](registry-inl_h_docs.md)

### `reset`

```
    if (is_default_logger) {
        default_logger_.reset();
    }
```

[↑ Back to docs](registry-inl_h_docs.md)

### `resources`

```

// clean all resources and threads started by the registry
SPDLOG_INLINE void registry::shutdown() {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `retrieval`

```
// set default logger.
// default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
SPDLOG_INLINE void registry::set...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `return`

```
    auto found = loggers_.find(logger_name);
    return found == loggers_.end() ? nullptr : found->second;
}
```

[↑ Back to docs](registry-inl_h_docs.md)


## S

### `SPDLOG_DISABLE_DEFAULT_LOGGER`

```

#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // support for the default stdout color logger
```

[↑ Back to docs](registry-inl_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/registry.h>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE registry::registry()
    : formatter_(new pattern_formatter()) {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `Set`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_INLINE void registry::set_formatter(std::unique_ptr<formatte...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `s_instance`

```
SPDLOG_INLINE registry &registry::instance() {
    static registry s_instance;
    return s_instance;
```

[↑ Back to docs](registry-inl_h_docs.md)

### `second`

```
    auto it = log_levels_.find(new_logger->name());
    auto new_level = it != log_levels_.end() ? it->second : global_log_level_;
    new_logger->set...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `set`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    new_logger->set_formatter(formatter_->clone());

```

[↑ Back to docs](registry-inl_h_docs.md)

### `set_automatic_registration`

```

SPDLOG_INLINE void registry::set_automatic_registration(bool automatic_registration) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `set_default_logger`

```
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but cannot be used concurrently with set_def...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `set_error_handler`

```
    if (err_handler_) {
        new_logger->set_error_handler(err_handler_);
    }
```

[↑ Back to docs](registry-inl_h_docs.md)

### `set_formatter`

```
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
    new_logger->set_formatter(formatter_->clone());

```

[↑ Back to docs](registry-inl_h_docs.md)

### `set_level`

```
    auto new_level = it != log_levels_.end() ? it->second : global_log_level_;
    new_logger->set_level(new_level);

```

[↑ Back to docs](registry-inl_h_docs.md)

### `set_levels`

```

SPDLOG_INLINE void registry::set_levels(log_levels levels, level::level_enum *global_level) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_)...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `set_tp`

```

SPDLOG_INLINE void registry::set_tp(std::shared_ptr<thread_pool> tp) {
    std::lock_guard<std::recursive_mutex> lock(tp_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `shared_ptr`

```

SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `shutdown`

```
// clean all resources and threads started by the registry
SPDLOG_INLINE void registry::shutdown() {
    {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `sink`

```
    #ifdef _WIN32
        #include <spdlog/sinks/wincolor_sink.h>
    #else
```

[↑ Back to docs](registry-inl_h_docs.md)

### `sinks`

```
    #ifdef _WIN32
        #include <spdlog/sinks/wincolor_sink.h>
    #else
```

[↑ Back to docs](registry-inl_h_docs.md)

### `size_t`

```

SPDLOG_INLINE void registry::enable_backtrace(size_t n_messages) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry-inl_h_docs.md)

### `started`

```

// clean all resources and threads started by the registry
SPDLOG_INLINE void registry::shutdown() {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `static`

```
SPDLOG_INLINE registry &registry::instance() {
    static registry s_instance;
    return s_instance;
```

[↑ Back to docs](registry-inl_h_docs.md)

### `std`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // support for the default stdout color logger
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)

### `stdout`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // support for the default stdout color logger
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)

### `stored`

```
// set default logger.
// default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
SPDLOG_INLINE void registry::set...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `string`

```
#include <memory>
#include <string>
#include <unordered_map>
```

[↑ Back to docs](registry-inl_h_docs.md)

### `support`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // support for the default stdout color logger
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)


## T

### `This`

```
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but cannot be used concurrently with set_def...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)

### `this`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_INLINE void registry::set_formatter(std::unique_ptr<formatte...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `thread`

```
// This make the default API faster, but cannot be used concurrently with set_default_logger().
// e.g do not call set_default_logger() from one threa...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `thread_pool`

```

SPDLOG_INLINE void registry::set_tp(std::shared_ptr<thread_pool> tp) {
    std::lock_guard<std::recursive_mutex> lock(tp_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)

### `threads`

```

// clean all resources and threads started by the registry
SPDLOG_INLINE void registry::shutdown() {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `throw_if_exists_`

```

SPDLOG_INLINE void registry::throw_if_exists_(const std::string &logger_name) {
    if (loggers_.find(logger_name) != loggers_.end()) {
```

[↑ Back to docs](registry-inl_h_docs.md)

### `throw_spdlog_ex`

```
    if (loggers_.find(logger_name) != loggers_.end()) {
        throw_spdlog_ex("logger with name '" + logger_name + "' already exists");
    }
```

[↑ Back to docs](registry-inl_h_docs.md)

### `tp_`

```
SPDLOG_INLINE void registry::set_tp(std::shared_ptr<thread_pool> tp) {
    std::lock_guard<std::recursive_mutex> lock(tp_mutex_);
    tp_ = std::move(...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `tp_mutex`

```
SPDLOG_INLINE void registry::set_tp(std::shared_ptr<thread_pool> tp) {
    std::lock_guard<std::recursive_mutex> lock(tp_mutex_);
    tp_ = std::move(...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `tp_mutex_`

```
SPDLOG_INLINE void registry::set_tp(std::shared_ptr<thread_pool> tp) {
    std::lock_guard<std::recursive_mutex> lock(tp_mutex_);
    tp_ = std::move(...
```

[↑ Back to docs](registry-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry-inl_h_docs.md)

### `unique_ptr`

```
// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_INLINE void registry::set_formatter(std::unique_ptr<formatter...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `unordered_map`

```
#include <string>
#include <unordered_map>

```

[↑ Back to docs](registry-inl_h_docs.md)

### `used`

```
// Return raw ptr to the default logger.
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but...
```

[↑ Back to docs](registry-inl_h_docs.md)


## V

### `void`

```

SPDLOG_INLINE void registry::register_logger(std::shared_ptr<logger> new_logger) {
    std::lock_guard<std::mutex> lock(logger_map_mutex_);
```

[↑ Back to docs](registry-inl_h_docs.md)


## W

### `while`

```
// This make the default API faster, but cannot be used concurrently with set_default_logger().
// e.g do not call set_default_logger() from one threa...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `will`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_INLINE void registry::set_formatter(std::unique_ptr<formatte...
```

[↑ Back to docs](registry-inl_h_docs.md)

### `wincolor_sink`

```
    #ifdef _WIN32
        #include <spdlog/sinks/wincolor_sink.h>
    #else
```

[↑ Back to docs](registry-inl_h_docs.md)

### `wincolor_stdout_sink_mt`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // create default logger (ansicolor_stdout_sink_mt or wincolor_stdout_sink_mt in windows).
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)

### `windows`

```
#ifndef SPDLOG_DISABLE_DEFAULT_LOGGER
    // create default logger (ansicolor_stdout_sink_mt or wincolor_stdout_sink_mt in windows).
    #ifdef _WIN32
```

[↑ Back to docs](registry-inl_h_docs.md)

### `with`

```
// To be used directly by the spdlog default api (e.g. spdlog::info)
// This make the default API faster, but cannot be used concurrently with set_def...
```

[↑ Back to docs](registry-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
