# Keywords Index: rotating_file_sink-inl.h

**Source:** `third_party/spdlog/include/spdlog/sinks/rotating_file_sink-inl.h`
**Total Keywords:** 183

---


## A

### `according`

```

// calc filename according to index and file extension if exists.
// e.g. calc_filename("logs/mylog.txt, 3) => "logs/mylog.3.txt".
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `after`

```
        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
            // this is a workaround to a windows iss...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `again`

```
        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
            // this is a workaround to a windows iss...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `already`

```
                                                           const filename_t &target_filename) {
    // try to delete the target file in case it alread...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `and`

```
    bool rotate_on_open,
    const file_event_handlers &event_handlers)
    : base_filename_(std::move(base_filename)),
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `antivirus`

```
            // this is a workaround to a windows issue, where very high rotation
            // rates can cause the rename to fail with permission den...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `anyway`

```
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prevent it to grow beyond its limit!
             ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `arg`

```
    if (max_size == 0) {
        throw_spdlog_ex("rotating sink constructor: max_size arg cannot be zero");
    }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `auto`

```
    base_sink<Mutex>::formatter_->format(msg, formatted);
    auto new_size = current_size_ + formatted.size();

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## B

### `base_filename`

```
SPDLOG_INLINE rotating_file_sink<Mutex>::rotating_file_sink(
    filename_t base_filename,
    std::size_t max_size,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `base_filename_`

```
    const file_event_handlers &event_handlers)
    : base_filename_(std::move(base_filename)),
      max_size_(max_size),
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `base_sink`

```
SPDLOG_INLINE filename_t rotating_file_sink<Mutex>::filename() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    return file_helper_.fi...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `basename`

```

    filename_t basename;
    filename_t ext;
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `because`

```
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261).
    // we only check the real size when new_size > max_size_ ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `better`

```
    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261)...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `beyond`

```
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prevent it to grow beyond its limit!
             ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `bool`

```
    std::size_t max_files,
    bool rotate_on_open,
    const file_event_handlers &event_handlers)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `calc`

```
    }
    file_helper_.open(calc_filename(base_filename_, 0));
    current_size_ = file_helper_.size();  // expensive. called only once
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `calc_filename`

```
    }
    file_helper_.open(calc_filename(base_filename_, 0));
    current_size_ = file_helper_.size();  // expensive. called only once
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `called`

```
    file_helper_.open(calc_filename(base_filename_, 0));
    current_size_ = file_helper_.size();  // expensive. called only once
    if (rotate_on_op...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `can`

```
    if (max_size == 0) {
        throw_spdlog_ex("rotating sink constructor: max_size arg cannot be zero");
    }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `cannot`

```
    if (max_size == 0) {
        throw_spdlog_ex("rotating sink constructor: max_size arg cannot be zero");
    }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `case`

```
                                                           const filename_t &target_filename) {
    // try to delete the target file in case it alread...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `cause`

```
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261).
    // we only check the real size when new_size > max_size_ ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `cerrno`

```

#include <cerrno>
#include <ctime>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `check`

```
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261).
    // we only check the real size when new_size > max_size_ ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `close`

```

    file_helper_.close();
    for (auto i = max_files_; i > 0; --i) {
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `common`

```

#include <spdlog/common.h>

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `const`

```
    bool rotate_on_open,
    const file_event_handlers &event_handlers)
    : base_filename_(std::move(base_filename)),
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `constructor`

```
    if (max_size == 0) {
        throw_spdlog_ex("rotating sink constructor: max_size arg cannot be zero");
    }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `continue`

```
        if (!path_exists(src)) {
            continue;
        }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `ctime`

```
#include <cerrno>
#include <ctime>
#include <mutex>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `current_size_`

```
    file_helper_.open(calc_filename(base_filename_, 0));
    current_size_ = file_helper_.size();  // expensive. called only once
    if (rotate_on_op...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `deal`

```
    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261)...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `delay`

```
        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
            // this is a workaround to a windows iss...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `delete`

```
// log.2.txt -> log.3.txt
// log.3.txt -> delete
template <typename Mutex>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `denied`

```
            // this is a workaround to a windows issue, where very high rotation
            // rates can cause the rename to fail with permission den...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `details`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `disk`

```
    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261)...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## E

### `endif`

```
    #include <spdlog/sinks/rotating_file_sink.h>
#endif

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `errno`

```

#include <cerrno>
#include <ctime>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `estimated`

```

    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `event_handlers`

```
    bool rotate_on_open,
    const file_event_handlers &event_handlers)
    : base_filename_(std::move(base_filename)),
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `exceed`

```
    if (max_files > MaxFiles) {
        throw_spdlog_ex("rotating sink constructor: max_files arg cannot exceed MaxFiles");
    }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `exceeds`

```

    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `exists`

```

// calc filename according to index and file extension if exists.
// e.g. calc_filename("logs/mylog.txt, 3) => "logs/mylog.3.txt".
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `expensive`

```
    file_helper_.open(calc_filename(base_filename_, 0));
    current_size_ = file_helper_.size();  // expensive. called only once
    if (rotate_on_op...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `ext`

```

// calc filename according to index and file extension if exists.
// e.g. calc_filename("logs/mylog.txt, 3) => "logs/mylog.3.txt".
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `extension`

```

// calc filename according to index and file extension if exists.
// e.g. calc_filename("logs/mylog.txt, 3) => "logs/mylog.3.txt".
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## F

### `fail`

```
        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
            // this is a workaround to a windows iss...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `failed`

```
        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
            // this is a workaround to a windows iss...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `false`

```
// delete the target if exists, and rename the src file  to target
// return true on success, false otherwise.
template <typename Mutex>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `file`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/rotating_file_sink.h>
#endif
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `file_event_handlers`

```
    bool rotate_on_open,
    const file_event_handlers &event_handlers)
    : base_filename_(std::move(base_filename)),
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `file_helper`

```

#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `file_helper_`

```
      max_files_(max_files),
      file_helper_{event_handlers} {
    if (max_size == 0) {
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `filename`

```
SPDLOG_INLINE rotating_file_sink<Mutex>::rotating_file_sink(
    filename_t base_filename,
    std::size_t max_size,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `filename_t`

```
SPDLOG_INLINE rotating_file_sink<Mutex>::rotating_file_sink(
    filename_t base_filename,
    std::size_t max_size,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `filename_to_str`

```
SPDLOG_INLINE void rotating_file_sink<Mutex>::rotate_() {
    using details::os::filename_to_str;
    using details::os::path_exists;
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `files`

```
    std::size_t max_size,
    std::size_t max_files,
    bool rotate_on_open,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `flush`

```
    if (new_size > max_size_) {
        file_helper_.flush();
        if (file_helper_.size() > 0) {
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `flush_`

```
template <typename Mutex>
SPDLOG_INLINE void rotating_file_sink<Mutex>::flush_() {
    file_helper_.flush();
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `fmt`

```
#include <spdlog/details/null_mutex.h>
#include <spdlog/fmt/fmt.h>

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `fmt_lib`

```
    std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
    return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME_T("{}.{...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `for`

```
    std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
    return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME_T("{}.{...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `format`

```
    std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
    return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME_T("{}.{...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `formatted`

```
SPDLOG_INLINE void rotating_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
    base_sink<Mutex>::formatter_->fo...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `formatter_`

```
    memory_buf_t formatted;
    base_sink<Mutex>::formatter_->format(msg, formatted);
    auto new_size = current_size_ + formatted.size();
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `full`

```
    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261)...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `get_max_files`

```
template <typename Mutex>
std::size_t rotating_file_sink<Mutex>::get_max_files() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `get_max_size`

```
template <typename Mutex>
SPDLOG_INLINE std::size_t rotating_file_sink<Mutex>::get_max_size() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mute...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `grow`

```
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prevent it to grow beyond its limit!
             ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## H

### `high`

```
            // if failed try again after a small delay.
            // this is a workaround to a windows issue, where very high rotation
            /...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/rotating_file_sink.h>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/rotating_file_sink.h>
#endif
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `index`

```

// calc filename according to index and file extension if exists.
// e.g. calc_filename("logs/mylog.txt, 3) => "logs/mylog.3.txt".
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `issue`

```
    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261)...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `its`

```
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prevent it to grow beyond its limit!
             ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `limit`

```
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prevent it to grow beyond its limit!
             ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `lock`

```
SPDLOG_INLINE filename_t rotating_file_sink<Mutex>::filename() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    return file_helper_.fi...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `lock_guard`

```
SPDLOG_INLINE filename_t rotating_file_sink<Mutex>::filename() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    return file_helper_.fi...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `log_msg`

```
template <typename Mutex>
SPDLOG_INLINE void rotating_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `logs`

```
// calc filename according to index and file extension if exists.
// e.g. calc_filename("logs/mylog.txt, 3) => "logs/mylog.3.txt".
template <typename ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `MaxFiles`

```

    if (max_files > MaxFiles) {
        throw_spdlog_ex("rotating sink constructor: max_files arg cannot exceed MaxFiles");
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `Mutex`

```

template <typename Mutex>
SPDLOG_INLINE rotating_file_sink<Mutex>::rotating_file_sink(
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `max`

```
    filename_t base_filename,
    std::size_t max_size,
    std::size_t max_files,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `max_files`

```
    std::size_t max_size,
    std::size_t max_files,
    bool rotate_on_open,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `max_files_`

```
      max_size_(max_size),
      max_files_(max_files),
      file_helper_{event_handlers} {
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `max_size`

```
    filename_t base_filename,
    std::size_t max_size,
    std::size_t max_files,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `max_size_`

```
    : base_filename_(std::move(base_filename)),
      max_size_(max_size),
      max_files_(max_files),
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `memory_buf_t`

```
SPDLOG_INLINE void rotating_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
    base_sink<Mutex>::formatter_->fo...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `move`

```
    const file_event_handlers &event_handlers)
    : base_filename_(std::move(base_filename)),
      max_size_(max_size),
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `msg`

```
template <typename Mutex>
SPDLOG_INLINE void rotating_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `mutex_`

```
SPDLOG_INLINE filename_t rotating_file_sink<Mutex>::filename() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
    return file_helper_.fi...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `mylog`

```
// calc filename according to index and file extension if exists.
// e.g. calc_filename("logs/mylog.txt, 3) => "logs/mylog.3.txt".
template <typename ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace sinks {
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `new`

```
    base_sink<Mutex>::formatter_->format(msg, formatted);
    auto new_size = current_size_ + formatted.size();

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `new_size`

```
    base_sink<Mutex>::formatter_->format(msg, formatted);
    auto new_size = current_size_ + formatted.size();

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `null_mutex`

```
#include <spdlog/details/file_helper.h>
#include <spdlog/details/null_mutex.h>
#include <spdlog/fmt/fmt.h>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `only`

```
    file_helper_.open(calc_filename(base_filename_, 0));
    current_size_ = file_helper_.size();  // expensive. called only once
    if (rotate_on_op...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `open`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `otherwise`

```
// delete the target if exists, and rename the src file  to target
// return true on success, false otherwise.
template <typename Mutex>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## P

### `path_exists`

```
    using details::os::filename_to_str;
    using details::os::path_exists;

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `permission`

```
            // this is a workaround to a windows issue, where very high rotation
            // rates can cause the rename to fail with permission den...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `prevent`

```
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prevent it to grow beyond its limit!
             ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## R

### `Rotate`

```

// Rotate files:
// log.txt -> log.1.txt
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rates`

```
            // this is a workaround to a windows issue, where very high rotation
            // rates can cause the rename to fail with permission den...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `real`

```
    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261)...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `relatively`

```
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261).
    // we only check the real size when new_size > max_size_ ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `remove`

```
    // try to delete the target file in case it already exists.
    (void)details::os::remove(target_filename);
    return details::os::rename(src_fil...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rename`

```

        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rename_file_`

```

        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `renaming`

```
                current_size_ = 0;
                throw_spdlog_ex("rotating_file_sink: failed renaming " + filename_to_str(src) +
                   ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `reopen`

```
            if (!rename_file_(src, target)) {
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prev...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `return`

```
    if (index == 0U) {
        return filename;
    }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rotate`

```
    std::size_t max_files,
    bool rotate_on_open,
    const file_event_handlers &event_handlers)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rotate_`

```
    std::size_t max_files,
    bool rotate_on_open,
    const file_event_handlers &event_handlers)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rotate_now`

```
template <typename Mutex>
SPDLOG_INLINE void rotating_file_sink<Mutex>::rotate_now() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rotate_on_open`

```
    std::size_t max_files,
    bool rotate_on_open,
    const file_event_handlers &event_handlers)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rotating`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/rotating_file_sink.h>
#endif
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rotating_file_sink`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/rotating_file_sink.h>
#endif
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `rotation`

```
            // if failed try again after a small delay.
            // this is a workaround to a windows issue, where very high rotation
            /...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## S

### `SPDLOG_FILENAME_T`

```
    std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
    return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME_T("{}.{...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `SPDLOG_FMT_STRING`

```
    std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
    return fmt_lib::format(SPDLOG_FMT_STRING(SPDLOG_FILENAME_T("{}.{...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/rotating_file_sink.h>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `SPDLOG_INLINE`

```
template <typename Mutex>
SPDLOG_INLINE rotating_file_sink<Mutex>::rotating_file_sink(
    filename_t base_filename,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `see`

```
    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261)...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `set_max_files`

```
template <typename Mutex>
SPDLOG_INLINE void rotating_file_sink<Mutex>::set_max_files(std::size_t max_files) {
    std::lock_guard<Mutex> lock(base_si...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `set_max_size`

```
template <typename Mutex>
SPDLOG_INLINE void rotating_file_sink<Mutex>::set_max_size(std::size_t max_size) {
    std::lock_guard<Mutex> lock(base_sink...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `sink`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/rotating_file_sink.h>
#endif
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `sink_it_`

```
template <typename Mutex>
SPDLOG_INLINE void rotating_file_sink<Mutex>::sink_it_(const details::log_msg &msg) {
    memory_buf_t formatted;
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `sinks`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/sinks/rotating_file_sink.h>
#endif
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `size`

```
    filename_t base_filename,
    std::size_t max_size,
    std::size_t max_files,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `size_t`

```
    filename_t base_filename,
    std::size_t max_size,
    std::size_t max_files,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `sleep_for_millis`

```
            // rates can cause the rename to fail with permission denied (because of antivirus?).
            details::os::sleep_for_millis(100);
    ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `small`

```
        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
            // this is a workaround to a windows iss...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `split_by_extension`

```
    filename_t ext;
    std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
    return fmt_lib::format(SPDLOG_FMT_STRING(SPD...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `src`

```
    for (auto i = max_files_; i > 0; --i) {
        filename_t src = calc_filename(base_filename_, i - 1);
        if (!path_exists(src)) {
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `src_filename`

```
template <typename Mutex>
SPDLOG_INLINE bool rotating_file_sink<Mutex>::rename_file_(const filename_t &src_filename,
                                 ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `std`

```
    filename_t base_filename,
    std::size_t max_size,
    std::size_t max_files,
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `string`

```
#include <mutex>
#include <string>
#include <tuple>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `success`

```
// delete the target if exists, and rename the src file  to target
// return true on success, false otherwise.
template <typename Mutex>
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## T

### `target`

```
        }
        filename_t target = calc_filename(base_filename_, i);

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `target_filename`

```
SPDLOG_INLINE bool rotating_file_sink<Mutex>::rename_file_(const filename_t &src_filename,
                                                           ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `template`

```

template <typename Mutex>
SPDLOG_INLINE rotating_file_sink<Mutex>::rotating_file_sink(
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `this`

```
            // if failed try again after a small delay.
            // this is a workaround to a windows issue, where very high rotation
            /...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `throw_spdlog_ex`

```
    if (max_size == 0) {
        throw_spdlog_ex("rotating sink constructor: max_size arg cannot be zero");
    }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `tie`

```
    filename_t ext;
    std::tie(basename, ext) = details::file_helper::split_by_extension(filename);
    return fmt_lib::format(SPDLOG_FMT_STRING(SPD...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `true`

```
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prevent it to grow beyond its limit!
             ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `truncate`

```
                file_helper_.reopen(
                    true);  // truncate the log file anyway to prevent it to grow beyond its limit!
             ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `try`

```
        if (!rename_file_(src, target)) {
            // if failed try again after a small delay.
            // this is a workaround to a windows iss...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `tuple`

```
#include <string>
#include <tuple>

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `txt`

```
// calc filename according to index and file extension if exists.
// e.g. calc_filename("logs/mylog.txt, 3) => "logs/mylog.3.txt".
template <typename ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `typename`

```

template <typename Mutex>
SPDLOG_INLINE rotating_file_sink<Mutex>::rotating_file_sink(
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `using`

```
SPDLOG_INLINE void rotating_file_sink<Mutex>::rotate_() {
    using details::os::filename_to_str;
    using details::os::path_exists;
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## V

### `very`

```
            // if failed try again after a small delay.
            // this is a workaround to a windows issue, where very high rotation
            /...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `void`

```
template <typename Mutex>
SPDLOG_INLINE void rotating_file_sink<Mutex>::rotate_now() {
    std::lock_guard<Mutex> lock(base_sink<Mutex>::mutex_);
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## W

### `when`

```
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261).
    // we only check the real size when new_size > max_size_ ...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `where`

```
            // if failed try again after a small delay.
            // this is a workaround to a windows issue, where very high rotation
            /...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `windows`

```
            // if failed try again after a small delay.
            // this is a workaround to a windows issue, where very high rotation
            /...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `with`

```
    // rotate if the new estimated file size exceeds max size.
    // rotate only if the real size > 0 to better deal with full disk (see issue #2261)...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `workaround`

```
            // if failed try again after a small delay.
            // this is a workaround to a windows issue, where very high rotation
            /...
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)

### `write`

```
    }
    file_helper_.write(formatted);
    current_size_ = new_size;
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


## Z

### `zero`

```
    if (max_size == 0) {
        throw_spdlog_ex("rotating sink constructor: max_size arg cannot be zero");
    }
```

[↑ Back to docs](rotating_file_sink-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
