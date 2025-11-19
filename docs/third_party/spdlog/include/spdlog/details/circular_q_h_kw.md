# Keywords Index: circular_q.h

**Source:** `third_party/spdlog/include/spdlog/details/circular_q.h`
**Total Keywords:** 117

---


## A

### `actually`

```

    // Return number of elements actually stored
    size_t size() const {
```

[↑ Back to docs](circular_q_h_docs.md)

### `ahead`

```
    bool full() const {
        // head is ahead of the tail by 1
        if (max_items_ > 0) {
```

[↑ Back to docs](circular_q_h_docs.md)

### `all`

```

    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;
```

[↑ Back to docs](circular_q_h_docs.md)

### `allocated`

```

    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;
```

[↑ Back to docs](circular_q_h_docs.md)

### `and`

```
private:
    // copy from other&& and reset it to disabled state
    void copy_moveable(circular_q &&other) SPDLOG_NOEXCEPT {
```

[↑ Back to docs](circular_q_h_docs.md)

### `are`

```
    // Return reference to the front item.
    // If there are no elements in the container, the behavior is undefined.
    const T &front() const { r...
```

[↑ Back to docs](circular_q_h_docs.md)

### `assert`

```

#include <cassert>
#include <vector>
```

[↑ Back to docs](circular_q_h_docs.md)


## B

### `back`

```

    // push back, overrun (oldest) item if no room left
    void push_back(T &&item) {
```

[↑ Back to docs](circular_q_h_docs.md)

### `behavior`

```
    // Return reference to the front item.
    // If there are no elements in the container, the behavior is undefined.
    const T &front() const { r...
```

[↑ Back to docs](circular_q_h_docs.md)

### `bool`

```

    bool empty() const { return tail_ == head_; }

```

[↑ Back to docs](circular_q_h_docs.md)

### `but`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](circular_q_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](circular_q_h_docs.md)

### `cannot`

```

    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
```

[↑ Back to docs](circular_q_h_docs.md)

### `cassert`

```

#include <cassert>
#include <vector>
```

[↑ Back to docs](circular_q_h_docs.md)

### `circular`

```

// circular q view of std::vector.
#pragma once
```

[↑ Back to docs](circular_q_h_docs.md)

### `circular_q`

```
template <typename T>
class circular_q {
    size_t max_items_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `class`

```
template <typename T>
class circular_q {
    size_t max_items_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `common`

```

#include "spdlog/common.h"

```

[↑ Back to docs](circular_q_h_docs.md)

### `const`

```

    circular_q(const circular_q &) = default;
    circular_q &operator=(const circular_q &) = default;
```

[↑ Back to docs](circular_q_h_docs.md)

### `container`

```
    // Return reference to the front item.
    // If there are no elements in the container, the behavior is undefined.
    const T &front() const { r...
```

[↑ Back to docs](circular_q_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](circular_q_h_docs.md)

### `copy`

```
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_NOEXCEPT { copy_moveable(std::mo...
```

[↑ Back to docs](circular_q_h_docs.md)

### `copy_moveable`

```
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_NOEXCEPT { copy_moveable(std::mo...
```

[↑ Back to docs](circular_q_h_docs.md)

### `create`

```

    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;
```

[↑ Back to docs](circular_q_h_docs.md)

### `ctor`

```

// circular q view of std::vector.
#pragma once
```

[↑ Back to docs](circular_q_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)

### `default`

```
    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;

```

[↑ Back to docs](circular_q_h_docs.md)

### `details`

```
namespace spdlog {
namespace details {
template <typename T>
```

[↑ Back to docs](circular_q_h_docs.md)

### `disabled`

```

    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;
```

[↑ Back to docs](circular_q_h_docs.md)


## E

### `elements`

```

    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;
```

[↑ Back to docs](circular_q_h_docs.md)

### `else`

```
            return tail_ - head_;
        } else {
            return max_items_ - (head_ - tail_);
```

[↑ Back to docs](circular_q_h_docs.md)

### `empty`

```

    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;
```

[↑ Back to docs](circular_q_h_docs.md)

### `etc`

```
    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_N...
```

[↑ Back to docs](circular_q_h_docs.md)

### `explicit`

```

    explicit circular_q(size_t max_items)
        : max_items_(max_items + 1)  // one item is reserved as marker for full q
```

[↑ Back to docs](circular_q_h_docs.md)


## F

### `false`

```
        }
        return false;
    }
```

[↑ Back to docs](circular_q_h_docs.md)

### `for`

```
    explicit circular_q(size_t max_items)
        : max_items_(max_items + 1)  // one item is reserved as marker for full q
          ,
```

[↑ Back to docs](circular_q_h_docs.md)

### `from`

```

    // Pop item from front.
    // If there are no elements in the container, the behavior is undefined.
```

[↑ Back to docs](circular_q_h_docs.md)

### `front`

```

    // Return reference to the front item.
    // If there are no elements in the container, the behavior is undefined.
```

[↑ Back to docs](circular_q_h_docs.md)

### `full`

```
    explicit circular_q(size_t max_items)
        : max_items_(max_items + 1)  // one item is reserved as marker for full q
          ,
```

[↑ Back to docs](circular_q_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](circular_q_h_docs.md)


## H

### `head`

```
    size_t max_items_ = 0;
    typename std::vector<T>::size_type head_ = 0;
    typename std::vector<T>::size_type tail_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `head_`

```
    size_t max_items_ = 0;
    typename std::vector<T>::size_type head_ = 0;
    typename std::vector<T>::size_type tail_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)


## I

### `include`

```

#include <cassert>
#include <vector>
```

[↑ Back to docs](circular_q_h_docs.md)

### `index`

```

    // Return const reference to item by index.
    // If index is out of range 0…size()-1, the behavior is undefined.
```

[↑ Back to docs](circular_q_h_docs.md)

### `item`

```
class circular_q {
    size_t max_items_ = 0;
    typename std::vector<T>::size_type head_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)

### `last`

```

            if (tail_ == head_)  // overrun last item if full
            {
```

[↑ Back to docs](circular_q_h_docs.md)

### `left`

```

    // push back, overrun (oldest) item if no room left
    void push_back(T &&item) {
```

[↑ Back to docs](circular_q_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](circular_q_h_docs.md)

### `marker`

```
    explicit circular_q(size_t max_items)
        : max_items_(max_items + 1)  // one item is reserved as marker for full q
          ,
```

[↑ Back to docs](circular_q_h_docs.md)

### `max_items`

```
class circular_q {
    size_t max_items_ = 0;
    typename std::vector<T>::size_type head_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `max_items_`

```
class circular_q {
    size_t max_items_ = 0;
    typename std::vector<T>::size_type head_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `move`

```

    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
```

[↑ Back to docs](circular_q_h_docs.md)

### `moved`

```
    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_N...
```

[↑ Back to docs](circular_q_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](circular_q_h_docs.md)

### `need`

```
    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_N...
```

[↑ Back to docs](circular_q_h_docs.md)

### `number`

```

    // Return number of elements actually stored
    size_t size() const {
```

[↑ Back to docs](circular_q_h_docs.md)


## O

### `object`

```
    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_N...
```

[↑ Back to docs](circular_q_h_docs.md)

### `oldest`

```

    // push back, overrun (oldest) item if no room left
    void push_back(T &&item) {
```

[↑ Back to docs](circular_q_h_docs.md)

### `once`

```
// circular q view of std::vector.
#pragma once

```

[↑ Back to docs](circular_q_h_docs.md)

### `one`

```
    explicit circular_q(size_t max_items)
        : max_items_(max_items + 1)  // one item is reserved as marker for full q
          ,
```

[↑ Back to docs](circular_q_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)

### `operator`

```
    circular_q(const circular_q &) = default;
    circular_q &operator=(const circular_q &) = default;

```

[↑ Back to docs](circular_q_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)

### `other`

```
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_NOEXCEPT { copy_moveable(std::mo...
```

[↑ Back to docs](circular_q_h_docs.md)

### `out`

```
    // Return const reference to item by index.
    // If index is out of range 0…size()-1, the behavior is undefined.
    const T &at(size_t i) const...
```

[↑ Back to docs](circular_q_h_docs.md)

### `overrun`

```
    typename std::vector<T>::size_type tail_ = 0;
    size_t overrun_counter_ = 0;
    std::vector<T> v_;
```

[↑ Back to docs](circular_q_h_docs.md)

### `overrun_counter`

```
    typename std::vector<T>::size_type tail_ = 0;
    size_t overrun_counter_ = 0;
    std::vector<T> v_;
```

[↑ Back to docs](circular_q_h_docs.md)

### `overrun_counter_`

```
    typename std::vector<T>::size_type tail_ = 0;
    size_t overrun_counter_ = 0;
    std::vector<T> v_;
```

[↑ Back to docs](circular_q_h_docs.md)


## P

### `Pop`

```

    // Pop item from front.
    // If there are no elements in the container, the behavior is undefined.
```

[↑ Back to docs](circular_q_h_docs.md)

### `pop_front`

```
    // If there are no elements in the container, the behavior is undefined.
    void pop_front() { head_ = (head_ + 1) % max_items_; }

```

[↑ Back to docs](circular_q_h_docs.md)

### `pragma`

```
// circular q view of std::vector.
#pragma once

```

[↑ Back to docs](circular_q_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](circular_q_h_docs.md)

### `private`

```

private:
    // copy from other&& and reset it to disabled state
```

[↑ Back to docs](circular_q_h_docs.md)

### `public`

```

public:
    using value_type = T;
```

[↑ Back to docs](circular_q_h_docs.md)

### `push`

```

    // push back, overrun (oldest) item if no room left
    void push_back(T &&item) {
```

[↑ Back to docs](circular_q_h_docs.md)

### `push_back`

```
    // push back, overrun (oldest) item if no room left
    void push_back(T &&item) {
        if (max_items_ > 0) {
```

[↑ Back to docs](circular_q_h_docs.md)

### `put`

```

        // put &&other in disabled, but valid state
        other.max_items_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)


## Q

### `queue`

```

    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;
```

[↑ Back to docs](circular_q_h_docs.md)


## R

### `Return`

```

    // Return reference to the front item.
    // If there are no elements in the container, the behavior is undefined.
```

[↑ Back to docs](circular_q_h_docs.md)

### `range`

```
    // Return const reference to item by index.
    // If index is out of range 0…size()-1, the behavior is undefined.
    const T &at(size_t i) const...
```

[↑ Back to docs](circular_q_h_docs.md)

### `reference`

```

    // Return reference to the front item.
    // If there are no elements in the container, the behavior is undefined.
```

[↑ Back to docs](circular_q_h_docs.md)

### `reserved`

```
    explicit circular_q(size_t max_items)
        : max_items_(max_items + 1)  // one item is reserved as marker for full q
          ,
```

[↑ Back to docs](circular_q_h_docs.md)

### `reset`

```
    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_N...
```

[↑ Back to docs](circular_q_h_docs.md)

### `reset_overrun_counter`

```

    void reset_overrun_counter() { overrun_counter_ = 0; }

```

[↑ Back to docs](circular_q_h_docs.md)

### `return`

```
        copy_moveable(std::move(other));
        return *this;
    }
```

[↑ Back to docs](circular_q_h_docs.md)

### `room`

```

    // push back, overrun (oldest) item if no room left
    void push_back(T &&item) {
```

[↑ Back to docs](circular_q_h_docs.md)


## S

### `SPDLOG_NOEXCEPT`

```
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_NOEXCEPT { copy_moveable(std::mo...
```

[↑ Back to docs](circular_q_h_docs.md)

### `since`

```
    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_N...
```

[↑ Back to docs](circular_q_h_docs.md)

### `size`

```
class circular_q {
    size_t max_items_ = 0;
    typename std::vector<T>::size_type head_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `size_t`

```
class circular_q {
    size_t max_items_ = 0;
    typename std::vector<T>::size_type head_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `size_type`

```
    size_t max_items_ = 0;
    typename std::vector<T>::size_type head_ = 0;
    typename std::vector<T>::size_type tail_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](circular_q_h_docs.md)

### `state`

```
private:
    // copy from other&& and reset it to disabled state
    void copy_moveable(circular_q &&other) SPDLOG_NOEXCEPT {
```

[↑ Back to docs](circular_q_h_docs.md)

### `std`

```

// circular q view of std::vector.
#pragma once
```

[↑ Back to docs](circular_q_h_docs.md)

### `stored`

```

    // Return number of elements actually stored
    size_t size() const {
```

[↑ Back to docs](circular_q_h_docs.md)


## T

### `T`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)

### `tail`

```
namespace spdlog {
namespace details {
template <typename T>
```

[↑ Back to docs](circular_q_h_docs.md)

### `tail_`

```
    typename std::vector<T>::size_type head_ = 0;
    typename std::vector<T>::size_type tail_ = 0;
    size_t overrun_counter_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `template`

```
namespace details {
template <typename T>
class circular_q {
```

[↑ Back to docs](circular_q_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)

### `there`

```
    // Return reference to the front item.
    // If there are no elements in the container, the behavior is undefined.
    const T &front() const { r...
```

[↑ Back to docs](circular_q_h_docs.md)

### `this`

```
        copy_moveable(std::move(other));
        return *this;
    }
```

[↑ Back to docs](circular_q_h_docs.md)

### `typename`

```
namespace details {
template <typename T>
class circular_q {
```

[↑ Back to docs](circular_q_h_docs.md)


## U

### `undefined`

```
    // Return reference to the front item.
    // If there are no elements in the container, the behavior is undefined.
    const T &front() const { r...
```

[↑ Back to docs](circular_q_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](circular_q_h_docs.md)

### `using`

```
public:
    using value_type = T;

```

[↑ Back to docs](circular_q_h_docs.md)


## V

### `valid`

```

        // put &&other in disabled, but valid state
        other.max_items_ = 0;
```

[↑ Back to docs](circular_q_h_docs.md)

### `value_type`

```
public:
    using value_type = T;

```

[↑ Back to docs](circular_q_h_docs.md)

### `vector`

```

// circular q view of std::vector.
#pragma once
```

[↑ Back to docs](circular_q_h_docs.md)

### `view`

```

// circular q view of std::vector.
#pragma once
```

[↑ Back to docs](circular_q_h_docs.md)

### `void`

```
    // push back, overrun (oldest) item if no room left
    void push_back(T &&item) {
        if (max_items_ > 0) {
```

[↑ Back to docs](circular_q_h_docs.md)


## W

### `with`

```

    // empty ctor - create a disabled queue with no elements allocated at all
    circular_q() = default;
```

[↑ Back to docs](circular_q_h_docs.md)


## Z

### `zero`

```
    // move cannot be default,
    // since we need to reset head_, tail_, etc to zero in the moved object
    circular_q(circular_q &&other) SPDLOG_N...
```

[↑ Back to docs](circular_q_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
