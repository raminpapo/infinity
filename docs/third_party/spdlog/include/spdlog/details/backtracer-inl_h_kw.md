# Keywords Index: backtracer-inl.h

**Source:** `third_party/spdlog/include/spdlog/details/backtracer-inl.h`
**Total Keywords:** 73

---


## A

### `all`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `and`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `apply`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `auto`

```
    while (!messages_.empty()) {
        auto &front_msg = messages_.front();
        fun(front_msg);
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## B

### `backtracer`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/backtracer.h>
#endif
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `bool`

```

SPDLOG_INLINE bool backtracer::enabled() const { return enabled_.load(std::memory_order_relaxed); }

```

[↑ Back to docs](backtracer-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `circular_q`

```
    enabled_.store(true, std::memory_order_relaxed);
    messages_ = circular_q<log_msg_buffer>{size};
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `const`

```
namespace details {
SPDLOG_INLINE backtracer::backtracer(const backtracer &other) {
    std::lock_guard<std::mutex> lock(other.mutex_);
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `details`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/backtracer.h>
#endif
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `disable`

```

SPDLOG_INLINE void backtracer::disable() {
    std::lock_guard<std::mutex> lock{mutex_};
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## E

### `each`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `empty`

```

SPDLOG_INLINE bool backtracer::empty() const {
    std::lock_guard<std::mutex> lock{mutex_};
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `enable`

```
    std::lock_guard<std::mutex> lock(other.mutex_);
    enabled_ = other.enabled();
    messages_ = other.messages_;
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `enabled`

```
    std::lock_guard<std::mutex> lock(other.mutex_);
    enabled_ = other.enabled();
    messages_ = other.messages_;
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `enabled_`

```
    std::lock_guard<std::mutex> lock(other.mutex_);
    enabled_ = other.enabled();
    messages_ = other.messages_;
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `endif`

```
    #include <spdlog/details/backtracer.h>
#endif
namespace spdlog {
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## F

### `false`

```
    std::lock_guard<std::mutex> lock{mutex_};
    enabled_.store(false, std::memory_order_relaxed);
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `foreach_pop`

```
// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_ms...
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `front`

```
    while (!messages_.empty()) {
        auto &front_msg = messages_.front();
        fun(front_msg);
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `front_msg`

```
    while (!messages_.empty()) {
        auto &front_msg = messages_.front();
        fun(front_msg);
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `fun`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `function`

```
// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_ms...
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `given`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/backtracer.h>
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/backtracer.h>
#endif
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `items`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `load`

```

SPDLOG_INLINE bool backtracer::enabled() const { return enabled_.load(std::memory_order_relaxed); }

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `lock`

```
SPDLOG_INLINE backtracer::backtracer(const backtracer &other) {
    std::lock_guard<std::mutex> lock(other.mutex_);
    enabled_ = other.enabled();
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `lock_guard`

```
SPDLOG_INLINE backtracer::backtracer(const backtracer &other) {
    std::lock_guard<std::mutex> lock(other.mutex_);
    enabled_ = other.enabled();
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `log_msg`

```
    enabled_.store(true, std::memory_order_relaxed);
    messages_ = circular_q<log_msg_buffer>{size};
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `log_msg_buffer`

```
    enabled_.store(true, std::memory_order_relaxed);
    messages_ = circular_q<log_msg_buffer>{size};
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `memory_order_relaxed`

```
    std::lock_guard<std::mutex> lock{mutex_};
    enabled_.store(true, std::memory_order_relaxed);
    messages_ = circular_q<log_msg_buffer>{size};
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `messages_`

```
    enabled_ = other.enabled();
    messages_ = other.messages_;
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `move`

```
    enabled_ = other.enabled();
    messages_ = std::move(other.messages_);
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `msg`

```
    enabled_.store(true, std::memory_order_relaxed);
    messages_ = circular_q<log_msg_buffer>{size};
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `mutex`

```
SPDLOG_INLINE backtracer::backtracer(const backtracer &other) {
    std::lock_guard<std::mutex> lock(other.mutex_);
    enabled_ = other.enabled();
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `mutex_`

```
SPDLOG_INLINE backtracer::backtracer(const backtracer &other) {
    std::lock_guard<std::mutex> lock(other.mutex_);
    enabled_ = other.enabled();
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## N

### `namespace`

```
#endif
namespace spdlog {
namespace details {
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `operator`

```

SPDLOG_INLINE backtracer &backtracer::operator=(backtracer other) {
    std::lock_guard<std::mutex> lock(mutex_);
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `other`

```
namespace details {
SPDLOG_INLINE backtracer::backtracer(const backtracer &other) {
    std::lock_guard<std::mutex> lock(other.mutex_);
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## P

### `pop`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `pop_front`

```
        fun(front_msg);
        messages_.pop_front();
    }
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `push_back`

```

SPDLOG_INLINE void backtracer::push_back(const log_msg &msg) {
    std::lock_guard<std::mutex> lock{mutex_};
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## R

### `return`

```
    messages_ = std::move(other.messages_);
    return *this;
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/backtracer.h>
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `SPDLOG_INLINE`

```
namespace details {
SPDLOG_INLINE backtracer::backtracer(const backtracer &other) {
    std::lock_guard<std::mutex> lock(other.mutex_);
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `SPDLOG_NOEXCEPT`

```

SPDLOG_INLINE backtracer::backtracer(backtracer &&other) SPDLOG_NOEXCEPT {
    std::lock_guard<std::mutex> lock(other.mutex_);
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `size`

```

SPDLOG_INLINE void backtracer::enable(size_t size) {
    std::lock_guard<std::mutex> lock{mutex_};
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `size_t`

```

SPDLOG_INLINE void backtracer::enable(size_t size) {
    std::lock_guard<std::mutex> lock{mutex_};
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `std`

```
SPDLOG_INLINE backtracer::backtracer(const backtracer &other) {
    std::lock_guard<std::mutex> lock(other.mutex_);
    enabled_ = other.enabled();
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `store`

```
    std::lock_guard<std::mutex> lock{mutex_};
    enabled_.store(true, std::memory_order_relaxed);
    messages_ = circular_q<log_msg_buffer>{size};
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `them`

```

// pop all items in the q and apply the given fun on each of them.
SPDLOG_INLINE void backtracer::foreach_pop(std::function<void(const details::log_m...
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `this`

```
    messages_ = std::move(other.messages_);
    return *this;
}
```

[↑ Back to docs](backtracer-inl_h_docs.md)

### `true`

```
    std::lock_guard<std::mutex> lock{mutex_};
    enabled_.store(true, std::memory_order_relaxed);
    messages_ = circular_q<log_msg_buffer>{size};
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer-inl_h_docs.md)


## V

### `void`

```

SPDLOG_INLINE void backtracer::enable(size_t size) {
    std::lock_guard<std::mutex> lock{mutex_};
```

[↑ Back to docs](backtracer-inl_h_docs.md)


## W

### `while`

```
    std::lock_guard<std::mutex> lock{mutex_};
    while (!messages_.empty()) {
        auto &front_msg = messages_.front();
```

[↑ Back to docs](backtracer-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
