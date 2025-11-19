# Keywords Index: periodic_worker.h

**Source:** `third_party/spdlog/include/spdlog/details/periodic_worker.h`
**Total Keywords:** 83

---


## A

### `active_`

```
                    std::chrono::duration<Rep, Period> interval) {
        active_ = (interval > std::chrono::duration<Rep, Period>::zero());
        ...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `and`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## B

### `bool`

```
private:
    bool active_;
    std::thread worker_thread_;
```

[↑ Back to docs](periodic_worker_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `callback`

```

// periodic worker thread - periodically executes the given callback function.
//
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `callback_fun`

```
    template <typename Rep, typename Period>
    periodic_worker(const std::function<void()> &callback_fun,
                    std::chrono::duration<...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `chrono`

```

#include <chrono>
#include <condition_variable>
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `class`

```

class SPDLOG_API periodic_worker {
public:
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `condition_variable`

```
#include <chrono>
#include <condition_variable>
#include <functional>
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `const`

```
// RAII over the owned thread:
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `construction`

```
// RAII over the owned thread:
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `creates`

```
// RAII over the owned thread:
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `cv_`

```
                std::unique_lock<std::mutex> lock(this->mutex_);
                if (this->cv_.wait_for(lock, interval, [this] { return !this->active_...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `delete`

```
    std::thread &get_thread() { return worker_thread_; }
    periodic_worker(const periodic_worker &) = delete;
    periodic_worker &operator=(const p...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `destruction`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `details`

```
namespace spdlog {
namespace details {

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `duration`

```
    periodic_worker(const std::function<void()> &callback_fun,
                    std::chrono::duration<Rep, Period> interval) {
        active_ = (i...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## E

### `endif`

```
    #include "periodic_worker-inl.h"
#endif

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `executes`

```

// periodic worker thread - periodically executes the given callback function.
//
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `executing`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `exit`

```
                if (this->cv_.wait_for(lock, interval, [this] { return !this->active_; })) {
                    return;  // active_ == false, so exit...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## F

### `false`

```
                if (this->cv_.wait_for(lock, interval, [this] { return !this->active_; })) {
                    return;  // active_ == false, so exit...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `finish`

```
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to finish first).

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `first`

```
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to finish first).

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `for`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `function`

```

// periodic worker thread - periodically executes the given callback function.
//
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `functional`

```
#include <condition_variable>
#include <functional>
#include <mutex>
```

[↑ Back to docs](periodic_worker_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `get_thread`

```
    }
    std::thread &get_thread() { return worker_thread_; }
    periodic_worker(const periodic_worker &) = delete;
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `given`

```

// periodic worker thread - periodically executes the given callback function.
//
```

[↑ Back to docs](periodic_worker_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "periodic_worker-inl.h"
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `include`

```

#include <chrono>
#include <condition_variable>
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "periodic_worker-inl.h"
#endif
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `interval`

```
    periodic_worker(const std::function<void()> &callback_fun,
                    std::chrono::duration<Rep, Period> interval) {
        active_ = (i...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## J

### `join`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `joins`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `lock`

```
            for (;;) {
                std::unique_lock<std::mutex> lock(this->mutex_);
                if (this->cv_.wait_for(lock, interval, [this] ...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `mutex`

```
#include <functional>
#include <mutex>
#include <thread>
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `mutex_`

```
            for (;;) {
                std::unique_lock<std::mutex> lock(this->mutex_);
                if (this->cv_.wait_for(lock, interval, [this] ...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## N

### `namespace`

```
#include <thread>
namespace spdlog {
namespace details {
```

[↑ Back to docs](periodic_worker_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `operator`

```
    periodic_worker(const periodic_worker &) = delete;
    periodic_worker &operator=(const periodic_worker &) = delete;
    // stop the worker thread...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `over`

```
//
// RAII over the owned thread:
//    creates the thread on construction.
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `owned`

```
//
// RAII over the owned thread:
//    creates the thread on construction.
```

[↑ Back to docs](periodic_worker_h_docs.md)


## P

### `Period`

```
public:
    template <typename Rep, typename Period>
    periodic_worker(const std::function<void()> &callback_fun,
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `periodic`

```

// periodic worker thread - periodically executes the given callback function.
//
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `periodic_worker`

```

class SPDLOG_API periodic_worker {
public:
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `periodically`

```

// periodic worker thread - periodically executes the given callback function.
//
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `private`

```

private:
    bool active_;
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `public`

```
class SPDLOG_API periodic_worker {
public:
    template <typename Rep, typename Period>
```

[↑ Back to docs](periodic_worker_h_docs.md)


## R

### `RAII`

```
//
// RAII over the owned thread:
//    creates the thread on construction.
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `Rep`

```
public:
    template <typename Rep, typename Period>
    periodic_worker(const std::function<void()> &callback_fun,
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `return`

```
        if (!active_) {
            return;
        }
```

[↑ Back to docs](periodic_worker_h_docs.md)


## S

### `SPDLOG_API`

```

class SPDLOG_API periodic_worker {
public:
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "periodic_worker-inl.h"
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `std`

```
    template <typename Rep, typename Period>
    periodic_worker(const std::function<void()> &callback_fun,
                    std::chrono::duration<...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `stop`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `stops`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## T

### `template`

```
public:
    template <typename Rep, typename Period>
    periodic_worker(const std::function<void()> &callback_fun,
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `this`

```

        worker_thread_ = std::thread([this, callback_fun, interval]() {
            for (;;) {
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `thread`

```

// periodic worker thread - periodically executes the given callback function.
//
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `typename`

```
public:
    template <typename Rep, typename Period>
    periodic_worker(const std::function<void()> &callback_fun,
```

[↑ Back to docs](periodic_worker_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker_h_docs.md)

### `unique_lock`

```
            for (;;) {
                std::unique_lock<std::mutex> lock(this->mutex_);
                if (this->cv_.wait_for(lock, interval, [this] ...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## V

### `void`

```
    template <typename Rep, typename Period>
    periodic_worker(const std::function<void()> &callback_fun,
                    std::chrono::duration<...
```

[↑ Back to docs](periodic_worker_h_docs.md)


## W

### `wait`

```
//    creates the thread on construction.
//    stops and joins the thread on destruction (if the thread is executing a callback, wait for it
//    to...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `wait_for`

```
                std::unique_lock<std::mutex> lock(this->mutex_);
                if (this->cv_.wait_for(lock, interval, [this] { return !this->active_...
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `worker`

```

// periodic worker thread - periodically executes the given callback function.
//
```

[↑ Back to docs](periodic_worker_h_docs.md)

### `worker_thread_`

```

        worker_thread_ = std::thread([this, callback_fun, interval]() {
            for (;;) {
```

[↑ Back to docs](periodic_worker_h_docs.md)


## Z

### `zero`

```
                    std::chrono::duration<Rep, Period> interval) {
        active_ = (interval > std::chrono::duration<Rep, Period>::zero());
        ...
```

[↑ Back to docs](periodic_worker_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
