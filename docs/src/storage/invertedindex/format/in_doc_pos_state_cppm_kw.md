# Keywords Index: in_doc_pos_state.cppm

**Source:** `src/storage/invertedindex/format/in_doc_pos_state.cppm`
**Total Keywords:** 54

---


## C

### `class`

```

class PositionListDecoder;
export class InDocPositionState {
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `const`

```
public:
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## D

### `default`

```
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_position_count_(0), option_(option) {}
    virtual ~InDocPositionState...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## E

### `export`

```
export module infinity_core:in_doc_pos_state;

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## G

### `GetOffsetInRecord`

```

    i32 GetOffsetInRecord() const { return offset_in_record_; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `GetPositionListDecoder`

```

    PositionListDecoder *GetPositionListDecoder() const { return pos_decoder_; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `GetRecordOffset`

```

    i32 GetRecordOffset() const { return record_offset_; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `GetRowID`

```

    RowID GetRowID() const { return row_id_; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `GetSeekedDocCount`

```

    u32 GetSeekedDocCount() const { return seeked_doc_count_; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `GetTermFreq`

```

    tf_t GetTermFreq();

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `GetTotalPosCount`

```

    u32 GetTotalPosCount() const { return total_position_count_; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## I

### `InDocPositionState`

```
class PositionListDecoder;
export class InDocPositionState {
public:
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `i32`

```

    void SetRecordOffset(i32 record_offset) { record_offset_ = record_offset; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `import`

```

import :position_list_format_option;
import :index_defines;
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `in_doc_pos_state`

```
export module infinity_core:in_doc_pos_state;

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `index_defines`

```
import :position_list_format_option;
import :index_defines;

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `infinity`

```
export module infinity_core:in_doc_pos_state;

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:in_doc_pos_state;

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## M

### `module`

```
export module infinity_core:in_doc_pos_state;

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `nullptr`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## O

### `offset_in_record`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `offset_in_record_`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `option`

```

import :position_list_format_option;
import :index_defines;
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `option_`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## P

### `PositionListDecoder`

```

class PositionListDecoder;
export class InDocPositionState {
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `PositionListFormatOption`

```
public:
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `pos_decoder`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `pos_decoder_`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `position_list_format_option`

```

import :position_list_format_option;
import :index_defines;
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `public`

```
export class InDocPositionState {
public:
    InDocPositionState(const PositionListFormatOption &option)
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## R

### `RowID`

```

    void SetRowID(RowID row_id) { row_id_ = row_id; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `record_offset`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `record_offset_`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `return`

```

    RowID GetRowID() const { return row_id_; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `row_id`

```

    void SetRowID(RowID row_id) { row_id_ = row_id; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `row_id_`

```

    void SetRowID(RowID row_id) { row_id_ = row_id; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## S

### `SetOffsetInRecord`

```

    void SetOffsetInRecord(i32 offset_in_record) { offset_in_record_ = offset_in_record; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `SetPositionListDecoder`

```

    void SetPositionListDecoder(PositionListDecoder *pos_decoder);

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `SetRecordOffset`

```

    void SetRecordOffset(i32 record_offset) { record_offset_ = record_offset; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `SetRowID`

```

    void SetRowID(RowID row_id) { row_id_ = row_id; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `SetSeekedDocCount`

```

    void SetSeekedDocCount(u32 seeked_doc_count) { seeked_doc_count_ = seeked_doc_count; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `SetTermFreq`

```

    void SetTermFreq(tf_t tf) { tf_ = tf; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `SetTotalPosCount`

```

    void SetTotalPosCount(u32 total_position_count) { total_position_count_ = total_position_count; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `seeked_doc_count`

```

    void SetSeekedDocCount(u32 seeked_doc_count) { seeked_doc_count_ = seeked_doc_count; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `seeked_doc_count_`

```

    void SetSeekedDocCount(u32 seeked_doc_count) { seeked_doc_count_ = seeked_doc_count; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## T

### `tf_`

```

    void SetTermFreq(tf_t tf) { tf_ = tf; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `tf_t`

```

    void SetTermFreq(tf_t tf) { tf_ = tf; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `total_position_count`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `total_position_count_`

```
    InDocPositionState(const PositionListFormatOption &option)
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_positio...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## U

### `u32`

```

    void SetSeekedDocCount(u32 seeked_doc_count) { seeked_doc_count_ = seeked_doc_count; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


## V

### `virtual`

```
        : pos_decoder_(nullptr), record_offset_(0), offset_in_record_(0), total_position_count_(0), option_(option) {}
    virtual ~InDocPositionState...
```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)

### `void`

```

    void SetRowID(RowID row_id) { row_id_ = row_id; }

```

[↑ Back to docs](in_doc_pos_state_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
