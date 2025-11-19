# Keywords Index: backtracer.h

**Source:** `third_party/spdlog/include/spdlog/details/backtracer.h`
**Total Keywords:** 80

---


## A

### `all`

```

    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
```

[↑ Back to docs](backtracer_h_docs.md)

### `and`

```

    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
```

[↑ Back to docs](backtracer_h_docs.md)

### `apply`

```

    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
```

[↑ Back to docs](backtracer_h_docs.md)

### `atomic`

```

#include <atomic>
#include <functional>
```

[↑ Back to docs](backtracer_h_docs.md)


## B

### `backtracer`

```
namespace details {
class SPDLOG_API backtracer {
    mutable std::mutex mutex_;
```

[↑ Back to docs](backtracer_h_docs.md)

### `bool`

```
    mutable std::mutex mutex_;
    std::atomic<bool> enabled_{false};
    circular_q<log_msg_buffer> messages_;
```

[↑ Back to docs](backtracer_h_docs.md)

### `buffer`

```
#include <spdlog/details/circular_q.h>
#include <spdlog/details/log_msg_buffer.h>

```

[↑ Back to docs](backtracer_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer_h_docs.md)

### `case`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)

### `circular`

```

#include <spdlog/details/circular_q.h>
#include <spdlog/details/log_msg_buffer.h>
```

[↑ Back to docs](backtracer_h_docs.md)

### `circular_q`

```

#include <spdlog/details/circular_q.h>
#include <spdlog/details/log_msg_buffer.h>
```

[↑ Back to docs](backtracer_h_docs.md)

### `class`

```
namespace details {
class SPDLOG_API backtracer {
    mutable std::mutex mutex_;
```

[↑ Back to docs](backtracer_h_docs.md)

### `const`

```
    backtracer() = default;
    backtracer(const backtracer &other);

```

[↑ Back to docs](backtracer_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)

### `data`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)

### `debug`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)

### `default`

```
public:
    backtracer() = default;
    backtracer(const backtracer &other);
```

[↑ Back to docs](backtracer_h_docs.md)

### `details`

```

#include <spdlog/details/circular_q.h>
#include <spdlog/details/log_msg_buffer.h>
```

[↑ Back to docs](backtracer_h_docs.md)

### `disable`

```
    void enable(size_t size);
    void disable();
    bool enabled() const;
```

[↑ Back to docs](backtracer_h_docs.md)


## E

### `each`

```

    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
```

[↑ Back to docs](backtracer_h_docs.md)

### `empty`

```
    void push_back(const log_msg &msg);
    bool empty() const;

```

[↑ Back to docs](backtracer_h_docs.md)

### `enable`

```
    mutable std::mutex mutex_;
    std::atomic<bool> enabled_{false};
    circular_q<log_msg_buffer> messages_;
```

[↑ Back to docs](backtracer_h_docs.md)

### `enabled`

```
    mutable std::mutex mutex_;
    std::atomic<bool> enabled_{false};
    circular_q<log_msg_buffer> messages_;
```

[↑ Back to docs](backtracer_h_docs.md)

### `enabled_`

```
    mutable std::mutex mutex_;
    std::atomic<bool> enabled_{false};
    circular_q<log_msg_buffer> messages_;
```

[↑ Back to docs](backtracer_h_docs.md)

### `endif`

```
    #include "backtracer-inl.h"
#endif

```

[↑ Back to docs](backtracer_h_docs.md)

### `error`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)


## F

### `false`

```
    mutable std::mutex mutex_;
    std::atomic<bool> enabled_{false};
    circular_q<log_msg_buffer> messages_;
```

[↑ Back to docs](backtracer_h_docs.md)

### `for`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)

### `foreach_pop`

```
    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
};
```

[↑ Back to docs](backtracer_h_docs.md)

### `fun`

```
#include <atomic>
#include <functional>
#include <mutex>
```

[↑ Back to docs](backtracer_h_docs.md)

### `function`

```
#include <atomic>
#include <functional>
#include <mutex>
```

[↑ Back to docs](backtracer_h_docs.md)

### `functional`

```
#include <atomic>
#include <functional>
#include <mutex>
```

[↑ Back to docs](backtracer_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer_h_docs.md)

### `given`

```

    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
```

[↑ Back to docs](backtracer_h_docs.md)


## H

### `happens`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "backtracer-inl.h"
```

[↑ Back to docs](backtracer_h_docs.md)

### `include`

```

#include <spdlog/details/circular_q.h>
#include <spdlog/details/log_msg_buffer.h>
```

[↑ Back to docs](backtracer_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "backtracer-inl.h"
#endif
```

[↑ Back to docs](backtracer_h_docs.md)

### `items`

```

    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
```

[↑ Back to docs](backtracer_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer_h_docs.md)

### `log_msg`

```
#include <spdlog/details/circular_q.h>
#include <spdlog/details/log_msg_buffer.h>

```

[↑ Back to docs](backtracer_h_docs.md)

### `log_msg_buffer`

```
#include <spdlog/details/circular_q.h>
#include <spdlog/details/log_msg_buffer.h>

```

[↑ Back to docs](backtracer_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer_h_docs.md)

### `messages`

```

// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.
```

[↑ Back to docs](backtracer_h_docs.md)

### `messages_`

```
    std::atomic<bool> enabled_{false};
    circular_q<log_msg_buffer> messages_;

```

[↑ Back to docs](backtracer_h_docs.md)

### `msg`

```
#include <spdlog/details/circular_q.h>
#include <spdlog/details/log_msg_buffer.h>

```

[↑ Back to docs](backtracer_h_docs.md)

### `mutable`

```
class SPDLOG_API backtracer {
    mutable std::mutex mutex_;
    std::atomic<bool> enabled_{false};
```

[↑ Back to docs](backtracer_h_docs.md)

### `mutex`

```
#include <functional>
#include <mutex>

```

[↑ Back to docs](backtracer_h_docs.md)

### `mutex_`

```
class SPDLOG_API backtracer {
    mutable std::mutex mutex_;
    std::atomic<bool> enabled_{false};
```

[↑ Back to docs](backtracer_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](backtracer_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](backtracer_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)

### `operator`

```
    backtracer(backtracer &&other) SPDLOG_NOEXCEPT;
    backtracer &operator=(backtracer other);

```

[↑ Back to docs](backtracer_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)

### `other`

```
    backtracer() = default;
    backtracer(const backtracer &other);

```

[↑ Back to docs](backtracer_h_docs.md)


## P

### `pop`

```

    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
```

[↑ Back to docs](backtracer_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](backtracer_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer_h_docs.md)

### `public`

```

public:
    backtracer() = default;
```

[↑ Back to docs](backtracer_h_docs.md)

### `push_back`

```
    bool enabled() const;
    void push_back(const log_msg &msg);
    bool empty() const;
```

[↑ Back to docs](backtracer_h_docs.md)


## S

### `SPDLOG_API`

```
namespace details {
class SPDLOG_API backtracer {
    mutable std::mutex mutex_;
```

[↑ Back to docs](backtracer_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "backtracer-inl.h"
```

[↑ Back to docs](backtracer_h_docs.md)

### `SPDLOG_NOEXCEPT`

```

    backtracer(backtracer &&other) SPDLOG_NOEXCEPT;
    backtracer &operator=(backtracer other);
```

[↑ Back to docs](backtracer_h_docs.md)

### `Store`

```

// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.
```

[↑ Back to docs](backtracer_h_docs.md)

### `size`

```

    void enable(size_t size);
    void disable();
```

[↑ Back to docs](backtracer_h_docs.md)

### `size_t`

```

    void enable(size_t size);
    void disable();
```

[↑ Back to docs](backtracer_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](backtracer_h_docs.md)

### `std`

```
class SPDLOG_API backtracer {
    mutable std::mutex mutex_;
    std::atomic<bool> enabled_{false};
```

[↑ Back to docs](backtracer_h_docs.md)

### `storing`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)

### `them`

```

    // pop all items in the q and apply the given fun on each of them.
    void foreach_pop(std::function<void(const details::log_msg &)> fun);
```

[↑ Back to docs](backtracer_h_docs.md)


## U

### `Useful`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](backtracer_h_docs.md)


## V

### `void`

```

    void enable(size_t size);
    void disable();
```

[↑ Back to docs](backtracer_h_docs.md)


## W

### `warning`

```
// Store log messages in circular buffer.
// Useful for storing debug data in case of error/warning happens.

```

[↑ Back to docs](backtracer_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
