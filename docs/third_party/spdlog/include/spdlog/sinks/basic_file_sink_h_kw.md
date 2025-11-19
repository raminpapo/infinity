# Keywords Index: basic_file_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/basic_file_sink.h`
**Total Keywords:** 77

---


## B

### `base_sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `basic_file_sink`

```
template <typename Mutex>
class basic_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `basic_file_sink_mt`

```

using basic_file_sink_mt = basic_file_sink<std::mutex>;
using basic_file_sink_st = basic_file_sink<details::null_mutex>;
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `basic_file_sink_st`

```
using basic_file_sink_mt = basic_file_sink<std::mutex>;
using basic_file_sink_st = basic_file_sink<details::null_mutex>;

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `basic_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> basic_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `basic_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> basic_logger_st(const std::string &logger_name,
             ...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `bool`

```
    explicit basic_file_sink(const filename_t &filename,
                             bool truncate = false,
                             const file_e...
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class basic_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `const`

```
public:
    explicit basic_file_sink(const filename_t &filename,
                             bool truncate = false,
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `create`

```
                                               const file_event_handlers &event_handlers = {}) {
    return Factory::template create<sinks::basic_file...
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `details`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## E

### `endif`

```
    #include "basic_file_sink-inl.h"
#endif

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `event_handlers`

```
                             bool truncate = false,
                             const file_event_handlers &event_handlers = {});
    const filename_t...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `explicit`

```
public:
    explicit basic_file_sink(const filename_t &filename,
                             bool truncate = false,
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## F

### `Factory`

```
//
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> basic_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `factory`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `false`

```
    explicit basic_file_sink(const filename_t &filename,
                             bool truncate = false,
                             const file_e...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `file`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `file_event_handlers`

```
                             bool truncate = false,
                             const file_event_handlers &event_handlers = {});
    const filename_t...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `file_helper`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `file_helper_`

```
private:
    details::file_helper file_helper_;
};
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `filename`

```
public:
    explicit basic_file_sink(const filename_t &filename,
                             bool truncate = false,
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `filename_t`

```
public:
    explicit basic_file_sink(const filename_t &filename,
                             bool truncate = false,
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `final`

```
template <typename Mutex>
class basic_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `flush_`

```
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `functions`

```
//
// factory functions
//
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "basic_file_sink-inl.h"
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `include`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `inl`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> basic_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `inline`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> basic_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `logger`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> basic_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> basic_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `Mutex`

```
 */
template <typename Mutex>
class basic_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `private`

```

private:
    details::file_helper file_helper_;
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override;
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class basic_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## R

### `return`

```
                                               const file_event_handlers &event_handlers = {}) {
    return Factory::template create<sinks::basic_file...
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "basic_file_sink-inl.h"
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
inline std::shared_ptr<logger> basic_logger_mt(const std::string &logger_name,
             ...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `single`

```
/*
 * Trivial file sink with single file as target
 */
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `std`

```

using basic_file_sink_mt = basic_file_sink<std::mutex>;
using basic_file_sink_st = basic_file_sink<details::null_mutex>;
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## T

### `Trivial`

```
/*
 * Trivial file sink with single file as target
 */
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `target`

```
/*
 * Trivial file sink with single file as target
 */
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `template`

```
 */
template <typename Mutex>
class basic_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `truncate`

```
    explicit basic_file_sink(const filename_t &filename,
                             bool truncate = false,
                             const file_e...
```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `typename`

```
 */
template <typename Mutex>
class basic_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](basic_file_sink_h_docs.md)

### `using`

```

using basic_file_sink_mt = basic_file_sink<std::mutex>;
using basic_file_sink_st = basic_file_sink<details::null_mutex>;
```

[↑ Back to docs](basic_file_sink_h_docs.md)


## V

### `void`

```
    const filename_t &filename() const;
    void truncate();

```

[↑ Back to docs](basic_file_sink_h_docs.md)


## W

### `with`

```
/*
 * Trivial file sink with single file as target
 */
```

[↑ Back to docs](basic_file_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
