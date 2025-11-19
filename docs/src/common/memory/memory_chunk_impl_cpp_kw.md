# Keywords Index: memory_chunk_impl.cpp

**Source:** `src/common/memory/memory_chunk_impl.cpp`
**Total Keywords:** 57

---


## A

### `Allocate`

```

void *MemoryChunk::Allocate(size_t num_bytes) {
    if (size_ - pos_ < num_bytes) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `alloc_size`

```
MemoryChunk *ChunkAllocator::Allocate(size_t num_bytes) {
    u32 alloc_size = num_bytes + sizeof(ChainedMemoryChunk);
    if (alloc_size <= chunk_siz...
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `allocated_chunk`

```
    } else {
        const auto allocated_chunk = static_cast<void *>(new char[alloc_size]);
        if (!allocated_chunk) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `auto`

```
    } else {
        const auto allocated_chunk = static_cast<void *>(new char[alloc_size]);
        if (!allocated_chunk) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `avoid`

```
    if (current_chunk_ == nullptr) {
        // skip useless reset to avoid cache-miss
        return total_bytes;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## C

### `ChainedMemoryChunk`

```
MemoryChunk *ChunkAllocator::Allocate(size_t num_bytes) {
    u32 alloc_size = num_bytes + sizeof(ChainedMemoryChunk);
    if (alloc_size <= chunk_siz...
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `ChunkAllocator`

```

MemoryChunk *ChunkAllocator::Allocate(size_t num_bytes) {
    u32 alloc_size = num_bytes + sizeof(ChainedMemoryChunk);
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `Clear`

```

void ChunkAllocator::Clear() {
    ChainedMemoryChunk *pChunk = chunk_header_;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `cache`

```
    if (current_chunk_ == nullptr) {
        // skip useless reset to avoid cache-miss
        return total_bytes;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `char`

```
    }
    void *ptr = (void *)((char *)(this) + pos_);
    pos_ += num_bytes;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `chunk`

```
module infinity_core:memory_chunk.impl;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `chunk_header_`

```

    ChainedMemoryChunk *next_chunk = current_chunk_ ? current_chunk_->Next() : chunk_header_;
    if (next_chunk && alloc_size <= chunk_size_) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `chunk_size_`

```
    u32 alloc_size = num_bytes + sizeof(ChainedMemoryChunk);
    if (alloc_size <= chunk_size_) {
        alloc_size = chunk_size_;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `const`

```
    } else {
        const auto allocated_chunk = static_cast<void *>(new char[alloc_size]);
        if (!allocated_chunk) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `current_chunk_`

```

    ChainedMemoryChunk *next_chunk = current_chunk_ ? current_chunk_->Next() : chunk_header_;
    if (next_chunk && alloc_size <= chunk_size_) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## D

### `delete`

```
        pChunk = pChunk2->Next();
        delete[] (char *)pChunk2;
    }
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## E

### `else`

```
        current_chunk_ = next_chunk;
    } else {
        const auto allocated_chunk = static_cast<void *>(new char[alloc_size]);
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## F

### `for`

```
    }
    for (ChainedMemoryChunk *chunk = chunk_header_; chunk;) {
        if (chunk->GetTotalBytes() <= chunk_size_) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## G

### `GetTotalBytes`

```
    }
    used_bytes_ += current_chunk_->GetTotalBytes();
    return current_chunk_;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## I

### `impl`

```
module infinity_core:memory_chunk.impl;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `import`

```

import :memory_chunk;
import :infinity_type;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:memory_chunk.impl;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:memory_chunk.impl;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `infinity_type`

```
import :memory_chunk;
import :infinity_type;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## M

### `MemoryChunk`

```

void *MemoryChunk::Allocate(size_t num_bytes) {
    if (size_ - pos_ < num_bytes) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `memory_chunk`

```
module infinity_core:memory_chunk.impl;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `miss`

```
    if (current_chunk_ == nullptr) {
        // skip useless reset to avoid cache-miss
        return total_bytes;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `module`

```
module infinity_core:memory_chunk.impl;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## N

### `Next`

```

    ChainedMemoryChunk *next_chunk = current_chunk_ ? current_chunk_->Next() : chunk_header_;
    if (next_chunk && alloc_size <= chunk_size_) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `new`

```
    } else {
        const auto allocated_chunk = static_cast<void *>(new char[alloc_size]);
        if (!allocated_chunk) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `next_chunk`

```

    ChainedMemoryChunk *next_chunk = current_chunk_ ? current_chunk_->Next() : chunk_header_;
    if (next_chunk && alloc_size <= chunk_size_) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `nullptr`

```
    if (size_ - pos_ < num_bytes) {
        return nullptr;
    }
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `num_bytes`

```

void *MemoryChunk::Allocate(size_t num_bytes) {
    if (size_ - pos_ < num_bytes) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## P

### `Prev`

```
                if (current_chunk_->Next()) {
                    current_chunk_->Next()->Prev() = next_chunk;
                }
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `pos_`

```
void *MemoryChunk::Allocate(size_t num_bytes) {
    if (size_ - pos_ < num_bytes) {
        return nullptr;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `prev_chunk`

```
        } else {
            ChainedMemoryChunk *prev_chunk = chunk->Prev();
            ChainedMemoryChunk *next_chunk = chunk->Next();
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `ptr`

```
    if (size_ - pos_ < num_bytes) {
        return nullptr;
    }
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## R

### `Release`

```

size_t ChunkAllocator::Release() {
    ChainedMemoryChunk *pChunk = chunk_header_;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `Reset`

```

size_t ChunkAllocator::Reset() {
    size_t total_bytes = total_bytes_;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `reset`

```
    if (current_chunk_ == nullptr) {
        // skip useless reset to avoid cache-miss
        return total_bytes;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `return`

```
    if (size_ - pos_ < num_bytes) {
        return nullptr;
    }
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## S

### `size_`

```

void *MemoryChunk::Allocate(size_t num_bytes) {
    if (size_ - pos_ < num_bytes) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `size_t`

```

void *MemoryChunk::Allocate(size_t num_bytes) {
    if (size_ - pos_ < num_bytes) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `sizeof`

```
MemoryChunk *ChunkAllocator::Allocate(size_t num_bytes) {
    u32 alloc_size = num_bytes + sizeof(ChainedMemoryChunk);
    if (alloc_size <= chunk_siz...
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `skip`

```
    if (current_chunk_ == nullptr) {
        // skip useless reset to avoid cache-miss
        return total_bytes;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `static_cast`

```
    } else {
        const auto allocated_chunk = static_cast<void *>(new char[alloc_size]);
        if (!allocated_chunk) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## T

### `this`

```
    }
    void *ptr = (void *)((char *)(this) + pos_);
    pos_ += num_bytes;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `total_bytes`

```
        }
        total_bytes_ += alloc_size;
        if (!chunk_header_) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `total_bytes_`

```
        }
        total_bytes_ += alloc_size;
        if (!chunk_header_) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## U

### `u32`

```
MemoryChunk *ChunkAllocator::Allocate(size_t num_bytes) {
    u32 alloc_size = num_bytes + sizeof(ChainedMemoryChunk);
    if (alloc_size <= chunk_siz...
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `used_bytes_`

```
    }
    used_bytes_ += current_chunk_->GetTotalBytes();
    return current_chunk_;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)

### `useless`

```
    if (current_chunk_ == nullptr) {
        // skip useless reset to avoid cache-miss
        return total_bytes;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## V

### `void`

```

void *MemoryChunk::Allocate(size_t num_bytes) {
    if (size_ - pos_ < num_bytes) {
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


## W

### `while`

```
    ChainedMemoryChunk *pChunk2 = nullptr;
    while (pChunk) {
        pChunk2 = pChunk;
```

[↑ Back to docs](memory_chunk_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
