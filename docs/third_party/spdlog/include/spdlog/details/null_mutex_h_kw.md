# Keywords Index: null_mutex.h

**Source:** `third_party/spdlog/include/spdlog/details/null_mutex.h`
**Total Keywords:** 49

---


## A

### `and`

```
#include <utility>
// null, no cost dummy "mutex" and dummy "atomic" int

```

[↑ Back to docs](null_mutex_h_docs.md)

### `atomic`

```

#include <atomic>
#include <utility>
```

[↑ Back to docs](null_mutex_h_docs.md)


## B

### `before`

```
        std::swap(new_value, value);
        return new_value;  // return value before the call
    }
```

[↑ Back to docs](null_mutex_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_mutex_h_docs.md)

### `call`

```
        std::swap(new_value, value);
        return new_value;  // return value before the call
    }
```

[↑ Back to docs](null_mutex_h_docs.md)

### `const`

```
struct null_mutex {
    void lock() const {}
    void unlock() const {}
```

[↑ Back to docs](null_mutex_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_mutex_h_docs.md)

### `cost`

```
#include <utility>
// null, no cost dummy "mutex" and dummy "atomic" int

```

[↑ Back to docs](null_mutex_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)

### `default`

```
    int value;
    null_atomic_int() = default;

```

[↑ Back to docs](null_mutex_h_docs.md)

### `details`

```
namespace spdlog {
namespace details {
struct null_mutex {
```

[↑ Back to docs](null_mutex_h_docs.md)

### `dummy`

```
#include <utility>
// null, no cost dummy "mutex" and dummy "atomic" int

```

[↑ Back to docs](null_mutex_h_docs.md)


## E

### `exchange`

```

    int exchange(int new_value, std::memory_order = std::memory_order_relaxed) {
        std::swap(new_value, value);
```

[↑ Back to docs](null_mutex_h_docs.md)

### `explicit`

```

    explicit null_atomic_int(int new_value)
        : value(new_value) {}
```

[↑ Back to docs](null_mutex_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_mutex_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)


## I

### `include`

```

#include <atomic>
#include <utility>
```

[↑ Back to docs](null_mutex_h_docs.md)

### `int`

```
#include <utility>
// null, no cost dummy "mutex" and dummy "atomic" int

```

[↑ Back to docs](null_mutex_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)

### `load`

```

    int load(std::memory_order = std::memory_order_relaxed) const { return value; }

```

[↑ Back to docs](null_mutex_h_docs.md)

### `lock`

```
struct null_mutex {
    void lock() const {}
    void unlock() const {}
```

[↑ Back to docs](null_mutex_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_mutex_h_docs.md)

### `memory_order`

```

    int load(std::memory_order = std::memory_order_relaxed) const { return value; }

```

[↑ Back to docs](null_mutex_h_docs.md)

### `memory_order_relaxed`

```

    int load(std::memory_order = std::memory_order_relaxed) const { return value; }

```

[↑ Back to docs](null_mutex_h_docs.md)

### `mutex`

```
#include <utility>
// null, no cost dummy "mutex" and dummy "atomic" int

```

[↑ Back to docs](null_mutex_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](null_mutex_h_docs.md)

### `new_value`

```

    explicit null_atomic_int(int new_value)
        : value(new_value) {}
```

[↑ Back to docs](null_mutex_h_docs.md)

### `null`

```
#include <utility>
// null, no cost dummy "mutex" and dummy "atomic" int

```

[↑ Back to docs](null_mutex_h_docs.md)

### `null_atomic_int`

```

struct null_atomic_int {
    int value;
```

[↑ Back to docs](null_mutex_h_docs.md)

### `null_mutex`

```
namespace details {
struct null_mutex {
    void lock() const {}
```

[↑ Back to docs](null_mutex_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](null_mutex_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](null_mutex_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_mutex_h_docs.md)


## R

### `return`

```

    int load(std::memory_order = std::memory_order_relaxed) const { return value; }

```

[↑ Back to docs](null_mutex_h_docs.md)


## S

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_mutex_h_docs.md)

### `std`

```

    int load(std::memory_order = std::memory_order_relaxed) const { return value; }

```

[↑ Back to docs](null_mutex_h_docs.md)

### `store`

```

    void store(int new_value, std::memory_order = std::memory_order_relaxed) { value = new_value; }

```

[↑ Back to docs](null_mutex_h_docs.md)

### `struct`

```
namespace details {
struct null_mutex {
    void lock() const {}
```

[↑ Back to docs](null_mutex_h_docs.md)

### `swap`

```
    int exchange(int new_value, std::memory_order = std::memory_order_relaxed) {
        std::swap(new_value, value);
        return new_value;  // re...
```

[↑ Back to docs](null_mutex_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_mutex_h_docs.md)

### `unlock`

```
    void lock() const {}
    void unlock() const {}
};
```

[↑ Back to docs](null_mutex_h_docs.md)

### `utility`

```
#include <atomic>
#include <utility>
// null, no cost dummy "mutex" and dummy "atomic" int
```

[↑ Back to docs](null_mutex_h_docs.md)


## V

### `value`

```
struct null_atomic_int {
    int value;
    null_atomic_int() = default;
```

[↑ Back to docs](null_mutex_h_docs.md)

### `void`

```
struct null_mutex {
    void lock() const {}
    void unlock() const {}
```

[↑ Back to docs](null_mutex_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
