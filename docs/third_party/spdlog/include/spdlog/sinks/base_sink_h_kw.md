# Keywords Index: base_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/base_sink.h`
**Total Keywords:** 80

---


## A

### `and`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)


## B

### `base`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)

### `base_sink`

```
template <typename Mutex>
class SPDLOG_API base_sink : public sink {
public:
```

[↑ Back to docs](base_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink_h_docs.md)

### `care`

```
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking is taken care of in this class - no locking needed by the
...
```

[↑ Back to docs](base_sink_h_docs.md)

### `class`

```
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking is taken care of in this class - no locking needed by the
...
```

[↑ Back to docs](base_sink_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](base_sink_h_docs.md)

### `concrete`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)

### `const`

```

    base_sink(const base_sink &) = delete;
    base_sink(base_sink &&) = delete;
```

[↑ Back to docs](base_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)

### `default`

```
    explicit base_sink(std::unique_ptr<spdlog::formatter> formatter);
    ~base_sink() override = default;

```

[↑ Back to docs](base_sink_h_docs.md)

### `delete`

```

    base_sink(const base_sink &) = delete;
    base_sink(base_sink &&) = delete;
```

[↑ Back to docs](base_sink_h_docs.md)

### `details`

```
#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](base_sink_h_docs.md)

### `dummy`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)


## E

### `either`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)

### `endif`

```
    #include "base_sink-inl.h"
#endif

```

[↑ Back to docs](base_sink_h_docs.md)

### `explicit`

```
    base_sink();
    explicit base_sink(std::unique_ptr<spdlog::formatter> formatter);
    ~base_sink() override = default;
```

[↑ Back to docs](base_sink_h_docs.md)


## F

### `final`

```

    void log(const details::log_msg &msg) final override;
    void flush() final override;
```

[↑ Back to docs](base_sink_h_docs.md)

### `flush`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)

### `flush_`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)

### `formatter`

```
    base_sink();
    explicit base_sink(std::unique_ptr<spdlog::formatter> formatter);
    ~base_sink() override = default;
```

[↑ Back to docs](base_sink_h_docs.md)

### `formatter_`

```
    // sink formatter
    std::unique_ptr<spdlog::formatter> formatter_;
    Mutex mutex_;
```

[↑ Back to docs](base_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "base_sink-inl.h"
```

[↑ Back to docs](base_sink_h_docs.md)

### `implementation`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)

### `implementers`

```
// locking is taken care of in this class - no locking needed by the
// implementers..
//
```

[↑ Back to docs](base_sink_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
```

[↑ Back to docs](base_sink_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "base_sink-inl.h"
#endif
```

[↑ Back to docs](base_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)

### `locking`

```
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking is taken care of in this class - no locking needed by the
...
```

[↑ Back to docs](base_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink_h_docs.md)

### `log_msg`

```
#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](base_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink_h_docs.md)

### `Mutex`

```
namespace sinks {
template <typename Mutex>
class SPDLOG_API base_sink : public sink {
```

[↑ Back to docs](base_sink_h_docs.md)

### `methods`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)

### `msg`

```
#include <spdlog/common.h>
#include <spdlog/details/log_msg.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](base_sink_h_docs.md)

### `mutex`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)

### `mutex_`

```
    std::unique_ptr<spdlog::formatter> formatter_;
    Mutex mutex_;

```

[↑ Back to docs](base_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](base_sink_h_docs.md)

### `needed`

```
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking is taken care of in this class - no locking needed by the
...
```

[↑ Back to docs](base_sink_h_docs.md)


## O

### `once`

```

#pragma once
//
```

[↑ Back to docs](base_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)

### `operator`

```

    base_sink &operator=(const base_sink &) = delete;
    base_sink &operator=(base_sink &&) = delete;
```

[↑ Back to docs](base_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)

### `over`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)

### `override`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)


## P

### `pattern`

```
    void flush() final override;
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::forma...
```

[↑ Back to docs](base_sink_h_docs.md)

### `pragma`

```

#pragma once
//
```

[↑ Back to docs](base_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink_h_docs.md)

### `protected`

```

protected:
    // sink formatter
```

[↑ Back to docs](base_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class SPDLOG_API base_sink : public sink {
public:
```

[↑ Back to docs](base_sink_h_docs.md)


## R

### `real`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)


## S

### `SPDLOG_API`

```
template <typename Mutex>
class SPDLOG_API base_sink : public sink {
public:
```

[↑ Back to docs](base_sink_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "base_sink-inl.h"
```

[↑ Back to docs](base_sink_h_docs.md)

### `set_formatter`

```
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) final overr...
```

[↑ Back to docs](base_sink_h_docs.md)

### `set_formatter_`

```
    virtual void set_pattern_(const std::string &pattern);
    virtual void set_formatter_(std::unique_ptr<spdlog::formatter> sink_formatter);
};
```

[↑ Back to docs](base_sink_h_docs.md)

### `set_pattern`

```
    void flush() final override;
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::forma...
```

[↑ Back to docs](base_sink_h_docs.md)

### `set_pattern_`

```
    virtual void flush_() = 0;
    virtual void set_pattern_(const std::string &pattern);
    virtual void set_formatter_(std::unique_ptr<spdlog::form...
```

[↑ Back to docs](base_sink_h_docs.md)

### `should`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)

### `sink`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)

### `sink_formatter`

```
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) final overr...
```

[↑ Back to docs](base_sink_h_docs.md)

### `sink_it_`

```
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking...
```

[↑ Back to docs](base_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/log_msg.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](base_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](base_sink_h_docs.md)

### `std`

```
    base_sink();
    explicit base_sink(std::unique_ptr<spdlog::formatter> formatter);
    ~base_sink() override = default;
```

[↑ Back to docs](base_sink_h_docs.md)

### `string`

```
    void flush() final override;
    void set_pattern(const std::string &pattern) final override;
    void set_formatter(std::unique_ptr<spdlog::forma...
```

[↑ Back to docs](base_sink_h_docs.md)


## T

### `taken`

```
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking is taken care of in this class - no locking needed by the
...
```

[↑ Back to docs](base_sink_h_docs.md)

### `template`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)

### `templated`

```
//
// base sink templated over a mutex (either dummy or real)
// concrete implementation should override the sink_it_() and flush_()  methods.
```

[↑ Back to docs](base_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)

### `this`

```
// concrete implementation should override the sink_it_() and flush_()  methods.
// locking is taken care of in this class - no locking needed by the
...
```

[↑ Back to docs](base_sink_h_docs.md)

### `typename`

```
namespace sinks {
template <typename Mutex>
class SPDLOG_API base_sink : public sink {
```

[↑ Back to docs](base_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](base_sink_h_docs.md)

### `unique_ptr`

```
    base_sink();
    explicit base_sink(std::unique_ptr<spdlog::formatter> formatter);
    ~base_sink() override = default;
```

[↑ Back to docs](base_sink_h_docs.md)


## V

### `virtual`

```

    virtual void sink_it_(const details::log_msg &msg) = 0;
    virtual void flush_() = 0;
```

[↑ Back to docs](base_sink_h_docs.md)

### `void`

```

    void log(const details::log_msg &msg) final override;
    void flush() final override;
```

[↑ Back to docs](base_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
