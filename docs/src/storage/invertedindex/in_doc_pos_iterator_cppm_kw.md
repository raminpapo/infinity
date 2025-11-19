# Keywords Index: in_doc_pos_iterator.cppm

**Source:** `src/storage/invertedindex/in_doc_pos_iterator.cppm`
**Total Keywords:** 39

---


## C

### `class`

```
namespace infinity {
export class InDocPositionIterator {
public:
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `const`

```
public:
    InDocPositionIterator(const PositionListFormatOption &option);

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `current_field_id_`

```
    u32 total_pos_count_;
    u32 current_field_id_;
    PositionListFormatOption option_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `current_pos_`

```
    pos_t pos_buffer_[MAX_POS_PER_RECORD];
    i64 current_pos_;
    i32 visited_pos_in_buffer_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## E

### `export`

```
export module infinity_core:in_doc_pos_iterator;

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## I

### `InDocPositionIterator`

```
namespace infinity {
export class InDocPositionIterator {
public:
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `InDocPositionState`

```

    void Init(const InDocPositionState &state);

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `Init`

```

    void Init(const InDocPositionState &state);

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `i32`

```
    i64 current_pos_;
    i32 visited_pos_in_buffer_;
    i32 visited_pos_in_doc_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `i64`

```
    pos_t pos_buffer_[MAX_POS_PER_RECORD];
    i64 current_pos_;
    i32 visited_pos_in_buffer_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `import`

```

import :in_doc_pos_state;
import :position_list_format_option;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `in_doc_pos_iterator`

```
export module infinity_core:in_doc_pos_iterator;

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `in_doc_pos_state`

```

import :in_doc_pos_state;
import :position_list_format_option;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `index_defines`

```
import :position_list_format_option;
import :index_defines;

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `infinity`

```
export module infinity_core:in_doc_pos_iterator;

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:in_doc_pos_iterator;

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## M

### `MAX_POS_PER_RECORD`

```
private:
    pos_t pos_buffer_[MAX_POS_PER_RECORD];
    i64 current_pos_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `module`

```
export module infinity_core:in_doc_pos_iterator;

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class InDocPositionIterator {
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## O

### `offset_in_record_`

```
    i32 pos_count_in_buffer_;
    u32 offset_in_record_;
    u32 total_pos_count_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `option`

```
import :in_doc_pos_state;
import :position_list_format_option;
import :index_defines;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `option_`

```
    u32 current_field_id_;
    PositionListFormatOption option_;
    InDocPositionState state_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## P

### `PositionListFormatOption`

```
public:
    InDocPositionIterator(const PositionListFormatOption &option);

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `pos`

```
export module infinity_core:in_doc_pos_iterator;

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `pos_buffer_`

```
private:
    pos_t pos_buffer_[MAX_POS_PER_RECORD];
    i64 current_pos_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `pos_count_in_buffer_`

```
    i32 visited_pos_in_doc_;
    i32 pos_count_in_buffer_;
    u32 offset_in_record_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `pos_t`

```

    void SeekPosition(pos_t pos, pos_t &result);

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `position_list_format_option`

```
import :in_doc_pos_state;
import :position_list_format_option;
import :index_defines;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `private`

```

private:
    pos_t pos_buffer_[MAX_POS_PER_RECORD];
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `public`

```
export class InDocPositionIterator {
public:
    InDocPositionIterator(const PositionListFormatOption &option);
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## R

### `result`

```

    void SeekPosition(pos_t pos, pos_t &result);

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## S

### `SeekPosition`

```

    void SeekPosition(pos_t pos, pos_t &result);

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `state`

```

import :in_doc_pos_state;
import :position_list_format_option;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `state_`

```
    PositionListFormatOption option_;
    InDocPositionState state_;
};
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## T

### `total_pos_count_`

```
    u32 offset_in_record_;
    u32 total_pos_count_;
    u32 current_field_id_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## U

### `u32`

```
    i32 pos_count_in_buffer_;
    u32 offset_in_record_;
    u32 total_pos_count_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


## V

### `visited_pos_in_buffer_`

```
    i64 current_pos_;
    i32 visited_pos_in_buffer_;
    i32 visited_pos_in_doc_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `visited_pos_in_doc_`

```
    i32 visited_pos_in_buffer_;
    i32 visited_pos_in_doc_;
    i32 pos_count_in_buffer_;
```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)

### `void`

```

    void Init(const InDocPositionState &state);

```

[↑ Back to docs](in_doc_pos_iterator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
