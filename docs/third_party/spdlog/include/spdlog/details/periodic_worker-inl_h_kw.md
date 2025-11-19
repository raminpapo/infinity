# Keywords Index: periodic_worker-inl.h

**Source:** `third_party/spdlog/include/spdlog/details/periodic_worker-inl.h`
**Total Keywords:** 41

---


## A

### `active_`

```
            std::lock_guard<std::mutex> lock(mutex_);
            active_ = false;
        }
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `and`

```

// stop the worker thread and join it
SPDLOG_INLINE periodic_worker::~periodic_worker() {
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `cv_`

```
        }
        cv_.notify_one();
        worker_thread_.join();
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `details`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/periodic_worker.h>
#endif
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## E

### `endif`

```
    #include <spdlog/details/periodic_worker.h>
#endif

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## F

### `false`

```
            std::lock_guard<std::mutex> lock(mutex_);
            active_ = false;
        }
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/periodic_worker.h>
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/periodic_worker.h>
#endif
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## J

### `join`

```

// stop the worker thread and join it
SPDLOG_INLINE periodic_worker::~periodic_worker() {
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `joinable`

```
SPDLOG_INLINE periodic_worker::~periodic_worker() {
    if (worker_thread_.joinable()) {
        {
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `lock`

```
        {
            std::lock_guard<std::mutex> lock(mutex_);
            active_ = false;
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `lock_guard`

```
        {
            std::lock_guard<std::mutex> lock(mutex_);
            active_ = false;
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `mutex`

```
        {
            std::lock_guard<std::mutex> lock(mutex_);
            active_ = false;
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `mutex_`

```
        {
            std::lock_guard<std::mutex> lock(mutex_);
            active_ = false;
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `notify_one`

```
        }
        cv_.notify_one();
        worker_thread_.join();
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## P

### `periodic_worker`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/periodic_worker.h>
#endif
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/periodic_worker.h>
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `SPDLOG_INLINE`

```
// stop the worker thread and join it
SPDLOG_INLINE periodic_worker::~periodic_worker() {
    if (worker_thread_.joinable()) {
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `std`

```
        {
            std::lock_guard<std::mutex> lock(mutex_);
            active_ = false;
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `stop`

```

// stop the worker thread and join it
SPDLOG_INLINE periodic_worker::~periodic_worker() {
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## T

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `thread`

```

// stop the worker thread and join it
SPDLOG_INLINE periodic_worker::~periodic_worker() {
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


## W

### `worker`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/periodic_worker.h>
#endif
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)

### `worker_thread_`

```
SPDLOG_INLINE periodic_worker::~periodic_worker() {
    if (worker_thread_.joinable()) {
        {
```

[↑ Back to docs](periodic_worker-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
