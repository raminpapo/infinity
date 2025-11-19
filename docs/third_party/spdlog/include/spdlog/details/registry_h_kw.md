# Keywords Index: registry.h

**Source:** `third_party/spdlog/include/spdlog/details/registry.h`
**Total Keywords:** 205

---


## A

### `API`

```

class SPDLOG_API registry {
public:
```

[↑ Back to docs](registry_h_docs.md)

### `add`

```

    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retrie...
```

[↑ Back to docs](registry_h_docs.md)

### `again`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)

### `all`

```
    // This make the default API faster, but cannot be used concurrently with set_default_logger().
    // e.g do not call set_default_logger() from o...
```

[↑ Back to docs](registry_h_docs.md)

### `already`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)

### `and`

```

    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retrie...
```

[↑ Back to docs](registry_h_docs.md)

### `another`

```
    // e.g do not call set_default_logger() from one thread while calling spdlog::info() from
    // another.
    logger *get_default_raw();
```

[↑ Back to docs](registry_h_docs.md)

### `api`

```
    // Return raw ptr to the default logger.
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API...
```

[↑ Back to docs](registry_h_docs.md)

### `apply_all`

```

    void apply_all(const std::function<void(const std::shared_ptr<logger>)> &fun);

```

[↑ Back to docs](registry_h_docs.md)

### `apply_logger_env_levels`

```

    void apply_logger_env_levels(std::shared_ptr<logger> new_logger);

```

[↑ Back to docs](registry_h_docs.md)

### `attempt`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)

### `auto`

```
        std::lock_guard<std::mutex> lock(flusher_mutex_);
        auto clbk = [this]() { this->flush_all(); };
        periodic_flusher_ = details::ma...
```

[↑ Back to docs](registry_h_docs.md)

### `automatic_registration`

```

    void set_automatic_registration(bool automatic_registration);

```

[↑ Back to docs](registry_h_docs.md)

### `automatic_registration_`

```
    std::shared_ptr<logger> default_logger_;
    bool automatic_registration_ = true;
    size_t backtrace_n_messages_ = 0;
```

[↑ Back to docs](registry_h_docs.md)


## B

### `backtrace_n_messages_`

```
    bool automatic_registration_ = true;
    size_t backtrace_n_messages_ = 0;
};
```

[↑ Back to docs](registry_h_docs.md)

### `before`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)

### `bool`

```

    void set_automatic_registration(bool automatic_registration);

```

[↑ Back to docs](registry_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry_h_docs.md)

### `call`

```
    // This make the default API faster, but cannot be used concurrently with set_default_logger().
    // e.g do not call set_default_logger() from o...
```

[↑ Back to docs](registry_h_docs.md)

### `calling`

```
    // This make the default API faster, but cannot be used concurrently with set_default_logger().
    // e.g do not call set_default_logger() from o...
```

[↑ Back to docs](registry_h_docs.md)

### `can`

```
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API faster, but cannot be used concurrently with...
```

[↑ Back to docs](registry_h_docs.md)

### `cannot`

```
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API faster, but cannot be used concurrently with...
```

[↑ Back to docs](registry_h_docs.md)

### `chrono`

```

#include <chrono>
#include <functional>
```

[↑ Back to docs](registry_h_docs.md)

### `class`

```
// If user requests a non existing logger, nullptr will be returned
// This class is thread safe

```

[↑ Back to docs](registry_h_docs.md)

### `clbk`

```
        std::lock_guard<std::mutex> lock(flusher_mutex_);
        auto clbk = [this]() { this->flush_all(); };
        periodic_flusher_ = details::ma...
```

[↑ Back to docs](registry_h_docs.md)

### `clean`

```

    // clean all resources and threads started by the registry
    void shutdown();
```

[↑ Back to docs](registry_h_docs.md)

### `clone`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/periodic_worker.h>
```

[↑ Back to docs](registry_h_docs.md)

### `concurrently`

```
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API faster, but cannot be used concurrently with...
```

[↑ Back to docs](registry_h_docs.md)

### `const`

```
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
    registry &operator=(const regi...
```

[↑ Back to docs](registry_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry_h_docs.md)

### `create`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)

### `default`

```
    std::shared_ptr<logger> get(const std::string &logger_name);
    std::shared_ptr<logger> default_logger();

```

[↑ Back to docs](registry_h_docs.md)

### `default_logger`

```
    std::shared_ptr<logger> get(const std::string &logger_name);
    std::shared_ptr<logger> default_logger();

```

[↑ Back to docs](registry_h_docs.md)

### `default_logger_`

```
    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retriev...
```

[↑ Back to docs](registry_h_docs.md)

### `delete`

```
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
    registry &operator=(const regi...
```

[↑ Back to docs](registry_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/periodic_worker.h>

```

[↑ Back to docs](registry_h_docs.md)

### `directly`

```
    // Return raw ptr to the default logger.
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API...
```

[↑ Back to docs](registry_h_docs.md)

### `disable_backtrace`

```

    void disable_backtrace();

```

[↑ Back to docs](registry_h_docs.md)

### `drop`

```

    void drop(const std::string &logger_name);

```

[↑ Back to docs](registry_h_docs.md)

### `drop_all`

```

    void drop_all();

```

[↑ Back to docs](registry_h_docs.md)

### `duration`

```
    template <typename Rep, typename Period>
    void flush_every(std::chrono::duration<Rep, Period> interval) {
        std::lock_guard<std::mutex> l...
```

[↑ Back to docs](registry_h_docs.md)


## E

### `Each`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `each`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `enable_backtrace`

```

    void enable_backtrace(size_t n_messages);

```

[↑ Back to docs](registry_h_docs.md)

### `endif`

```
    #include "registry-inl.h"
#endif

```

[↑ Back to docs](registry_h_docs.md)

### `err_handler`

```

    void set_error_handler(err_handler handler);

```

[↑ Back to docs](registry_h_docs.md)

### `err_handler_`

```
    level::level_enum flush_level_ = level::off;
    err_handler err_handler_;
    std::shared_ptr<thread_pool> tp_;
```

[↑ Back to docs](registry_h_docs.md)

### `exception`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)

### `existing`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)


## F

### `faster`

```
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API faster, but cannot be used concurrently with...
```

[↑ Back to docs](registry_h_docs.md)

### `flush_all`

```
        std::lock_guard<std::mutex> lock(flusher_mutex_);
        auto clbk = [this]() { this->flush_all(); };
        periodic_flusher_ = details::ma...
```

[↑ Back to docs](registry_h_docs.md)

### `flush_every`

```
    template <typename Rep, typename Period>
    void flush_every(std::chrono::duration<Rep, Period> interval) {
        std::lock_guard<std::mutex> l...
```

[↑ Back to docs](registry_h_docs.md)

### `flush_level_`

```
    spdlog::level::level_enum global_log_level_ = level::info;
    level::level_enum flush_level_ = level::off;
    err_handler err_handler_;
```

[↑ Back to docs](registry_h_docs.md)

### `flush_on`

```

    void flush_on(level::level_enum log_level);

```

[↑ Back to docs](registry_h_docs.md)

### `flusher_mutex_`

```
    void flush_every(std::chrono::duration<Rep, Period> interval) {
        std::lock_guard<std::mutex> lock(flusher_mutex_);
        auto clbk = [thi...
```

[↑ Back to docs](registry_h_docs.md)

### `for`

```
    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retriev...
```

[↑ Back to docs](registry_h_docs.md)

### `formatter`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `formatter_`

```
    log_levels log_levels_;
    std::unique_ptr<formatter> formatter_;
    spdlog::level::level_enum global_log_level_ = level::info;
```

[↑ Back to docs](registry_h_docs.md)

### `from`

```
    // This make the default API faster, but cannot be used concurrently with set_default_logger().
    // e.g do not call set_default_logger() from o...
```

[↑ Back to docs](registry_h_docs.md)

### `fun`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](registry_h_docs.md)

### `function`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](registry_h_docs.md)

### `functional`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](registry_h_docs.md)

### `future`

```

    // set levels for all existing/future loggers. global_level can be null if should not set.
    void set_levels(log_levels levels, level::level_en...
```

[↑ Back to docs](registry_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry_h_docs.md)

### `get`

```
    void initialize_logger(std::shared_ptr<logger> new_logger);
    std::shared_ptr<logger> get(const std::string &logger_name);
    std::shared_ptr<l...
```

[↑ Back to docs](registry_h_docs.md)

### `get_default_raw`

```
    // another.
    logger *get_default_raw();

```

[↑ Back to docs](registry_h_docs.md)

### `get_flusher`

```

    std::unique_ptr<periodic_worker> &get_flusher() {
        std::lock_guard<std::mutex> lock(flusher_mutex_);
```

[↑ Back to docs](registry_h_docs.md)

### `get_tp`

```

    std::shared_ptr<thread_pool> get_tp();

```

[↑ Back to docs](registry_h_docs.md)

### `global`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `global_level`

```

    // set levels for all existing/future loggers. global_level can be null if should not set.
    void set_levels(log_levels levels, level::level_en...
```

[↑ Back to docs](registry_h_docs.md)

### `global_log_level_`

```
    std::unique_ptr<formatter> formatter_;
    spdlog::level::level_enum global_log_level_ = level::info;
    level::level_enum flush_level_ = level::...
```

[↑ Back to docs](registry_h_docs.md)


## H

### `handler`

```

    void set_error_handler(err_handler handler);

```

[↑ Back to docs](registry_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "registry-inl.h"
```

[↑ Back to docs](registry_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/periodic_worker.h>
```

[↑ Back to docs](registry_h_docs.md)

### `info`

```
    // Return raw ptr to the default logger.
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API...
```

[↑ Back to docs](registry_h_docs.md)

### `initialize_logger`

```
    void register_or_replace(std::shared_ptr<logger> new_logger);
    void initialize_logger(std::shared_ptr<logger> new_logger);
    std::shared_ptr<...
```

[↑ Back to docs](registry_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "registry-inl.h"
#endif
```

[↑ Back to docs](registry_h_docs.md)

### `instance`

```

    static registry &instance();

```

[↑ Back to docs](registry_h_docs.md)

### `interval`

```
    template <typename Rep, typename Period>
    void flush_every(std::chrono::duration<Rep, Period> interval) {
        std::lock_guard<std::mutex> l...
```

[↑ Back to docs](registry_h_docs.md)

### `is`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)

### `Loggers`

```

// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exceptio...
```

[↑ Back to docs](registry_h_docs.md)

### `level`

```
public:
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
```

[↑ Back to docs](registry_h_docs.md)

### `level_enum`

```
public:
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
```

[↑ Back to docs](registry_h_docs.md)

### `levels`

```
public:
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
```

[↑ Back to docs](registry_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)

### `lock`

```
    void flush_every(std::chrono::duration<Rep, Period> interval) {
        std::lock_guard<std::mutex> lock(flusher_mutex_);
        auto clbk = [thi...
```

[↑ Back to docs](registry_h_docs.md)

### `lock_guard`

```
    void flush_every(std::chrono::duration<Rep, Period> interval) {
        std::lock_guard<std::mutex> lock(flusher_mutex_);
        auto clbk = [thi...
```

[↑ Back to docs](registry_h_docs.md)

### `log_level`

```
public:
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
```

[↑ Back to docs](registry_h_docs.md)

### `log_levels`

```
public:
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
```

[↑ Back to docs](registry_h_docs.md)

### `log_levels_`

```
    std::unordered_map<std::string, std::shared_ptr<logger>> loggers_;
    log_levels log_levels_;
    std::unique_ptr<formatter> formatter_;
```

[↑ Back to docs](registry_h_docs.md)

### `logger`

```

// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exceptio...
```

[↑ Back to docs](registry_h_docs.md)

### `logger_map_mutex_`

```
    bool set_level_from_cfg_(logger *logger);
    std::mutex logger_map_mutex_, flusher_mutex_;
    std::recursive_mutex tp_mutex_;
```

[↑ Back to docs](registry_h_docs.md)

### `logger_name`

```
    void initialize_logger(std::shared_ptr<logger> new_logger);
    std::shared_ptr<logger> get(const std::string &logger_name);
    std::shared_ptr<l...
```

[↑ Back to docs](registry_h_docs.md)

### `loggers`

```
    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retriev...
```

[↑ Back to docs](registry_h_docs.md)

### `loggers_`

```
    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retriev...
```

[↑ Back to docs](registry_h_docs.md)

### `longer`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)

### `Make`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry_h_docs.md)

### `make`

```
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API faster, but cannot be used concurrently with...
```

[↑ Back to docs](registry_h_docs.md)

### `make_unique`

```
        auto clbk = [this]() { this->flush_all(); };
        periodic_flusher_ = details::make_unique<periodic_worker>(clbk, interval);
    }
```

[↑ Back to docs](registry_h_docs.md)

### `map`

```
#include <string>
#include <unordered_map>

```

[↑ Back to docs](registry_h_docs.md)

### `memory`

```
#include <functional>
#include <memory>
#include <mutex>
```

[↑ Back to docs](registry_h_docs.md)

### `mutex`

```
#include <memory>
#include <mutex>
#include <string>
```

[↑ Back to docs](registry_h_docs.md)


## N

### `Note`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)

### `n_messages`

```

    void enable_backtrace(size_t n_messages);

```

[↑ Back to docs](registry_h_docs.md)

### `name`

```

// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exceptio...
```

[↑ Back to docs](registry_h_docs.md)

### `namespace`

```

namespace spdlog {
class logger;
```

[↑ Back to docs](registry_h_docs.md)

### `needed`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)

### `new`

```

    void register_logger(std::shared_ptr<logger> new_logger);
    void register_or_replace(std::shared_ptr<logger> new_logger);
```

[↑ Back to docs](registry_h_docs.md)

### `new_default_logger`

```
    // logger.
    void set_default_logger(std::shared_ptr<logger> new_default_logger);

```

[↑ Back to docs](registry_h_docs.md)

### `new_logger`

```

    void register_logger(std::shared_ptr<logger> new_logger);
    void register_or_replace(std::shared_ptr<logger> new_logger);
```

[↑ Back to docs](registry_h_docs.md)

### `non`

```
// An attempt to create a logger with an already existing name will result with spdlog_ex exception.
// If user requests a non existing logger, nullpt...
```

[↑ Back to docs](registry_h_docs.md)

### `not`

```
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API faster, but cannot be used concurrently with...
```

[↑ Back to docs](registry_h_docs.md)

### `null`

```
// An attempt to create a logger with an already existing name will result with spdlog_ex exception.
// If user requests a non existing logger, nullpt...
```

[↑ Back to docs](registry_h_docs.md)

### `nullptr`

```
// An attempt to create a logger with an already existing name will result with spdlog_ex exception.
// If user requests a non existing logger, nullpt...
```

[↑ Back to docs](registry_h_docs.md)


## O

### `object`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `off`

```
    spdlog::level::level_enum global_log_level_ = level::info;
    level::level_enum flush_level_ = level::off;
    err_handler err_handler_;
```

[↑ Back to docs](registry_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](registry_h_docs.md)

### `one`

```
    // This make the default API faster, but cannot be used concurrently with set_default_logger().
    // e.g do not call set_default_logger() from o...
```

[↑ Back to docs](registry_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)

### `operator`

```
    registry(const registry &) = delete;
    registry &operator=(const registry &) = delete;

```

[↑ Back to docs](registry_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)


## P

### `Period`

```

    template <typename Rep, typename Period>
    void flush_every(std::chrono::duration<Rep, Period> interval) {
```

[↑ Back to docs](registry_h_docs.md)

### `periodic_flusher_`

```
        auto clbk = [this]() { this->flush_all(); };
        periodic_flusher_ = details::make_unique<periodic_worker>(clbk, interval);
    }
```

[↑ Back to docs](registry_h_docs.md)

### `periodic_worker`

```
#include <spdlog/common.h>
#include <spdlog/details/periodic_worker.h>

```

[↑ Back to docs](registry_h_docs.md)

### `pointer`

```

// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exceptio...
```

[↑ Back to docs](registry_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](registry_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry_h_docs.md)

### `private`

```

private:
    registry();
```

[↑ Back to docs](registry_h_docs.md)

### `ptr`

```
// An attempt to create a logger with an already existing name will result with spdlog_ex exception.
// If user requests a non existing logger, nullpt...
```

[↑ Back to docs](registry_h_docs.md)

### `public`

```
class SPDLOG_API registry {
public:
    using log_levels = std::unordered_map<std::string, level::level_enum>;
```

[↑ Back to docs](registry_h_docs.md)


## R

### `Rep`

```

    template <typename Rep, typename Period>
    void flush_every(std::chrono::duration<Rep, Period> interval) {
```

[↑ Back to docs](registry_h_docs.md)

### `Return`

```

    // Return raw ptr to the default logger.
    // To be used directly by the spdlog default api (e.g. spdlog::info)
```

[↑ Back to docs](registry_h_docs.md)

### `raw`

```

    // Return raw ptr to the default logger.
    // To be used directly by the spdlog default api (e.g. spdlog::info)
```

[↑ Back to docs](registry_h_docs.md)

### `recursive_mutex`

```

    std::recursive_mutex &tp_mutex();

```

[↑ Back to docs](registry_h_docs.md)

### `register_logger`

```

    void register_logger(std::shared_ptr<logger> new_logger);
    void register_or_replace(std::shared_ptr<logger> new_logger);
```

[↑ Back to docs](registry_h_docs.md)

### `register_logger_`

```
    void throw_if_exists_(const std::string &logger_name);
    void register_logger_(std::shared_ptr<logger> new_logger);
    void register_or_replace...
```

[↑ Back to docs](registry_h_docs.md)

### `register_or_replace`

```
    void register_logger(std::shared_ptr<logger> new_logger);
    void register_or_replace(std::shared_ptr<logger> new_logger);
    void initialize_lo...
```

[↑ Back to docs](registry_h_docs.md)

### `register_or_replace_`

```
    void register_logger_(std::shared_ptr<logger> new_logger);
    void register_or_replace_(std::shared_ptr<logger> new_logger);
    bool set_level_f...
```

[↑ Back to docs](registry_h_docs.md)

### `registered`

```

    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retrie...
```

[↑ Back to docs](registry_h_docs.md)

### `registry`

```

// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exceptio...
```

[↑ Back to docs](registry_h_docs.md)

### `requests`

```
// An attempt to create a logger with an already existing name will result with spdlog_ex exception.
// If user requests a non existing logger, nullpt...
```

[↑ Back to docs](registry_h_docs.md)

### `resources`

```

    // clean all resources and threads started by the registry
    void shutdown();
```

[↑ Back to docs](registry_h_docs.md)

### `result`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)

### `retrieval`

```
    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retriev...
```

[↑ Back to docs](registry_h_docs.md)

### `return`

```
// An attempt to create a logger with an already existing name will result with spdlog_ex exception.
// If user requests a non existing logger, nullpt...
```

[↑ Back to docs](registry_h_docs.md)

### `returned`

```
// An attempt to create a logger with an already existing name will result with spdlog_ex exception.
// If user requests a non existing logger, nullpt...
```

[↑ Back to docs](registry_h_docs.md)


## S

### `SPDLOG_API`

```

class SPDLOG_API registry {
public:
```

[↑ Back to docs](registry_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "registry-inl.h"
```

[↑ Back to docs](registry_h_docs.md)

### `Set`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `safe`

```
// If user requests a non existing logger, nullptr will be returned
// This class is thread safe

```

[↑ Back to docs](registry_h_docs.md)

### `set`

```
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API faster, but cannot be used concurrently with...
```

[↑ Back to docs](registry_h_docs.md)

### `set_automatic_registration`

```

    void set_automatic_registration(bool automatic_registration);

```

[↑ Back to docs](registry_h_docs.md)

### `set_default_logger`

```
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API faster, but cannot be used concurrently with...
```

[↑ Back to docs](registry_h_docs.md)

### `set_error_handler`

```

    void set_error_handler(err_handler handler);

```

[↑ Back to docs](registry_h_docs.md)

### `set_formatter`

```
    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);

```

[↑ Back to docs](registry_h_docs.md)

### `set_level`

```

    void set_level(level::level_enum log_level);

```

[↑ Back to docs](registry_h_docs.md)

### `set_level_from_cfg_`

```
    void register_or_replace_(std::shared_ptr<logger> new_logger);
    bool set_level_from_cfg_(logger *logger);
    std::mutex logger_map_mutex_, flu...
```

[↑ Back to docs](registry_h_docs.md)

### `set_levels`

```
    // set levels for all existing/future loggers. global_level can be null if should not set.
    void set_levels(log_levels levels, level::level_enu...
```

[↑ Back to docs](registry_h_docs.md)

### `set_tp`

```

    void set_tp(std::shared_ptr<thread_pool> tp);

```

[↑ Back to docs](registry_h_docs.md)

### `shared_ptr`

```

    void register_logger(std::shared_ptr<logger> new_logger);
    void register_or_replace(std::shared_ptr<logger> new_logger);
```

[↑ Back to docs](registry_h_docs.md)

### `should`

```

    // set levels for all existing/future loggers. global_level can be null if should not set.
    void set_levels(log_levels levels, level::level_en...
```

[↑ Back to docs](registry_h_docs.md)

### `shutdown`

```
    // clean all resources and threads started by the registry
    void shutdown();

```

[↑ Back to docs](registry_h_docs.md)

### `sink`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `size_t`

```

    void enable_backtrace(size_t n_messages);

```

[↑ Back to docs](registry_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](registry_h_docs.md)

### `spdlog_ex`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)

### `started`

```

    // clean all resources and threads started by the registry
    void shutdown();
```

[↑ Back to docs](registry_h_docs.md)

### `static`

```

    static registry &instance();

```

[↑ Back to docs](registry_h_docs.md)

### `std`

```
public:
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
```

[↑ Back to docs](registry_h_docs.md)

### `stored`

```
    // set default logger and add it to the registry if not registered already.
    // default logger is stored in default_logger_ (for faster retriev...
```

[↑ Back to docs](registry_h_docs.md)

### `string`

```
#include <mutex>
#include <string>
#include <unordered_map>
```

[↑ Back to docs](registry_h_docs.md)

### `sure`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)


## T

### `This`

```
// If user requests a non existing logger, nullptr will be returned
// This class is thread safe

```

[↑ Back to docs](registry_h_docs.md)

### `template`

```

    template <typename Rep, typename Period>
    void flush_every(std::chrono::duration<Rep, Period> interval) {
```

[↑ Back to docs](registry_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)

### `this`

```

    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);
```

[↑ Back to docs](registry_h_docs.md)

### `thread`

```
// If user requests a non existing logger, nullptr will be returned
// This class is thread safe

```

[↑ Back to docs](registry_h_docs.md)

### `thread_pool`

```
namespace details {
class thread_pool;

```

[↑ Back to docs](registry_h_docs.md)

### `threads`

```

    // clean all resources and threads started by the registry
    void shutdown();
```

[↑ Back to docs](registry_h_docs.md)

### `throw_if_exists_`

```

    void throw_if_exists_(const std::string &logger_name);
    void register_logger_(std::shared_ptr<logger> new_logger);
```

[↑ Back to docs](registry_h_docs.md)

### `tp_`

```

    std::recursive_mutex &tp_mutex();

```

[↑ Back to docs](registry_h_docs.md)

### `tp_mutex`

```

    std::recursive_mutex &tp_mutex();

```

[↑ Back to docs](registry_h_docs.md)

### `tp_mutex_`

```
    std::mutex logger_map_mutex_, flusher_mutex_;
    std::recursive_mutex tp_mutex_;
    std::unordered_map<std::string, std::shared_ptr<logger>> log...
```

[↑ Back to docs](registry_h_docs.md)

### `true`

```
    std::shared_ptr<logger> default_logger_;
    bool automatic_registration_ = true;
    size_t backtrace_n_messages_ = 0;
```

[↑ Back to docs](registry_h_docs.md)

### `typename`

```

    template <typename Rep, typename Period>
    void flush_every(std::chrono::duration<Rep, Period> interval) {
```

[↑ Back to docs](registry_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](registry_h_docs.md)

### `unique`

```

// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exceptio...
```

[↑ Back to docs](registry_h_docs.md)

### `unique_ptr`

```
    // Set global formatter. Each sink in each logger will get a clone of this object
    void set_formatter(std::unique_ptr<formatter> formatter);

```

[↑ Back to docs](registry_h_docs.md)

### `unordered_map`

```
#include <string>
#include <unordered_map>

```

[↑ Back to docs](registry_h_docs.md)

### `unregister`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)

### `used`

```
    // Return raw ptr to the default logger.
    // To be used directly by the spdlog default api (e.g. spdlog::info)
    // This make the default API...
```

[↑ Back to docs](registry_h_docs.md)

### `user`

```
// An attempt to create a logger with an already existing name will result with spdlog_ex exception.
// If user requests a non existing logger, nullpt...
```

[↑ Back to docs](registry_h_docs.md)

### `using`

```
public:
    using log_levels = std::unordered_map<std::string, level::level_enum>;
    registry(const registry &) = delete;
```

[↑ Back to docs](registry_h_docs.md)


## V

### `void`

```

    void register_logger(std::shared_ptr<logger> new_logger);
    void register_or_replace(std::shared_ptr<logger> new_logger);
```

[↑ Back to docs](registry_h_docs.md)


## W

### `when`

```
    // default logger is stored in default_logger_ (for faster retrieval) and in the loggers_ map.
    // Note: Make sure to unregister it when no lon...
```

[↑ Back to docs](registry_h_docs.md)

### `while`

```
    // This make the default API faster, but cannot be used concurrently with set_default_logger().
    // e.g do not call set_default_logger() from o...
```

[↑ Back to docs](registry_h_docs.md)

### `will`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)

### `with`

```
// Loggers registry of unique name->logger pointer
// An attempt to create a logger with an already existing name will result with spdlog_ex exception...
```

[↑ Back to docs](registry_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
