# Keywords Index: ringbuffer_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/ringbuffer_sink.h`
**Total Keywords:** 74

---


## A

### `auto`

```
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        auto items_available = q_.size();
        auto n_items = lim > 0 ? (std::min)(l...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## B

### `base_sink`

```
#include "spdlog/details/null_mutex.h"
#include "spdlog/sinks/base_sink.h"

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `buffer`

```
#include "spdlog/details/circular_q.h"
#include "spdlog/details/log_msg_buffer.h"
#include "spdlog/details/null_mutex.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `circular_q`

```

#include "spdlog/details/circular_q.h"
#include "spdlog/details/log_msg_buffer.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class ringbuffer_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `const`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        q_.push_back(details::log_msg_buffer{msg});
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `details`

```

#include "spdlog/details/circular_q.h"
#include "spdlog/details/log_msg_buffer.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## E

### `explicit`

```
public:
    explicit ringbuffer_sink(size_t n_items)
        : q_{n_items} {}
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## F

### `final`

```
template <typename Mutex>
class ringbuffer_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `flush_`

```
    }
    void flush_() override {}

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `for`

```
        ret.reserve(n_items);
        for (size_t i = (items_available - n_items); i < items_available; i++) {
            ret.push_back(q_.at(i));
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `format`

```

    std::vector<std::string> last_formatted(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `formatted`

```

    std::vector<std::string> last_formatted(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `formatter_`

```
            memory_buf_t formatted;
            base_sink<Mutex>::formatter_->format(q_.at(i), formatted);
            ret.push_back(SPDLOG_BUF_TO_STR...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## I

### `include`

```

#include "spdlog/details/circular_q.h"
#include "spdlog/details/log_msg_buffer.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `items_available`

```
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        auto items_available = q_.size();
        auto n_items = lim > 0 ? (std::min)(l...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `last_formatted`

```

    std::vector<std::string> last_formatted(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `last_raw`

```

    std::vector<details::log_msg_buffer> last_raw(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `lim`

```

    std::vector<details::log_msg_buffer> last_raw(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `lock`

```
    std::vector<details::log_msg_buffer> last_raw(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        auto items_...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `lock_guard`

```
    std::vector<details::log_msg_buffer> last_raw(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        auto items_...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `log_msg`

```
#include "spdlog/details/circular_q.h"
#include "spdlog/details/log_msg_buffer.h"
#include "spdlog/details/null_mutex.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `log_msg_buffer`

```
#include "spdlog/details/circular_q.h"
#include "spdlog/details/log_msg_buffer.h"
#include "spdlog/details/null_mutex.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex>
class ringbuffer_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `memory_buf_t`

```
        for (size_t i = (items_available - n_items); i < items_available; i++) {
            memory_buf_t formatted;
            base_sink<Mutex>::for...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `min`

```
        auto items_available = q_.size();
        auto n_items = lim > 0 ? (std::min)(lim, items_available) : items_available;
        std::vector<det...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `msg`

```
#include "spdlog/details/circular_q.h"
#include "spdlog/details/log_msg_buffer.h"
#include "spdlog/details/null_mutex.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `mutex`

```
#include "spdlog/details/log_msg_buffer.h"
#include "spdlog/details/null_mutex.h"
#include "spdlog/sinks/base_sink.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `mutex_`

```
    std::vector<details::log_msg_buffer> last_raw(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        auto items_...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## N

### `n_items`

```
public:
    explicit ringbuffer_sink(size_t n_items)
        : q_{n_items} {}
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `null_mutex`

```
#include "spdlog/details/log_msg_buffer.h"
#include "spdlog/details/null_mutex.h"
#include "spdlog/sinks/base_sink.h"
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        q_.push_back(details::log_msg_buffer{msg});
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `private`

```

private:
    details::circular_q<details::log_msg_buffer> q_;
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class ringbuffer_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `push_back`

```
        for (size_t i = (items_available - n_items); i < items_available; i++) {
            ret.push_back(q_.at(i));
        }
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## R

### `Ring`

```
/*
 * Ring buffer sink
 */
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `reserve`

```
        std::vector<details::log_msg_buffer> ret;
        ret.reserve(n_items);
        for (size_t i = (items_available - n_items); i < items_availab...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `ret`

```
        auto n_items = lim > 0 ? (std::min)(lim, items_available) : items_available;
        std::vector<details::log_msg_buffer> ret;
        ret.res...
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `return`

```
        }
        return ret;
    }
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `ringbuffer_sink`

```
template <typename Mutex>
class ringbuffer_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `ringbuffer_sink_mt`

```

using ringbuffer_sink_mt = ringbuffer_sink<std::mutex>;
using ringbuffer_sink_st = ringbuffer_sink<details::null_mutex>;
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `ringbuffer_sink_st`

```
using ringbuffer_sink_mt = ringbuffer_sink<std::mutex>;
using ringbuffer_sink_st = ringbuffer_sink<details::null_mutex>;

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## S

### `SPDLOG_BUF_TO_STRING`

```
            base_sink<Mutex>::formatter_->format(q_.at(i), formatted);
            ret.push_back(SPDLOG_BUF_TO_STRING(formatted));
        }
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `sink`

```
#include "spdlog/details/null_mutex.h"
#include "spdlog/sinks/base_sink.h"

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        q_.push_back(details::log_msg_buffer{msg});
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `sinks`

```
#include "spdlog/details/null_mutex.h"
#include "spdlog/sinks/base_sink.h"

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `size`

```
public:
    explicit ringbuffer_sink(size_t n_items)
        : q_{n_items} {}
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `size_t`

```
public:
    explicit ringbuffer_sink(size_t n_items)
        : q_{n_items} {}
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `std`

```

    std::vector<details::log_msg_buffer> last_raw(size_t lim = 0) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>
#include <vector>
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## T

### `template`

```
 */
template <typename Mutex>
class ringbuffer_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex>
class ringbuffer_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `using`

```

using ringbuffer_sink_mt = ringbuffer_sink<std::mutex>;
using ringbuffer_sink_st = ringbuffer_sink<details::null_mutex>;
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


## V

### `vector`

```
#include <string>
#include <vector>

```

[↑ Back to docs](ringbuffer_sink_h_docs.md)

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        q_.push_back(details::log_msg_buffer{msg});
```

[↑ Back to docs](ringbuffer_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
