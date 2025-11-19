# Keywords Index: thread_pool-inl.h

**Source:** `third_party/spdlog/include/spdlog/details/thread_pool-inl.h`
**Total Keywords:** 109

---


## A

### `active`

```
// process next message in the queue
// return true if this thread should still be active (while no terminate msg
// was received)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `all`

```

// message all threads to terminate gracefully join them
SPDLOG_INLINE thread_pool::~thread_pool() {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `assert`

```

#include <cassert>
#include <spdlog/common.h>
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `async_logger_ptr`

```

void SPDLOG_INLINE thread_pool::post_log(async_logger_ptr &&worker_ptr,
                                         const details::log_msg &msg,
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `async_m`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `async_msg`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `async_msg_type`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `async_overflow_policy`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `auto`

```

        for (auto &t : threads_) {
            t.join();
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## B

### `backend_flush_`

```
        case async_msg_type::flush: {
            incoming_async_msg.worker_ptr->backend_flush_();
            return true;
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `backend_sink_it_`

```
        case async_msg_type::log: {
            incoming_async_msg.worker_ptr->backend_sink_it_(incoming_async_msg);
            return true;
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `block`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `bool`

```
// was received)
bool SPDLOG_INLINE thread_pool::process_next_msg_() {
    async_msg incoming_async_msg;
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `case`

```
    switch (incoming_async_msg.msg_type) {
        case async_msg_type::log: {
            incoming_async_msg.worker_ptr->backend_sink_it_(incoming_as...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `cassert`

```

#include <cassert>
#include <spdlog/common.h>
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `common`

```
#include <cassert>
#include <spdlog/common.h>

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `const`

```
void SPDLOG_INLINE thread_pool::post_log(async_logger_ptr &&worker_ptr,
                                         const details::log_msg &msg,
        ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `default`

```

        default: {
            assert(false);
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `dequeue`

```
    async_msg incoming_async_msg;
    q_.dequeue(incoming_async_msg);

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `details`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/thread_pool.h>
#endif
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `discard_counter`

```

size_t SPDLOG_INLINE thread_pool::discard_counter() { return q_.discard_counter(); }

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `discard_new`

```
    } else {
        assert(overflow_policy == async_overflow_policy::discard_new);
        q_.enqueue_if_have_room(std::move(new_msg));
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## E

### `else`

```
        q_.enqueue(std::move(new_msg));
    } else if (overflow_policy == async_overflow_policy::overrun_oldest) {
        q_.enqueue_nowait(std::move...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `emplace_back`

```
    for (size_t i = 0; i < threads_n; i++) {
        threads_.emplace_back([this, on_thread_start, on_thread_stop] {
            on_thread_start();
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `endif`

```
    #include <spdlog/details/thread_pool.h>
#endif

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `enqueue`

```
    if (overflow_policy == async_overflow_policy::block) {
        q_.enqueue(std::move(new_msg));
    } else if (overflow_policy == async_overflow_po...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `enqueue_if_have_room`

```
        assert(overflow_policy == async_overflow_policy::discard_new);
        q_.enqueue_if_have_room(std::move(new_msg));
    }
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `enqueue_nowait`

```
    } else if (overflow_policy == async_overflow_policy::overrun_oldest) {
        q_.enqueue_nowait(std::move(new_msg));
    } else {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## F

### `false`

```
        case async_msg_type::terminate: {
            return false;
        }
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `flush`

```

void SPDLOG_INLINE thread_pool::post_flush(async_logger_ptr &&worker_ptr,
                                           async_overflow_policy overflow_p...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `for`

```
    }
    for (size_t i = 0; i < threads_n; i++) {
        threads_.emplace_back([this, on_thread_start, on_thread_stop] {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `function`

```
                                       size_t threads_n,
                                       std::function<void()> on_thread_start,
               ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `gracefully`

```

// message all threads to terminate gracefully join them
SPDLOG_INLINE thread_pool::~thread_pool() {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/thread_pool.h>
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/thread_pool.h>
#endif
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `incoming_async_msg`

```
bool SPDLOG_INLINE thread_pool::process_next_msg_() {
    async_msg incoming_async_msg;
    q_.dequeue(incoming_async_msg);
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `invalid`

```
        throw_spdlog_ex(
            "spdlog::thread_pool(): invalid threads_n param (valid "
            "range is 1-1000)");
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## J

### `join`

```

// message all threads to terminate gracefully join them
SPDLOG_INLINE thread_pool::~thread_pool() {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `log_msg`

```
void SPDLOG_INLINE thread_pool::post_log(async_logger_ptr &&worker_ptr,
                                         const details::log_msg &msg,
        ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `message`

```

// message all threads to terminate gracefully join them
SPDLOG_INLINE thread_pool::~thread_pool() {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `move`

```
                                         async_overflow_policy overflow_policy) {
    async_msg async_m(std::move(worker_ptr), async_msg_type::log, ms...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `msg`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `msg_type`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `new_msg`

```

void SPDLOG_INLINE thread_pool::post_async_msg_(async_msg &&new_msg,
                                                async_overflow_policy overflow_p...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `next`

```
void SPDLOG_INLINE thread_pool::worker_loop_() {
    while (process_next_msg_()) {
    }
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## O

### `on_thread_start`

```
                                       size_t threads_n,
                                       std::function<void()> on_thread_start,
               ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `on_thread_stop`

```
                                       std::function<void()> on_thread_start,
                                       std::function<void()> on_thread_s...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `overflow_policy`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `overrun_counter`

```

size_t SPDLOG_INLINE thread_pool::overrun_counter() { return q_.overrun_counter(); }

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `overrun_oldest`

```
        q_.enqueue(std::move(new_msg));
    } else if (overflow_policy == async_overflow_policy::overrun_oldest) {
        q_.enqueue_nowait(std::move...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## P

### `param`

```
        throw_spdlog_ex(
            "spdlog::thread_pool(): invalid threads_n param (valid "
            "range is 1-1000)");
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `post_async_msg_`

```
        for (size_t i = 0; i < threads_.size(); i++) {
            post_async_msg_(async_msg(async_msg_type::terminate), async_overflow_policy::block)...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `post_flush`

```

void SPDLOG_INLINE thread_pool::post_flush(async_logger_ptr &&worker_ptr,
                                           async_overflow_policy overflow_p...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `post_log`

```

void SPDLOG_INLINE thread_pool::post_log(async_logger_ptr &&worker_ptr,
                                         const details::log_msg &msg,
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `process`

```
void SPDLOG_INLINE thread_pool::worker_loop_() {
    while (process_next_msg_()) {
    }
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `process_next_msg_`

```
void SPDLOG_INLINE thread_pool::worker_loop_() {
    while (process_next_msg_()) {
    }
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## Q

### `q_max_items`

```

SPDLOG_INLINE thread_pool::thread_pool(size_t q_max_items,
                                       size_t threads_n,
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `queue`

```

size_t SPDLOG_INLINE thread_pool::queue_size() { return q_.size(); }

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `queue_size`

```

size_t SPDLOG_INLINE thread_pool::queue_size() { return q_.size(); }

```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## R

### `range`

```
            "spdlog::thread_pool(): invalid threads_n param (valid "
            "range is 1-1000)");
    }
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `received`

```
// return true if this thread should still be active (while no terminate msg
// was received)
bool SPDLOG_INLINE thread_pool::process_next_msg_() {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `reset_discard_counter`

```

void SPDLOG_INLINE thread_pool::reset_discard_counter() { q_.reset_discard_counter(); }

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `reset_overrun_counter`

```

void SPDLOG_INLINE thread_pool::reset_overrun_counter() { q_.reset_overrun_counter(); }

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `return`

```

size_t SPDLOG_INLINE thread_pool::overrun_counter() { return q_.overrun_counter(); }

```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## S

### `SPDLOG_CATCH_STD`

```
    }
    SPDLOG_CATCH_STD
}
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/thread_pool.h>
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE thread_pool::thread_pool(size_t q_max_items,
                                       size_t threads_n,
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `SPDLOG_TRY`

```
SPDLOG_INLINE thread_pool::~thread_pool() {
    SPDLOG_TRY {
        for (size_t i = 0; i < threads_.size(); i++) {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `should`

```
// process next message in the queue
// return true if this thread should still be active (while no terminate msg
// was received)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `size`

```

SPDLOG_INLINE thread_pool::thread_pool(size_t q_max_items,
                                       size_t threads_n,
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `size_t`

```

SPDLOG_INLINE thread_pool::thread_pool(size_t q_max_items,
                                       size_t threads_n,
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `std`

```
                                       size_t threads_n,
                                       std::function<void()> on_thread_start,
               ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `still`

```
// process next message in the queue
// return true if this thread should still be active (while no terminate msg
// was received)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `switch`

```

    switch (incoming_async_msg.msg_type) {
        case async_msg_type::log: {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## T

### `terminate`

```

// message all threads to terminate gracefully join them
SPDLOG_INLINE thread_pool::~thread_pool() {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `them`

```

// message all threads to terminate gracefully join them
SPDLOG_INLINE thread_pool::~thread_pool() {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `this`

```
    for (size_t i = 0; i < threads_n; i++) {
        threads_.emplace_back([this, on_thread_start, on_thread_stop] {
            on_thread_start();
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `thread`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/thread_pool.h>
#endif
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `thread_pool`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/thread_pool.h>
#endif
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `threads`

```
SPDLOG_INLINE thread_pool::thread_pool(size_t q_max_items,
                                       size_t threads_n,
                                  ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `threads_`

```
SPDLOG_INLINE thread_pool::thread_pool(size_t q_max_items,
                                       size_t threads_n,
                                  ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `threads_n`

```
SPDLOG_INLINE thread_pool::thread_pool(size_t q_max_items,
                                       size_t threads_n,
                                  ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `throw_spdlog_ex`

```
    if (threads_n == 0 || threads_n > 1000) {
        throw_spdlog_ex(
            "spdlog::thread_pool(): invalid threads_n param (valid "
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `true`

```
// process next message in the queue
// return true if this thread should still be active (while no terminate msg
// was received)
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## V

### `valid`

```
        throw_spdlog_ex(
            "spdlog::thread_pool(): invalid threads_n param (valid "
            "range is 1-1000)");
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `void`

```
                                       size_t threads_n,
                                       std::function<void()> on_thread_start,
               ...
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


## W

### `was`

```
// return true if this thread should still be active (while no terminate msg
// was received)
bool SPDLOG_INLINE thread_pool::process_next_msg_() {
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `while`

```
void SPDLOG_INLINE thread_pool::worker_loop_() {
    while (process_next_msg_()) {
    }
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `worker_loop_`

```
            on_thread_start();
            this->thread_pool::worker_loop_();
            on_thread_stop();
```

[↑ Back to docs](thread_pool-inl_h_docs.md)

### `worker_ptr`

```

void SPDLOG_INLINE thread_pool::post_log(async_logger_ptr &&worker_ptr,
                                         const details::log_msg &msg,
```

[↑ Back to docs](thread_pool-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
