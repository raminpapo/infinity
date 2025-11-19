# Keywords Index: in_doc_pos_iterator_impl.cpp

**Source:** `src/storage/invertedindex/in_doc_pos_iterator_impl.cpp`
**Total Keywords:** 60

---


## A

### `allowed`

```
    if (current_pos_ != i64(-1) && (i64)pos <= current_pos_) {
        // seek backwards is disallowed, while seek to current position or forward is a...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## B

### `backwards`

```
    if (current_pos_ != i64(-1) && (i64)pos <= current_pos_) {
        // seek backwards is disallowed, while seek to current position or forward is a...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `bool`

```

    bool need_unpack = pos_decoder->LocateRecord(&state, total_pos_count_);
    offset_in_record_ = pos_decoder->GetOffsetInRecord();
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## C

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `const`

```
namespace infinity {
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffe...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `current`

```
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_i...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `current_field_id_`

```
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_in_doc_(-1), pos_count_in_buffer_(0), offset_in_record_(0), total_pos_count_(0),
     ...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `current_pos_`

```
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_i...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## D

### `DecodeRecord`

```
            PositionListDecoder *pos_decoder = state_.GetPositionListDecoder();
            pos_count_in_buffer_ = pos_decoder->DecodeRecord(pos_buffe...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `disallowed`

```
    if (current_pos_ != i64(-1) && (i64)pos <= current_pos_) {
        // seek backwards is disallowed, while seek to current position or forward is a...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## E

### `else`

```
        pos_count_in_buffer_ = 0;
    } else {
        visited_pos_in_buffer_ = offset_in_record_ - 1;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## F

### `forward`

```
    if (current_pos_ != i64(-1) && (i64)pos <= current_pos_) {
        // seek backwards is disallowed, while seek to current position or forward is a...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## G

### `GetOffsetInRecord`

```
    bool need_unpack = pos_decoder->LocateRecord(&state, total_pos_count_);
    offset_in_record_ = pos_decoder->GetOffsetInRecord();

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `GetPositionListDecoder`

```
void InDocPositionIterator::Init(const InDocPositionState &state) {
    PositionListDecoder *pos_decoder = state.GetPositionListDecoder();

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## I

### `INVALID_POSITION`

```
void InDocPositionIterator::SeekPosition(pos_t pos, pos_t &result) {
    assert(pos != INVALID_POSITION && pos >= 0);
    if (current_pos_ != i64(-1) ...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `InDocPositionIterator`

```
namespace infinity {
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffe...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `InDocPositionState`

```

void InDocPositionIterator::Init(const InDocPositionState &state) {
    PositionListDecoder *pos_decoder = state.GetPositionListDecoder();
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `Init`

```

void InDocPositionIterator::Init(const InDocPositionState &state) {
    PositionListDecoder *pos_decoder = state.GetPositionListDecoder();
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `i32`

```
    while ((i64)pos > current_pos_) {
        if (++visited_pos_in_doc_ > (i32)total_pos_count_) {
            result = INVALID_POSITION;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `i64`

```
    assert(pos != INVALID_POSITION && pos >= 0);
    if (current_pos_ != i64(-1) && (i64)pos <= current_pos_) {
        // seek backwards is disallowe...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `impl`

```

module infinity_core:in_doc_pos_iterator.impl;

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `import`

```

import :in_doc_pos_iterator;
import :index_defines;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `in_doc_pos_iterator`

```

module infinity_core:in_doc_pos_iterator.impl;

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `in_doc_pos_state`

```
import :index_defines;
import :in_doc_pos_state;
import :position_list_format_option;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `index_defines`

```
import :in_doc_pos_iterator;
import :index_defines;
import :in_doc_pos_state;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:in_doc_pos_iterator.impl;

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:in_doc_pos_iterator.impl;

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## L

### `LocateRecord`

```

    bool need_unpack = pos_decoder->LocateRecord(&state, total_pos_count_);
    offset_in_record_ = pos_decoder->GetOffsetInRecord();
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## M

### `MAX_POS_PER_RECORD`

```
            PositionListDecoder *pos_decoder = state_.GetPositionListDecoder();
            pos_count_in_buffer_ = pos_decoder->DecodeRecord(pos_buffe...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `need_unpack`

```

    bool need_unpack = pos_decoder->LocateRecord(&state, total_pos_count_);
    offset_in_record_ = pos_decoder->GetOffsetInRecord();
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## O

### `offset_in_record_`

```
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_i...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `option`

```
import :in_doc_pos_state;
import :position_list_format_option;
import :position_list_decoder;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `option_`

```
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_in_doc_(-1), pos_count_in_buffer_(0), offset_in_record_(0), total_pos_count_(0),
     ...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## P

### `PositionListDecoder`

```
void InDocPositionIterator::Init(const InDocPositionState &state) {
    PositionListDecoder *pos_decoder = state.GetPositionListDecoder();

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `PositionListFormatOption`

```
namespace infinity {
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffe...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `pos`

```

module infinity_core:in_doc_pos_iterator.impl;

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `pos_buffer_`

```
        visited_pos_in_buffer_ = offset_in_record_ - 1;
        pos_buffer_[visited_pos_in_buffer_ + 1] += 1;
    }
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `pos_count_in_buffer_`

```
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_i...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `pos_decoder`

```
void InDocPositionIterator::Init(const InDocPositionState &state) {
    PositionListDecoder *pos_decoder = state.GetPositionListDecoder();

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `pos_t`

```

void InDocPositionIterator::SeekPosition(pos_t pos, pos_t &result) {
    assert(pos != INVALID_POSITION && pos >= 0);
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `position`

```
import :in_doc_pos_state;
import :position_list_format_option;
import :position_list_decoder;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `position_list_decoder`

```
import :position_list_format_option;
import :position_list_decoder;

```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `position_list_format_option`

```
import :in_doc_pos_state;
import :position_list_format_option;
import :position_list_decoder;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## R

### `result`

```

void InDocPositionIterator::SeekPosition(pos_t pos, pos_t &result) {
    assert(pos != INVALID_POSITION && pos >= 0);
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `return`

```
        result = (pos_t)current_pos_;
        return;
    }
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## S

### `SeekPosition`

```

void InDocPositionIterator::SeekPosition(pos_t pos, pos_t &result) {
    assert(pos != INVALID_POSITION && pos >= 0);
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `SetNeedReopen`

```
    if (state_.GetPositionListDecoder() != pos_decoder) {
        pos_decoder->SetNeedReopen(true);
    }
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `seek`

```
    if (current_pos_ != i64(-1) && (i64)pos <= current_pos_) {
        // seek backwards is disallowed, while seek to current position or forward is a...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `state`

```
import :index_defines;
import :in_doc_pos_state;
import :position_list_format_option;
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `state_`

```
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_in_doc_(-1), pos_count_in_buffer_(0), offset_in_record_(0), total_pos_count_(0),
     ...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## T

### `total_pos_count_`

```
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_i...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `true`

```
    if (state_.GetPositionListDecoder() != pos_decoder) {
        pos_decoder->SetNeedReopen(true);
    }
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## V

### `visited_pos_in_buffer_`

```
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_i...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `visited_pos_in_doc_`

```
InDocPositionIterator::InDocPositionIterator(const PositionListFormatOption &option)
    : current_pos_(-1), visited_pos_in_buffer_(-1), visited_pos_i...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)

### `void`

```

void InDocPositionIterator::Init(const InDocPositionState &state) {
    PositionListDecoder *pos_decoder = state.GetPositionListDecoder();
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


## W

### `while`

```
    if (current_pos_ != i64(-1) && (i64)pos <= current_pos_) {
        // seek backwards is disallowed, while seek to current position or forward is a...
```

[↑ Back to docs](in_doc_pos_iterator_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
