# Keywords Index: base_sink-inl.h

**Source:** `third_party/spdlog/include/spdlog/sinks/base_sink-inl.h`
**Total Keywords:** 56

---


## B

### `base_sink`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/base_sink.h>
#endif
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `const`

```
template <typename Mutex>
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::log(const details::log_msg &msg) {
    std::lock_guard<Mutex> lock(mutex...
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `details`

```
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink()
    : formatter_{details::make_unique<spdlog::pattern_formatter>()} {}

```

[↑ Back to docs](base_sink-inl_h_docs.md)


## E

### `endif`

```
    #include <spdlog/sinks/base_sink.h>
#endif

```

[↑ Back to docs](base_sink-inl_h_docs.md)


## F

### `flush`

```
template <typename Mutex>
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::flush() {
    std::lock_guard<Mutex> lock(mutex_);
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `flush_`

```
    std::lock_guard<Mutex> lock(mutex_);
    flush_();
}
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `formatter`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `formatter_`

```
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink()
    : formatter_{details::make_unique<spdlog::pattern_formatter>()} {}

```

[↑ Back to docs](base_sink-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/base_sink.h>
#endif
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `lock`

```
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::log(const details::log_msg &msg) {
    std::lock_guard<Mutex> lock(mutex_);
    sink_it_(msg);
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `lock_guard`

```
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::log(const details::log_msg &msg) {
    std::lock_guard<Mutex> lock(mutex_);
    sink_it_(msg);
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `log_msg`

```
template <typename Mutex>
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::log(const details::log_msg &msg) {
    std::lock_guard<Mutex> lock(mutex...
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `Mutex`

```

template <typename Mutex>
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink()
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `make_unique`

```
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink()
    : formatter_{details::make_unique<spdlog::pattern_formatter>()} {}

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `memory`

```

#include <memory>
#include <mutex>
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `move`

```
    std::unique_ptr<spdlog::formatter> formatter)
    : formatter_{std::move(formatter)} {}

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `msg`

```
template <typename Mutex>
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::log(const details::log_msg &msg) {
    std::lock_guard<Mutex> lock(mutex...
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `mutex`

```
#include <memory>
#include <mutex>

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `mutex_`

```
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::log(const details::log_msg &msg) {
    std::lock_guard<Mutex> lock(mutex_);
    sink_it_(msg);
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)


## P

### `pattern`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `pattern_formatter`

```
#include <spdlog/common.h>
#include <spdlog/pattern_formatter.h>

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `SPDLOG_INLINE`

```
template <typename Mutex>
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink()
    : formatter_{details::make_unique<spdlog::pattern_formatter>(...
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `set_formatter`

```
void SPDLOG_INLINE
spdlog::sinks::base_sink<Mutex>::set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) {
    std::lock_guard<Mutex> lock...
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `set_formatter_`

```
    std::lock_guard<Mutex> lock(mutex_);
    set_formatter_(std::move(sink_formatter));
}
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `set_pattern`

```
template <typename Mutex>
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::set_pattern(const std::string &pattern) {
    std::lock_guard<Mutex> loc...
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `set_pattern_`

```
    std::lock_guard<Mutex> lock(mutex_);
    set_pattern_(pattern);
}
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `sink_formatter`

```
void SPDLOG_INLINE
spdlog::sinks::base_sink<Mutex>::set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) {
    std::lock_guard<Mutex> lock...
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `sink_it_`

```
    std::lock_guard<Mutex> lock(mutex_);
    sink_it_(msg);
}
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `sinks`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/base_sink.h>
#endif
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `std`

```
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink(
    std::unique_ptr<spdlog::formatter> formatter)
    : formatter_{std::move(formatter)} {}
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `string`

```
template <typename Mutex>
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::set_pattern(const std::string &pattern) {
    std::lock_guard<Mutex> loc...
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## T

### `template`

```

template <typename Mutex>
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink()
```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `typename`

```

template <typename Mutex>
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink()
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink-inl_h_docs.md)

### `unique_ptr`

```
SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::base_sink(
    std::unique_ptr<spdlog::formatter> formatter)
    : formatter_{std::move(formatter)} {}
```

[↑ Back to docs](base_sink-inl_h_docs.md)


## V

### `void`

```
template <typename Mutex>
void SPDLOG_INLINE spdlog::sinks::base_sink<Mutex>::log(const details::log_msg &msg) {
    std::lock_guard<Mutex> lock(mutex...
```

[↑ Back to docs](base_sink-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
