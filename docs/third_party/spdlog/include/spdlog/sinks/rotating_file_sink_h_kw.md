# Keywords Index: rotating_file_sink.h

**Source:** `third_party/spdlog/include/spdlog/sinks/rotating_file_sink.h`
**Total Keywords:** 110

---


## A

### `and`

```
                       bool rotate_on_open = false,
                       const file_event_handlers &event_handlers = {});
    static filename_t calc...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## B

### `base_filename`

```
    static constexpr size_t MaxFiles = 200000;
    rotating_file_sink(filename_t base_filename,
                       std::size_t max_size,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `base_filename_`

```

    filename_t base_filename_;
    std::size_t max_size_;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `base_sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `based`

```
//
// Rotating file sink based on size
//
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `bool`

```
                       std::size_t max_files,
                       bool rotate_on_open = false,
                       const file_event_handlers &ev...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `calc_filename`

```
                       const file_event_handlers &event_handlers = {});
    static filename_t calc_filename(const filename_t &filename, std::size_t in...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `class`

```
template <typename Mutex>
class rotating_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `const`

```
public:
    static constexpr size_t MaxFiles = 200000;
    rotating_file_sink(filename_t base_filename,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `constexpr`

```
public:
    static constexpr size_t MaxFiles = 200000;
    rotating_file_sink(filename_t base_filename,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `create`

```
                                           const file_event_handlers &event_handlers = {}) {
    return Factory::template create<sinks::rotating_file_...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `current_size_`

```
    std::size_t max_files_;
    std::size_t current_size_;
    details::file_helper file_helper_;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `delete`

```
    // log.2.txt -> log.3.txt
    // log.3.txt -> delete
    void rotate_();
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `details`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## E

### `endif`

```
    #include "rotating_file_sink-inl.h"
#endif

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `event_handlers`

```
                       bool rotate_on_open = false,
                       const file_event_handlers &event_handlers = {});
    static filename_t calc...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `exists`

```

    // delete the target if exists, and rename the src file to target
    // return true on success, false otherwise.
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## F

### `Factory`

```
//
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> rotating_logger_mt(const std::string &logger_name,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `factory`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `false`

```
                       std::size_t max_files,
                       bool rotate_on_open = false,
                       const file_event_handlers &ev...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `file`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `file_event_handlers`

```
                       bool rotate_on_open = false,
                       const file_event_handlers &event_handlers = {});
    static filename_t calc...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `file_helper`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `file_helper_`

```
    std::size_t current_size_;
    details::file_helper file_helper_;
};
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `filename`

```
    static constexpr size_t MaxFiles = 200000;
    rotating_file_sink(filename_t base_filename,
                       std::size_t max_size,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `filename_t`

```
    static constexpr size_t MaxFiles = 200000;
    rotating_file_sink(filename_t base_filename,
                       std::size_t max_size,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `files`

```
                       std::size_t max_size,
                       std::size_t max_files,
                       bool rotate_on_open = false,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `final`

```
template <typename Mutex>
class rotating_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `flush_`

```
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `functions`

```
//
// factory functions
//
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `get_max_files`

```
    void set_max_files(std::size_t max_files);
    std::size_t get_max_files();

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `get_max_size`

```
    void set_max_size(std::size_t max_size);
    std::size_t get_max_size();
    void set_max_files(std::size_t max_files);
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## H

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "rotating_file_sink-inl.h"
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `include`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `index`

```
                       const file_event_handlers &event_handlers = {});
    static filename_t calc_filename(const filename_t &filename, std::size_t in...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "rotating_file_sink-inl.h"
#endif
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `log_msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `logger`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> rotating_logger_mt(const std::string &logger_name,
                 ...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `logger_name`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> rotating_logger_mt(const std::string &logger_name,
                 ...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `MaxFiles`

```
public:
    static constexpr size_t MaxFiles = 200000;
    rotating_file_sink(filename_t base_filename,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `Mutex`

```
//
template <typename Mutex>
class rotating_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `max_file_size`

```
                                           const filename_t &filename,
                                           size_t max_file_size,
              ...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `max_files`

```
                       std::size_t max_size,
                       std::size_t max_files,
                       bool rotate_on_open = false,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `max_files_`

```
    std::size_t max_size_;
    std::size_t max_files_;
    std::size_t current_size_;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `max_size`

```
    rotating_file_sink(filename_t base_filename,
                       std::size_t max_size,
                       std::size_t max_files,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `max_size_`

```
    filename_t base_filename_;
    std::size_t max_size_;
    std::size_t max_files_;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `msg`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `otherwise`

```
    // delete the target if exists, and rename the src file to target
    // return true on success, false otherwise.
    bool rename_file_(const file...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `override`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `private`

```

private:
    // Rotate files:
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `protected`

```

protected:
    void sink_it_(const details::log_msg &msg) override;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `public`

```
template <typename Mutex>
class rotating_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## R

### `Rotate`

```
private:
    // Rotate files:
    // log.txt -> log.1.txt
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `Rotating`

```
//
// Rotating file sink based on size
//
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rename`

```

    // delete the target if exists, and rename the src file to target
    // return true on success, false otherwise.
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rename_file_`

```
    // return true on success, false otherwise.
    bool rename_file_(const filename_t &src_filename, const filename_t &target_filename);

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `return`

```
    // delete the target if exists, and rename the src file to target
    // return true on success, false otherwise.
    bool rename_file_(const file...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rotate_`

```
                       std::size_t max_files,
                       bool rotate_on_open = false,
                       const file_event_handlers &ev...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rotate_now`

```
    filename_t filename();
    void rotate_now();
    void set_max_size(std::size_t max_size);
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rotate_on_open`

```
                       std::size_t max_files,
                       bool rotate_on_open = false,
                       const file_event_handlers &ev...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rotating_file_sink`

```
template <typename Mutex>
class rotating_file_sink final : public base_sink<Mutex> {
public:
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rotating_file_sink_mt`

```

using rotating_file_sink_mt = rotating_file_sink<std::mutex>;
using rotating_file_sink_st = rotating_file_sink<details::null_mutex>;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rotating_file_sink_st`

```
using rotating_file_sink_mt = rotating_file_sink<std::mutex>;
using rotating_file_sink_st = rotating_file_sink<details::null_mutex>;

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rotating_logger_mt`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> rotating_logger_mt(const std::string &logger_name,
                 ...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `rotating_logger_st`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> rotating_logger_st(const std::string &logger_name,
                 ...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## S

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "rotating_file_sink-inl.h"
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `set_max_files`

```
    std::size_t get_max_size();
    void set_max_files(std::size_t max_files);
    std::size_t get_max_files();
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `set_max_size`

```
    void rotate_now();
    void set_max_size(std::size_t max_size);
    std::size_t get_max_size();
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `shared_ptr`

```
template <typename Factory = spdlog::synchronous_factory>
std::shared_ptr<logger> rotating_logger_mt(const std::string &logger_name,
                 ...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `sink`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `sink_it_`

```
protected:
    void sink_it_(const details::log_msg &msg) override;
    void flush_() override;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `sinks`

```
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `size`

```
//
// Rotating file sink based on size
//
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `size_t`

```
public:
    static constexpr size_t MaxFiles = 200000;
    rotating_file_sink(filename_t base_filename,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `src`

```

    // delete the target if exists, and rename the src file to target
    // return true on success, false otherwise.
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `src_filename`

```
    // return true on success, false otherwise.
    bool rename_file_(const filename_t &src_filename, const filename_t &target_filename);

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `static`

```
public:
    static constexpr size_t MaxFiles = 200000;
    rotating_file_sink(filename_t base_filename,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `std`

```
    rotating_file_sink(filename_t base_filename,
                       std::size_t max_size,
                       std::size_t max_files,
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `string`

```
#include <mutex>
#include <string>

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `success`

```
    // delete the target if exists, and rename the src file to target
    // return true on success, false otherwise.
    bool rename_file_(const file...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `synchronous_factory`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/details/synchronous_factory.h>
#include <spdlog/sinks/base_sink.h>
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## T

### `target`

```

    // delete the target if exists, and rename the src file to target
    // return true on success, false otherwise.
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `target_filename`

```
    // return true on success, false otherwise.
    bool rename_file_(const filename_t &src_filename, const filename_t &target_filename);

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `template`

```
//
template <typename Mutex>
class rotating_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `true`

```
    // delete the target if exists, and rename the src file to target
    // return true on success, false otherwise.
    bool rename_file_(const file...
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `txt`

```
    // Rotate files:
    // log.txt -> log.1.txt
    // log.1.txt -> log.2.txt
```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `typename`

```
//
template <typename Mutex>
class rotating_file_sink final : public base_sink<Mutex> {
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink_h_docs.md)

### `using`

```

using rotating_file_sink_mt = rotating_file_sink<std::mutex>;
using rotating_file_sink_st = rotating_file_sink<details::null_mutex>;
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


## V

### `void`

```
    filename_t filename();
    void rotate_now();
    void set_max_size(std::size_t max_size);
```

[↑ Back to docs](rotating_file_sink_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
