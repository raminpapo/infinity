# Keywords Index: file_helper-inl.h

**Source:** `third_party/spdlog/include/spdlog/details/file_helper-inl.h`
**Total Keywords:** 157

---


## A

### `abc`

```

    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `actual`

```
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-to in "ab" mode, since t...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `after_close`

```

        if (event_handlers_.after_close) {
            event_handlers_.after_close(filename_);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `after_open`

```
        if (!os::fopen_s(&fd_, fname, mode)) {
            if (event_handlers_.after_open) {
                event_handlers_.after_open(filename_, fd_...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `already`

```
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
        os::create_dir(os::dir_name...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `always`

```
        if (truncate) {
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `and`

```

SPDLOG_INLINE file_helper::file_helper(const file_event_handlers &event_handlers)
    : event_handlers_(event_handlers) {}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `auto`

```

    auto *mode = SPDLOG_FILENAME_T("ab");
    auto *trunc_mode = SPDLOG_FILENAME_T("wb");
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## B

### `base`

```

    // finally - return a valid base and extension tuple
    return std::make_tuple(fname.substr(0, ext_index), fname.substr(ext_index));
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `before`

```

    if (event_handlers_.before_open) {
        event_handlers_.before_open(filename_);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `before_close`

```
    if (fd_ != nullptr) {
        if (event_handlers_.before_close) {
            event_handlers_.before_close(filename_, fd_);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `before_open`

```

    if (event_handlers_.before_open) {
        event_handlers_.before_open(filename_);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `bool`

```

SPDLOG_INLINE void file_helper::open(const filename_t &fname, bool truncate) {
    close();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `buf`

```

SPDLOG_INLINE void file_helper::write(const memory_buf_t &buf) {
    if (fd_ == nullptr) return;
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## C

### `Cannot`

```
    if (fd_ == nullptr) {
        throw_spdlog_ex("Cannot use size() on closed file " + os::filename_to_str(filename_));
    }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `cases`

```

    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `cerrno`

```

#include <cerrno>
#include <chrono>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `chrono`

```
#include <cerrno>
#include <chrono>
#include <cstdio>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `close`

```

SPDLOG_INLINE file_helper::~file_helper() { close(); }

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `closed`

```
    if (fd_ == nullptr) {
        throw_spdlog_ex("Cannot use size() on closed file " + os::filename_to_str(filename_));
    }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `closing`

```
        if (truncate) {
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <spdlog/details/os.h>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `const`

```

SPDLOG_INLINE file_helper::file_helper(const file_event_handlers &event_handlers)
    : event_handlers_(event_handlers) {}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `containing`

```
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
        os::create_dir(os::dir_name...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `continue`

```
            if (os::fopen_s(&tmp, fname, trunc_mode)) {
                continue;
            }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `create`

```
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
        os::create_dir(os::dir_name...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `create_dir`

```
        // create containing folder if not exists already.
        os::create_dir(os::dir_name(fname));
        if (truncate) {
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `cstdio`

```
#include <chrono>
#include <cstdio>
#include <string>
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `data`

```
    size_t msg_size = buf.size();
    auto data = buf.data();

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `details`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/file_helper.h>
#endif
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `dir1`

```
// "mylog." => ("mylog.", "")
// "/dir1/dir2/mylog.txt" => ("/dir1/dir2/mylog", ".txt")
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `dir2`

```
// "mylog." => ("mylog.", "")
// "/dir1/dir2/mylog.txt" => ("/dir1/dir2/mylog", ".txt")
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `dir_name`

```
        // create containing folder if not exists already.
        os::create_dir(os::dir_name(fname));
        if (truncate) {
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `dot`

```
//
// the starting dot in filenames is ignored (hidden files):
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## E

### `empty`

```
SPDLOG_INLINE void file_helper::reopen(bool truncate) {
    if (filename_.empty()) {
        throw_spdlog_ex("Failed re opening file - was not opened ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `endif`

```
    #include <spdlog/details/file_helper.h>
#endif

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `errno`

```

#include <cerrno>
#include <chrono>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `etc`

```

    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `eternal`

```
            // opening the actual log-we-write-to in "ab" mode, since that
            // interacts more politely with eternal processes that might
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `event_handlers`

```

SPDLOG_INLINE file_helper::file_helper(const file_event_handlers &event_handlers)
    : event_handlers_(event_handlers) {}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `event_handlers_`

```
SPDLOG_INLINE file_helper::file_helper(const file_event_handlers &event_handlers)
    : event_handlers_(event_handlers) {}

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `exists`

```
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
        os::create_dir(os::dir_name...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `ext_index`

```
    const filename_t &fname) {
    auto ext_index = fname.rfind('.');

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `extension`

```
//
// return file path and its extension:
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## F

### `FILE`

```

    auto *mode = SPDLOG_FILENAME_T("ab");
    auto *trunc_mode = SPDLOG_FILENAME_T("wb");
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `Failed`

```

    throw_spdlog_ex("Failed opening file " + os::filename_to_str(filename_) + " for writing",
                    errno);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `fclose`

```
            }
            std::fclose(tmp);
        }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `fd_`

```
        }
        if (!os::fopen_s(&fd_, fname, mode)) {
            if (event_handlers_.after_open) {
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `fflush`

```
SPDLOG_INLINE void file_helper::flush() {
    if (std::fflush(fd_) != 0) {
        throw_spdlog_ex("Failed flush to file " + os::filename_to_str(filen...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `file`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/file_helper.h>
#endif
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `file_event_handlers`

```

SPDLOG_INLINE file_helper::file_helper(const file_event_handlers &event_handlers)
    : event_handlers_(event_handlers) {}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `file_helper`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/file_helper.h>
#endif
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `filename`

```

SPDLOG_INLINE void file_helper::open(const filename_t &fname, bool truncate) {
    close();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `filename_`

```

SPDLOG_INLINE void file_helper::open(const filename_t &fname, bool truncate) {
    close();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `filename_t`

```

SPDLOG_INLINE void file_helper::open(const filename_t &fname, bool truncate) {
    close();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `filename_to_str`

```

    throw_spdlog_ex("Failed opening file " + os::filename_to_str(filename_) + " for writing",
                    errno);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `filenames`

```
//
// the starting dot in filenames is ignored (hidden files):
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `files`

```
    }
    return os::filesize(fd_);
}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `filesize`

```
    }
    return os::filesize(fd_);
}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `finally`

```

    // finally - return a valid base and extension tuple
    return std::make_tuple(fname.substr(0, ext_index), fname.substr(ext_index));
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `find_last_of`

```
    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `flush`

```

SPDLOG_INLINE void file_helper::flush() {
    if (std::fflush(fd_) != 0) {
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `fname`

```

SPDLOG_INLINE void file_helper::open(const filename_t &fname, bool truncate) {
    close();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `folder`

```
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
        os::create_dir(os::dir_name...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `folder_index`

```
    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `folder_seps_filename`

```
    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `fopen_s`

```
            std::FILE *tmp;
            if (os::fopen_s(&tmp, fname, trunc_mode)) {
                continue;
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `for`

```

    if (event_handlers_.before_open) {
        event_handlers_.before_open(filename_);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `found`

```

    // no valid extension found - return whole path and empty string as
    // extension
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `fsync`

```
SPDLOG_INLINE void file_helper::sync() {
    if (!os::fsync(fd_)) {
        throw_spdlog_ex("Failed to fsync file " + os::filename_to_str(filename_), ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `fwrite_bytes`

```

    if (!details::os::fwrite_bytes(data, msg_size, fd_)) {
        throw_spdlog_ex("Failed writing to file " + os::filename_to_str(filename_), errno)...
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## H

### `hidden`

```
//
// the starting dot in filenames is ignored (hidden files):
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `hiddenfile`

```

    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)


## I

### `ifndef`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/file_helper.h>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `ignored`

```
//
// the starting dot in filenames is ignored (hidden files):
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `include`

```
#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/file_helper.h>
#endif
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `int`

```
    }
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `interacts`

```
            // opening the actual log-we-write-to in "ab" mode, since that
            // interacts more politely with eternal processes that might
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `its`

```
//
// return file path and its extension:
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `like`

```

    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `log`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `make_tuple`

```
    if (ext_index == filename_t::npos || ext_index == 0 || ext_index == fname.size() - 1) {
        return std::make_tuple(fname, filename_t());
    }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `memory_buf_t`

```

SPDLOG_INLINE void file_helper::write(const memory_buf_t &buf) {
    if (fd_ == nullptr) return;
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `might`

```
            // opening the actual log-we-write-to in "ab" mode, since that
            // interacts more politely with eternal processes that might
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `mode`

```

    auto *mode = SPDLOG_FILENAME_T("ab");
    auto *trunc_mode = SPDLOG_FILENAME_T("wb");
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `more`

```
            // opening the actual log-we-write-to in "ab" mode, since that
            // interacts more politely with eternal processes that might
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `msg_size`

```
    if (fd_ == nullptr) return;
    size_t msg_size = buf.size();
    auto data = buf.data();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `my_folder`

```
// ".mylog" => (".mylog". "")
// "my_folder/.mylog" => ("my_folder/.mylog", "")
// "my_folder/.mylog.txt" => ("my_folder/.mylog", ".txt")
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `mylog`

```
//
// "mylog.txt" => ("mylog", ".txt")
// "mylog" => ("mylog", "")
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `not`

```
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
        os::create_dir(os::dir_name...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `npos`

```
    // extension
    if (ext_index == filename_t::npos || ext_index == 0 || ext_index == fname.size() - 1) {
        return std::make_tuple(fname, fil...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `nullptr`

```
SPDLOG_INLINE void file_helper::close() {
    if (fd_ != nullptr) {
        if (event_handlers_.before_close) {
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `open`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `open_interval_`

```

        details::os::sleep_for_millis(open_interval_);
    }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `open_tries_`

```
    }
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `opened`

```
    if (filename_.empty()) {
        throw_spdlog_ex("Failed re opening file - was not opened before");
    }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `opening`

```
        if (truncate) {
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)


## P

### `path`

```
//
// return file path and its extension:
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `politely`

```
            // opening the actual log-we-write-to in "ab" mode, since that
            // interacts more politely with eternal processes that might
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `processes`

```
            // opening the actual log-we-write-to in "ab" mode, since that
            // interacts more politely with eternal processes that might
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## R

### `reopen`

```

SPDLOG_INLINE void file_helper::reopen(bool truncate) {
    if (filename_.empty()) {
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `return`

```
            }
            return;
        }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `rfind`

```
    const filename_t &fname) {
    auto ext_index = fname.rfind('.');

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `rotate`

```
            // interacts more politely with eternal processes that might
            // rotate/truncate the file underneath us.
            std::FILE ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## S

### `SPDLOG_FILENAME_T`

```

    auto *mode = SPDLOG_FILENAME_T("ab");
    auto *trunc_mode = SPDLOG_FILENAME_T("wb");
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifndef SPDLOG_HEADER_ONLY
    #include <spdlog/details/file_helper.h>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `SPDLOG_INLINE`

```

SPDLOG_INLINE file_helper::file_helper(const file_event_handlers &event_handlers)
    : event_handlers_(event_handlers) {}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `since`

```
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-to in "ab" mode, since t...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `size`

```
    if (fd_ == nullptr) return;
    size_t msg_size = buf.size();
    auto data = buf.data();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `size_t`

```
    if (fd_ == nullptr) return;
    size_t msg_size = buf.size();
    auto data = buf.data();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `sleep_for_millis`

```

        details::os::sleep_for_millis(open_interval_);
    }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `somelogfile`

```

    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `split_by_extension`

```
// "my_folder/.mylog.txt" => ("my_folder/.mylog", ".txt")
SPDLOG_INLINE std::tuple<filename_t, filename_t> file_helper::split_by_extension(
    const ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `starting`

```
//
// the starting dot in filenames is ignored (hidden files):
//
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `std`

```
#include <chrono>
#include <cstdio>
#include <string>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `string`

```
#include <cstdio>
#include <string>
#include <thread>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `substr`

```
    // finally - return a valid base and extension tuple
    return std::make_tuple(fname.substr(0, ext_index), fname.substr(ext_index));
}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `sync`

```

SPDLOG_INLINE void file_helper::sync() {
    if (!os::fsync(fd_)) {
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## T

### `Truncate`

```
        if (truncate) {
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `that`

```
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-to in "ab" mode, since t...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `this`

```
    }
    this->open(filename_, truncate);
}
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `thread`

```
#include <string>
#include <thread>
#include <tuple>
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `throw_spdlog_ex`

```

    throw_spdlog_ex("Failed opening file " + os::filename_to_str(filename_) + " for writing",
                    errno);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `tmp`

```
        if (truncate) {
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `treat`

```

    // treat cases like "/etc/rc.d/somelogfile or "/abc/.hiddenfile"
    auto folder_index = fname.find_last_of(details::os::folder_seps_filename);
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `tries`

```
    }
    for (int tries = 0; tries < open_tries_; ++tries) {
        // create containing folder if not exists already.
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `trunc_mode`

```
    auto *mode = SPDLOG_FILENAME_T("ab");
    auto *trunc_mode = SPDLOG_FILENAME_T("wb");

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `truncate`

```

SPDLOG_INLINE void file_helper::open(const filename_t &fname, bool truncate) {
    close();
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `tuple`

```
#include <thread>
#include <tuple>

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `txt`

```
//
// "mylog.txt" => ("mylog", ".txt")
// "mylog" => ("mylog", "")
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `underneath`

```
            // interacts more politely with eternal processes that might
            // rotate/truncate the file underneath us.
            std::FILE ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `use`

```
    if (fd_ == nullptr) {
        throw_spdlog_ex("Cannot use size() on closed file " + os::filename_to_str(filename_));
    }
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## V

### `valid`

```

    // no valid extension found - return whole path and empty string as
    // extension
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `void`

```

SPDLOG_INLINE void file_helper::open(const filename_t &fname, bool truncate) {
    close();
```

[↑ Back to docs](file_helper-inl_h_docs.md)


## W

### `was`

```
    if (filename_.empty()) {
        throw_spdlog_ex("Failed re opening file - was not opened before");
    }
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `whole`

```

    // no valid extension found - return whole path and empty string as
    // extension
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `with`

```
            // opening the actual log-we-write-to in "ab" mode, since that
            // interacts more politely with eternal processes that might
  ...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `write`

```
            // Truncate by opening-and-closing a tmp file in "wb" mode, always
            // opening the actual log-we-write-to in "ab" mode, since t...
```

[↑ Back to docs](file_helper-inl_h_docs.md)

### `writing`

```

    throw_spdlog_ex("Failed opening file " + os::filename_to_str(filename_) + " for writing",
                    errno);
```

[↑ Back to docs](file_helper-inl_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
