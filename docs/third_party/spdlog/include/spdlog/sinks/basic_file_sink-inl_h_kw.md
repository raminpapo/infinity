# Keywords Index: basic_file_sink-inl.h

**Source:** `third_party/spdlog/include/spdlog/sinks/basic_file_sink-inl.h`
**Total Keywords:** 58

---


## B

### `base_sink`

```
SPDLOG_INLINE void basic_file_sink<Mutex>::truncate() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    file_helper_.reopen(true);
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `basic_file_sink`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/basic_file_sink.h>
#endif
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `bool`

```
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
                                                      bool truncate,...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `const`

```
template <typename Mutex>
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
                                          ...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/os.h>

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## E

### `endif`

```
    #include <spdlog/sinks/basic_file_sink.h>
#endif

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `event_handlers`

```
                                                      bool truncate,
                                                      const file_event_handlers &...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## F

### `file_event_handlers`

```
                                                      bool truncate,
                                                      const file_event_handlers &...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `file_helper_`

```
                                                      const file_event_handlers &event_handlers)
    : file_helper_{event_handlers} {
    file_helper_...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `filename`

```
template <typename Mutex>
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
                                          ...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `filename_t`

```
template <typename Mutex>
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
                                          ...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `flush`

```
template <typename Mutex>
SPDLOG_INLINE void basic_file_sink<Mutex>::flush_() {
    file_helper_.flush();
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `flush_`

```
template <typename Mutex>
SPDLOG_INLINE void basic_file_sink<Mutex>::flush_() {
    file_helper_.flush();
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `format`

```
SPDLOG_INLINE void basic_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
    base_sink<Mutex>::formatter_->forma...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `formatted`

```
SPDLOG_INLINE void basic_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
    base_sink<Mutex>::formatter_->forma...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `formatter_`

```
    memory_buf_t formatted;
    base_sink<Mutex>::formatter_->format(msg, formatted);
    file_helper_.write(formatted);
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/basic_file_sink.h>
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/basic_file_sink.h>
#endif
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `lock`

```
SPDLOG_INLINE void basic_file_sink<Mutex>::truncate() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    file_helper_.reopen(true);
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `lock_guard`

```
SPDLOG_INLINE void basic_file_sink<Mutex>::truncate() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    file_helper_.reopen(true);
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `log_msg`

```
template <typename Mutex>
SPDLOG_INLINE void basic_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `Mutex`

```

template <typename Mutex>
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `memory_buf_t`

```
SPDLOG_INLINE void basic_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
    base_sink<Mutex>::formatter_->forma...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `msg`

```
template <typename Mutex>
SPDLOG_INLINE void basic_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `mutex_`

```
SPDLOG_INLINE void basic_file_sink<Mutex>::truncate() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    file_helper_.reopen(true);
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `open`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## R

### `reopen`

```
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    file_helper_.reopen(true);
}
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `return`

```
SPDLOG_INLINE const filename_t &basic_file_sink<Mutex>::filename() const {
    return file_helper_.filename();
}
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/basic_file_sink.h>
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `SPDLOG_INLINE`

```
template <typename Mutex>
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
                                          ...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `sink_it_`

```
template <typename Mutex>
SPDLOG_INLINE void basic_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `sinks`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/basic_file_sink.h>
#endif
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `std`

```
SPDLOG_INLINE void basic_file_sink<Mutex>::truncate() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    file_helper_.reopen(true);
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## T

### `template`

```

template <typename Mutex>
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `true`

```
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    file_helper_.reopen(true);
}
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `truncate`

```
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
                                                      bool truncate,...
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)

### `typename`

```

template <typename Mutex>
SPDLOG_INLINE basic_file_sink<Mutex>::basic_file_sink(const filename_t &filename,
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## V

### `void`

```
template <typename Mutex>
SPDLOG_INLINE void basic_file_sink<Mutex>::truncate() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


## W

### `write`

```
    base_sink<Mutex>::formatter_->format(msg, formatted);
    file_helper_.write(formatted);
}
```

[↑ Back to docs](basic_file_sink-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
