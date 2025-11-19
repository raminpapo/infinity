# Keywords Index: file_helper.h

**Source:** `third_party/spdlog/include/spdlog/details/file_helper.h`
**Total Keywords:** 99

---


## A

### `and`

```
    file_helper() = default;
    explicit file_helper(const file_event_handlers &event_handlers);

```

[↑ Back to docs](file_helper_h_docs.md)


## B

### `bool`

```

    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
```

[↑ Back to docs](file_helper_h_docs.md)

### `buf`

```
    void close();
    void write(const memory_buf_t &buf);
    size_t size() const;
```

[↑ Back to docs](file_helper_h_docs.md)


## C

### `Copyright`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper_h_docs.md)

### `class`

```

// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
```

[↑ Back to docs](file_helper_h_docs.md)

### `close`

```
    void sync();
    void close();
    void write(const memory_buf_t &buf);
```

[↑ Back to docs](file_helper_h_docs.md)

### `common`

```

#include <spdlog/common.h>
#include <tuple>
```

[↑ Back to docs](file_helper_h_docs.md)

### `const`

```
    file_helper() = default;
    explicit file_helper(const file_event_handlers &event_handlers);

```

[↑ Back to docs](file_helper_h_docs.md)

### `contributors`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper_h_docs.md)


## D

### `Distributed`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)

### `default`

```
public:
    file_helper() = default;
    explicit file_helper(const file_event_handlers &event_handlers);
```

[↑ Back to docs](file_helper_h_docs.md)

### `delay`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `delete`

```

    file_helper(const file_helper &) = delete;
    file_helper &operator=(const file_helper &) = delete;
```

[↑ Back to docs](file_helper_h_docs.md)

### `details`

```
namespace spdlog {
namespace details {

```

[↑ Back to docs](file_helper_h_docs.md)

### `dir1`

```
    // "mylog." => ("mylog.", "")
    // "/dir1/dir2/mylog.txt" => ("/dir1/dir2/mylog", ".txt")
    //
```

[↑ Back to docs](file_helper_h_docs.md)

### `dir2`

```
    // "mylog." => ("mylog.", "")
    // "/dir1/dir2/mylog.txt" => ("/dir1/dir2/mylog", ".txt")
    //
```

[↑ Back to docs](file_helper_h_docs.md)

### `dot`

```
    //
    // the starting dot in filenames is ignored (hidden files):
    //
```

[↑ Back to docs](file_helper_h_docs.md)


## E

### `endif`

```
    #include "file_helper-inl.h"
#endif

```

[↑ Back to docs](file_helper_h_docs.md)

### `errors`

```
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on errors.

```

[↑ Back to docs](file_helper_h_docs.md)

### `event_handlers`

```
    file_helper() = default;
    explicit file_helper(const file_event_handlers &event_handlers);

```

[↑ Back to docs](file_helper_h_docs.md)

### `event_handlers_`

```
    filename_t filename_;
    file_event_handlers event_handlers_;
};
```

[↑ Back to docs](file_helper_h_docs.md)

### `exception`

```
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on errors.

```

[↑ Back to docs](file_helper_h_docs.md)

### `explicit`

```
    file_helper() = default;
    explicit file_helper(const file_event_handlers &event_handlers);

```

[↑ Back to docs](file_helper_h_docs.md)

### `extension`

```
    //
    // return file path and its extension:
    //
```

[↑ Back to docs](file_helper_h_docs.md)


## F

### `FILE`

```
    const unsigned int open_interval_ = 10;
    std::FILE *fd_{nullptr};
    filename_t filename_;
```

[↑ Back to docs](file_helper_h_docs.md)

### `failing`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `false`

```

    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
```

[↑ Back to docs](file_helper_h_docs.md)

### `fd_`

```
    const unsigned int open_interval_ = 10;
    std::FILE *fd_{nullptr};
    filename_t filename_;
```

[↑ Back to docs](file_helper_h_docs.md)

### `file`

```

// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
```

[↑ Back to docs](file_helper_h_docs.md)

### `file_event_handlers`

```
    file_helper() = default;
    explicit file_helper(const file_event_handlers &event_handlers);

```

[↑ Back to docs](file_helper_h_docs.md)

### `file_helper`

```

class SPDLOG_API file_helper {
public:
```

[↑ Back to docs](file_helper_h_docs.md)

### `filename`

```

    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
```

[↑ Back to docs](file_helper_h_docs.md)

### `filename_`

```

    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
```

[↑ Back to docs](file_helper_h_docs.md)

### `filename_t`

```

    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
```

[↑ Back to docs](file_helper_h_docs.md)

### `filenames`

```
    //
    // the starting dot in filenames is ignored (hidden files):
    //
```

[↑ Back to docs](file_helper_h_docs.md)

### `files`

```
    //
    // the starting dot in filenames is ignored (hidden files):
    //
```

[↑ Back to docs](file_helper_h_docs.md)

### `flush`

```
    void reopen(bool truncate);
    void flush();
    void sync();
```

[↑ Back to docs](file_helper_h_docs.md)

### `fname`

```

    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
```

[↑ Back to docs](file_helper_h_docs.md)

### `for`

```

// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
```

[↑ Back to docs](file_helper_h_docs.md)


## G

### `Gabi`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper_h_docs.md)


## H

### `Helper`

```

// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
```

[↑ Back to docs](file_helper_h_docs.md)

### `hidden`

```
    //
    // the starting dot in filenames is ignored (hidden files):
    //
```

[↑ Back to docs](file_helper_h_docs.md)

### `http`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)


## I

### `ifdef`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "file_helper-inl.h"
```

[↑ Back to docs](file_helper_h_docs.md)

### `ignored`

```
    //
    // the starting dot in filenames is ignored (hidden files):
    //
```

[↑ Back to docs](file_helper_h_docs.md)

### `include`

```

#include <spdlog/common.h>
#include <tuple>
```

[↑ Back to docs](file_helper_h_docs.md)

### `inl`

```
#ifdef SPDLOG_HEADER_ONLY
    #include "file_helper-inl.h"
#endif
```

[↑ Back to docs](file_helper_h_docs.md)

### `int`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `interval`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `its`

```
    //
    // return file path and its extension:
    //
```

[↑ Back to docs](file_helper_h_docs.md)


## L

### `License`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)

### `licenses`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)


## M

### `MIT`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)

### `Melman`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper_h_docs.md)

### `memory_buf_t`

```
    void close();
    void write(const memory_buf_t &buf);
    size_t size() const;
```

[↑ Back to docs](file_helper_h_docs.md)

### `my_folder`

```
    // ".mylog" => (".mylog". "")
    // "my_folder/.mylog" => ("my_folder/.mylog", "")
    // "my_folder/.mylog.txt" => ("my_folder/.mylog", ".txt")
```

[↑ Back to docs](file_helper_h_docs.md)

### `mylog`

```
    //
    // "mylog.txt" => ("mylog", ".txt")
    // "mylog" => ("mylog", "")
```

[↑ Back to docs](file_helper_h_docs.md)


## N

### `namespace`

```

namespace spdlog {
namespace details {
```

[↑ Back to docs](file_helper_h_docs.md)

### `nullptr`

```
    const unsigned int open_interval_ = 10;
    std::FILE *fd_{nullptr};
    filename_t filename_;
```

[↑ Back to docs](file_helper_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](file_helper_h_docs.md)

### `open`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)

### `open_interval_`

```
    const int open_tries_ = 5;
    const unsigned int open_interval_ = 10;
    std::FILE *fd_{nullptr};
```

[↑ Back to docs](file_helper_h_docs.md)

### `open_tries_`

```
private:
    const int open_tries_ = 5;
    const unsigned int open_interval_ = 10;
```

[↑ Back to docs](file_helper_h_docs.md)

### `opensource`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)

### `operator`

```
    file_helper(const file_helper &) = delete;
    file_helper &operator=(const file_helper &) = delete;
    ~file_helper();
```

[↑ Back to docs](file_helper_h_docs.md)

### `org`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)


## P

### `path`

```
    //
    // return file path and its extension:
    //
```

[↑ Back to docs](file_helper_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](file_helper_h_docs.md)

### `present`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper_h_docs.md)

### `private`

```

private:
    const int open_tries_ = 5;
```

[↑ Back to docs](file_helper_h_docs.md)

### `public`

```
class SPDLOG_API file_helper {
public:
    file_helper() = default;
```

[↑ Back to docs](file_helper_h_docs.md)


## R

### `reopen`

```
    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
    void flush();
```

[↑ Back to docs](file_helper_h_docs.md)

### `retry`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `return`

```
    //
    // return file path and its extension:
    //
```

[↑ Back to docs](file_helper_h_docs.md)


## S

### `SPDLOG_API`

```

class SPDLOG_API file_helper {
public:
```

[↑ Back to docs](file_helper_h_docs.md)

### `SPDLOG_HEADER_ONLY`

```

#ifdef SPDLOG_HEADER_ONLY
    #include "file_helper-inl.h"
```

[↑ Back to docs](file_helper_h_docs.md)

### `several`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `sinks`

```

// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
```

[↑ Back to docs](file_helper_h_docs.md)

### `size`

```
    void write(const memory_buf_t &buf);
    size_t size() const;
    const filename_t &filename() const;
```

[↑ Back to docs](file_helper_h_docs.md)

### `size_t`

```
    void write(const memory_buf_t &buf);
    size_t size() const;
    const filename_t &filename() const;
```

[↑ Back to docs](file_helper_h_docs.md)

### `spdlog`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)
```

[↑ Back to docs](file_helper_h_docs.md)

### `spdlog_ex`

```
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on errors.

```

[↑ Back to docs](file_helper_h_docs.md)

### `split_by_extension`

```
    // "my_folder/.mylog.txt" => ("my_folder/.mylog", ".txt")
    static std::tuple<filename_t, filename_t> split_by_extension(const filename_t &fname...
```

[↑ Back to docs](file_helper_h_docs.md)

### `starting`

```
    //
    // the starting dot in filenames is ignored (hidden files):
    //
```

[↑ Back to docs](file_helper_h_docs.md)

### `static`

```
    // "my_folder/.mylog.txt" => ("my_folder/.mylog", ".txt")
    static std::tuple<filename_t, filename_t> split_by_extension(const filename_t &fname...
```

[↑ Back to docs](file_helper_h_docs.md)

### `std`

```
    // "my_folder/.mylog.txt" => ("my_folder/.mylog", ".txt")
    static std::tuple<filename_t, filename_t> split_by_extension(const filename_t &fname...
```

[↑ Back to docs](file_helper_h_docs.md)

### `sync`

```
    void flush();
    void sync();
    void close();
```

[↑ Back to docs](file_helper_h_docs.md)


## T

### `Throw`

```
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on errors.

```

[↑ Back to docs](file_helper_h_docs.md)

### `the`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)

### `times`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `truncate`

```

    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
```

[↑ Back to docs](file_helper_h_docs.md)

### `tuple`

```
#include <spdlog/common.h>
#include <tuple>

```

[↑ Back to docs](file_helper_h_docs.md)

### `txt`

```
    //
    // "mylog.txt" => ("mylog", ".txt")
    // "mylog" => ("mylog", "")
```

[↑ Back to docs](file_helper_h_docs.md)


## U

### `under`

```
// Copyright(c) 2015-present, Gabi Melman & spdlog contributors.
// Distributed under the MIT License (http://opensource.org/licenses/MIT)

```

[↑ Back to docs](file_helper_h_docs.md)

### `unsigned`

```
    const int open_tries_ = 5;
    const unsigned int open_interval_ = 10;
    std::FILE *fd_{nullptr};
```

[↑ Back to docs](file_helper_h_docs.md)


## V

### `void`

```

    void open(const filename_t &fname, bool truncate = false);
    void reopen(bool truncate);
```

[↑ Back to docs](file_helper_h_docs.md)


## W

### `When`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `with`

```
// Helper class for file sinks.
// When failing to open a file, retry several times(5) with a delay interval(10 ms).
// Throw spdlog_ex exception on e...
```

[↑ Back to docs](file_helper_h_docs.md)

### `write`

```
    void close();
    void write(const memory_buf_t &buf);
    size_t size() const;
```

[↑ Back to docs](file_helper_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
