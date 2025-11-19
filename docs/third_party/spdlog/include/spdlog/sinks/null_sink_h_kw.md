# Keywords Index: null_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/null_sink.h`
**Total Keywords:** 58

---


## A

### `auto`

```
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto null_logger = Factory::template create<sinks::null_sink_mt>(l...
```

[↑ Back to docs](null_sink_h_docs.md)


## B

### `base_sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](null_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class null_sink final : public base_sink<Mutex> {
protected:
```

[↑ Back to docs](null_sink_h_docs.md)

### `const`

```
protected:
    void sink_it_(const details::log_msg &) override {}
    void flush_() override {}
```

[↑ Back to docs](null_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_sink_h_docs.md)

### `create`

```
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto null_logger = Factory::template create<sinks::null_sink_mt>(l...
```

[↑ Back to docs](null_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)

### `details`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](null_sink_h_docs.md)


## F

### `Factory`

```

template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
```

[↑ Back to docs](null_sink_h_docs.md)

### `final`

```
template <typename Mutex>
class null_sink final : public base_sink<Mutex> {
protected:
```

[↑ Back to docs](null_sink_h_docs.md)

### `flush_`

```
    void sink_it_(const details::log_msg &) override {}
    void flush_() override {}
};
```

[↑ Back to docs](null_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)


## I

### `include`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](null_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)

### `level`

```
    auto null_logger = Factory::template create<sinks::null_sink_mt>(logger_name);
    null_logger->set_level(level::off);
    return null_logger;
```

[↑ Back to docs](null_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &) override {}
    void flush_() override {}
```

[↑ Back to docs](null_sink_h_docs.md)

### `logger`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_sink_h_docs.md)

### `Mutex`

```

template <typename Mutex>
class null_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](null_sink_h_docs.md)

### `mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](null_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](null_sink_h_docs.md)

### `null_logger`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)

### `null_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)

### `null_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_st(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)

### `null_mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](null_sink_h_docs.md)

### `null_sink`

```
template <typename Mutex>
class null_sink final : public base_sink<Mutex> {
protected:
```

[↑ Back to docs](null_sink_h_docs.md)

### `null_sink_mt`

```

using null_sink_mt = null_sink<details::null_mutex>;
using null_sink_st = null_sink<details::null_mutex>;
```

[↑ Back to docs](null_sink_h_docs.md)

### `null_sink_st`

```
using null_sink_mt = null_sink<details::null_mutex>;
using null_sink_st = null_sink<details::null_mutex>;

```

[↑ Back to docs](null_sink_h_docs.md)


## O

### `off`

```
    auto null_logger = Factory::template create<sinks::null_sink_mt>(logger_name);
    null_logger->set_level(level::off);
    return null_logger;
```

[↑ Back to docs](null_sink_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](null_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &) override {}
    void flush_() override {}
```

[↑ Back to docs](null_sink_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](null_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_sink_h_docs.md)

### `protected`

```
class null_sink final : public base_sink<Mutex> {
protected:
    void sink_it_(const details::log_msg &) override {}
```

[↑ Back to docs](null_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class null_sink final : public base_sink<Mutex> {
protected:
```

[↑ Back to docs](null_sink_h_docs.md)


## R

### `return`

```
    null_logger->set_level(level::off);
    return null_logger;
}
```

[↑ Back to docs](null_sink_h_docs.md)


## S

### `set_level`

```
    auto null_logger = Factory::template create<sinks::null_sink_mt>(logger_name);
    null_logger->set_level(level::off);
    return null_logger;
```

[↑ Back to docs](null_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &) override {}
    void flush_() override {}
```

[↑ Back to docs](null_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](null_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](null_sink_h_docs.md)

### `std`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)

### `string`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> null_logger_mt(const std::string &logger_name) {
    auto nul...
```

[↑ Back to docs](null_sink_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](null_sink_h_docs.md)


## T

### `template`

```

template <typename Mutex>
class null_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](null_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)

### `typename`

```

template <typename Mutex>
class null_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](null_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](null_sink_h_docs.md)

### `using`

```

using null_sink_mt = null_sink<details::null_mutex>;
using null_sink_st = null_sink<details::null_mutex>;
```

[↑ Back to docs](null_sink_h_docs.md)


## V

### `void`

```
protected:
    void sink_it_(const details::log_msg &) override {}
    void flush_() override {}
```

[↑ Back to docs](null_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
