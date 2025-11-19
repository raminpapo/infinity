# Keywords Index: mpmc_blocking_q.h

**Source:** `third_party/spdlog/include/spdlog/details/mpmc_blocking_q.h`
**Total Keywords:** 118

---


## A

### `and`

```
#ifndef __MINGW32__
    // try to enqueue and block if no room left
    void enqueue(T &&item) {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `apparently`

```
#else
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `atomic`

```

#include <atomic>
#include <condition_variable>
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## B

### `before`

```
#else
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `block`

```

// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `blocking`

```

// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `bool`

```
    void enqueue_if_have_room(T &&item) {
        bool pushed = false;
        {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `chrono`

```
    // Return true, if succeeded dequeue item, false otherwise
    bool dequeue_for(T &popped_item, std::chrono::milliseconds wait_duration) {
       ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `circular_q`

```

#include <spdlog/details/circular_q.h>

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `class`

```
template <typename T>
class mpmc_blocking_queue {
public:
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `condition_variable`

```
#include <atomic>
#include <condition_variable>
#include <mutex>
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `consumer`

```

// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `deadlocks`

```
#else
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `dequeue`

```
// the queue.
// dequeue_for(..) - will block until the queue is not empty or timeout have
// passed.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `dequeue_for`

```
// the queue.
// dequeue_for(..) - will block until the queue is not empty or timeout have
// passed.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `details`

```

#include <spdlog/details/circular_q.h>

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `discard_counter`

```
        } else {
            ++discard_counter_;
        }
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `discard_counter_`

```
        } else {
            ++discard_counter_;
        }
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## E

### `each`

```
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `else`

```
            push_cv_.notify_one();
        } else {
            ++discard_counter_;
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `empty`

```
// the queue.
// dequeue_for(..) - will block until the queue is not empty or timeout have
// passed.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `end`

```
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `enqueue`

```
// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will ret...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `enqueue_if_have_room`

```

    void enqueue_if_have_room(T &&item) {
        bool pushed = false;
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `enqueue_nowait`

```
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will return immediately with false if no room left in
// ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `explicit`

```
    using item_type = T;
    explicit mpmc_blocking_queue(size_t max_items)
        : q_(max_items) {}
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## F

### `false`

```
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will return immediately with false if no room left in
// ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `found`

```
// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will ret...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `front`

```
            }
            popped_item = std::move(q_.front());
            q_.pop_front();
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `full`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            pop_cv_.wait(lock, [this] { return !this->q_.full(); });
            q_.push_...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `function`

```
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## H

### `have`

```
// the queue.
// dequeue_for(..) - will block until the queue is not empty or timeout have
// passed.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## I

### `ifndef`

```

#ifndef __MINGW32__
    // try to enqueue and block if no room left
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `immediately`

```
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will return immediately with false if no room left in
// ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `include`

```

#include <spdlog/details/circular_q.h>

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `item`

```
public:
    using item_type = T;
    explicit mpmc_blocking_queue(size_t max_items)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `item_type`

```
public:
    using item_type = T;
    explicit mpmc_blocking_queue(size_t max_items)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `left`

```
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will return immediately with false if no room left in
// ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `load`

```

    size_t discard_counter() { return discard_counter_.load(std::memory_order_relaxed); }

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `lock`

```

// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `lock_guard`

```
    size_t overrun_counter() {
        std::lock_guard<std::mutex> lock(queue_mutex_);
        return q_.overrun_counter();
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `max_items`

```
    using item_type = T;
    explicit mpmc_blocking_queue(size_t max_items)
        : q_(max_items) {}
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `memory_order_relaxed`

```

    size_t discard_counter() { return discard_counter_.load(std::memory_order_relaxed); }

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `message`

```
// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will ret...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `milliseconds`

```
    // Return true, if succeeded dequeue item, false otherwise
    bool dequeue_for(T &popped_item, std::chrono::milliseconds wait_duration) {
       ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `mingw`

```
#else
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `move`

```
            pop_cv_.wait(lock, [this] { return !this->q_.full(); });
            q_.push_back(std::move(item));
        }
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `mpmc_blocking_queue`

```
template <typename T>
class mpmc_blocking_queue {
public:
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `multi`

```

// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `mutex`

```
#include <condition_variable>
#include <mutex>

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `new`

```
// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will ret...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `not`

```
// the queue.
// dequeue_for(..) - will block until the queue is not empty or timeout have
// passed.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `notify_one`

```
        }
        push_cv_.notify_one();
    }
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## O

### `oldest`

```

    // enqueue immediately. overrun oldest message in the queue if no room left.
    void enqueue_nowait(T &&item) {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `otherwise`

```
    // dequeue with a timeout.
    // Return true, if succeeded dequeue item, false otherwise
    bool dequeue_for(T &popped_item, std::chrono::millis...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `overrun`

```

    // enqueue immediately. overrun oldest message in the queue if no room left.
    void enqueue_nowait(T &&item) {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `overrun_counter`

```

    size_t overrun_counter() {
        std::lock_guard<std::mutex> lock(queue_mutex_);
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## P

### `passed`

```
// dequeue_for(..) - will block until the queue is not empty or timeout have
// passed.

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `pop_cv_`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            pop_cv_.wait(lock, [this] { return !this->q_.full(); });
            q_.push_...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `pop_front`

```
            popped_item = std::move(q_.front());
            q_.pop_front();
        }
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `popped_item`

```
    // Return true, if succeeded dequeue item, false otherwise
    bool dequeue_for(T &popped_item, std::chrono::milliseconds wait_duration) {
       ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `private`

```

private:
    std::mutex queue_mutex_;
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `producer`

```

// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `public`

```
class mpmc_blocking_queue {
public:
    using item_type = T;
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `push_back`

```
            pop_cv_.wait(lock, [this] { return !this->q_.full(); });
            q_.push_back(std::move(item));
        }
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `push_cv_`

```
        }
        push_cv_.notify_one();
    }
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `pushed`

```
    void enqueue_if_have_room(T &&item) {
        bool pushed = false;
        {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `put`

```
// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will ret...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## Q

### `queue`

```

// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `queue_mutex_`

```
        {
            std::unique_lock<std::mutex> lock(queue_mutex_);
            pop_cv_.wait(lock, [this] { return !this->q_.full(); });
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## R

### `Return`

```
    // dequeue with a timeout.
    // Return true, if succeeded dequeue item, false otherwise
    bool dequeue_for(T &popped_item, std::chrono::millis...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `release`

```
#else
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `released`

```
#else
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `reset_discard_counter`

```

    void reset_discard_counter() { discard_counter_.store(0, std::memory_order_relaxed); }

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `reset_overrun_counter`

```

    void reset_overrun_counter() {
        std::lock_guard<std::mutex> lock(queue_mutex_);
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `return`

```
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will return immediately with false if no room left in
// ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `room`

```
// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will ret...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## S

### `size`

```
    using item_type = T;
    explicit mpmc_blocking_queue(size_t max_items)
        : q_(max_items) {}
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `size_t`

```
    using item_type = T;
    explicit mpmc_blocking_queue(size_t max_items)
        : q_(max_items) {}
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `std`

```
        {
            std::unique_lock<std::mutex> lock(queue_mutex_);
            pop_cv_.wait(lock, [this] { return !this->q_.full(); });
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `store`

```

    void reset_discard_counter() { discard_counter_.store(0, std::memory_order_relaxed); }

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `succeeded`

```
    // dequeue with a timeout.
    // Return true, if succeeded dequeue item, false otherwise
    bool dequeue_for(T &popped_item, std::chrono::millis...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## T

### `template`

```

template <typename T>
class mpmc_blocking_queue {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `this`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            pop_cv_.wait(lock, [this] { return !this->q_.full(); });
            q_.push_...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `timeout`

```
// the queue.
// dequeue_for(..) - will block until the queue is not empty or timeout have
// passed.
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `true`

```
                q_.push_back(std::move(item));
                pushed = true;
            }
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `try`

```
#ifndef __MINGW32__
    // try to enqueue and block if no room left
    void enqueue(T &&item) {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `typename`

```

template <typename T>
class mpmc_blocking_queue {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `unique_lock`

```
        {
            std::unique_lock<std::mutex> lock(queue_mutex_);
            pop_cv_.wait(lock, [this] { return !this->q_.full(); });
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `until`

```
// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will ret...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `using`

```
public:
    using item_type = T;
    explicit mpmc_blocking_queue(size_t max_items)
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## V

### `very`

```
    // apparently mingw deadlocks if the mutex is released before cv.notify_one(),
    // so release the mutex at the very end each function.

```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `void`

```
    // try to enqueue and block if no room left
    void enqueue(T &&item) {
        {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


## W

### `wait`

```
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will return immediately with false if no room left in
// ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `wait_duration`

```
    // Return true, if succeeded dequeue item, false otherwise
    bool dequeue_for(T &popped_item, std::chrono::milliseconds wait_duration) {
       ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `wait_for`

```
            std::unique_lock<std::mutex> lock(queue_mutex_);
            if (!push_cv_.wait_for(lock, wait_duration, [this] { return !this->q_.empty()...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `will`

```
// multi producer-multi consumer blocking queue.
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will ret...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `with`

```
// enqueue(..) - will block until room found to put the new message.
// enqueue_nowait(..) - will return immediately with false if no room left in
// ...
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)

### `without`

```

    // blocking dequeue without a timeout.
    void dequeue(T &popped_item) {
```

[↑ Back to docs](mpmc_blocking_q_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
