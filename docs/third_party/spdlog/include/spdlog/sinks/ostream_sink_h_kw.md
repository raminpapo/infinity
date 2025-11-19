# Keywords Index: ostream_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/ostream_sink.h`
**Total Keywords:** 62

---


## B

### `base_sink`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `bool`

```
public:
    explicit ostream_sink(std::ostream &os, bool force_flush = false)
        : ostream_(os),
```

[↑ Back to docs](ostream_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class ostream_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `const`

```
          force_flush_(force_flush) {}
    ostream_sink(const ostream_sink &) = delete;
    ostream_sink &operator=(const ostream_sink &) = delete;
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ostream_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `data`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        ostream_.write(formatted.data(), static_cast<std::streamsize>(formatted.size()))...
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `delete`

```
          force_flush_(force_flush) {}
    ostream_sink(const ostream_sink &) = delete;
    ostream_sink &operator=(const ostream_sink &) = delete;
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `details`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](ostream_sink_h_docs.md)


## E

### `explicit`

```
public:
    explicit ostream_sink(std::ostream &os, bool force_flush = false)
        : ostream_(os),
```

[↑ Back to docs](ostream_sink_h_docs.md)


## F

### `false`

```
public:
    explicit ostream_sink(std::ostream &os, bool force_flush = false)
        : ostream_(os),
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `final`

```
template <typename Mutex>
class ostream_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `flush`

```
public:
    explicit ostream_sink(std::ostream &os, bool force_flush = false)
        : ostream_(os),
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `flush_`

```
        : ostream_(os),
          force_flush_(force_flush) {}
    ostream_sink(const ostream_sink &) = delete;
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `force_flush`

```
public:
    explicit ostream_sink(std::ostream &os, bool force_flush = false)
        : ostream_(os),
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `force_flush_`

```
        : ostream_(os),
          force_flush_(force_flush) {}
    ostream_sink(const ostream_sink &) = delete;
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `format`

```
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted)...
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `formatted`

```
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted)...
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `formatter_`

```
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted);
        ostream_.write(formatted.data(), static_cast<std...
```

[↑ Back to docs](ostream_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ostream_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)


## I

### `include`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](ostream_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](ostream_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `Mutex`

```
namespace sinks {
template <typename Mutex>
class ostream_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `memory_buf_t`

```
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
        base_sink<Mutex>::formatter_->format(msg, formatted)...
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](ostream_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `null_mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](ostream_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `operator`

```
    ostream_sink(const ostream_sink &) = delete;
    ostream_sink &operator=(const ostream_sink &) = delete;

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `ostream`

```
#include <mutex>
#include <ostream>

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `ostream_`

```
template <typename Mutex>
class ostream_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `ostream_sink`

```
template <typename Mutex>
class ostream_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `ostream_sink_mt`

```

using ostream_sink_mt = ostream_sink<std::mutex>;
using ostream_sink_st = ostream_sink<details::null_mutex>;
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `ostream_sink_st`

```
using ostream_sink_mt = ostream_sink<std::mutex>;
using ostream_sink_st = ostream_sink<details::null_mutex>;

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](ostream_sink_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override {
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class ostream_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](ostream_sink_h_docs.md)


## S

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `size`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        ostream_.write(formatted.data(), static_cast<std::streamsize>(formatted.size()))...
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `static_cast`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        ostream_.write(formatted.data(), static_cast<std::streamsize>(formatted.size()))...
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `std`

```
public:
    explicit ostream_sink(std::ostream &os, bool force_flush = false)
        : ostream_(os),
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `streamsize`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        ostream_.write(formatted.data(), static_cast<std::streamsize>(formatted.size()))...
```

[↑ Back to docs](ostream_sink_h_docs.md)


## T

### `template`

```
namespace sinks {
template <typename Mutex>
class ostream_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](ostream_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `typename`

```
namespace sinks {
template <typename Mutex>
class ostream_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](ostream_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](ostream_sink_h_docs.md)

### `using`

```

using ostream_sink_mt = ostream_sink<std::mutex>;
using ostream_sink_st = ostream_sink<details::null_mutex>;
```

[↑ Back to docs](ostream_sink_h_docs.md)


## V

### `void`

```
protected:
    void sink_it_(const details::log_msg &msg) override {
        memory_buf_t formatted;
```

[↑ Back to docs](ostream_sink_h_docs.md)


## W

### `write`

```
        base_sink<Mutex>::formatter_->format(msg, formatted);
        ostream_.write(formatted.data(), static_cast<std::streamsize>(formatted.size()))...
```

[↑ Back to docs](ostream_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
