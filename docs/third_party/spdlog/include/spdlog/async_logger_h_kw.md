# Keywords Index: async_logger.h

**Source:** `third_party/spdlog/include/spdlog/async_logger.h`
**Total Keywords:** 120

---


## A

### `Async`

```

// Async overflow policy - block by default.
enum class async_overflow_policy {
```

[↑ Back to docs](async_logger_h_docs.md)

### `add`

```
    overrun_oldest,  // Discard oldest message in the queue if full when trying to
                     // add new item.
    discard_new      // Disca...
```

[↑ Back to docs](async_logger_h_docs.md)

### `all`

```
// Fast asynchronous logger.
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
```

[↑ Back to docs](async_logger_h_docs.md)

### `allocated`

```
// Fast asynchronous logger.
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
```

[↑ Back to docs](async_logger_h_docs.md)

### `and`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `async_logger`

```

class SPDLOG_API async_logger final : public std::enable_shared_from_this<async_logger>,
                                      public logger {
```

[↑ Back to docs](async_logger_h_docs.md)

### `async_overflow_policy`

```
// Async overflow policy - block by default.
enum class async_overflow_policy {
    block,           // Block until message can be enqueued
```

[↑ Back to docs](async_logger_h_docs.md)

### `asynchronous`

```

// Fast asynchronous logger.
// Uses pre allocated queue.
```

[↑ Back to docs](async_logger_h_docs.md)

### `available`

```
//    2. Push a new copy of the message to a queue (or block the caller until
//    space is available in the queue)
// Upon destruction, logs all rem...
```

[↑ Back to docs](async_logger_h_docs.md)


## B

### `Block`

```
enum class async_overflow_policy {
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the q...
```

[↑ Back to docs](async_logger_h_docs.md)

### `back`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `backend_flush_`

```
    void backend_sink_it_(const details::log_msg &incoming_log_msg);
    void backend_flush_();

```

[↑ Back to docs](async_logger_h_docs.md)

### `backend_sink_it_`

```
    void flush_() override;
    void backend_sink_it_(const details::log_msg &incoming_log_msg);
    void backend_flush_();
```

[↑ Back to docs](async_logger_h_docs.md)

### `before`

```
//    space is available in the queue)
// Upon destruction, logs all remaining messages in the queue before
// destructing..
```

[↑ Back to docs](async_logger_h_docs.md)

### `begin`

```
    async_logger(std::string logger_name,
                 It begin,
                 It end,
```

[↑ Back to docs](async_logger_h_docs.md)

### `block`

```
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (or block the caller until
//    spac...
```

[↑ Back to docs](async_logger_h_docs.md)


## C

### `Checks`

```
// Upon each log write the logger:
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (o...
```

[↑ Back to docs](async_logger_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger_h_docs.md)

### `Creates`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `caller`

```
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (or block the caller until
//    spac...
```

[↑ Back to docs](async_logger_h_docs.md)

### `can`

```
enum class async_overflow_policy {
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the q...
```

[↑ Back to docs](async_logger_h_docs.md)

### `class`

```
// Async overflow policy - block by default.
enum class async_overflow_policy {
    block,           // Block until message can be enqueued
```

[↑ Back to docs](async_logger_h_docs.md)

### `clone`

```

    std::shared_ptr<logger> clone(std::string new_name) override;

```

[↑ Back to docs](async_logger_h_docs.md)

### `const`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](async_logger_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger_h_docs.md)

### `copy`

```
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (or block the caller until
//    spac...
```

[↑ Back to docs](async_logger_h_docs.md)


## D

### `Discard`

```
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the queue if full when trying to
       ...
```

[↑ Back to docs](async_logger_h_docs.md)

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)

### `default`

```

// Async overflow policy - block by default.
enum class async_overflow_policy {
```

[↑ Back to docs](async_logger_h_docs.md)

### `destructing`

```
// Upon destruction, logs all remaining messages in the queue before
// destructing..

```

[↑ Back to docs](async_logger_h_docs.md)

### `destruction`

```
//    space is available in the queue)
// Upon destruction, logs all remaining messages in the queue before
// destructing..
```

[↑ Back to docs](async_logger_h_docs.md)

### `details`

```

namespace details {
class thread_pool;
```

[↑ Back to docs](async_logger_h_docs.md)

### `discard_new`

```
                     // add new item.
    discard_new      // Discard new message if the queue is full when trying to add new item.
};
```

[↑ Back to docs](async_logger_h_docs.md)


## E

### `each`

```
//
// Upon each log write the logger:
//    1. Checks if its log level is enough to log the message
```

[↑ Back to docs](async_logger_h_docs.md)

### `enable_shared_from_this`

```

class SPDLOG_API async_logger final : public std::enable_shared_from_this<async_logger>,
                                      public logger {
```

[↑ Back to docs](async_logger_h_docs.md)

### `end`

```
                                      public logger {
    friend class details::thread_pool;

```

[↑ Back to docs](async_logger_h_docs.md)

### `endif`

```
    #include "async_logger-inl.h"
#endif

```

[↑ Back to docs](async_logger_h_docs.md)

### `enough`

```
// Upon each log write the logger:
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (o...
```

[↑ Back to docs](async_logger_h_docs.md)

### `enqueued`

```
enum class async_overflow_policy {
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the q...
```

[↑ Back to docs](async_logger_h_docs.md)

### `enum`

```
// Async overflow policy - block by default.
enum class async_overflow_policy {
    block,           // Block until message can be enqueued
```

[↑ Back to docs](async_logger_h_docs.md)


## F

### `Fast`

```

// Fast asynchronous logger.
// Uses pre allocated queue.
```

[↑ Back to docs](async_logger_h_docs.md)

### `final`

```

class SPDLOG_API async_logger final : public std::enable_shared_from_this<async_logger>,
                                      public logger {
```

[↑ Back to docs](async_logger_h_docs.md)

### `flush_`

```
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
    void backend_sink_it_(const details::log_msg &incoming_log_ms...
```

[↑ Back to docs](async_logger_h_docs.md)

### `friend`

```
                                      public logger {
    friend class details::thread_pool;

```

[↑ Back to docs](async_logger_h_docs.md)

### `from`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `full`

```
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the queue if full when trying to
       ...
```

[↑ Back to docs](async_logger_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "async_logger-inl.h"
```

[↑ Back to docs](async_logger_h_docs.md)

### `include`

```

#include <spdlog/logger.h>

```

[↑ Back to docs](async_logger_h_docs.md)

### `incoming_log_msg`

```
    void flush_() override;
    void backend_sink_it_(const details::log_msg &incoming_log_msg);
    void backend_flush_();
```

[↑ Back to docs](async_logger_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "async_logger-inl.h"
#endif
```

[↑ Back to docs](async_logger_h_docs.md)

### `item`

```
    overrun_oldest,  // Discard oldest message in the queue if full when trying to
                     // add new item.
    discard_new      // Disca...
```

[↑ Back to docs](async_logger_h_docs.md)

### `its`

```
// Upon each log write the logger:
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (o...
```

[↑ Back to docs](async_logger_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)

### `level`

```
// Upon each log write the logger:
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (o...
```

[↑ Back to docs](async_logger_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](async_logger_h_docs.md)

### `logger`

```

// Fast asynchronous logger.
// Uses pre allocated queue.
```

[↑ Back to docs](async_logger_h_docs.md)

### `logger_name`

```
    template <typename It>
    async_logger(std::string logger_name,
                 It begin,
```

[↑ Back to docs](async_logger_h_docs.md)

### `logs`

```
//    space is available in the queue)
// Upon destruction, logs all remaining messages in the queue before
// destructing..
```

[↑ Back to docs](async_logger_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger_h_docs.md)

### `message`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `messages`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `move`

```
                 async_overflow_policy overflow_policy = async_overflow_policy::block)
        : logger(std::move(logger_name), begin, end),
         ...
```

[↑ Back to docs](async_logger_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](async_logger_h_docs.md)


## N

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](async_logger_h_docs.md)

### `new`

```
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (or block the caller until
//    spac...
```

[↑ Back to docs](async_logger_h_docs.md)

### `new_name`

```

    std::shared_ptr<logger> clone(std::string new_name) override;

```

[↑ Back to docs](async_logger_h_docs.md)


## O

### `oldest`

```
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the queue if full when trying to
       ...
```

[↑ Back to docs](async_logger_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](async_logger_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)

### `overflow`

```

// Async overflow policy - block by default.
enum class async_overflow_policy {
```

[↑ Back to docs](async_logger_h_docs.md)

### `overflow_policy`

```
// Async overflow policy - block by default.
enum class async_overflow_policy {
    block,           // Block until message can be enqueued
```

[↑ Back to docs](async_logger_h_docs.md)

### `overflow_policy_`

```
          thread_pool_(std::move(tp)),
          overflow_policy_(overflow_policy) {}

```

[↑ Back to docs](async_logger_h_docs.md)

### `override`

```

    std::shared_ptr<logger> clone(std::string new_name) override;

```

[↑ Back to docs](async_logger_h_docs.md)

### `overrun_oldest`

```
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the queue if full when trying to
       ...
```

[↑ Back to docs](async_logger_h_docs.md)


## P

### `Push`

```
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (or block the caller until
//    spac...
```

[↑ Back to docs](async_logger_h_docs.md)

### `policy`

```

// Async overflow policy - block by default.
enum class async_overflow_policy {
```

[↑ Back to docs](async_logger_h_docs.md)

### `pop`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](async_logger_h_docs.md)

### `pre`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger_h_docs.md)

### `private`

```

private:
    std::weak_ptr<details::thread_pool> thread_pool_;
```

[↑ Back to docs](async_logger_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override;
```

[↑ Back to docs](async_logger_h_docs.md)

### `public`

```

class SPDLOG_API async_logger final : public std::enable_shared_from_this<async_logger>,
                                      public logger {
```

[↑ Back to docs](async_logger_h_docs.md)


## Q

### `queue`

```
// Fast asynchronous logger.
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
```

[↑ Back to docs](async_logger_h_docs.md)


## R

### `remaining`

```
//    space is available in the queue)
// Upon destruction, logs all remaining messages in the queue before
// destructing..
```

[↑ Back to docs](async_logger_h_docs.md)


## S

### `SPDLOG_API`

```

class SPDLOG_API async_logger final : public std::enable_shared_from_this<async_logger>,
                                      public logger {
```

[↑ Back to docs](async_logger_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "async_logger-inl.h"
```

[↑ Back to docs](async_logger_h_docs.md)

### `shared_ptr`

```

    std::shared_ptr<logger> clone(std::string new_name) override;

```

[↑ Back to docs](async_logger_h_docs.md)

### `single`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `single_sink`

```
    async_logger(std::string logger_name,
                 sink_ptr single_sink,
                 std::weak_ptr<details::thread_pool> tp,
```

[↑ Back to docs](async_logger_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](async_logger_h_docs.md)

### `sink_ptr`

```
    async_logger(std::string logger_name,
                 sink_ptr single_sink,
                 std::weak_ptr<details::thread_pool> tp,
```

[↑ Back to docs](async_logger_h_docs.md)

### `sinks_init_list`

```
    async_logger(std::string logger_name,
                 sinks_init_list sinks_list,
                 std::weak_ptr<details::thread_pool> tp,
```

[↑ Back to docs](async_logger_h_docs.md)

### `sinks_list`

```
    async_logger(std::string logger_name,
                 sinks_init_list sinks_list,
                 std::weak_ptr<details::thread_pool> tp,
```

[↑ Back to docs](async_logger_h_docs.md)

### `space`

```
//    2. Push a new copy of the message to a queue (or block the caller until
//    space is available in the queue)
// Upon destruction, logs all rem...
```

[↑ Back to docs](async_logger_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](async_logger_h_docs.md)

### `std`

```

class SPDLOG_API async_logger final : public std::enable_shared_from_this<async_logger>,
                                      public logger {
```

[↑ Back to docs](async_logger_h_docs.md)

### `string`

```
    template <typename It>
    async_logger(std::string logger_name,
                 It begin,
```

[↑ Back to docs](async_logger_h_docs.md)


## T

### `template`

```
public:
    template <typename It>
    async_logger(std::string logger_name,
```

[↑ Back to docs](async_logger_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)

### `them`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `thread`

```
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
//
```

[↑ Back to docs](async_logger_h_docs.md)

### `thread_pool`

```
namespace details {
class thread_pool;
}
```

[↑ Back to docs](async_logger_h_docs.md)

### `thread_pool_`

```
        : logger(std::move(logger_name), begin, end),
          thread_pool_(std::move(tp)),
          overflow_policy_(overflow_policy) {}
```

[↑ Back to docs](async_logger_h_docs.md)

### `trying`

```
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the queue if full when trying to
       ...
```

[↑ Back to docs](async_logger_h_docs.md)

### `typename`

```
public:
    template <typename It>
    async_logger(std::string logger_name,
```

[↑ Back to docs](async_logger_h_docs.md)


## U

### `Upon`

```
//
// Upon each log write the logger:
//    1. Checks if its log level is enough to log the message
```

[↑ Back to docs](async_logger_h_docs.md)

### `Uses`

```
// Fast asynchronous logger.
// Uses pre allocated queue.
// Creates a single back thread to pop messages from the queue and log them.
```

[↑ Back to docs](async_logger_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](async_logger_h_docs.md)

### `until`

```
//    1. Checks if its log level is enough to log the message
//    2. Push a new copy of the message to a queue (or block the caller until
//    spac...
```

[↑ Back to docs](async_logger_h_docs.md)


## V

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](async_logger_h_docs.md)


## W

### `weak_ptr`

```
                 It end,
                 std::weak_ptr<details::thread_pool> tp,
                 async_overflow_policy overflow_policy = async_overf...
```

[↑ Back to docs](async_logger_h_docs.md)

### `when`

```
    block,           // Block until message can be enqueued
    overrun_oldest,  // Discard oldest message in the queue if full when trying to
       ...
```

[↑ Back to docs](async_logger_h_docs.md)

### `write`

```
//
// Upon each log write the logger:
//    1. Checks if its log level is enough to log the message
```

[↑ Back to docs](async_logger_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
