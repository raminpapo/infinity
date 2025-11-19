# Keywords Index: thread_pool.h

**Source:** `third_party/spdlog/include/spdlog/details/thread_pool.h`
**Total Keywords:** 124

---


## A

### `Async`

```

// Async msg to move to/from the queue
// Movable only. should never be copied
```

[↑ Back to docs](thread_pool_h_docs.md)

### `active`

```
    // process next message in the queue
    // return true if this thread should still be active (while no terminate msg
    // was received)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `all`

```

    // message all threads to terminate gracefully and join them
    ~thread_pool();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `and`

```

    // message all threads to terminate gracefully and join them
    ~thread_pool();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `async_logger`

```
namespace spdlog {
class async_logger;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `async_logger_ptr`

```

using async_logger_ptr = std::shared_ptr<spdlog::async_logger>;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `async_msg`

```

enum class async_msg_type { log, flush, terminate };

```

[↑ Back to docs](thread_pool_h_docs.md)

### `async_msg_type`

```

enum class async_msg_type { log, flush, terminate };

```

[↑ Back to docs](thread_pool_h_docs.md)

### `async_overflow_policy`

```
                  const details::log_msg &msg,
                  async_overflow_policy overflow_policy);
    void post_flush(async_logger_ptr &&worker...
```

[↑ Back to docs](thread_pool_h_docs.md)


## B

### `bool`

```
    // was received)
    bool process_next_msg_();
};
```

[↑ Back to docs](thread_pool_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `chrono`

```

#include <chrono>
#include <functional>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `class`

```
namespace spdlog {
class async_logger;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `const`

```
    // should only be moved in or out of the queue..
    async_msg(const async_msg &) = delete;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `construct`

```

    // construct from log_msg with given type
    async_msg(async_logger_ptr &&worker, async_msg_type the_type, const details::log_msg &m)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `copied`

```
// Async msg to move to/from the queue
// Movable only. should never be copied
struct async_msg : log_msg_buffer {
```

[↑ Back to docs](thread_pool_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)

### `default`

```

    async_msg() = default;
    ~async_msg() = default;
```

[↑ Back to docs](thread_pool_h_docs.md)

### `defined`

```
// support for vs2013 move
#if defined(_MSC_VER) && _MSC_VER <= 1800
    async_msg(async_msg &&other)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `delete`

```
    // should only be moved in or out of the queue..
    async_msg(const async_msg &) = delete;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `details`

```

#include <spdlog/details/log_msg_buffer.h>
#include <spdlog/details/mpmc_blocking_q.h>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `discard_counter`

```
    void reset_overrun_counter();
    size_t discard_counter();
    void reset_discard_counter();
```

[↑ Back to docs](thread_pool_h_docs.md)


## E

### `else`

```
    }
#else  // (_MSC_VER) && _MSC_VER <= 1800
    async_msg(async_msg &&) = default;
```

[↑ Back to docs](thread_pool_h_docs.md)

### `endif`

```
    async_msg &operator=(async_msg &&) = default;
#endif

```

[↑ Back to docs](thread_pool_h_docs.md)

### `enum`

```

enum class async_msg_type { log, flush, terminate };

```

[↑ Back to docs](thread_pool_h_docs.md)

### `explicit`

```

    explicit async_msg(async_msg_type the_type)
        : async_msg{nullptr, the_type} {}
```

[↑ Back to docs](thread_pool_h_docs.md)


## F

### `flush`

```

enum class async_msg_type { log, flush, terminate };

```

[↑ Back to docs](thread_pool_h_docs.md)

### `for`

```

// support for vs2013 move
#if defined(_MSC_VER) && _MSC_VER <= 1800
```

[↑ Back to docs](thread_pool_h_docs.md)

### `from`

```

// Async msg to move to/from the queue
// Movable only. should never be copied
```

[↑ Back to docs](thread_pool_h_docs.md)

### `function`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `functional`

```
#include <chrono>
#include <functional>
#include <memory>
```

[↑ Back to docs](thread_pool_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `given`

```

    // construct from log_msg with given type
    async_msg(async_logger_ptr &&worker, async_msg_type the_type, const details::log_msg &m)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `gracefully`

```

    // message all threads to terminate gracefully and join them
    ~thread_pool();
```

[↑ Back to docs](thread_pool_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "thread_pool-inl.h"
```

[↑ Back to docs](thread_pool_h_docs.md)

### `include`

```

#include <spdlog/details/log_msg_buffer.h>
#include <spdlog/details/mpmc_blocking_q.h>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "thread_pool-inl.h"
#endif
```

[↑ Back to docs](thread_pool_h_docs.md)

### `item_type`

```
public:
    using item_type = async_msg;
    using q_type = details::mpmc_blocking_queue<item_type>;
```

[↑ Back to docs](thread_pool_h_docs.md)


## J

### `join`

```

    // message all threads to terminate gracefully and join them
    ~thread_pool();
```

[↑ Back to docs](thread_pool_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `log_msg`

```

#include <spdlog/details/log_msg_buffer.h>
#include <spdlog/details/mpmc_blocking_q.h>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `log_msg_buffer`

```

#include <spdlog/details/log_msg_buffer.h>
#include <spdlog/details/mpmc_blocking_q.h>
```

[↑ Back to docs](thread_pool_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `Movable`

```
// Async msg to move to/from the queue
// Movable only. should never be copied
struct async_msg : log_msg_buffer {
```

[↑ Back to docs](thread_pool_h_docs.md)

### `memory`

```
#include <functional>
#include <memory>
#include <thread>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `message`

```

    // message all threads to terminate gracefully and join them
    ~thread_pool();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `move`

```

// Async msg to move to/from the queue
// Movable only. should never be copied
```

[↑ Back to docs](thread_pool_h_docs.md)

### `moved`

```

    // should only be moved in or out of the queue..
    async_msg(const async_msg &) = delete;
```

[↑ Back to docs](thread_pool_h_docs.md)

### `mpmc_blocking_q`

```
#include <spdlog/details/log_msg_buffer.h>
#include <spdlog/details/mpmc_blocking_q.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `mpmc_blocking_queue`

```
    using item_type = async_msg;
    using q_type = details::mpmc_blocking_queue<item_type>;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `msg`

```

#include <spdlog/details/log_msg_buffer.h>
#include <spdlog/details/mpmc_blocking_q.h>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `msg_type`

```

enum class async_msg_type { log, flush, terminate };

```

[↑ Back to docs](thread_pool_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
class async_logger;
```

[↑ Back to docs](thread_pool_h_docs.md)

### `never`

```
// Async msg to move to/from the queue
// Movable only. should never be copied
struct async_msg : log_msg_buffer {
```

[↑ Back to docs](thread_pool_h_docs.md)

### `new_msg`

```

    void post_async_msg_(async_msg &&new_msg, async_overflow_policy overflow_policy);
    void worker_loop_();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `next`

```

    // process next message in the queue
    // return true if this thread should still be active (while no terminate msg
```

[↑ Back to docs](thread_pool_h_docs.md)

### `nullptr`

```
    explicit async_msg(async_msg_type the_type)
        : async_msg{nullptr, the_type} {}
};
```

[↑ Back to docs](thread_pool_h_docs.md)


## O

### `on_thread_start`

```
                size_t threads_n,
                std::function<void()> on_thread_start,
                std::function<void()> on_thread_stop);
```

[↑ Back to docs](thread_pool_h_docs.md)

### `on_thread_stop`

```
                std::function<void()> on_thread_start,
                std::function<void()> on_thread_stop);
    thread_pool(size_t q_max_items, size...
```

[↑ Back to docs](thread_pool_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](thread_pool_h_docs.md)

### `only`

```
// Async msg to move to/from the queue
// Movable only. should never be copied
struct async_msg : log_msg_buffer {
```

[↑ Back to docs](thread_pool_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)

### `operator`

```

    async_msg &operator=(async_msg &&other) {
        *static_cast<log_msg_buffer *>(this) = std::move(other);
```

[↑ Back to docs](thread_pool_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)

### `other`

```
#if defined(_MSC_VER) && _MSC_VER <= 1800
    async_msg(async_msg &&other)
        : log_msg_buffer(std::move(other)),
```

[↑ Back to docs](thread_pool_h_docs.md)

### `out`

```

    // should only be moved in or out of the queue..
    async_msg(const async_msg &) = delete;
```

[↑ Back to docs](thread_pool_h_docs.md)

### `overflow_policy`

```
                  const details::log_msg &msg,
                  async_overflow_policy overflow_policy);
    void post_flush(async_logger_ptr &&worker...
```

[↑ Back to docs](thread_pool_h_docs.md)

### `overrun_counter`

```
    void post_flush(async_logger_ptr &&worker_ptr, async_overflow_policy overflow_policy);
    size_t overrun_counter();
    void reset_overrun_counte...
```

[↑ Back to docs](thread_pool_h_docs.md)


## P

### `post_async_msg_`

```

    void post_async_msg_(async_msg &&new_msg, async_overflow_policy overflow_policy);
    void worker_loop_();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `post_flush`

```
                  async_overflow_policy overflow_policy);
    void post_flush(async_logger_ptr &&worker_ptr, async_overflow_policy overflow_policy);
 ...
```

[↑ Back to docs](thread_pool_h_docs.md)

### `post_log`

```

    void post_log(async_logger_ptr &&worker_ptr,
                  const details::log_msg &msg,
```

[↑ Back to docs](thread_pool_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](thread_pool_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `private`

```

private:
    q_type q_;
```

[↑ Back to docs](thread_pool_h_docs.md)

### `process`

```

    // process next message in the queue
    // return true if this thread should still be active (while no terminate msg
```

[↑ Back to docs](thread_pool_h_docs.md)

### `process_next_msg_`

```
    // was received)
    bool process_next_msg_();
};
```

[↑ Back to docs](thread_pool_h_docs.md)

### `public`

```
class SPDLOG_API thread_pool {
public:
    using item_type = async_msg;
```

[↑ Back to docs](thread_pool_h_docs.md)


## Q

### `q_max_items`

```

    thread_pool(size_t q_max_items,
                size_t threads_n,
```

[↑ Back to docs](thread_pool_h_docs.md)

### `q_type`

```
    using item_type = async_msg;
    using q_type = details::mpmc_blocking_queue<item_type>;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `queue`

```

// Async msg to move to/from the queue
// Movable only. should never be copied
```

[↑ Back to docs](thread_pool_h_docs.md)

### `queue_size`

```
    void reset_discard_counter();
    size_t queue_size();

```

[↑ Back to docs](thread_pool_h_docs.md)


## R

### `received`

```
    // return true if this thread should still be active (while no terminate msg
    // was received)
    bool process_next_msg_();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `reset_discard_counter`

```
    size_t discard_counter();
    void reset_discard_counter();
    size_t queue_size();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `reset_overrun_counter`

```
    size_t overrun_counter();
    void reset_overrun_counter();
    size_t discard_counter();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `return`

```
        worker_ptr = std::move(other.worker_ptr);
        return *this;
    }
```

[↑ Back to docs](thread_pool_h_docs.md)


## S

### `SPDLOG_API`

```

class SPDLOG_API thread_pool {
public:
```

[↑ Back to docs](thread_pool_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "thread_pool-inl.h"
```

[↑ Back to docs](thread_pool_h_docs.md)

### `shared_ptr`

```

using async_logger_ptr = std::shared_ptr<spdlog::async_logger>;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `should`

```
// Async msg to move to/from the queue
// Movable only. should never be copied
struct async_msg : log_msg_buffer {
```

[↑ Back to docs](thread_pool_h_docs.md)

### `size_t`

```

    thread_pool(size_t q_max_items,
                size_t threads_n,
```

[↑ Back to docs](thread_pool_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `static_cast`

```
    async_msg &operator=(async_msg &&other) {
        *static_cast<log_msg_buffer *>(this) = std::move(other);
        msg_type = other.msg_type;
```

[↑ Back to docs](thread_pool_h_docs.md)

### `std`

```

using async_logger_ptr = std::shared_ptr<spdlog::async_logger>;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `still`

```
    // process next message in the queue
    // return true if this thread should still be active (while no terminate msg
    // was received)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `struct`

```
// Movable only. should never be copied
struct async_msg : log_msg_buffer {
    async_msg_type msg_type{async_msg_type::log};
```

[↑ Back to docs](thread_pool_h_docs.md)

### `support`

```

// support for vs2013 move
#if defined(_MSC_VER) && _MSC_VER <= 1800
```

[↑ Back to docs](thread_pool_h_docs.md)


## T

### `terminate`

```

enum class async_msg_type { log, flush, terminate };

```

[↑ Back to docs](thread_pool_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)

### `the_type`

```
    // construct from log_msg with given type
    async_msg(async_logger_ptr &&worker, async_msg_type the_type, const details::log_msg &m)
        : l...
```

[↑ Back to docs](thread_pool_h_docs.md)

### `them`

```

    // message all threads to terminate gracefully and join them
    ~thread_pool();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `this`

```
    async_msg &operator=(async_msg &&other) {
        *static_cast<log_msg_buffer *>(this) = std::move(other);
        msg_type = other.msg_type;
```

[↑ Back to docs](thread_pool_h_docs.md)

### `thread`

```
#include <memory>
#include <thread>
#include <vector>
```

[↑ Back to docs](thread_pool_h_docs.md)

### `thread_pool`

```

class SPDLOG_API thread_pool {
public:
```

[↑ Back to docs](thread_pool_h_docs.md)

### `threads`

```
    thread_pool(size_t q_max_items,
                size_t threads_n,
                std::function<void()> on_thread_start,
```

[↑ Back to docs](thread_pool_h_docs.md)

### `threads_`

```
    thread_pool(size_t q_max_items,
                size_t threads_n,
                std::function<void()> on_thread_start,
```

[↑ Back to docs](thread_pool_h_docs.md)

### `threads_n`

```
    thread_pool(size_t q_max_items,
                size_t threads_n,
                std::function<void()> on_thread_start,
```

[↑ Back to docs](thread_pool_h_docs.md)

### `true`

```
    // process next message in the queue
    // return true if this thread should still be active (while no terminate msg
    // was received)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `type`

```

enum class async_msg_type { log, flush, terminate };

```

[↑ Back to docs](thread_pool_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool_h_docs.md)

### `using`

```

using async_logger_ptr = std::shared_ptr<spdlog::async_logger>;

```

[↑ Back to docs](thread_pool_h_docs.md)


## V

### `vector`

```
#include <thread>
#include <vector>

```

[↑ Back to docs](thread_pool_h_docs.md)

### `void`

```
                size_t threads_n,
                std::function<void()> on_thread_start,
                std::function<void()> on_thread_stop);
```

[↑ Back to docs](thread_pool_h_docs.md)

### `vs2013`

```

// support for vs2013 move
#if defined(_MSC_VER) && _MSC_VER <= 1800
```

[↑ Back to docs](thread_pool_h_docs.md)


## W

### `was`

```
    // return true if this thread should still be active (while no terminate msg
    // was received)
    bool process_next_msg_();
```

[↑ Back to docs](thread_pool_h_docs.md)

### `while`

```
    // process next message in the queue
    // return true if this thread should still be active (while no terminate msg
    // was received)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `with`

```

    // construct from log_msg with given type
    async_msg(async_logger_ptr &&worker, async_msg_type the_type, const details::log_msg &m)
```

[↑ Back to docs](thread_pool_h_docs.md)

### `worker`

```
    async_msg_type msg_type{async_msg_type::log};
    async_logger_ptr worker_ptr;

```

[↑ Back to docs](thread_pool_h_docs.md)

### `worker_loop_`

```
    void post_async_msg_(async_msg &&new_msg, async_overflow_policy overflow_policy);
    void worker_loop_();

```

[↑ Back to docs](thread_pool_h_docs.md)

### `worker_ptr`

```
    async_msg_type msg_type{async_msg_type::log};
    async_logger_ptr worker_ptr;

```

[↑ Back to docs](thread_pool_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
