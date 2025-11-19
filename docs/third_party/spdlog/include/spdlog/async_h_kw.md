# Keywords Index: async.h

**Source:** `third_party/spdlog/include/spdlog/async.h`
**Total Keywords:** 133

---


## A

### `All`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `Async`

```
//
// Async logging using global thread pool
// All loggers created here share same global thread pool.
```

[↑ Back to docs](async_h_docs.md)

### `actual`

```
// logger.
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
```

[↑ Back to docs](async_h_docs.md)

### `all`

```
// destruction will defer
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr ...
```

[↑ Back to docs](async_h_docs.md)

### `along`

```
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along with a shared pointer to the
// logger.
```

[↑ Back to docs](async_h_docs.md)

### `already`

```
// async logger factory - creates async loggers backed with thread pool.
// if a global thread pool doesn't already exist, create it with default queu...
```

[↑ Back to docs](async_h_docs.md)

### `and`

```
// if a global thread pool doesn't already exist, create it with default queue
// size of 8192 items and single thread.
template <async_overflow_polic...
```

[↑ Back to docs](async_h_docs.md)

### `are`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `args`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<async_logger> create(std::string logger_name, SinkArgs &&...args) {
    ...
```

[↑ Back to docs](async_h_docs.md)

### `async`

```

#include <spdlog/async_logger.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](async_h_docs.md)

### `async_factory`

```
template <async_overflow_policy OverflowPolicy = async_overflow_policy::block>
struct async_factory_impl {
    template <typename Sink, typename... Si...
```

[↑ Back to docs](async_h_docs.md)

### `async_factory_impl`

```
template <async_overflow_policy OverflowPolicy = async_overflow_policy::block>
struct async_factory_impl {
    template <typename Sink, typename... Si...
```

[↑ Back to docs](async_h_docs.md)

### `async_factory_nonblock`

```
using async_factory = async_factory_impl<async_overflow_policy::block>;
using async_factory_nonblock = async_factory_impl<async_overflow_policy::overr...
```

[↑ Back to docs](async_h_docs.md)

### `async_logger`

```

#include <spdlog/async_logger.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](async_h_docs.md)

### `async_overflow_policy`

```
// size of 8192 items and single thread.
template <async_overflow_policy OverflowPolicy = async_overflow_policy::block>
struct async_factory_impl {
```

[↑ Back to docs](async_h_docs.md)

### `auto`

```
    static std::shared_ptr<async_logger> create(std::string logger_name, SinkArgs &&...args) {
        auto &registry_inst = details::registry::instan...
```

[↑ Back to docs](async_h_docs.md)


## B

### `backed`

```

// async logger factory - creates async loggers backed with thread pool.
// if a global thread pool doesn't already exist, create it with default que...
```

[↑ Back to docs](async_h_docs.md)

### `because`

```
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr to the
// originating logg...
```

[↑ Back to docs](async_h_docs.md)

### `block`

```
// size of 8192 items and single thread.
template <async_overflow_policy OverflowPolicy = async_overflow_policy::block>
struct async_factory_impl {
```

[↑ Back to docs](async_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_h_docs.md)

### `const`

```
namespace details {
static const size_t default_async_q_size = 8192;
}
```

[↑ Back to docs](async_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_h_docs.md)

### `create`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `create_async`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create_async(std::string logger_name,
                          ...
```

[↑ Back to docs](async_h_docs.md)

### `create_async_nb`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create_async_nb(std::string logger_name,
                       ...
```

[↑ Back to docs](async_h_docs.md)

### `created`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `creates`

```

// async logger factory - creates async loggers backed with thread pool.
// if a global thread pool doesn't already exist, create it with default que...
```

[↑ Back to docs](async_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)

### `default`

```
namespace details {
static const size_t default_async_q_size = 8192;
}
```

[↑ Back to docs](async_h_docs.md)

### `default_async_q_size`

```
namespace details {
static const size_t default_async_q_size = 8192;
}
```

[↑ Back to docs](async_h_docs.md)

### `defer`

```
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
// until all its messages are processed by th...
```

[↑ Back to docs](async_h_docs.md)

### `deleted`

```
// logger.
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
```

[↑ Back to docs](async_h_docs.md)

### `destruction`

```
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
// until all its messages are processed by th...
```

[↑ Back to docs](async_h_docs.md)

### `details`

```
#include <spdlog/async_logger.h>
#include <spdlog/details/registry.h>
#include <spdlog/details/thread_pool.h>
```

[↑ Back to docs](async_h_docs.md)

### `doesn`

```
// async logger factory - creates async loggers backed with thread pool.
// if a global thread pool doesn't already exist, create it with default queu...
```

[↑ Back to docs](async_h_docs.md)


## E

### `Each`

```
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along with a shared pointer to the
// logger.
```

[↑ Back to docs](async_h_docs.md)

### `each`

```
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr to the
// originating logg...
```

[↑ Back to docs](async_h_docs.md)

### `exist`

```
// async logger factory - creates async loggers backed with thread pool.
// if a global thread pool doesn't already exist, create it with default queu...
```

[↑ Back to docs](async_h_docs.md)

### `exists`

```

        // create global thread pool if not already exists..

```

[↑ Back to docs](async_h_docs.md)


## F

### `factory`

```

// async logger factory - creates async loggers backed with thread pool.
// if a global thread pool doesn't already exist, create it with default que...
```

[↑ Back to docs](async_h_docs.md)

### `forward`

```

        auto sink = std::make_shared<Sink>(std::forward<SinkArgs>(args)...);
        auto new_logger = std::make_shared<async_logger>(std::move(logge...
```

[↑ Back to docs](async_h_docs.md)

### `function`

```

#include <functional>
#include <memory>
```

[↑ Back to docs](async_h_docs.md)

### `functional`

```

#include <functional>
#include <memory>
```

[↑ Back to docs](async_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_h_docs.md)

### `get`

```
        std::lock_guard<std::recursive_mutex> tp_lock(mutex);
        auto tp = registry_inst.get_tp();
        if (tp == nullptr) {
```

[↑ Back to docs](async_h_docs.md)

### `get_tp`

```
        std::lock_guard<std::recursive_mutex> tp_lock(mutex);
        auto tp = registry_inst.get_tp();
        if (tp == nullptr) {
```

[↑ Back to docs](async_h_docs.md)

### `global`

```
//
// Async logging using global thread pool
// All loggers created here share same global thread pool.
```

[↑ Back to docs](async_h_docs.md)


## H

### `having`

```
// logger.
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
```

[↑ Back to docs](async_h_docs.md)

### `here`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `holds`

```
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr to the
// originating logg...
```

[↑ Back to docs](async_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)


## I

### `include`

```

#include <spdlog/async_logger.h>
#include <spdlog/details/registry.h>
```

[↑ Back to docs](async_h_docs.md)

### `init_thread_pool`

```
// set global thread pool.
inline void init_thread_pool(size_t q_size,
                             size_t thread_count,
```

[↑ Back to docs](async_h_docs.md)

### `initialize_logger`

```
                                                         std::move(tp), OverflowPolicy);
        registry_inst.initialize_logger(new_logger);
        ...
```

[↑ Back to docs](async_h_docs.md)

### `inline`

```
template <typename Sink, typename... SinkArgs>
inline std::shared_ptr<spdlog::logger> create_async(std::string logger_name,
                          ...
```

[↑ Back to docs](async_h_docs.md)

### `instance`

```
    static std::shared_ptr<async_logger> create(std::string logger_name, SinkArgs &&...args) {
        auto &registry_inst = details::registry::instan...
```

[↑ Back to docs](async_h_docs.md)

### `items`

```
// if a global thread pool doesn't already exist, create it with default queue
// size of 8192 items and single thread.
template <async_overflow_polic...
```

[↑ Back to docs](async_h_docs.md)

### `its`

```
// destruction will defer
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr ...
```

[↑ Back to docs](async_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)

### `lock_guard`

```
        auto &mutex = registry_inst.tp_mutex();
        std::lock_guard<std::recursive_mutex> tp_lock(mutex);
        auto tp = registry_inst.get_tp()...
```

[↑ Back to docs](async_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_h_docs.md)

### `logger`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `logger_name`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<async_logger> create(std::string logger_name, SinkArgs &&...args) {
    ...
```

[↑ Back to docs](async_h_docs.md)

### `loggers`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `logging`

```
//
// Async logging using global thread pool
// All loggers created here share same global thread pool.
```

[↑ Back to docs](async_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_h_docs.md)

### `make_shared`

```
        if (tp == nullptr) {
            tp = std::make_shared<details::thread_pool>(details::default_async_q_size, 1U);
            registry_inst.set...
```

[↑ Back to docs](async_h_docs.md)

### `memory`

```
#include <functional>
#include <memory>
#include <mutex>
```

[↑ Back to docs](async_h_docs.md)

### `message`

```
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along with a shared pointer to the
// logger.
```

[↑ Back to docs](async_h_docs.md)

### `messages`

```
// logger.
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
```

[↑ Back to docs](async_h_docs.md)

### `move`

```
        auto sink = std::make_shared<Sink>(std::forward<SinkArgs>(args)...);
        auto new_logger = std::make_shared<async_logger>(std::move(logger...
```

[↑ Back to docs](async_h_docs.md)

### `mutex`

```
#include <memory>
#include <mutex>

```

[↑ Back to docs](async_h_docs.md)


## N

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](async_h_docs.md)

### `new_logger`

```
        auto sink = std::make_shared<Sink>(std::forward<SinkArgs>(args)...);
        auto new_logger = std::make_shared<async_logger>(std::move(logger...
```

[↑ Back to docs](async_h_docs.md)

### `not`

```

        // create global thread pool if not already exists..

```

[↑ Back to docs](async_h_docs.md)

### `nullptr`

```
        auto tp = registry_inst.get_tp();
        if (tp == nullptr) {
            tp = std::make_shared<details::thread_pool>(details::default_async_...
```

[↑ Back to docs](async_h_docs.md)


## O

### `OverflowPolicy`

```
// size of 8192 items and single thread.
template <async_overflow_policy OverflowPolicy = async_overflow_policy::block>
struct async_factory_impl {
```

[↑ Back to docs](async_h_docs.md)

### `on_thread_start`

```
                             size_t thread_count,
                             std::function<void()> on_thread_start,
                             std...
```

[↑ Back to docs](async_h_docs.md)

### `on_thread_stop`

```
                             std::function<void()> on_thread_start,
                             std::function<void()> on_thread_stop) {
    auto tp =...
```

[↑ Back to docs](async_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](async_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)

### `originating`

```
// This is because each message in the queue holds a shared_ptr to the
// originating logger.

```

[↑ Back to docs](async_h_docs.md)

### `overrun_oldest`

```
using async_factory = async_factory_impl<async_overflow_policy::block>;
using async_factory_nonblock = async_factory_impl<async_overflow_policy::overr...
```

[↑ Back to docs](async_h_docs.md)


## P

### `pending`

```
// logger.
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
```

[↑ Back to docs](async_h_docs.md)

### `pointer`

```
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along with a shared pointer to the
// logger.
```

[↑ Back to docs](async_h_docs.md)

### `pool`

```
//
// Async logging using global thread pool
// All loggers created here share same global thread pool.
```

[↑ Back to docs](async_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](async_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_h_docs.md)

### `processed`

```
// destruction will defer
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr ...
```

[↑ Back to docs](async_h_docs.md)

### `pushed`

```
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along with a shared pointer to the
// logger.
```

[↑ Back to docs](async_h_docs.md)


## Q

### `q_size`

```
namespace details {
static const size_t default_async_q_size = 8192;
}
```

[↑ Back to docs](async_h_docs.md)

### `queue`

```
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along with a shared pointer to the
// logger.
```

[↑ Back to docs](async_h_docs.md)


## R

### `recursive_mutex`

```
        auto &mutex = registry_inst.tp_mutex();
        std::lock_guard<std::recursive_mutex> tp_lock(mutex);
        auto tp = registry_inst.get_tp()...
```

[↑ Back to docs](async_h_docs.md)

### `registry`

```
#include <spdlog/async_logger.h>
#include <spdlog/details/registry.h>
#include <spdlog/details/thread_pool.h>
```

[↑ Back to docs](async_h_docs.md)

### `registry_inst`

```
    static std::shared_ptr<async_logger> create(std::string logger_name, SinkArgs &&...args) {
        auto &registry_inst = details::registry::instan...
```

[↑ Back to docs](async_h_docs.md)

### `return`

```
        registry_inst.initialize_logger(new_logger);
        return new_logger;
    }
```

[↑ Back to docs](async_h_docs.md)


## S

### `Sink`

```
struct async_factory_impl {
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<async_logger> create(std::string logger_name...
```

[↑ Back to docs](async_h_docs.md)

### `SinkArgs`

```
struct async_factory_impl {
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<async_logger> create(std::string logger_name...
```

[↑ Back to docs](async_h_docs.md)

### `same`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `set`

```
            tp = std::make_shared<details::thread_pool>(details::default_async_q_size, 1U);
            registry_inst.set_tp(tp);
        }
```

[↑ Back to docs](async_h_docs.md)

### `set_tp`

```
            tp = std::make_shared<details::thread_pool>(details::default_async_q_size, 1U);
            registry_inst.set_tp(tp);
        }
```

[↑ Back to docs](async_h_docs.md)

### `share`

```
// Async logging using global thread pool
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along wi...
```

[↑ Back to docs](async_h_docs.md)

### `shared`

```
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along with a shared pointer to the
// logger.
```

[↑ Back to docs](async_h_docs.md)

### `shared_ptr`

```
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr to the
// originating logg...
```

[↑ Back to docs](async_h_docs.md)

### `single`

```
// if a global thread pool doesn't already exist, create it with default queue
// size of 8192 items and single thread.
template <async_overflow_polic...
```

[↑ Back to docs](async_h_docs.md)

### `sink`

```

        auto sink = std::make_shared<Sink>(std::forward<SinkArgs>(args)...);
        auto new_logger = std::make_shared<async_logger>(std::move(logge...
```

[↑ Back to docs](async_h_docs.md)

### `sink_args`

```
inline std::shared_ptr<spdlog::logger> create_async(std::string logger_name,
                                                    SinkArgs &&...sink_ar...
```

[↑ Back to docs](async_h_docs.md)

### `size`

```
namespace details {
static const size_t default_async_q_size = 8192;
}
```

[↑ Back to docs](async_h_docs.md)

### `size_t`

```
namespace details {
static const size_t default_async_q_size = 8192;
}
```

[↑ Back to docs](async_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_h_docs.md)

### `static`

```
namespace details {
static const size_t default_async_q_size = 8192;
}
```

[↑ Back to docs](async_h_docs.md)

### `std`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<async_logger> create(std::string logger_name, SinkArgs &&...args) {
    ...
```

[↑ Back to docs](async_h_docs.md)

### `string`

```
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<async_logger> create(std::string logger_name, SinkArgs &&...args) {
    ...
```

[↑ Back to docs](async_h_docs.md)

### `struct`

```
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
// until all its messages are processed by th...
```

[↑ Back to docs](async_h_docs.md)


## T

### `This`

```
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr to the
// originating logg...
```

[↑ Back to docs](async_h_docs.md)

### `template`

```
// size of 8192 items and single thread.
template <async_overflow_policy OverflowPolicy = async_overflow_policy::block>
struct async_factory_impl {
```

[↑ Back to docs](async_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)

### `thread`

```
//
// Async logging using global thread pool
// All loggers created here share same global thread pool.
```

[↑ Back to docs](async_h_docs.md)

### `thread_count`

```
inline void init_thread_pool(size_t q_size,
                             size_t thread_count,
                             std::function<void()> on_th...
```

[↑ Back to docs](async_h_docs.md)

### `thread_pool`

```
#include <spdlog/details/registry.h>
#include <spdlog/details/thread_pool.h>

```

[↑ Back to docs](async_h_docs.md)

### `tp_lock`

```
        auto &mutex = registry_inst.tp_mutex();
        std::lock_guard<std::recursive_mutex> tp_lock(mutex);
        auto tp = registry_inst.get_tp()...
```

[↑ Back to docs](async_h_docs.md)

### `tp_mutex`

```

        auto &mutex = registry_inst.tp_mutex();
        std::lock_guard<std::recursive_mutex> tp_lock(mutex);
```

[↑ Back to docs](async_h_docs.md)

### `typename`

```
struct async_factory_impl {
    template <typename Sink, typename... SinkArgs>
    static std::shared_ptr<async_logger> create(std::string logger_name...
```

[↑ Back to docs](async_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_h_docs.md)

### `until`

```
// destruction will defer
// until all its messages are processed by the thread pool.
// This is because each message in the queue holds a shared_ptr ...
```

[↑ Back to docs](async_h_docs.md)

### `using`

```
//
// Async logging using global thread pool
// All loggers created here share same global thread pool.
```

[↑ Back to docs](async_h_docs.md)


## V

### `void`

```
// set global thread pool.
inline void init_thread_pool(size_t q_size,
                             size_t thread_count,
```

[↑ Back to docs](async_h_docs.md)


## W

### `while`

```
// logger.
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
```

[↑ Back to docs](async_h_docs.md)

### `will`

```
// If a logger deleted while having pending messages in the queue, it's actual
// destruction will defer
// until all its messages are processed by th...
```

[↑ Back to docs](async_h_docs.md)

### `with`

```
// All loggers created here share same global thread pool.
// Each log message is pushed to a queue along with a shared pointer to the
// logger.
```

[↑ Back to docs](async_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
