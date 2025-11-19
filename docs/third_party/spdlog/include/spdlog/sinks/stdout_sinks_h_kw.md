# Keywords Index: stdout_sinks.h

**Source:** `third_party/spdlog/include/spdlog/sinks/stdout_sinks.h`
**Total Keywords:** 86

---


## C

### `ConsoleMutex`

```

template <typename ConsoleMutex>
class stdout_sink_base : public sink {
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `class`

```
template <typename ConsoleMutex>
class stdout_sink_base : public sink {
public:
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `console_globals`

```
#include <cstdio>
#include <spdlog/details/console_globals.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `console_mutex`

```

using stdout_sink_mt = stdout_sink<details::console_mutex>;
using stdout_sink_st = stdout_sink<details::console_nullmutex>;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `console_nullmutex`

```
using stdout_sink_mt = stdout_sink<details::console_mutex>;
using stdout_sink_st = stdout_sink<details::console_nullmutex>;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `const`

```

    stdout_sink_base(const stdout_sink_base &other) = delete;
    stdout_sink_base(stdout_sink_base &&other) = delete;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `cstdio`

```

#include <cstdio>
#include <spdlog/details/console_globals.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `default`

```
    explicit stdout_sink_base(FILE *file);
    ~stdout_sink_base() override = default;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `delete`

```

    stdout_sink_base(const stdout_sink_base &other) = delete;
    stdout_sink_base(stdout_sink_base &&other) = delete;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `details`

```
#include <cstdio>
#include <spdlog/details/console_globals.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## E

### `endif`

```
    #include <spdlog/details/windows_include.h>
#endif

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `explicit`

```
    using mutex_t = typename ConsoleMutex::mutex_t;
    explicit stdout_sink_base(FILE *file);
    ~stdout_sink_base() override = default;
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## F

### `FILE`

```
    using mutex_t = typename ConsoleMutex::mutex_t;
    explicit stdout_sink_base(FILE *file);
    ~stdout_sink_base() override = default;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `Factory`

```
// factory methods
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name);
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `factory`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `file`

```
    using mutex_t = typename ConsoleMutex::mutex_t;
    explicit stdout_sink_base(FILE *file);
    ~stdout_sink_base() override = default;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `file_`

```
    mutex_t &mutex_;
    FILE *file_;
    std::unique_ptr<spdlog::formatter> formatter_;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `flush`

```
    void log(const details::log_msg &msg) override;
    void flush() override;
    void set_pattern(const std::string &pattern) override;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `formatter`

```

    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `formatter_`

```
    FILE *file_;
    std::unique_ptr<spdlog::formatter> formatter_;
#ifdef _WIN32
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## H

### `HANDLE`

```
#ifdef _WIN32
    HANDLE handle_;
#endif  // WIN32
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `handle_`

```
#ifdef _WIN32
    HANDLE handle_;
#endif  // WIN32
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)


## I

### `ifdef`

```

#ifdef _WIN32
    #include <spdlog/details/windows_include.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `include`

```

#include <cstdio>
#include <spdlog/details/console_globals.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "stdout_sinks-inl.h"
#endif
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `log_msg`

```

    void log(const details::log_msg &msg) override;
    void flush() override;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `logger`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name);

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name);

```

[↑ Back to docs](stdout_sinks_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `methods`

```

// factory methods
template <typename Factory = spdlog::synchronous_factory>
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `msg`

```

    void log(const details::log_msg &msg) override;
    void flush() override;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `mutex_`

```
public:
    using mutex_t = typename ConsoleMutex::mutex_t;
    explicit stdout_sink_base(FILE *file);
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `mutex_t`

```
public:
    using mutex_t = typename ConsoleMutex::mutex_t;
    explicit stdout_sink_base(FILE *file);
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## N

### `namespace`

```

namespace spdlog {

```

[↑ Back to docs](stdout_sinks_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `operator`

```

    stdout_sink_base &operator=(const stdout_sink_base &other) = delete;
    stdout_sink_base &operator=(stdout_sink_base &&other) = delete;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `other`

```

    stdout_sink_base(const stdout_sink_base &other) = delete;
    stdout_sink_base(stdout_sink_base &&other) = delete;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `override`

```
    explicit stdout_sink_base(FILE *file);
    ~stdout_sink_base() override = default;

```

[↑ Back to docs](stdout_sinks_h_docs.md)


## P

### `pattern`

```
    void flush() override;
    void set_pattern(const std::string &pattern) override;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `protected`

```

protected:
    mutex_t &mutex_;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `public`

```
template <typename ConsoleMutex>
class stdout_sink_base : public sink {
public:
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "stdout_sinks-inl.h"
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `set_formatter`

```

    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `set_pattern`

```
    void flush() override;
    void set_pattern(const std::string &pattern) override;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name);

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `sink_formatter`

```

    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `sinks`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/sink.h>

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `std`

```

#include <cstdio>
#include <spdlog/details/console_globals.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stderr_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> stderr_logger_mt(const std::string &logger_name);

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stderr_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> stderr_logger_st(const std::string &logger_name);

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stderr_sink`

```
template <typename ConsoleMutex>
class stderr_sink : public stdout_sink_base<ConsoleMutex> {
public:
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stderr_sink_mt`

```

using stderr_sink_mt = stderr_sink<details::console_mutex>;
using stderr_sink_st = stderr_sink<details::console_nullmutex>;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stderr_sink_st`

```
using stderr_sink_mt = stderr_sink<details::console_mutex>;
using stderr_sink_st = stderr_sink<details::console_nullmutex>;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stdout_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> stdout_logger_mt(const std::string &logger_name);

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stdout_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> stdout_logger_st(const std::string &logger_name);

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stdout_sink`

```
template <typename ConsoleMutex>
class stdout_sink_base : public sink {
public:
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stdout_sink_base`

```
template <typename ConsoleMutex>
class stdout_sink_base : public sink {
public:
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stdout_sink_mt`

```

using stdout_sink_mt = stdout_sink<details::console_mutex>;
using stdout_sink_st = stdout_sink<details::console_nullmutex>;
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stdout_sink_st`

```
using stdout_sink_mt = stdout_sink<details::console_mutex>;
using stdout_sink_st = stdout_sink<details::console_nullmutex>;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `stdout_sinks`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "stdout_sinks-inl.h"
#endif
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `string`

```
    void flush() override;
    void set_pattern(const std::string &pattern) override;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/console_globals.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/sink.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## T

### `template`

```

template <typename ConsoleMutex>
class stdout_sink_base : public sink {
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `typename`

```

template <typename ConsoleMutex>
class stdout_sink_base : public sink {
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `unique_ptr`

```

    void set_formatter(std::unique_ptr<spdlog::formatter> sink_formatter) override;

```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `using`

```
public:
    using mutex_t = typename ConsoleMutex::mutex_t;
    explicit stdout_sink_base(FILE *file);
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## V

### `void`

```

    void log(const details::log_msg &msg) override;
    void flush() override;
```

[↑ Back to docs](stdout_sinks_h_docs.md)


## W

### `WIN32`

```

#ifdef _WIN32
    #include <spdlog/details/windows_include.h>
```

[↑ Back to docs](stdout_sinks_h_docs.md)

### `windows_include`

```
#ifdef _WIN32
    #include <spdlog/details/windows_include.h>
#endif
```

[↑ Back to docs](stdout_sinks_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
