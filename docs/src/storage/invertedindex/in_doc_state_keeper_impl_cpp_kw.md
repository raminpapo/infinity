# Keywords Index: in_doc_state_keeper_impl.cpp

**Source:** `src/storage/invertedindex/in_doc_state_keeper_impl.cpp`
**Total Keywords:** 49

---


## B

### `ByteSlice`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `ByteSliceList`

```

void InDocStateKeeper::MoveToSegment(ByteSliceList *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionLis...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `back`

```
void InDocStateKeeper::MoveToDoc(ttf_t current_ttf) {
    PositionListDecoder *decoder = pos_decoders_.back();
    decoder->SkipTo(current_ttf, state_...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `byte_slice`

```
import :in_doc_state_keeper;
import :byte_slice;
import :in_doc_pos_state;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## C

### `const`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `current_ttf`

```

void InDocStateKeeper::MoveToDoc(ttf_t current_ttf) {
    PositionListDecoder *decoder = pos_decoders_.back();
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## D

### `decoder`

```
import :in_doc_pos_state;
import :position_list_decoder;
import :posting_decoder;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `delete`

```
    for (size_t i = 0; i < pos_decoders_.size(); ++i) {
        delete pos_decoders_[i];
    }
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## F

### `for`

```
import :index_defines;
import :posting_list_format;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## I

### `InDocPositionState`

```
namespace infinity {
InDocStateKeeper::InDocStateKeeper(InDocPositionState *state) : state_(state) {}

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `InDocStateKeeper`

```
namespace infinity {
InDocStateKeeper::InDocStateKeeper(InDocPositionState *state) : state_(state) {}

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `InMemPositionListDecoder`

```

void InDocStateKeeper::MoveToSegment(InMemPositionListDecoder *decoder) {
    pos_decoders_.push_back(decoder);
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `Init`

```
    pos_decoders_.push_back(decoder);
    decoder->Init(pos_list, total_tf, pos_list_begin, state_);
    state_->SetPositionListDecoder(decoder);
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `impl`

```
module infinity_core:in_doc_state_keeper.impl;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `import`

```

import :in_doc_state_keeper;
import :byte_slice;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `in_doc_pos_state`

```
import :byte_slice;
import :in_doc_pos_state;
import :position_list_decoder;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `in_doc_state_keeper`

```
module infinity_core:in_doc_state_keeper.impl;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `index_defines`

```
import :inmem_position_list_decoder;
import :index_defines;
import :posting_list_format;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:in_doc_state_keeper.impl;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:in_doc_state_keeper.impl;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `inmem_position_list_decoder`

```
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
import :index_defines;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `inmem_posting_decoder`

```
import :posting_decoder;
import :inmem_posting_decoder;
import :inmem_position_list_decoder;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## M

### `MoveToDoc`

```

void InDocStateKeeper::MoveToDoc(ttf_t current_ttf) {
    PositionListDecoder *decoder = pos_decoders_.back();
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `MoveToSegment`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `module`

```
module infinity_core:in_doc_state_keeper.impl;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {
InDocStateKeeper::InDocStateKeeper(InDocPositionState *state) : state_(state) {}
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `new`

```
void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDeco...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## O

### `option`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## P

### `PositionListDecoder`

```
void InDocStateKeeper::MoveToDoc(ttf_t current_ttf) {
    PositionListDecoder *decoder = pos_decoders_.back();
    decoder->SkipTo(current_ttf, state_...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `PostingFormatOption`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `pos_decoders_`

```
InDocStateKeeper::~InDocStateKeeper() {
    for (size_t i = 0; i < pos_decoders_.size(); ++i) {
        delete pos_decoders_[i];
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `pos_list`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `pos_list_begin`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `position_list_decoder`

```
import :in_doc_pos_state;
import :position_list_decoder;
import :posting_decoder;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `posting_decoder`

```
import :position_list_decoder;
import :posting_decoder;
import :inmem_posting_decoder;
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `posting_list_format`

```
import :index_defines;
import :posting_list_format;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `push_back`

```
    PositionListDecoder *decoder = new PositionListDecoder(option);
    pos_decoders_.push_back(decoder);
    decoder->Init(pos_list, total_tf, pos_li...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## S

### `SetPositionListDecoder`

```
    decoder->Init(pos_list, total_tf, pos_list_begin, state_);
    state_->SetPositionListDecoder(decoder);
}
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `SkipTo`

```
    PositionListDecoder *decoder = pos_decoders_.back();
    decoder->SkipTo(current_ttf, state_);
}
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `size`

```
InDocStateKeeper::~InDocStateKeeper() {
    for (size_t i = 0; i < pos_decoders_.size(); ++i) {
        delete pos_decoders_[i];
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `size_t`

```
InDocStateKeeper::~InDocStateKeeper() {
    for (size_t i = 0; i < pos_decoders_.size(); ++i) {
        delete pos_decoders_[i];
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `state`

```
module infinity_core:in_doc_state_keeper.impl;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `state_`

```
module infinity_core:in_doc_state_keeper.impl;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## T

### `tf_t`

```

void InDocStateKeeper::MoveToDoc(ttf_t current_ttf) {
    PositionListDecoder *decoder = pos_decoders_.back();
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `total_tf`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)

### `ttf_t`

```

void InDocStateKeeper::MoveToDoc(ttf_t current_ttf) {
    PositionListDecoder *decoder = pos_decoders_.back();
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## U

### `u32`

```

void InDocStateKeeper::MoveToSegment(ByteSlice *pos_list, tf_t total_tf, u32 pos_list_begin, const PostingFormatOption &option) {
    PositionListDec...
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


## V

### `void`

```

void InDocStateKeeper::MoveToDoc(ttf_t current_ttf) {
    PositionListDecoder *decoder = pos_decoders_.back();
```

[↑ Back to docs](in_doc_state_keeper_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
