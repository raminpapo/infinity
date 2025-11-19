# Keywords Index: spdlog.h

**Source:** `third_party/spdlog/include/spdlog/spdlog.h`
**Total Keywords:** 279

---


## A

### `API`

```
//   spdlog::initialize_logger(mylogger);
SPDLOG_API void initialize_logger(std::shared_ptr<logger> logger);

```

[↑ Back to docs](spdlog_h_docs.md)

### `Apply`

```

// Apply a user-defined function on all registered loggers
// Example:
```

[↑ Back to docs](spdlog_h_docs.md)

### `Args`

```
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
template <typename Sink, typename... SinkArgs>
inline std::shared...
```

[↑ Back to docs](spdlog_h_docs.md)

### `Automatic`

```

// Automatic registration of loggers when using spdlog::create() or spdlog::create_async
SPDLOG_API void set_automatic_registration(bool automatic_re...
```

[↑ Back to docs](spdlog_h_docs.md)

### `accessed`

```
//
// The default logger object can be accessed using the spdlog::default_logger():
// For example, to add another sink to it:
```

[↑ Back to docs](spdlog_h_docs.md)

### `according`

```
// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
// global set...
```

[↑ Back to docs](spdlog_h_docs.md)

### `add`

```
// The default logger object can be accessed using the spdlog::default_logger():
// For example, to add another sink to it:
// spdlog::default_logger(...
```

[↑ Back to docs](spdlog_h_docs.md)

### `all`

```
//
// Useful for initializing manually created loggers with the global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `already`

```
// Register the given logger with the given name
// Will throw if a logger with the same name already exists.
SPDLOG_API void register_logger(std::sha...
```

[↑ Back to docs](spdlog_h_docs.md)

### `and`

```

// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
```

[↑ Back to docs](spdlog_h_docs.md)

### `another`

```
// The default logger object can be accessed using the spdlog::default_logger():
// For example, to add another sink to it:
// spdlog::default_logger(...
```

[↑ Back to docs](spdlog_h_docs.md)

### `any`

```
// Register the given logger with the given name
// Will replace any existing logger with the same name.
SPDLOG_API void register_or_replace(std::shar...
```

[↑ Back to docs](spdlog_h_docs.md)

### `apply_all`

```
// Example:
// spdlog::apply_all([&](std::shared_ptr<spdlog::logger> l) {l->flush();});
SPDLOG_API void apply_all(const std::function<void(std::shared...
```

[↑ Back to docs](spdlog_h_docs.md)

### `apply_logger_env_levels`

```
//   auto mylogger = std::make_shared<spdlog::logger>("mylogger", ...);
//   spdlog::apply_logger_env_levels(mylogger);
SPDLOG_API void apply_logger_e...
```

[↑ Back to docs](spdlog_h_docs.md)

### `applying`

```
//
// Useful for applying SPDLOG_LEVEL to manually created loggers.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `are`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    r...
```

[↑ Back to docs](spdlog_h_docs.md)

### `args`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    r...
```

[↑ Back to docs](spdlog_h_docs.md)

### `auto`

```
// Example:
//   auto mylogger = std::make_shared<spdlog::logger>("mylogger", ...);
//   spdlog::initialize_logger(mylogger);
```

[↑ Back to docs](spdlog_h_docs.md)

### `automatic_registration`

```
// Automatic registration of loggers when using spdlog::create() or spdlog::create_async
SPDLOG_API void set_automatic_registration(bool automatic_reg...
```

[↑ Back to docs](spdlog_h_docs.md)


## B

### `backtrace`

```

// enable global backtrace support
SPDLOG_API void enable_backtrace(size_t n_messages);
```

[↑ Back to docs](spdlog_h_docs.md)

### `based`

```

// Initialize logger level based on environment configs.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `before`

```
//
// define SPDLOG_ACTIVE_LEVEL to one of those (before including spdlog.h):
// SPDLOG_LEVEL_TRACE,
```

[↑ Back to docs](spdlog_h_docs.md)

### `bool`

```
// Determine whether the default logger should log messages with a certain level
SPDLOG_API bool should_log(level::level_enum lvl);

```

[↑ Back to docs](spdlog_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)

### `Create`

```

// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
```

[↑ Back to docs](spdlog_h_docs.md)

### `call`

```

// call dump backtrace on default logger
SPDLOG_API void dump_backtrace();
```

[↑ Back to docs](spdlog_h_docs.md)

### `calling`

```
// set_default_logger() *should not* be used concurrently with the default API.
// e.g., do not call set_default_logger() from one thread while callin...
```

[↑ Back to docs](spdlog_h_docs.md)

### `calls`

```
//
// enable/disable log calls at compile time according to global level.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `can`

```
//
// The default logger object can be accessed using the spdlog::default_logger():
// For example, to add another sink to it:
```

[↑ Back to docs](spdlog_h_docs.md)

### `certain`

```

// Determine whether the default logger should log messages with a certain level
SPDLOG_API bool should_log(level::level_enum lvl);
```

[↑ Back to docs](spdlog_h_docs.md)

### `chrono`

```
#include <spdlog/details/registry.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/logger.h>
```

[↑ Back to docs](spdlog_h_docs.md)

### `clean`

```

// stop any running threads started by spdlog and clean registry loggers
SPDLOG_API void shutdown();
```

[↑ Back to docs](spdlog_h_docs.md)

### `clone`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> fo...
```

[↑ Back to docs](spdlog_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](spdlog_h_docs.md)

### `compile`

```
//
// enable/disable log calls at compile time according to global level.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `concurrently`

```
// The default API is thread safe (for _mt loggers), but:
// set_default_logger() *should not* be used concurrently with the default API.
// e.g., do ...
```

[↑ Back to docs](spdlog_h_docs.md)

### `configs`

```

// Initialize logger level based on environment configs.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `const`

```
// example: spdlog::get("my_logger")->info("hello {}", "world");
SPDLOG_API std::shared_ptr<logger> get(const std::string &name);

```

[↑ Back to docs](spdlog_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)

### `cpp`

```
// spdlog main header file.
// see example.cpp for usage example

```

[↑ Back to docs](spdlog_h_docs.md)

### `create`

```
// Example:
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
template <typename Sink, typename... SinkArgs>
```

[↑ Back to docs](spdlog_h_docs.md)

### `create_async`

```

// Automatic registration of loggers when using spdlog::create() or spdlog::create_async
SPDLOG_API void set_automatic_registration(bool automatic_re...
```

[↑ Back to docs](spdlog_h_docs.md)

### `created`

```
//
// Useful for initializing manually created loggers with the global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `critical`

```
template <typename... Args>
inline void critical(format_string_t<Args...> fmt, Args &&...args) {
    default_logger_raw()->critical(fmt, std::forward<...
```

[↑ Back to docs](spdlog_h_docs.md)


## D

### `Determine`

```

// Determine whether the default logger should log messages with a certain level
SPDLOG_API bool should_log(level::level_enum lvl);
```

[↑ Back to docs](spdlog_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `Drop`

```

// Drop the reference to the given logger
SPDLOG_API void drop(const std::string &name);
```

[↑ Back to docs](spdlog_h_docs.md)

### `daily_file_sink_st`

```
// Example:
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
template <typename Sink, typename... SinkArgs>
```

[↑ Back to docs](spdlog_h_docs.md)

### `dailylog_filename`

```
// Example:
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
template <typename Sink, typename... SinkArgs>
```

[↑ Back to docs](spdlog_h_docs.md)

### `debug`

```
template <typename... Args>
inline void debug(format_string_t<Args...> fmt, Args &&...args) {
    default_logger_raw()->debug(fmt, std::forward<Args>(...
```

[↑ Back to docs](spdlog_h_docs.md)

### `default`

```

using default_factory = synchronous_factory;

```

[↑ Back to docs](spdlog_h_docs.md)

### `default_factory`

```

using default_factory = synchronous_factory;

```

[↑ Back to docs](spdlog_h_docs.md)

### `default_logger`

```
//
// The default logger object can be accessed using the spdlog::default_logger():
// For example, to add another sink to it:
```

[↑ Back to docs](spdlog_h_docs.md)

### `default_logger_raw`

```

SPDLOG_API spdlog::logger *default_logger_raw();

```

[↑ Back to docs](spdlog_h_docs.md)

### `define`

```
#ifndef SPDLOG_H
#define SPDLOG_H

```

[↑ Back to docs](spdlog_h_docs.md)

### `defined`

```

// Apply a user-defined function on all registered loggers
// Example:
```

[↑ Back to docs](spdlog_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/registry.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](spdlog_h_docs.md)

### `disable`

```

// disable global backtrace support
SPDLOG_API void disable_backtrace();
```

[↑ Back to docs](spdlog_h_docs.md)

### `disable_backtrace`

```
// disable global backtrace support
SPDLOG_API void disable_backtrace();

```

[↑ Back to docs](spdlog_h_docs.md)

### `doesn`

```

// Return an existing logger or nullptr if a logger with such a name doesn't
// exist.
```

[↑ Back to docs](spdlog_h_docs.md)

### `drop`

```
// Drop the reference to the given logger
SPDLOG_API void drop(const std::string &name);

```

[↑ Back to docs](spdlog_h_docs.md)

### `drop_all`

```
// Drop all references from the registry
SPDLOG_API void drop_all();

```

[↑ Back to docs](spdlog_h_docs.md)

### `dump`

```

// call dump backtrace on default logger
SPDLOG_API void dump_backtrace();
```

[↑ Back to docs](spdlog_h_docs.md)

### `dump_backtrace`

```
// call dump backtrace on default logger
SPDLOG_API void dump_backtrace();

```

[↑ Back to docs](spdlog_h_docs.md)

### `duration`

```
template <typename Rep, typename Period>
inline void flush_every(std::chrono::duration<Rep, Period> interval) {
    details::registry::instance().flus...
```

[↑ Back to docs](spdlog_h_docs.md)


## E

### `Each`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> fo...
```

[↑ Back to docs](spdlog_h_docs.md)

### `Example`

```
//
// Example:
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
```

[↑ Back to docs](spdlog_h_docs.md)

### `each`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> fo...
```

[↑ Back to docs](spdlog_h_docs.md)

### `else`

```
        (logger)->log(spdlog::source_loc{__FILE__, __LINE__, SPDLOG_FUNCTION}, level, __VA_ARGS__)
#else
    #define SPDLOG_LOGGER_CALL(logger, level,...
```

[↑ Back to docs](spdlog_h_docs.md)

### `enable`

```

// enable global backtrace support
SPDLOG_API void enable_backtrace(size_t n_messages);
```

[↑ Back to docs](spdlog_h_docs.md)

### `enable_backtrace`

```
// enable global backtrace support
SPDLOG_API void enable_backtrace(size_t n_messages);

```

[↑ Back to docs](spdlog_h_docs.md)

### `endif`

```
}
#endif

```

[↑ Back to docs](spdlog_h_docs.md)

### `environment`

```

// Initialize logger level based on environment configs.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `err`

```

// Set global error handler
SPDLOG_API void set_error_handler(void (*handler)(const std::string &msg));
```

[↑ Back to docs](spdlog_h_docs.md)

### `error`

```

// Set global error handler
SPDLOG_API void set_error_handler(void (*handler)(const std::string &msg));
```

[↑ Back to docs](spdlog_h_docs.md)

### `example`

```
// spdlog main header file.
// see example.cpp for usage example

```

[↑ Back to docs](spdlog_h_docs.md)

### `exist`

```

// Return an existing logger or nullptr if a logger with such a name doesn't
// exist.
```

[↑ Back to docs](spdlog_h_docs.md)

### `existing`

```

// Return an existing logger or nullptr if a logger with such a name doesn't
// exist.
```

[↑ Back to docs](spdlog_h_docs.md)

### `exists`

```
// Register the given logger with the given name
// Will throw if a logger with the same name already exists.
SPDLOG_API void register_logger(std::sha...
```

[↑ Back to docs](spdlog_h_docs.md)


## F

### `For`

```
// The default logger object can be accessed using the spdlog::default_logger():
// For example, to add another sink to it:
// spdlog::default_logger(...
```

[↑ Back to docs](spdlog_h_docs.md)

### `file`

```

// spdlog main header file.
// see example.cpp for usage example
```

[↑ Back to docs](spdlog_h_docs.md)

### `flush`

```
// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
// global set...
```

[↑ Back to docs](spdlog_h_docs.md)

### `flush_every`

```
template <typename Rep, typename Period>
inline void flush_every(std::chrono::duration<Rep, Period> interval) {
    details::registry::instance().flus...
```

[↑ Back to docs](spdlog_h_docs.md)

### `flush_on`

```
// Set a global flush level
SPDLOG_API void flush_on(level::level_enum log_level);

```

[↑ Back to docs](spdlog_h_docs.md)

### `flusher`

```

// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
```

[↑ Back to docs](spdlog_h_docs.md)

### `fmt`

```
                level::level_enum lvl,
                format_string_t<Args...> fmt,
                Args &&...args) {
```

[↑ Back to docs](spdlog_h_docs.md)

### `for`

```
// spdlog main header file.
// see example.cpp for usage example

```

[↑ Back to docs](spdlog_h_docs.md)

### `format`

```
// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
// global set...
```

[↑ Back to docs](spdlog_h_docs.md)

### `format_string_t`

```
                level::level_enum lvl,
                format_string_t<Args...> fmt,
                Args &&...args) {
```

[↑ Back to docs](spdlog_h_docs.md)

### `formatter`

```
// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
// global set...
```

[↑ Back to docs](spdlog_h_docs.md)

### `forward`

```
    return default_factory::create<Sink>(std::move(logger_name),
                                         std::forward<SinkArgs>(sink_args)...);
}
```

[↑ Back to docs](spdlog_h_docs.md)

### `from`

```

// Drop all references from the registry
SPDLOG_API void drop_all();
```

[↑ Back to docs](spdlog_h_docs.md)

### `fun`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](spdlog_h_docs.md)

### `function`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](spdlog_h_docs.md)

### `functional`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](spdlog_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)

### `Get`

```

// Get global logging level
SPDLOG_API level::level_enum get_level();
```

[↑ Back to docs](spdlog_h_docs.md)

### `get`

```
// exist.
// example: spdlog::get("my_logger")->info("hello {}", "world");
SPDLOG_API std::shared_ptr<logger> get(const std::string &name);
```

[↑ Back to docs](spdlog_h_docs.md)

### `get_level`

```
// Get global logging level
SPDLOG_API level::level_enum get_level();

```

[↑ Back to docs](spdlog_h_docs.md)

### `given`

```

// Register the given logger with the given name
// Will throw if a logger with the same name already exists.
```

[↑ Back to docs](spdlog_h_docs.md)

### `global`

```
// The logger's level, formatter and flush level will be set according to the
// global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)


## H

### `handler`

```

// Set global error handler
SPDLOG_API void set_error_handler(void (*handler)(const std::string &msg));
```

[↑ Back to docs](spdlog_h_docs.md)

### `header`

```

// spdlog main header file.
// see example.cpp for usage example
```

[↑ Back to docs](spdlog_h_docs.md)

### `hello`

```
// exist.
// example: spdlog::get("my_logger")->info("hello {}", "world");
SPDLOG_API std::shared_ptr<logger> get(const std::string &name);
```

[↑ Back to docs](spdlog_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)


## I

### `IMPORTANT`

```
//
// IMPORTANT:
// The default API is thread safe (for _mt loggers), but:
```

[↑ Back to docs](spdlog_h_docs.md)

### `Initialize`

```

// Initialize and register a logger,
// formatter and flush level will be set according the global settings.
```

[↑ Back to docs](spdlog_h_docs.md)

### `ifdef`

```

#ifdef SPDLOG_WCHAR_TO_UTF8_SUPPORT
template <typename... Args>
```

[↑ Back to docs](spdlog_h_docs.md)

### `ifndef`

```

#ifndef SPDLOG_H
#define SPDLOG_H
```

[↑ Back to docs](spdlog_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](spdlog_h_docs.md)

### `including`

```
//
// define SPDLOG_ACTIVE_LEVEL to one of those (before including spdlog.h):
// SPDLOG_LEVEL_TRACE,
```

[↑ Back to docs](spdlog_h_docs.md)

### `info`

```
// exist.
// example: spdlog::get("my_logger")->info("hello {}", "world");
SPDLOG_API std::shared_ptr<logger> get(const std::string &name);
```

[↑ Back to docs](spdlog_h_docs.md)

### `initialize_logger`

```
//   auto mylogger = std::make_shared<spdlog::logger>("mylogger", ...);
//   spdlog::initialize_logger(mylogger);
SPDLOG_API void initialize_logger(st...
```

[↑ Back to docs](spdlog_h_docs.md)

### `initializing`

```
//
// Useful for initializing manually created loggers with the global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `inl`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    r...
```

[↑ Back to docs](spdlog_h_docs.md)

### `inline`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    r...
```

[↑ Back to docs](spdlog_h_docs.md)

### `instance`

```
inline void flush_every(std::chrono::duration<Rep, Period> interval) {
    details::registry::instance().flush_every(interval);
}
```

[↑ Back to docs](spdlog_h_docs.md)

### `interval`

```
template <typename Rep, typename Period>
inline void flush_every(std::chrono::duration<Rep, Period> interval) {
    details::registry::instance().flus...
```

[↑ Back to docs](spdlog_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `level`

```
// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
// global set...
```

[↑ Back to docs](spdlog_h_docs.md)

### `level_enum`

```
// Get global logging level
SPDLOG_API level::level_enum get_level();

```

[↑ Back to docs](spdlog_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `local`

```
SPDLOG_API void set_pattern(std::string pattern,
                            pattern_time_type time_type = pattern_time_type::local);

```

[↑ Back to docs](spdlog_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)

### `log_level`

```
// Set the global logging level
SPDLOG_API void set_level(level::level_enum log_level);

```

[↑ Back to docs](spdlog_h_docs.md)

### `logger`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/logger.h>
#include <spdlog/version.h>
```

[↑ Back to docs](spdlog_h_docs.md)

### `logger_name`

```
// Example:
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
template <typename Sink, typename... SinkArgs>
```

[↑ Back to docs](spdlog_h_docs.md)

### `loggers`

```
//
// Useful for initializing manually created loggers with the global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `logging`

```

// Get global logging level
SPDLOG_API level::level_enum get_level();
```

[↑ Back to docs](spdlog_h_docs.md)

### `lvl`

```
// Determine whether the default logger should log messages with a certain level
SPDLOG_API bool should_log(level::level_enum lvl);

```

[↑ Back to docs](spdlog_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)

### `Message`

```
// API for using default logger (stdout_color_mt),
// e.g.: spdlog::info("Message {}", 1);
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `main`

```

// spdlog main header file.
// see example.cpp for usage example
```

[↑ Back to docs](spdlog_h_docs.md)

### `make_shared`

```
// Example:
//   auto mylogger = std::make_shared<spdlog::logger>("mylogger", ...);
//   spdlog::initialize_logger(mylogger);
```

[↑ Back to docs](spdlog_h_docs.md)

### `manually`

```
//
// Useful for initializing manually created loggers with the global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `memory`

```
#include <functional>
#include <memory>
#include <string>
```

[↑ Back to docs](spdlog_h_docs.md)

### `messages`

```
// enable global backtrace support
SPDLOG_API void enable_backtrace(size_t n_messages);

```

[↑ Back to docs](spdlog_h_docs.md)

### `move`

```
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    return default_factory::create<Sink>(std::move(l...
```

[↑ Back to docs](spdlog_h_docs.md)

### `msg`

```
// Set global error handler
SPDLOG_API void set_error_handler(void (*handler)(const std::string &msg));

```

[↑ Back to docs](spdlog_h_docs.md)

### `my_logger`

```
// exist.
// example: spdlog::get("my_logger")->info("hello {}", "world");
SPDLOG_API std::shared_ptr<logger> get(const std::string &name);
```

[↑ Back to docs](spdlog_h_docs.md)

### `mylogger`

```
// Example:
//   auto mylogger = std::make_shared<spdlog::logger>("mylogger", ...);
//   spdlog::initialize_logger(mylogger);
```

[↑ Back to docs](spdlog_h_docs.md)


## N

### `n_messages`

```
// enable global backtrace support
SPDLOG_API void enable_backtrace(size_t n_messages);

```

[↑ Back to docs](spdlog_h_docs.md)

### `name`

```

namespace spdlog {

```

[↑ Back to docs](spdlog_h_docs.md)

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](spdlog_h_docs.md)

### `new_logger`

```
//
// The default logger can be replaced using spdlog::set_default_logger(new_logger).
// For example, to replace it with a file logger.
```

[↑ Back to docs](spdlog_h_docs.md)

### `not`

```
// The default logger object can be accessed using the spdlog::default_logger():
// For example, to add another sink to it:
// spdlog::default_logger(...
```

[↑ Back to docs](spdlog_h_docs.md)

### `nullptr`

```

// Return an existing logger or nullptr if a logger with such a name doesn't
// exist.
```

[↑ Back to docs](spdlog_h_docs.md)


## O

### `object`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> fo...
```

[↑ Back to docs](spdlog_h_docs.md)

### `on`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](spdlog_h_docs.md)

### `one`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> fo...
```

[↑ Back to docs](spdlog_h_docs.md)

### `only`

```
// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
template <typename Rep, typename Period>
```

[↑ Back to docs](spdlog_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)


## P

### `Period`

```
// Warning: Use only if all your loggers are thread safe!
template <typename Rep, typename Period>
inline void flush_every(std::chrono::duration<Rep, ...
```

[↑ Back to docs](spdlog_h_docs.md)

### `pattern`

```
// Set global format string.
// example: spdlog::set_pattern("%Y-%m-%d %H:%M:%S.%e %l : %v");
SPDLOG_API void set_pattern(std::string pattern,
```

[↑ Back to docs](spdlog_h_docs.md)

### `pattern_time_type`

```
SPDLOG_API void set_pattern(std::string pattern,
                            pattern_time_type time_type = pattern_time_type::local);

```

[↑ Back to docs](spdlog_h_docs.md)

### `periodic`

```

// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
```

[↑ Back to docs](spdlog_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](spdlog_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)

### `push_back`

```
// For example, to add another sink to it:
// spdlog::default_logger()->sinks().push_back(some_sink);
//
```

[↑ Back to docs](spdlog_h_docs.md)


## R

### `Register`

```

// Register the given logger with the given name
// Will throw if a logger with the same name already exists.
```

[↑ Back to docs](spdlog_h_docs.md)

### `Rep`

```
// Warning: Use only if all your loggers are thread safe!
template <typename Rep, typename Period>
inline void flush_every(std::chrono::duration<Rep, ...
```

[↑ Back to docs](spdlog_h_docs.md)

### `Restart`

```

// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
```

[↑ Back to docs](spdlog_h_docs.md)

### `Return`

```

// Return an existing logger or nullptr if a logger with such a name doesn't
// exist.
```

[↑ Back to docs](spdlog_h_docs.md)

### `reference`

```

// Drop the reference to the given logger
SPDLOG_API void drop(const std::string &name);
```

[↑ Back to docs](spdlog_h_docs.md)

### `references`

```

// Drop all references from the registry
SPDLOG_API void drop_all();
```

[↑ Back to docs](spdlog_h_docs.md)

### `register`

```

// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
```

[↑ Back to docs](spdlog_h_docs.md)

### `register_logger`

```
// Will throw if a logger with the same name already exists.
SPDLOG_API void register_logger(std::shared_ptr<logger> logger);

```

[↑ Back to docs](spdlog_h_docs.md)

### `register_or_replace`

```
// Will replace any existing logger with the same name.
SPDLOG_API void register_or_replace(std::shared_ptr<logger> logger);

```

[↑ Back to docs](spdlog_h_docs.md)

### `registered`

```

// Apply a user-defined function on all registered loggers
// Example:
```

[↑ Back to docs](spdlog_h_docs.md)

### `registration`

```

// Automatic registration of loggers when using spdlog::create() or spdlog::create_async
SPDLOG_API void set_automatic_registration(bool automatic_re...
```

[↑ Back to docs](spdlog_h_docs.md)

### `registry`

```
#include <spdlog/common.h>
#include <spdlog/details/registry.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](spdlog_h_docs.md)

### `replace`

```
// Register the given logger with the given name
// Will replace any existing logger with the same name.
SPDLOG_API void register_or_replace(std::shar...
```

[↑ Back to docs](spdlog_h_docs.md)

### `replaced`

```
//
// The default logger can be replaced using spdlog::set_default_logger(new_logger).
// For example, to replace it with a file logger.
```

[↑ Back to docs](spdlog_h_docs.md)

### `return`

```
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    return default_factory::create<Sink>(std::move(l...
```

[↑ Back to docs](spdlog_h_docs.md)

### `running`

```

// stop any running threads started by spdlog and clean registry loggers
SPDLOG_API void shutdown();
```

[↑ Back to docs](spdlog_h_docs.md)


## S

### `SPDLOG_ACTIVE_LEVEL`

```
//
// define SPDLOG_ACTIVE_LEVEL to one of those (before including spdlog.h):
// SPDLOG_LEVEL_TRACE,
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_API`

```
//   spdlog::initialize_logger(mylogger);
SPDLOG_API void initialize_logger(std::shared_ptr<logger> logger);

```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_CRITICAL`

```
        SPDLOG_LOGGER_CALL(logger, spdlog::level::critical, __VA_ARGS__)
    #define SPDLOG_CRITICAL(...) SPDLOG_LOGGER_CRITICAL(spdlog::default_logge...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_DEBUG`

```
        SPDLOG_LOGGER_CALL(logger, spdlog::level::debug, __VA_ARGS__)
    #define SPDLOG_DEBUG(...) SPDLOG_LOGGER_DEBUG(spdlog::default_logger_raw(), ...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_ERROR`

```
        SPDLOG_LOGGER_CALL(logger, spdlog::level::err, __VA_ARGS__)
    #define SPDLOG_ERROR(...) SPDLOG_LOGGER_ERROR(spdlog::default_logger_raw(), __...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_FUNCTION`

```
    #define SPDLOG_LOGGER_CALL(logger, level, ...) \
        (logger)->log(spdlog::source_loc{__FILE__, __LINE__, SPDLOG_FUNCTION}, level, __VA_ARGS__...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_H`

```

#ifndef SPDLOG_H
#define SPDLOG_H
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "spdlog-inl.h"
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_INFO`

```
        SPDLOG_LOGGER_CALL(logger, spdlog::level::info, __VA_ARGS__)
    #define SPDLOG_INFO(...) SPDLOG_LOGGER_INFO(spdlog::default_logger_raw(), __V...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LEVEL`

```
//
// Useful for applying SPDLOG_LEVEL to manually created loggers.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LEVEL_CRITICAL`

```
// SPDLOG_LEVEL_ERROR,
// SPDLOG_LEVEL_CRITICAL,
// SPDLOG_LEVEL_OFF
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LEVEL_DEBUG`

```
// SPDLOG_LEVEL_TRACE,
// SPDLOG_LEVEL_DEBUG,
// SPDLOG_LEVEL_INFO,
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LEVEL_ERROR`

```
// SPDLOG_LEVEL_WARN,
// SPDLOG_LEVEL_ERROR,
// SPDLOG_LEVEL_CRITICAL,
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LEVEL_INFO`

```
// SPDLOG_LEVEL_DEBUG,
// SPDLOG_LEVEL_INFO,
// SPDLOG_LEVEL_WARN,
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LEVEL_OFF`

```
// SPDLOG_LEVEL_CRITICAL,
// SPDLOG_LEVEL_OFF
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LEVEL_TRACE`

```
// define SPDLOG_ACTIVE_LEVEL to one of those (before including spdlog.h):
// SPDLOG_LEVEL_TRACE,
// SPDLOG_LEVEL_DEBUG,
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LEVEL_WARN`

```
// SPDLOG_LEVEL_INFO,
// SPDLOG_LEVEL_WARN,
// SPDLOG_LEVEL_ERROR,
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LOGGER_CALL`

```
#ifndef SPDLOG_NO_SOURCE_LOC
    #define SPDLOG_LOGGER_CALL(logger, level, ...) \
        (logger)->log(spdlog::source_loc{__FILE__, __LINE__, SPDLOG_...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LOGGER_CRITICAL`

```
#if SPDLOG_ACTIVE_LEVEL <= SPDLOG_LEVEL_CRITICAL
    #define SPDLOG_LOGGER_CRITICAL(logger, ...) \
        SPDLOG_LOGGER_CALL(logger, spdlog::level::c...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LOGGER_DEBUG`

```
#if SPDLOG_ACTIVE_LEVEL <= SPDLOG_LEVEL_DEBUG
    #define SPDLOG_LOGGER_DEBUG(logger, ...) \
        SPDLOG_LOGGER_CALL(logger, spdlog::level::debug, ...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LOGGER_ERROR`

```
#if SPDLOG_ACTIVE_LEVEL <= SPDLOG_LEVEL_ERROR
    #define SPDLOG_LOGGER_ERROR(logger, ...) \
        SPDLOG_LOGGER_CALL(logger, spdlog::level::err, __...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LOGGER_INFO`

```
#if SPDLOG_ACTIVE_LEVEL <= SPDLOG_LEVEL_INFO
    #define SPDLOG_LOGGER_INFO(logger, ...) \
        SPDLOG_LOGGER_CALL(logger, spdlog::level::info, __V...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LOGGER_TRACE`

```
#if SPDLOG_ACTIVE_LEVEL <= SPDLOG_LEVEL_TRACE
    #define SPDLOG_LOGGER_TRACE(logger, ...) \
        SPDLOG_LOGGER_CALL(logger, spdlog::level::trace, ...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_LOGGER_WARN`

```
#if SPDLOG_ACTIVE_LEVEL <= SPDLOG_LEVEL_WARN
    #define SPDLOG_LOGGER_WARN(logger, ...) \
        SPDLOG_LOGGER_CALL(logger, spdlog::level::warn, __V...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_NO_SOURCE_LOC`

```

#ifndef SPDLOG_NO_SOURCE_LOC
    #define SPDLOG_LOGGER_CALL(logger, level, ...) \
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_TRACE`

```
        SPDLOG_LOGGER_CALL(logger, spdlog::level::trace, __VA_ARGS__)
    #define SPDLOG_TRACE(...) SPDLOG_LOGGER_TRACE(spdlog::default_logger_raw(), ...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_WARN`

```
        SPDLOG_LOGGER_CALL(logger, spdlog::level::warn, __VA_ARGS__)
    #define SPDLOG_WARN(...) SPDLOG_LOGGER_WARN(spdlog::default_logger_raw(), __V...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SPDLOG_WCHAR_TO_UTF8_SUPPORT`

```

#ifdef SPDLOG_WCHAR_TO_UTF8_SUPPORT
template <typename... Args>
```

[↑ Back to docs](spdlog_h_docs.md)

### `Set`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> fo...
```

[↑ Back to docs](spdlog_h_docs.md)

### `Sink`

```
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
template <typename Sink, typename... SinkArgs>
inline std::shared...
```

[↑ Back to docs](spdlog_h_docs.md)

### `SinkArgs`

```
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
template <typename Sink, typename... SinkArgs>
inline std::shared...
```

[↑ Back to docs](spdlog_h_docs.md)

### `Start`

```

// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
```

[↑ Back to docs](spdlog_h_docs.md)

### `safe`

```
// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
template <typename Rep, typename Period>
```

[↑ Back to docs](spdlog_h_docs.md)

### `same`

```
// Register the given logger with the given name
// Will throw if a logger with the same name already exists.
SPDLOG_API void register_logger(std::sha...
```

[↑ Back to docs](spdlog_h_docs.md)

### `see`

```
// spdlog main header file.
// see example.cpp for usage example

```

[↑ Back to docs](spdlog_h_docs.md)

### `set`

```
// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
// global set...
```

[↑ Back to docs](spdlog_h_docs.md)

### `set_automatic_registration`

```
// Automatic registration of loggers when using spdlog::create() or spdlog::create_async
SPDLOG_API void set_automatic_registration(bool automatic_reg...
```

[↑ Back to docs](spdlog_h_docs.md)

### `set_default_logger`

```
//
// The default logger can be replaced using spdlog::set_default_logger(new_logger).
// For example, to replace it with a file logger.
```

[↑ Back to docs](spdlog_h_docs.md)

### `set_error_handler`

```
// Set global error handler
SPDLOG_API void set_error_handler(void (*handler)(const std::string &msg));

```

[↑ Back to docs](spdlog_h_docs.md)

### `set_formatter`

```
// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> for...
```

[↑ Back to docs](spdlog_h_docs.md)

### `set_level`

```
// Set the global logging level
SPDLOG_API void set_level(level::level_enum log_level);

```

[↑ Back to docs](spdlog_h_docs.md)

### `set_pattern`

```
// Set global format string.
// example: spdlog::set_pattern("%Y-%m-%d %H:%M:%S.%e %l : %v");
SPDLOG_API void set_pattern(std::string pattern,
```

[↑ Back to docs](spdlog_h_docs.md)

### `settings`

```
// The logger's level, formatter and flush level will be set according to the
// global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `shared_ptr`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    r...
```

[↑ Back to docs](spdlog_h_docs.md)

### `should`

```

// Determine whether the default logger should log messages with a certain level
SPDLOG_API bool should_log(level::level_enum lvl);
```

[↑ Back to docs](spdlog_h_docs.md)

### `should_log`

```
// Determine whether the default logger should log messages with a certain level
SPDLOG_API bool should_log(level::level_enum lvl);

```

[↑ Back to docs](spdlog_h_docs.md)

### `shutdown`

```
// stop any running threads started by spdlog and clean registry loggers
SPDLOG_API void shutdown();

```

[↑ Back to docs](spdlog_h_docs.md)

### `sink`

```

// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
```

[↑ Back to docs](spdlog_h_docs.md)

### `sink_args`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    r...
```

[↑ Back to docs](spdlog_h_docs.md)

### `sinks`

```
// For example, to add another sink to it:
// spdlog::default_logger()->sinks().push_back(some_sink);
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `size_t`

```
// enable global backtrace support
SPDLOG_API void enable_backtrace(size_t n_messages);

```

[↑ Back to docs](spdlog_h_docs.md)

### `some_sink`

```
// For example, to add another sink to it:
// spdlog::default_logger()->sinks().push_back(some_sink);
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `source`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `source_loc`

```
template <typename... Args>
inline void log(source_loc source,
                level::level_enum lvl,
```

[↑ Back to docs](spdlog_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](spdlog_h_docs.md)

### `started`

```

// stop any running threads started by spdlog and clean registry loggers
SPDLOG_API void shutdown();
```

[↑ Back to docs](spdlog_h_docs.md)

### `std`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create(std::string logger_name, SinkArgs &&...sink_args) {
    r...
```

[↑ Back to docs](spdlog_h_docs.md)

### `stdout_color_mt`

```

// API for using default logger (stdout_color_mt),
// e.g.: spdlog::info("Message {}", 1);
```

[↑ Back to docs](spdlog_h_docs.md)

### `stop`

```

// stop any running threads started by spdlog and clean registry loggers
SPDLOG_API void shutdown();
```

[↑ Back to docs](spdlog_h_docs.md)

### `string`

```
#include <memory>
#include <string>

```

[↑ Back to docs](spdlog_h_docs.md)

### `such`

```

// Return an existing logger or nullptr if a logger with such a name doesn't
// exist.
```

[↑ Back to docs](spdlog_h_docs.md)

### `support`

```

// enable global backtrace support
SPDLOG_API void enable_backtrace(size_t n_messages);
```

[↑ Back to docs](spdlog_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/registry.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/logger.h>
```

[↑ Back to docs](spdlog_h_docs.md)


## T

### `T`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `The`

```
// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
// global set...
```

[↑ Back to docs](spdlog_h_docs.md)

### `template`

```

// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
```

[↑ Back to docs](spdlog_h_docs.md)

### `templated`

```

// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
```

[↑ Back to docs](spdlog_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `this`

```

// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> fo...
```

[↑ Back to docs](spdlog_h_docs.md)

### `those`

```
//
// define SPDLOG_ACTIVE_LEVEL to one of those (before including spdlog.h):
// SPDLOG_LEVEL_TRACE,
```

[↑ Back to docs](spdlog_h_docs.md)

### `thread`

```

// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
```

[↑ Back to docs](spdlog_h_docs.md)

### `threads`

```

// stop any running threads started by spdlog and clean registry loggers
SPDLOG_API void shutdown();
```

[↑ Back to docs](spdlog_h_docs.md)

### `throw`

```
// Register the given logger with the given name
// Will throw if a logger with the same name already exists.
SPDLOG_API void register_logger(std::sha...
```

[↑ Back to docs](spdlog_h_docs.md)

### `time`

```
SPDLOG_API void set_pattern(std::string pattern,
                            pattern_time_type time_type = pattern_time_type::local);

```

[↑ Back to docs](spdlog_h_docs.md)

### `time_type`

```
SPDLOG_API void set_pattern(std::string pattern,
                            pattern_time_type time_type = pattern_time_type::local);

```

[↑ Back to docs](spdlog_h_docs.md)

### `trace`

```

// enable global backtrace support
SPDLOG_API void enable_backtrace(size_t n_messages);
```

[↑ Back to docs](spdlog_h_docs.md)

### `type`

```

// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
```

[↑ Back to docs](spdlog_h_docs.md)

### `typename`

```
//   spdlog::create<daily_file_sink_st>("logger_name", "dailylog_filename", 11, 59);
template <typename Sink, typename... SinkArgs>
inline std::shared...
```

[↑ Back to docs](spdlog_h_docs.md)


## U

### `Use`

```
//
// Useful for initializing manually created loggers with the global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `Useful`

```
//
// Useful for initializing manually created loggers with the global settings.
//
```

[↑ Back to docs](spdlog_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](spdlog_h_docs.md)

### `unique_ptr`

```
// Set global formatter. Each sink in each logger will get a clone of this object
SPDLOG_API void set_formatter(std::unique_ptr<spdlog::formatter> for...
```

[↑ Back to docs](spdlog_h_docs.md)

### `usage`

```
// spdlog main header file.
// see example.cpp for usage example

```

[↑ Back to docs](spdlog_h_docs.md)

### `used`

```
// The default API is thread safe (for _mt loggers), but:
// set_default_logger() *should not* be used concurrently with the default API.
// e.g., do ...
```

[↑ Back to docs](spdlog_h_docs.md)

### `user`

```

// Apply a user-defined function on all registered loggers
// Example:
```

[↑ Back to docs](spdlog_h_docs.md)

### `using`

```

using default_factory = synchronous_factory;

```

[↑ Back to docs](spdlog_h_docs.md)


## V

### `version`

```
#include <spdlog/logger.h>
#include <spdlog/version.h>

```

[↑ Back to docs](spdlog_h_docs.md)

### `void`

```
//   spdlog::initialize_logger(mylogger);
SPDLOG_API void initialize_logger(std::shared_ptr<logger> logger);

```

[↑ Back to docs](spdlog_h_docs.md)


## W

### `Warning`

```
// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
template <typename Rep, typename Period>
```

[↑ Back to docs](spdlog_h_docs.md)

### `Will`

```
// Register the given logger with the given name
// Will throw if a logger with the same name already exists.
SPDLOG_API void register_logger(std::sha...
```

[↑ Back to docs](spdlog_h_docs.md)

### `warn`

```
template <typename... Args>
inline void warn(format_string_t<Args...> fmt, Args &&...args) {
    default_logger_raw()->warn(fmt, std::forward<Args>(ar...
```

[↑ Back to docs](spdlog_h_docs.md)

### `wformat_string_t`

```
                level::level_enum lvl,
                wformat_string_t<Args...> fmt,
                Args &&...args) {
```

[↑ Back to docs](spdlog_h_docs.md)

### `when`

```

// Automatic registration of loggers when using spdlog::create() or spdlog::create_async
SPDLOG_API void set_automatic_registration(bool automatic_re...
```

[↑ Back to docs](spdlog_h_docs.md)

### `whether`

```

// Determine whether the default logger should log messages with a certain level
SPDLOG_API bool should_log(level::level_enum lvl);
```

[↑ Back to docs](spdlog_h_docs.md)

### `while`

```
// set_default_logger() *should not* be used concurrently with the default API.
// e.g., do not call set_default_logger() from one thread while callin...
```

[↑ Back to docs](spdlog_h_docs.md)

### `will`

```
// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
// global set...
```

[↑ Back to docs](spdlog_h_docs.md)

### `with`

```

// Create and register a logger with a templated sink type
// The logger's level, formatter and flush level will be set according to the
```

[↑ Back to docs](spdlog_h_docs.md)

### `world`

```
// exist.
// example: spdlog::get("my_logger")->info("hello {}", "world");
SPDLOG_API std::shared_ptr<logger> get(const std::string &name);
```

[↑ Back to docs](spdlog_h_docs.md)


## Y

### `your`

```
// Start/Restart a periodic flusher thread
// Warning: Use only if all your loggers are thread safe!
template <typename Rep, typename Period>
```

[↑ Back to docs](spdlog_h_docs.md)


## _

### `_mt`

```

// API for using default logger (stdout_color_mt),
// e.g.: spdlog::info("Message {}", 1);
```

[↑ Back to docs](spdlog_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
