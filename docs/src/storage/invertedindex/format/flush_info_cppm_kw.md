# Keywords Index: flush_info.cppm

**Source:** `src/storage/invertedindex/format/flush_info.cppm`
**Total Keywords:** 50

---


## A

### `atomic`

```

    std::atomic<u64> flush_info_{};
};
```

[↑ Back to docs](flush_info_cppm_docs.md)


## B

### `bool`

```

    bool IsValidPostingBuffer() const { return GET_BIT_VALUE(MASK_IS_VALID, OFFSET_IS_VALID); }
    void SetIsValidPostingBuffer(bool is_valid) {
```

[↑ Back to docs](flush_info_cppm_docs.md)


## C

### `class`

```

export class FlushInfo {
private:
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `const`

```

    FlushInfo(const FlushInfo &other) { flush_info_ = other.flush_info_.load(); }

```

[↑ Back to docs](flush_info_cppm_docs.md)


## D

### `default`

```

    ~FlushInfo() = default;

```

[↑ Back to docs](flush_info_cppm_docs.md)

### `define`

```
private:
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
#define GET_BIT_VALUE(mask, offset) (...
```

[↑ Back to docs](flush_info_cppm_docs.md)


## E

### `export`

```
export module infinity_core:flush_info;

```

[↑ Back to docs](flush_info_cppm_docs.md)


## F

### `FlushInfo`

```

export class FlushInfo {
private:
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `flush_count`

```
    u32 GetFlushCount() const { return GET_BIT_VALUE(MASK_FLUSH_COUNT, OFFSET_FLUSH_COUNT); }
    void SetFlushCount(u32 flush_count) { SET_BIT_VALUE(...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `flush_info`

```
export module infinity_core:flush_info;

```

[↑ Back to docs](flush_info_cppm_docs.md)

### `flush_info_`

```
private:
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
#define GET_BIT_VALUE(mask, offset) (...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `flush_length`

```
    u32 GetFlushLength() const { return GET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH); }
    void SetFlushLength(u32 flush_length) { SET_BIT_V...
```

[↑ Back to docs](flush_info_cppm_docs.md)


## G

### `GET_BIT_VALUE`

```
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
#define GET_BIT_VALUE(mask, offset) (flush_inf...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `GetFlushCount`

```
    void SetFlushLength(u32 flush_length) { SET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH, flush_length); }
    u32 GetFlushCount() const { ret...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `GetFlushLength`

```
    }
    u32 GetFlushLength() const { return GET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH); }
    void SetFlushLength(u32 flush_length) { SET...
```

[↑ Back to docs](flush_info_cppm_docs.md)


## I

### `IsValidPostingBuffer`

```

    bool IsValidPostingBuffer() const { return GET_BIT_VALUE(MASK_IS_VALID, OFFSET_IS_VALID); }
    void SetIsValidPostingBuffer(bool is_valid) {
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](flush_info_cppm_docs.md)

### `infinity`

```
export module infinity_core:flush_info;

```

[↑ Back to docs](flush_info_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:flush_info;

```

[↑ Back to docs](flush_info_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](flush_info_cppm_docs.md)

### `is_valid`

```
    bool IsValidPostingBuffer() const { return GET_BIT_VALUE(MASK_IS_VALID, OFFSET_IS_VALID); }
    void SetIsValidPostingBuffer(bool is_valid) {
    ...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `is_valid_posting_buffer`

```
    void SetIsValidPostingBuffer(bool is_valid) {
        u64 is_valid_posting_buffer = is_valid ? 1 : 0;
        SET_BIT_VALUE(MASK_IS_VALID, OFFSET_...
```

[↑ Back to docs](flush_info_cppm_docs.md)


## L

### `load`

```

    FlushInfo(const FlushInfo &other) { flush_info_ = other.flush_info_.load(); }

```

[↑ Back to docs](flush_info_cppm_docs.md)


## M

### `MASK_FLUSH_COUNT`

```
    void SetFlushLength(u32 flush_length) { SET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH, flush_length); }
    u32 GetFlushCount() const { ret...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `MASK_FLUSH_LENGTH`

```
    }
    u32 GetFlushLength() const { return GET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH); }
    void SetFlushLength(u32 flush_length) { SET...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `MASK_IS_VALID`

```

    bool IsValidPostingBuffer() const { return GET_BIT_VALUE(MASK_IS_VALID, OFFSET_IS_VALID); }
    void SetIsValidPostingBuffer(bool is_valid) {
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `mask`

```
private:
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
#define GET_BIT_VALUE(mask, offset) (...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `module`

```
export module infinity_core:flush_info;

```

[↑ Back to docs](flush_info_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](flush_info_cppm_docs.md)


## O

### `OFFSET_FLUSH_COUNT`

```
    void SetFlushLength(u32 flush_length) { SET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH, flush_length); }
    u32 GetFlushCount() const { ret...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `OFFSET_FLUSH_LENGTH`

```
    }
    u32 GetFlushLength() const { return GET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH); }
    void SetFlushLength(u32 flush_length) { SET...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `OFFSET_IS_VALID`

```

    bool IsValidPostingBuffer() const { return GET_BIT_VALUE(MASK_IS_VALID, OFFSET_IS_VALID); }
    void SetIsValidPostingBuffer(bool is_valid) {
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `offset`

```
private:
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
#define GET_BIT_VALUE(mask, offset) (...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `operator`

```

    FlushInfo &operator=(const FlushInfo &other) {
        if (this != &other) {
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `other`

```

    FlushInfo(const FlushInfo &other) { flush_info_ = other.flush_info_.load(); }

```

[↑ Back to docs](flush_info_cppm_docs.md)


## P

### `private`

```
export class FlushInfo {
private:
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `public`

```

public:
    FlushInfo() { Reset(); }
```

[↑ Back to docs](flush_info_cppm_docs.md)


## R

### `Reset`

```
public:
    FlushInfo() { Reset(); }

```

[↑ Back to docs](flush_info_cppm_docs.md)

### `return`

```
        }
        return *this;
    }
```

[↑ Back to docs](flush_info_cppm_docs.md)


## S

### `SET_BIT_VALUE`

```
private:
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
#define GET_BIT_VALUE(mask, offset) (...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `SetFlushCount`

```
    u32 GetFlushCount() const { return GET_BIT_VALUE(MASK_FLUSH_COUNT, OFFSET_FLUSH_COUNT); }
    void SetFlushCount(u32 flush_count) { SET_BIT_VALUE(...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `SetFlushLength`

```
    u32 GetFlushLength() const { return GET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH); }
    void SetFlushLength(u32 flush_length) { SET_BIT_V...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `SetIsValidPostingBuffer`

```
    bool IsValidPostingBuffer() const { return GET_BIT_VALUE(MASK_IS_VALID, OFFSET_IS_VALID); }
    void SetIsValidPostingBuffer(bool is_valid) {
    ...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `static`

```
public:
    static const u64 OFFSET_IS_VALID = 0;
    static const u64 OFFSET_FLUSH_LENGTH = 1;
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](flush_info_cppm_docs.md)


## T

### `this`

```
    FlushInfo &operator=(const FlushInfo &other) {
        if (this != &other) {
            flush_info_ = other.flush_info_.load();
```

[↑ Back to docs](flush_info_cppm_docs.md)


## U

### `u32`

```
    }
    u32 GetFlushLength() const { return GET_BIT_VALUE(MASK_FLUSH_LENGTH, OFFSET_FLUSH_LENGTH); }
    void SetFlushLength(u32 flush_length) { SET...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `u64`

```
private:
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
#define GET_BIT_VALUE(mask, offset) (...
```

[↑ Back to docs](flush_info_cppm_docs.md)


## V

### `value`

```
private:
#define SET_BIT_VALUE(mask, offset, value) flush_info_ = (flush_info_ & ~mask) | ((u64)value << offset)
#define GET_BIT_VALUE(mask, offset) (...
```

[↑ Back to docs](flush_info_cppm_docs.md)

### `void`

```
    bool IsValidPostingBuffer() const { return GET_BIT_VALUE(MASK_IS_VALID, OFFSET_IS_VALID); }
    void SetIsValidPostingBuffer(bool is_valid) {
    ...
```

[↑ Back to docs](flush_info_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
