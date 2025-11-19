# Keywords Index: callback_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/callback_sink.h`
**Total Keywords:** 72

---


## A

### `and`

```
/*
 * Trivial callback sink, gets a callback function and calls it on each log
 */
```

[↑ Back to docs](callback_sink_h_docs.md)


## B

### `base_sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](callback_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](callback_sink_h_docs.md)

### `callback`

```

// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;
```

[↑ Back to docs](callback_sink_h_docs.md)

### `callback_`

```
template <typename Mutex>
class callback_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](callback_sink_h_docs.md)

### `callback_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> callback_logger_mt(const std::string &logger_name,
          ...
```

[↑ Back to docs](callback_sink_h_docs.md)

### `callback_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> callback_logger_st(const std::string &logger_name,
          ...
```

[↑ Back to docs](callback_sink_h_docs.md)

### `callback_sink`

```
template <typename Mutex>
class callback_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](callback_sink_h_docs.md)

### `callback_sink_mt`

```

using callback_sink_mt = callback_sink<std::mutex>;
using callback_sink_st = callback_sink<details::null_mutex>;
```

[↑ Back to docs](callback_sink_h_docs.md)

### `callback_sink_st`

```
using callback_sink_mt = callback_sink<std::mutex>;
using callback_sink_st = callback_sink<details::null_mutex>;

```

[↑ Back to docs](callback_sink_h_docs.md)

### `callbacks`

```

// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;
```

[↑ Back to docs](callback_sink_h_docs.md)

### `calls`

```
/*
 * Trivial callback sink, gets a callback function and calls it on each log
 */
```

[↑ Back to docs](callback_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class callback_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](callback_sink_h_docs.md)

### `const`

```
// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;

```

[↑ Back to docs](callback_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](callback_sink_h_docs.md)

### `create`

```
                                                  const custom_log_callback &callback) {
    return Factory::template create<sinks::callback_sink_mt>(...
```

[↑ Back to docs](callback_sink_h_docs.md)

### `custom_log_callback`

```
// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;

```

[↑ Back to docs](callback_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)

### `details`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](callback_sink_h_docs.md)


## E

### `each`

```
/*
 * Trivial callback sink, gets a callback function and calls it on each log
 */
```

[↑ Back to docs](callback_sink_h_docs.md)

### `explicit`

```
public:
    explicit callback_sink(const custom_log_callback &callback)
        : callback_{callback} {}
```

[↑ Back to docs](callback_sink_h_docs.md)


## F

### `Factory`

```
//
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> callback_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](callback_sink_h_docs.md)

### `factory`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](callback_sink_h_docs.md)

### `final`

```
template <typename Mutex>
class callback_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](callback_sink_h_docs.md)

### `flush_`

```
    void sink_it_(const details::log_msg &msg) override { callback_(msg); }
    void flush_() override {}

```

[↑ Back to docs](callback_sink_h_docs.md)

### `function`

```
// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;

```

[↑ Back to docs](callback_sink_h_docs.md)

### `functions`

```
//
// factory functions
//
```

[↑ Back to docs](callback_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](callback_sink_h_docs.md)

### `gets`

```
/*
 * Trivial callback sink, gets a callback function and calls it on each log
 */
```

[↑ Back to docs](callback_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)


## I

### `include`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](callback_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> callback_logger_mt(const std::string &logger_name,
          ...
```

[↑ Back to docs](callback_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](callback_sink_h_docs.md)

### `log_msg`

```
// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;

```

[↑ Back to docs](callback_sink_h_docs.md)

### `logger`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> callback_logger_mt(const std::string &logger_name,
          ...
```

[↑ Back to docs](callback_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> callback_logger_mt(const std::string &logger_name,
          ...
```

[↑ Back to docs](callback_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](callback_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex>
class callback_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](callback_sink_h_docs.md)

### `msg`

```
// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;

```

[↑ Back to docs](callback_sink_h_docs.md)

### `mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](callback_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](callback_sink_h_docs.md)

### `null_mutex`

```

#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](callback_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](callback_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override { callback_(msg); }
    void flush_() override {}
```

[↑ Back to docs](callback_sink_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](callback_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](callback_sink_h_docs.md)

### `private`

```

private:
    custom_log_callback callback_;
```

[↑ Back to docs](callback_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override { callback_(msg); }
```

[↑ Back to docs](callback_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class callback_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](callback_sink_h_docs.md)


## R

### `return`

```
                                                  const custom_log_callback &callback) {
    return Factory::template create<sinks::callback_sink_mt>(...
```

[↑ Back to docs](callback_sink_h_docs.md)


## S

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> callback_logger_mt(const std::string &logger_name,
          ...
```

[↑ Back to docs](callback_sink_h_docs.md)

### `sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](callback_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override { callback_(msg); }
    void flush_() override {}
```

[↑ Back to docs](callback_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](callback_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](callback_sink_h_docs.md)

### `std`

```
// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;

```

[↑ Back to docs](callback_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>

```

[↑ Back to docs](callback_sink_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](callback_sink_h_docs.md)


## T

### `Trivial`

```
/*
 * Trivial callback sink, gets a callback function and calls it on each log
 */
```

[↑ Back to docs](callback_sink_h_docs.md)

### `template`

```
 */
template <typename Mutex>
class callback_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](callback_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)

### `type`

```

// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;
```

[↑ Back to docs](callback_sink_h_docs.md)

### `typedef`

```
// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;

```

[↑ Back to docs](callback_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex>
class callback_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](callback_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](callback_sink_h_docs.md)

### `using`

```

using callback_sink_mt = callback_sink<std::mutex>;
using callback_sink_st = callback_sink<details::null_mutex>;
```

[↑ Back to docs](callback_sink_h_docs.md)


## V

### `void`

```
// callbacks type
typedef std::function<void(const details::log_msg &msg)> custom_log_callback;

```

[↑ Back to docs](callback_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
