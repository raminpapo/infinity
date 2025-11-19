# Keywords Index: mmap.cppm

**Source:** `src/storage/invertedindex/common/mmap.cppm`
**Total Keywords:** 94

---


## A

### `advice`

```
                    size_t &data_len,
                    int advice = (MADV_RANDOM
#if defined(linux) || defined(__linux) || defined(__linux__)
```

[↑ Back to docs](mmap_cppm_docs.md)

### `aligned_offset`

```

        size_t aligned_offset = offset & ~(page_size - 1);
        offset_diff_ = offset - aligned_offset;
```

[↑ Back to docs](mmap_cppm_docs.md)

### `assert`

```

#include <cassert>
#include <fcntl.h>
```

[↑ Back to docs](mmap_cppm_docs.md)


## B

### `bool`

```

    void Seek(size_t pos, bool set = false) {
        if (set) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `buf`

```

    size_t ReadBuf(char *buf, size_t len) {
        if (idx_ + len <= data_len_) {
```

[↑ Back to docs](mmap_cppm_docs.md)


## C

### `c_str`

```
        return -1;
    int f = open(fp.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `cassert`

```

#include <cassert>
#include <fcntl.h>
```

[↑ Back to docs](mmap_cppm_docs.md)

### `char`

```

    size_t ReadBuf(char *buf, size_t len) {
        if (idx_ + len <= data_len_) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `close`

```
        return -1;
    close(f);
    int rc = madvise(tmpd, len_f, advice);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `const`

```

export int MmapFile(const std::string &fp,
                    u8 *&data_ptr,
```

[↑ Back to docs](mmap_cppm_docs.md)


## D

### `DataLen`

```

    size_t DataLen() { return data_len_; }

```

[↑ Back to docs](mmap_cppm_docs.md)

### `data_len`

```
                    u8 *&data_ptr,
                    size_t &data_len,
                    int advice = (MADV_RANDOM
```

[↑ Back to docs](mmap_cppm_docs.md)

### `data_len_`

```
        idx_ = 0;
        data_len_ = len;
        if (rc < 0) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `data_ptr`

```
export int MmapFile(const std::string &fp,
                    u8 *&data_ptr,
                    size_t &data_len,
```

[↑ Back to docs](mmap_cppm_docs.md)

### `data_ptr_`

```
    MmapReader(const std::string &filename, size_t offset = 0, size_t len = size_t(-1), int advice = MADV_SEQUENTIAL) {
        int rc = MmapPartFile(...
```

[↑ Back to docs](mmap_cppm_docs.md)

### `defined`

```
                    int advice = (MADV_RANDOM
#if defined(linux) || defined(__linux) || defined(__linux__)
                                  | MADV_DO...
```

[↑ Back to docs](mmap_cppm_docs.md)


## E

### `else`

```
            idx_ = pos;
        } else {
            idx_ += pos;
```

[↑ Back to docs](mmap_cppm_docs.md)

### `endif`

```
                                  | MADV_DONTDUMP
#endif
                                  )) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `export`

```

export module infinity_core:mmap;

```

[↑ Back to docs](mmap_cppm_docs.md)


## F

### `failed`

```
        if (rc < 0) {
            UnrecoverableError(fmt::format("MmapPartFile failed, path: {}", filename));
        }
```

[↑ Back to docs](mmap_cppm_docs.md)

### `false`

```

    void Seek(size_t pos, bool set = false) {
        if (set) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `fcntl`

```
#include <cassert>
#include <fcntl.h>
#include <sys/mman.h>
```

[↑ Back to docs](mmap_cppm_docs.md)

### `file_size`

```
    data_len = 0;
    long len_f = fs::file_size(fp);
    if (len_f == 0)
```

[↑ Back to docs](mmap_cppm_docs.md)

### `filename`

```
export struct MmapReader {
    MmapReader(const std::string &filename, size_t offset = 0, size_t len = size_t(-1), int advice = MADV_SEQUENTIAL) {
   ...
```

[↑ Back to docs](mmap_cppm_docs.md)

### `filesystem`

```
using namespace infinity;
namespace fs = std::filesystem;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `fmt`

```
        if (rc < 0) {
            UnrecoverableError(fmt::format("MmapPartFile failed, path: {}", filename));
        }
```

[↑ Back to docs](mmap_cppm_docs.md)

### `format`

```
        if (rc < 0) {
            UnrecoverableError(fmt::format("MmapPartFile failed, path: {}", filename));
        }
```

[↑ Back to docs](mmap_cppm_docs.md)

### `fs`

```
using namespace infinity;
namespace fs = std::filesystem;

```

[↑ Back to docs](mmap_cppm_docs.md)


## G

### `getpagesize`

```

        size_t page_size = getpagesize();

```

[↑ Back to docs](mmap_cppm_docs.md)


## I

### `idx_`

```
        int rc = MmapPartFile(filename, data_ptr_, len, advice, offset);
        idx_ = 0;
        data_len_ = len;
```

[↑ Back to docs](mmap_cppm_docs.md)

### `import`

```

import :infinity_exception;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `include`

```

#include <cassert>
#include <fcntl.h>
```

[↑ Back to docs](mmap_cppm_docs.md)

### `infinity`

```

export module infinity_core:mmap;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:mmap;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `infinity_exception`

```

import :infinity_exception;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `int`

```

export int MmapFile(const std::string &fp,
                    u8 *&data_ptr,
```

[↑ Back to docs](mmap_cppm_docs.md)

### `is_absolute`

```
                                  )) {
    assert(std::filesystem::path(fp).is_absolute());
    data_ptr = nullptr;
```

[↑ Back to docs](mmap_cppm_docs.md)


## L

### `left`

```
        } else {
            size_t left = data_len_ - idx_;
            memcpy(buf, data_ptr_ + idx_, left);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `len`

```
                    u8 *&data_ptr,
                    size_t &data_len,
                    int advice = (MADV_RANDOM
```

[↑ Back to docs](mmap_cppm_docs.md)

### `len_f`

```
    data_len = 0;
    long len_f = fs::file_size(fp);
    if (len_f == 0)
```

[↑ Back to docs](mmap_cppm_docs.md)

### `linux`

```
                    int advice = (MADV_RANDOM
#if defined(linux) || defined(__linux) || defined(__linux__)
                                  | MADV_DO...
```

[↑ Back to docs](mmap_cppm_docs.md)

### `long`

```
    data_len = 0;
    long len_f = fs::file_size(fp);
    if (len_f == 0)
```

[↑ Back to docs](mmap_cppm_docs.md)


## M

### `MADV_DONTDUMP`

```
#if defined(linux) || defined(__linux) || defined(__linux__)
                                  | MADV_DONTDUMP
#endif
```

[↑ Back to docs](mmap_cppm_docs.md)

### `MADV_RANDOM`

```
                    size_t &data_len,
                    int advice = (MADV_RANDOM
#if defined(linux) || defined(__linux) || defined(__linux__)
```

[↑ Back to docs](mmap_cppm_docs.md)

### `MADV_SEQUENTIAL`

```
export struct MmapReader {
    MmapReader(const std::string &filename, size_t offset = 0, size_t len = size_t(-1), int advice = MADV_SEQUENTIAL) {
   ...
```

[↑ Back to docs](mmap_cppm_docs.md)

### `MAP_FAILED`

```
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    if (tmpd == MAP_FAILED)
        return -1;
```

[↑ Back to docs](mmap_cppm_docs.md)

### `MAP_SHARED`

```
    int f = open(fp.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    if (tmpd == MAP_FAILED)
```

[↑ Back to docs](mmap_cppm_docs.md)

### `MmapFile`

```

export int MmapFile(const std::string &fp,
                    u8 *&data_ptr,
```

[↑ Back to docs](mmap_cppm_docs.md)

### `MmapPartFile`

```
    MmapReader(const std::string &filename, size_t offset = 0, size_t len = size_t(-1), int advice = MADV_SEQUENTIAL) {
        int rc = MmapPartFile(...
```

[↑ Back to docs](mmap_cppm_docs.md)

### `MmapReader`

```

export struct MmapReader {
    MmapReader(const std::string &filename, size_t offset = 0, size_t len = size_t(-1), int advice = MADV_SEQUENTIAL) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `MunmapFile`

```

export int MunmapFile(u8 *&data_ptr, size_t &data_len, size_t offset_diff = 0) {
    if (data_ptr != nullptr) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `madvise`

```
    close(f);
    int rc = madvise(tmpd, len_f, advice);
    if (rc < 0)
```

[↑ Back to docs](mmap_cppm_docs.md)

### `mapped_length`

```

        size_t mapped_length = data_len + offset_diff_;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `memcpy`

```
        if (idx_ + len <= data_len_) {
            memcpy(buf, data_ptr_ + idx_, len);
            idx_ += len;
```

[↑ Back to docs](mmap_cppm_docs.md)

### `min`

```
        char *buf = (char *)(data_ptr_ + idx_);
        idx_ = std::min(idx_ + len, data_len_);
        return buf;
```

[↑ Back to docs](mmap_cppm_docs.md)

### `mman`

```
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>
```

[↑ Back to docs](mmap_cppm_docs.md)

### `mmap`

```

export module infinity_core:mmap;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `module`

```
module;

```

[↑ Back to docs](mmap_cppm_docs.md)

### `munmap`

```
    if (data_ptr != nullptr) {
        int rc = munmap(data_ptr - offset_diff, data_len + offset_diff);
        if (rc < 0)
```

[↑ Back to docs](mmap_cppm_docs.md)


## N

### `NULL`

```
    int f = open(fp.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    if (tmpd == MAP_FAILED)
```

[↑ Back to docs](mmap_cppm_docs.md)

### `namespace`

```

using namespace infinity;
namespace fs = std::filesystem;
```

[↑ Back to docs](mmap_cppm_docs.md)

### `nullptr`

```
    assert(std::filesystem::path(fp).is_absolute());
    data_ptr = nullptr;
    data_len = 0;
```

[↑ Back to docs](mmap_cppm_docs.md)


## O

### `O_RDONLY`

```
        return -1;
    int f = open(fp.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `offset`

```

export int MunmapFile(u8 *&data_ptr, size_t &data_len, size_t offset_diff = 0) {
    if (data_ptr != nullptr) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `offset_diff`

```

export int MunmapFile(u8 *&data_ptr, size_t &data_len, size_t offset_diff = 0) {
    if (data_ptr != nullptr) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `offset_diff_`

```

    ~MmapReader() { MunmapFile(data_ptr_, data_len_, offset_diff_); }

```

[↑ Back to docs](mmap_cppm_docs.md)

### `open`

```
        return -1;
    int f = open(fp.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
```

[↑ Back to docs](mmap_cppm_docs.md)


## P

### `PROT_READ`

```
    int f = open(fp.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    if (tmpd == MAP_FAILED)
```

[↑ Back to docs](mmap_cppm_docs.md)

### `page_size`

```

        size_t page_size = getpagesize();

```

[↑ Back to docs](mmap_cppm_docs.md)

### `path`

```
                                  )) {
    assert(std::filesystem::path(fp).is_absolute());
    data_ptr = nullptr;
```

[↑ Back to docs](mmap_cppm_docs.md)

### `pos`

```

    void Seek(size_t pos, bool set = false) {
        if (set) {
```

[↑ Back to docs](mmap_cppm_docs.md)


## R

### `ReadBuf`

```

    size_t ReadBuf(char *buf, size_t len) {
        if (idx_ + len <= data_len_) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `ReadBufNonCopy`

```

    char *ReadBufNonCopy(size_t len) {
        char *buf = (char *)(data_ptr_ + idx_);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `ReadU32`

```

    void ReadU32(u32 &val) {
        val = *(u32 *)(data_ptr_ + idx_);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `ReadU64`

```

    void ReadU64(u64 &val) {
        val = *(u64 *)(data_ptr_ + idx_);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `return`

```
    if (len_f == 0)
        return -1;
    int f = open(fp.c_str(), O_RDONLY);
```

[↑ Back to docs](mmap_cppm_docs.md)


## S

### `Seek`

```

    void Seek(size_t pos, bool set = false) {
        if (set) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `set`

```

export int MunmapFile(u8 *&data_ptr, size_t &data_len, size_t offset_diff = 0) {
    if (data_ptr != nullptr) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `size_t`

```
                    u8 *&data_ptr,
                    size_t &data_len,
                    int advice = (MADV_RANDOM
```

[↑ Back to docs](mmap_cppm_docs.md)

### `sizeof`

```
        val = *(u64 *)(data_ptr_ + idx_);
        idx_ += sizeof(u64);
    }
```

[↑ Back to docs](mmap_cppm_docs.md)

### `std`

```
#include <sys/mman.h>
#include <unistd.h>

```

[↑ Back to docs](mmap_cppm_docs.md)

### `string`

```

export int MmapFile(const std::string &fp,
                    u8 *&data_ptr,
```

[↑ Back to docs](mmap_cppm_docs.md)

### `struct`

```

export struct MmapReader {
    MmapReader(const std::string &filename, size_t offset = 0, size_t len = size_t(-1), int advice = MADV_SEQUENTIAL) {
```

[↑ Back to docs](mmap_cppm_docs.md)

### `sys`

```
#include <fcntl.h>
#include <sys/mman.h>
#include <unistd.h>
```

[↑ Back to docs](mmap_cppm_docs.md)


## T

### `Tell`

```

    size_t Tell() { return idx_; }

```

[↑ Back to docs](mmap_cppm_docs.md)

### `tmpd`

```
    int f = open(fp.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    if (tmpd == MAP_FAILED)
```

[↑ Back to docs](mmap_cppm_docs.md)


## U

### `UnrecoverableError`

```
        if (rc < 0) {
            UnrecoverableError(fmt::format("MmapPartFile failed, path: {}", filename));
        }
```

[↑ Back to docs](mmap_cppm_docs.md)

### `u32`

```

    void ReadU32(u32 &val) {
        val = *(u32 *)(data_ptr_ + idx_);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `u64`

```

    void ReadU64(u64 &val) {
        val = *(u64 *)(data_ptr_ + idx_);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `unistd`

```
#include <sys/mman.h>
#include <unistd.h>

```

[↑ Back to docs](mmap_cppm_docs.md)

### `using`

```

using namespace infinity;
namespace fs = std::filesystem;
```

[↑ Back to docs](mmap_cppm_docs.md)


## V

### `val`

```

    void ReadU64(u64 &val) {
        val = *(u64 *)(data_ptr_ + idx_);
```

[↑ Back to docs](mmap_cppm_docs.md)

### `void`

```
    int f = open(fp.c_str(), O_RDONLY);
    void *tmpd = mmap(NULL, len_f, PROT_READ, MAP_SHARED, f, 0);
    if (tmpd == MAP_FAILED)
```

[↑ Back to docs](mmap_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
