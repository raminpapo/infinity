# Keywords Index: memory_chunk.cppm

**Source:** `src/common/memory/memory_chunk.cppm`
**Total Keywords:** 62

---


## A

### `Allocate`

```
public:
    void *Allocate(size_t num_bytes);

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `auto`

```
        }
        auto nDataBytes = size_ - holder_;
        auto p = (char *)(this) + holder_;
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## B

### `bool`

```

    bool IsInChunk(const void *ptr) const { return ptr >= (void *)this && ptr < (void *)((char *)this + pos_); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## C

### `ChainedMemoryChunk`

```

export class ChainedMemoryChunk : public MemoryChunk {
public:
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `ChunkAllocator`

```

export class ChunkAllocator {
public:
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `Clear`

```

    void Clear() {
        if (size_ <= holder_) {
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `char`

```

    bool IsInChunk(const void *ptr) const { return ptr >= (void *)this && ptr < (void *)((char *)this + pos_); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `chunk`

```
export module infinity_core:memory_chunk;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `chunk_header_`

```
    bool IsInChunk(const void *ptr) const {
        ChainedMemoryChunk *chunk = chunk_header_;
        while (chunk) {
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `chunk_size`

```
public:
    ChunkAllocator(size_t chunk_size) : chunk_size_(chunk_size), used_bytes_(0), total_bytes_(0) {}
    ~ChunkAllocator() { Release(); }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `chunk_size_`

```
public:
    ChunkAllocator(size_t chunk_size) : chunk_size_(chunk_size), used_bytes_(0), total_bytes_(0) {}
    ~ChunkAllocator() { Release(); }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `class`

```

export class MemoryChunk {
public:
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `const`

```

    bool IsInChunk(const void *ptr) const { return ptr >= (void *)this && ptr < (void *)((char *)this + pos_); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `current_chunk_`

```
    ChainedMemoryChunk *chunk_header_ = nullptr;
    ChainedMemoryChunk *current_chunk_ = nullptr;
    size_t chunk_size_;
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## E

### `export`

```
export module infinity_core:memory_chunk;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## F

### `false`

```
        }
        return false;
    }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## G

### `GetAvailableChunkSize`

```

    size_t GetAvailableChunkSize() const { return chunk_size_ - sizeof(ChainedMemoryChunk); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `GetChunkSize`

```

    size_t GetChunkSize() const { return chunk_size_; }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `GetFreeSize`

```

    size_t GetFreeSize() const { return size_ - pos_; }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `GetHolderSize`

```

    size_t GetHolderSize() const { return holder_; }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `GetPos`

```

    size_t GetPos() const { return pos_; }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `GetTotalBytes`

```

    size_t GetTotalBytes() const { return size_; }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `GetUsedBytes`

```

    size_t GetUsedBytes() const { return used_bytes_; }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `GetUsedSize`

```

    size_t GetUsedSize() const { return pos_ - holder_; }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## H

### `holder_`

```
    MemoryChunk(size_t num_size = 0) : size_(num_size) {
        pos_ = holder_ = sizeof(MemoryChunk);
        if (size_ < pos_) {
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## I

### `IsEmpty`

```

    bool IsEmpty() const { return (pos_ >= size_); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `IsInChunk`

```

    bool IsInChunk(const void *ptr) const { return ptr >= (void *)this && ptr < (void *)((char *)this + pos_); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `import`

```

import std.compat;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `infinity`

```
export module infinity_core:memory_chunk;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:memory_chunk;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `inline`

```
public:
    inline ChainedMemoryChunk *Next() const { return next_; }
    inline ChainedMemoryChunk *&Next() { return next_; }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## M

### `MemoryChunk`

```

export class MemoryChunk {
public:
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `memory_chunk`

```
export module infinity_core:memory_chunk;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `memset`

```
        auto p = (char *)(this) + holder_;
        std::memset(p, 0, nDataBytes);
    }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `module`

```
export module infinity_core:memory_chunk;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## N

### `Next`

```
public:
    inline ChainedMemoryChunk *Next() const { return next_; }
    inline ChainedMemoryChunk *&Next() { return next_; }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `next_`

```
public:
    ChainedMemoryChunk(size_t nSize) : MemoryChunk(nSize), next_(nullptr), prev_(nullptr) {
        pos_ = holder_ = sizeof(ChainedMemoryChunk...
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `nullptr`

```
public:
    ChainedMemoryChunk(size_t nSize) : MemoryChunk(nSize), next_(nullptr), prev_(nullptr) {
        pos_ = holder_ = sizeof(ChainedMemoryChunk...
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `num_bytes`

```
public:
    void *Allocate(size_t num_bytes);

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `num_size`

```
public:
    MemoryChunk(size_t num_size = 0) : size_(num_size) {
        pos_ = holder_ = sizeof(MemoryChunk);
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## P

### `Prev`

```

    inline ChainedMemoryChunk *Prev() const { return prev_; }
    inline ChainedMemoryChunk *&Prev() { return prev_; }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `pos_`

```
    MemoryChunk(size_t num_size = 0) : size_(num_size) {
        pos_ = holder_ = sizeof(MemoryChunk);
        if (size_ < pos_) {
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `prev_`

```
public:
    ChainedMemoryChunk(size_t nSize) : MemoryChunk(nSize), next_(nullptr), prev_(nullptr) {
        pos_ = holder_ = sizeof(ChainedMemoryChunk...
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `private`

```

private:
    ChainedMemoryChunk *next_;
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `protected`

```

protected:
    size_t size_;
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `ptr`

```

    bool IsInChunk(const void *ptr) const { return ptr >= (void *)this && ptr < (void *)((char *)this + pos_); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `public`

```
export class MemoryChunk {
public:
    MemoryChunk(size_t num_size = 0) : size_(num_size) {
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## R

### `Release`

```
    ChunkAllocator(size_t chunk_size) : chunk_size_(chunk_size), used_bytes_(0), total_bytes_(0) {}
    ~ChunkAllocator() { Release(); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `Reset`

```

    void Reset() { pos_ = holder_; }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `return`

```

    bool IsInChunk(const void *ptr) const { return ptr >= (void *)this && ptr < (void *)((char *)this + pos_); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## S

### `size_`

```
public:
    MemoryChunk(size_t num_size = 0) : size_(num_size) {
        pos_ = holder_ = sizeof(MemoryChunk);
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `size_t`

```
public:
    MemoryChunk(size_t num_size = 0) : size_(num_size) {
        pos_ = holder_ = sizeof(MemoryChunk);
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `sizeof`

```
    MemoryChunk(size_t num_size = 0) : size_(num_size) {
        pos_ = holder_ = sizeof(MemoryChunk);
        if (size_ < pos_) {
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## T

### `this`

```

    bool IsInChunk(const void *ptr) const { return ptr >= (void *)this && ptr < (void *)((char *)this + pos_); }

```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `total_bytes_`

```
public:
    ChunkAllocator(size_t chunk_size) : chunk_size_(chunk_size), used_bytes_(0), total_bytes_(0) {}
    ~ChunkAllocator() { Release(); }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)

### `true`

```
            if (chunk->IsInChunk(ptr)) {
                return true;
            }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## U

### `used_bytes_`

```
public:
    ChunkAllocator(size_t chunk_size) : chunk_size_(chunk_size), used_bytes_(0), total_bytes_(0) {}
    ~ChunkAllocator() { Release(); }
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## V

### `void`

```
public:
    void *Allocate(size_t num_bytes);

```

[↑ Back to docs](memory_chunk_cppm_docs.md)


## W

### `while`

```
        ChainedMemoryChunk *chunk = chunk_header_;
        while (chunk) {
            if (chunk->IsInChunk(ptr)) {
```

[↑ Back to docs](memory_chunk_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
