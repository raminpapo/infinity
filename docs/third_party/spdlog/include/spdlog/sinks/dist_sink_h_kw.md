# Keywords Index: dist_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/dist_sink.h`
**Total Keywords:** 91

---


## A

### `add_sink`

```

    void add_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `algorithm`

```

#include <algorithm>
#include <memory>
```

[↑ Back to docs](dist_sink_h_docs.md)

### `auto`

```
    void sink_it_(const details::log_msg &msg) override {
        for (auto &sub_sink : sinks_) {
            if (sub_sink->should_log(msg.level)) {
```

[↑ Back to docs](dist_sink_h_docs.md)


## B

### `base_sink`

```

#include "base_sink.h"
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](dist_sink_h_docs.md)

### `begin`

```
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        sinks_.erase(std::remove(sinks_.begin(), sinks_.end(), sub_sink), sinks_.end())...
```

[↑ Back to docs](dist_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dist_sink_h_docs.md)

### `called`

```

// Distribution sink (mux). Stores a vector of sinks which get called when log
// is called
```

[↑ Back to docs](dist_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class dist_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](dist_sink_h_docs.md)

### `clone`

```
        for (auto &sub_sink : sinks_) {
            sub_sink->set_formatter(base_sink<Mutex>::formatter_->clone());
        }
```

[↑ Back to docs](dist_sink_h_docs.md)

### `const`

```

    dist_sink(const dist_sink &) = delete;
    dist_sink &operator=(const dist_sink &) = delete;
```

[↑ Back to docs](dist_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dist_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)

### `Distribution`

```

// Distribution sink (mux). Stores a vector of sinks which get called when log
// is called
```

[↑ Back to docs](dist_sink_h_docs.md)

### `default`

```
public:
    dist_sink() = default;
    explicit dist_sink(std::vector<std::shared_ptr<sink>> sinks)
```

[↑ Back to docs](dist_sink_h_docs.md)

### `delete`

```

    dist_sink(const dist_sink &) = delete;
    dist_sink &operator=(const dist_sink &) = delete;
```

[↑ Back to docs](dist_sink_h_docs.md)

### `details`

```
#include "base_sink.h"
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](dist_sink_h_docs.md)

### `dist_sink`

```
template <typename Mutex>
class dist_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](dist_sink_h_docs.md)

### `dist_sink_mt`

```

using dist_sink_mt = dist_sink<std::mutex>;
using dist_sink_st = dist_sink<details::null_mutex>;
```

[↑ Back to docs](dist_sink_h_docs.md)

### `dist_sink_st`

```
using dist_sink_mt = dist_sink<std::mutex>;
using dist_sink_st = dist_sink<details::null_mutex>;

```

[↑ Back to docs](dist_sink_h_docs.md)


## E

### `end`

```
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        sinks_.erase(std::remove(sinks_.begin(), sinks_.end(), sub_sink), sinks_.end())...
```

[↑ Back to docs](dist_sink_h_docs.md)

### `erase`

```
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        sinks_.erase(std::remove(sinks_.begin(), sinks_.end(), sub_sink), sinks_.end())...
```

[↑ Back to docs](dist_sink_h_docs.md)

### `explicit`

```
    dist_sink() = default;
    explicit dist_sink(std::vector<std::shared_ptr<sink>> sinks)
        : sinks_(sinks) {}
```

[↑ Back to docs](dist_sink_h_docs.md)


## F

### `flush`

```

    void flush_() override {
        for (auto &sub_sink : sinks_) {
```

[↑ Back to docs](dist_sink_h_docs.md)

### `flush_`

```

    void flush_() override {
        for (auto &sub_sink : sinks_) {
```

[↑ Back to docs](dist_sink_h_docs.md)

### `for`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](dist_sink_h_docs.md)

### `formatter`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](dist_sink_h_docs.md)

### `formatter_`

```
    void set_pattern_(const std::string &pattern) override {
        set_formatter_(details::make_unique<spdlog::pattern_formatter>(pattern));
    }
```

[↑ Back to docs](dist_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dist_sink_h_docs.md)

### `get`

```

// Distribution sink (mux). Stores a vector of sinks which get called when log
// is called
```

[↑ Back to docs](dist_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)


## I

### `include`

```

#include "base_sink.h"
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](dist_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)

### `level`

```
        for (auto &sub_sink : sinks_) {
            if (sub_sink->should_log(msg.level)) {
                sub_sink->log(msg);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)

### `lock`

```
    void add_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        sinks_.push_back(sub_sink);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `lock_guard`

```
    void add_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        sinks_.push_back(sub_sink);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dist_sink_h_docs.md)

### `log_msg`

```
#include "base_sink.h"
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](dist_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dist_sink_h_docs.md)

### `Mutex`

```

template <typename Mutex>
class dist_sink : public base_sink<Mutex> {
```

[↑ Back to docs](dist_sink_h_docs.md)

### `make_unique`

```
    void set_pattern_(const std::string &pattern) override {
        set_formatter_(details::make_unique<spdlog::pattern_formatter>(pattern));
    }
```

[↑ Back to docs](dist_sink_h_docs.md)

### `memory`

```
#include <algorithm>
#include <memory>
#include <mutex>
```

[↑ Back to docs](dist_sink_h_docs.md)

### `move`

```

    void remove_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `msg`

```
#include "base_sink.h"
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](dist_sink_h_docs.md)

### `mutex`

```
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](dist_sink_h_docs.md)

### `mutex_`

```
    void add_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        sinks_.push_back(sub_sink);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `mux`

```

// Distribution sink (mux). Stores a vector of sinks which get called when log
// is called
```

[↑ Back to docs](dist_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](dist_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/log_msg.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](dist_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](dist_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)

### `operator`

```
    dist_sink(const dist_sink &) = delete;
    dist_sink &operator=(const dist_sink &) = delete;

```

[↑ Back to docs](dist_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        for (auto &sub_sink : sinks_) {
```

[↑ Back to docs](dist_sink_h_docs.md)


## P

### `pattern`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](dist_sink_h_docs.md)

### `pattern_formatter`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](dist_sink_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](dist_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dist_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](dist_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class dist_sink : public base_sink<Mutex> {
public:
```

[↑ Back to docs](dist_sink_h_docs.md)

### `push_back`

```
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
        sinks_.push_back(sub_sink);
    }
```

[↑ Back to docs](dist_sink_h_docs.md)


## R

### `remove`

```

    void remove_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `remove_sink`

```

    void remove_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `return`

```

    std::vector<std::shared_ptr<sink>> &sinks() { return sinks_; }

```

[↑ Back to docs](dist_sink_h_docs.md)


## S

### `Stores`

```

// Distribution sink (mux). Stores a vector of sinks which get called when log
// is called
```

[↑ Back to docs](dist_sink_h_docs.md)

### `set_formatter`

```
    void set_pattern_(const std::string &pattern) override {
        set_formatter_(details::make_unique<spdlog::pattern_formatter>(pattern));
    }
```

[↑ Back to docs](dist_sink_h_docs.md)

### `set_formatter_`

```
    void set_pattern_(const std::string &pattern) override {
        set_formatter_(details::make_unique<spdlog::pattern_formatter>(pattern));
    }
```

[↑ Back to docs](dist_sink_h_docs.md)

### `set_pattern_`

```

    void set_pattern_(const std::string &pattern) override {
        set_formatter_(details::make_unique<spdlog::pattern_formatter>(pattern));
```

[↑ Back to docs](dist_sink_h_docs.md)

### `set_sinks`

```

    void set_sinks(std::vector<std::shared_ptr<sink>> sinks) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `shared_ptr`

```
    dist_sink() = default;
    explicit dist_sink(std::vector<std::shared_ptr<sink>> sinks)
        : sinks_(sinks) {}
```

[↑ Back to docs](dist_sink_h_docs.md)

### `should_log`

```
        for (auto &sub_sink : sinks_) {
            if (sub_sink->should_log(msg.level)) {
                sub_sink->log(msg);
```

[↑ Back to docs](dist_sink_h_docs.md)

### `sink`

```

#include "base_sink.h"
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](dist_sink_h_docs.md)

### `sink_formatter`

```

    void set_formatter_(std::unique_ptr<spdlog::formatter> sink_formatter) override {
        base_sink<Mutex>::formatter_ = std::move(sink_formatter...
```

[↑ Back to docs](dist_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        for (auto &sub_sink : sinks_) {
```

[↑ Back to docs](dist_sink_h_docs.md)

### `sinks`

```

// Distribution sink (mux). Stores a vector of sinks which get called when log
// is called
```

[↑ Back to docs](dist_sink_h_docs.md)

### `sinks_`

```
    explicit dist_sink(std::vector<std::shared_ptr<sink>> sinks)
        : sinks_(sinks) {}

```

[↑ Back to docs](dist_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](dist_sink_h_docs.md)

### `std`

```
    dist_sink() = default;
    explicit dist_sink(std::vector<std::shared_ptr<sink>> sinks)
        : sinks_(sinks) {}
```

[↑ Back to docs](dist_sink_h_docs.md)

### `string`

```

    void set_pattern_(const std::string &pattern) override {
        set_formatter_(details::make_unique<spdlog::pattern_formatter>(pattern));
```

[↑ Back to docs](dist_sink_h_docs.md)

### `sub_sink`

```

    void add_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](dist_sink_h_docs.md)


## T

### `template`

```

template <typename Mutex>
class dist_sink : public base_sink<Mutex> {
```

[↑ Back to docs](dist_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)

### `typename`

```

template <typename Mutex>
class dist_sink : public base_sink<Mutex> {
```

[↑ Back to docs](dist_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](dist_sink_h_docs.md)

### `unique_ptr`

```

    void set_formatter_(std::unique_ptr<spdlog::formatter> sink_formatter) override {
        base_sink<Mutex>::formatter_ = std::move(sink_formatter...
```

[↑ Back to docs](dist_sink_h_docs.md)

### `using`

```

using dist_sink_mt = dist_sink<std::mutex>;
using dist_sink_st = dist_sink<details::null_mutex>;
```

[↑ Back to docs](dist_sink_h_docs.md)


## V

### `vector`

```
#include <mutex>
#include <vector>

```

[↑ Back to docs](dist_sink_h_docs.md)

### `void`

```

    void add_sink(std::shared_ptr<sink> sub_sink) {
        std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](dist_sink_h_docs.md)


## W

### `when`

```

// Distribution sink (mux). Stores a vector of sinks which get called when log
// is called
```

[↑ Back to docs](dist_sink_h_docs.md)

### `which`

```

// Distribution sink (mux). Stores a vector of sinks which get called when log
// is called
```

[↑ Back to docs](dist_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
