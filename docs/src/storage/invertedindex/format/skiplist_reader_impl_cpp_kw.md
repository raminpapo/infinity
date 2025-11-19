# Keywords Index: skiplist_reader_impl.cpp

**Source:** `src/storage/invertedindex/format/skiplist_reader_impl.cpp`
**Total Keywords:** 137

---


## A

### `assert`

```
            auto [status, ret] = LoadBuffer();
            //            assert(status == 0);
            if (!ret) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `auto`

```
        if (current_cursor >= num_in_buffer) {
            auto [status, ret] = LoadBuffer();
            //            assert(status == 0);
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## B

### `ByteSlice`

```

void SkipListReaderByteSlice::Load(const ByteSliceList *byte_slice_list, u32 start, u32 end) {
    if (start > byte_slice_list->GetTotalSize()) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `ByteSliceList`

```

void SkipListReaderByteSlice::Load(const ByteSliceList *byte_slice_list, u32 start, u32 end) {
    if (start > byte_slice_list->GetTotalSize()) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `block`

```
                // current segment is exhausted
                // skip current block
                ++skipped_item_count;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `block_max_tf_buffer_`

```
            if (has_block_max_) {
                current_block_max_tf_ = block_max_tf_buffer_[current_cursor];
                current_block_max_tf_p...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `block_max_tf_encoder`

```
        if (has_block_max_) {
            const Int32Encoder *block_max_tf_encoder = GetSkipListEncoder();
            u32 block_max_tf_num = block_ma...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `block_max_tf_num`

```
            const Int32Encoder *block_max_tf_encoder = GetSkipListEncoder();
            u32 block_max_tf_num = block_max_tf_encoder->Decode(block_max...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `block_max_tf_percentage_buffer_`

```
                current_block_max_tf_ = block_max_tf_buffer_[current_cursor];
                current_block_max_tf_percentage_ = block_max_tf_percenta...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `block_max_tf_percentage_num`

```
            if (tf_percentage_num != doc_num) {
                UnrecoverableError(fmt::format("SKipList decode error, doc_num = {} block_max_tf_perce...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `bool`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `break`

```
                ++skipped_item_count;
                break;
            }
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `byte_slice`

```
import :skiplist_reader;
import :byte_slice;
import :status;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `byte_slice_list`

```

void SkipListReaderByteSlice::Load(const ByteSliceList *byte_slice_list, u32 start, u32 end) {
    if (start > byte_slice_list->GetTotalSize()) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `byte_slice_reader_`

```
    end_ = end;
    byte_slice_reader_.Open(const_cast<ByteSliceList *>(byte_slice_list));
    byte_slice_reader_.Seek(start);
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## C

### `case`

```
    }
    // case for LoadBuffer() return (0, false)
    skipped_item_count_ = skipped_item_count;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `const`

```
    for (;; ++current_cursor) {
        const u32 local_prev_doc_id = current_doc_id;
        const u32 local_prev_offset = current_offset;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `const_cast`

```
    end_ = end;
    byte_slice_reader_.Open(const_cast<ByteSliceList *>(byte_slice_list));
    byte_slice_reader_.Seek(start);
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current`

```
bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
    ...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_block_max_tf_`

```
            if (has_block_max_) {
                current_block_max_tf_ = block_max_tf_buffer_[current_cursor];
                current_block_max_tf_p...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_block_max_tf_percentage_`

```
                current_block_max_tf_ = block_max_tf_buffer_[current_cursor];
                current_block_max_tf_percentage_ = block_max_tf_percenta...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_cursor`

```
    u32 current_ttf = current_ttf_;
    u32 current_cursor = current_cursor_;
    i32 skipped_item_count = skipped_item_count_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_cursor_`

```
    u32 current_ttf = current_ttf_;
    u32 current_cursor = current_cursor_;
    i32 skipped_item_count = skipped_item_count_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_doc_id`

```
bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
    ...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_doc_id_`

```
bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
    ...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_offset`

```
    u32 current_doc_id = current_doc_id_;
    u32 current_offset = current_offset_;
    u32 current_ttf = current_ttf_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_offset_`

```
    u32 current_doc_id = current_doc_id_;
    u32 current_offset = current_offset_;
    u32 current_ttf = current_ttf_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_ttf`

```
    u32 current_offset = current_offset_;
    u32 current_ttf = current_ttf_;
    u32 current_cursor = current_cursor_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `current_ttf_`

```
    u32 current_offset = current_offset_;
    u32 current_ttf = current_ttf_;
    u32 current_cursor = current_cursor_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## D

### `Decode`

```
        const Int32Encoder *doc_id_encoder = GetSkipListEncoder();
        u32 doc_num = doc_id_encoder->Decode(static_cast<u32 *>(doc_id_buffer_), SK...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `decode`

```
            if (ttf_num != doc_num) {
                UnrecoverableError(fmt::format("SKipList decode error, doc_num = {} ttf_num = {}", doc_num, ttf_...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `decode_count`

```

    size_t decode_count = SKIP_LIST_BUFFER_SIZE;
    if (flush_info.IsValidPostingBuffer() == false) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `delete`

```
SkipListReaderPostingByteSlice::~SkipListReaderPostingByteSlice() {
    delete skiplist_buffer_;
    skiplist_buffer_ = nullptr;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `delta`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `doc_id`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `doc_id_buffer_`

```
        }
        current_doc_id += doc_id_buffer_[current_cursor];
        current_offset += offset_buffer_[current_cursor];
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `doc_id_encoder`

```
    if (end < end_) {
        const Int32Encoder *doc_id_encoder = GetSkipListEncoder();
        u32 doc_num = doc_id_encoder->Decode(static_cast<u32 ...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `doc_num`

```
        const Int32Encoder *doc_id_encoder = GetSkipListEncoder();
        u32 doc_num = doc_id_encoder->Decode(static_cast<u32 *>(doc_id_buffer_), SK...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## E

### `end`

```

void SkipListReaderByteSlice::Load(const ByteSliceList *byte_slice_list, u32 start, u32 end) {
    if (start > byte_slice_list->GetTotalSize()) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `end_`

```
    start_ = start;
    end_ = end;
    byte_slice_reader_.Open(const_cast<ByteSliceList *>(byte_slice_list));
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `error`

```
            if (ttf_num != doc_num) {
                UnrecoverableError(fmt::format("SKipList decode error, doc_num = {} ttf_num = {}", doc_num, ttf_...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `exhausted`

```
            if (!ret) {
                // current segment is exhausted
                // skip current block
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## F

### `FlushInfo`

```
    size_t flush_count = skiplist_buffer_->GetTotalCount();
    FlushInfo flush_info = skiplist_buffer_->GetFlushInfo();

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `false`

```
    }
    // case for LoadBuffer() return (0, false)
    skipped_item_count_ = skipped_item_count;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `flush_count`

```
std::pair<int, bool> SkipListReaderPostingByteSlice::LoadBuffer() {
    size_t flush_count = skiplist_buffer_->GetTotalCount();
    FlushInfo flush_in...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `flush_info`

```
import :posting_field;
import :flush_info;
import :infinity_exception;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `fmt`

```
            if (ttf_num != doc_num) {
                UnrecoverableError(fmt::format("SKipList decode error, doc_num = {} ttf_num = {}", doc_num, ttf_...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `for`

```
    u32 num_in_buffer = num_in_buffer_;
    for (;; ++current_cursor) {
        const u32 local_prev_doc_id = current_doc_id;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `format`

```
            if (ttf_num != doc_num) {
                UnrecoverableError(fmt::format("SKipList decode error, doc_num = {} ttf_num = {}", doc_num, ttf_...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## G

### `GetFlushInfo`

```
    size_t flush_count = skiplist_buffer_->GetTotalCount();
    FlushInfo flush_info = skiplist_buffer_->GetFlushInfo();

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `GetLastKeyInBuffer`

```

u32 SkipListReader::GetLastKeyInBuffer() const {
    u32 last_key_in_buffer = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `GetLastValueInBuffer`

```

u32 SkipListReader::GetLastValueInBuffer() const {
    u32 last_value_in_buffer = current_offset_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `GetSkipListEncoder`

```
    if (end < end_) {
        const Int32Encoder *doc_id_encoder = GetSkipListEncoder();
        u32 doc_num = doc_id_encoder->Decode(static_cast<u32 ...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `GetTermPercentageEncoder`

```
            }
            const Int16Encoder *tf_percentage_encoder = GetTermPercentageEncoder();
            u32 tf_percentage_num = tf_percentage_en...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `GetTotalCount`

```
std::pair<int, bool> SkipListReaderPostingByteSlice::LoadBuffer() {
    size_t flush_count = skiplist_buffer_->GetTotalCount();
    FlushInfo flush_in...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `GetTotalSize`

```
void SkipListReaderByteSlice::Load(const ByteSliceList *byte_slice_list, u32 start, u32 end) {
    if (start > byte_slice_list->GetTotalSize()) {
    ...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `get`

```
            const Int32Encoder *tf_encoder = GetSkipListEncoder();
            u32 ttf_num = tf_encoder->Decode(ttf_buffer_.get(), SKIP_LIST_BUFFER_SI...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## H

### `has_block_max_`

```
            current_ttf_ = current_ttf;
            if (has_block_max_) {
                current_block_max_tf_ = block_max_tf_buffer_[current_cursor]...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `has_tf_list_`

```
        current_offset += offset_buffer_[current_cursor];
        if (has_tf_list_) {
            current_ttf += ttf_buffer_[current_cursor];
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## I

### `Int16Encoder`

```
            }
            const Int16Encoder *tf_percentage_encoder = GetTermPercentageEncoder();
            u32 tf_percentage_num = tf_percentage_en...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `Int32Encoder`

```
    if (end < end_) {
        const Int32Encoder *doc_id_encoder = GetSkipListEncoder();
        u32 doc_num = doc_id_encoder->Decode(static_cast<u32 ...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `IsValidPostingBuffer`

```
    size_t decode_count = SKIP_LIST_BUFFER_SIZE;
    if (flush_info.IsValidPostingBuffer() == false) {
        decode_count = flush_count;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `i32`

```
    u32 current_cursor = current_cursor_;
    i32 skipped_item_count = skipped_item_count_;
    u32 num_in_buffer = num_in_buffer_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `impl`

```
module infinity_core:skiplist_reader.impl;

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `import`

```

import :skiplist_reader;
import :byte_slice;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:skiplist_reader.impl;

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:skiplist_reader.impl;

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `infinity_exception`

```
import :flush_info;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `int`

```
            prev_ttf_ = local_prev_ttf;
            // point to next block
            current_cursor_ = current_cursor + 1;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## L

### `Load`

```
        if (current_cursor >= num_in_buffer) {
            auto [status, ret] = LoadBuffer();
            //            assert(status == 0);
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `LoadBuffer`

```
        if (current_cursor >= num_in_buffer) {
            auto [status, ret] = LoadBuffer();
            //            assert(status == 0);
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `last_key_in_buffer`

```
u32 SkipListReader::GetLastKeyInBuffer() const {
    u32 last_key_in_buffer = current_doc_id_;
    for (u32 current_cursor = current_cursor_; current_...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `last_value_in_buffer`

```
u32 SkipListReader::GetLastValueInBuffer() const {
    u32 last_value_in_buffer = current_offset_;
    for (u32 current_cursor = current_cursor_; curr...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `len_num`

```
            const Int32Encoder *offset_encoder = GetSkipListEncoder();
            u32 len_num = offset_encoder->Decode(static_cast<u32 *>(offset_buff...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `local_prev_doc_id`

```
    for (;; ++current_cursor) {
        const u32 local_prev_doc_id = current_doc_id;
        const u32 local_prev_offset = current_offset;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `local_prev_offset`

```
        const u32 local_prev_doc_id = current_doc_id;
        const u32 local_prev_offset = current_offset;
        const u32 local_prev_ttf = current...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `local_prev_ttf`

```
        const u32 local_prev_offset = current_offset;
        const u32 local_prev_ttf = current_ttf;
        if (current_cursor >= num_in_buffer) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## M

### `make_pair`

```

                return std::make_pair(-1, false);
            }
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `module`

```
module infinity_core:skiplist_reader.impl;

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `new`

```
void SkipListReaderPostingByteSlice::Load(const PostingByteSlice *posting_buffer) {
    PostingByteSlice *skiplist_buffer = new PostingByteSlice();
  ...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `next`

```
            prev_ttf_ = local_prev_ttf;
            // point to next block
            current_cursor_ = current_cursor + 1;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `nullptr`

```
    delete skiplist_buffer_;
    skiplist_buffer_ = nullptr;
}
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `num_in_buffer`

```
    i32 skipped_item_count = skipped_item_count_;
    u32 num_in_buffer = num_in_buffer_;
    for (;; ++current_cursor) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `num_in_buffer_`

```
    i32 skipped_item_count = skipped_item_count_;
    u32 num_in_buffer = num_in_buffer_;
    for (;; ++current_cursor) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## O

### `Open`

```
    end_ = end;
    byte_slice_reader_.Open(const_cast<ByteSliceList *>(byte_slice_list));
    byte_slice_reader_.Seek(start);
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `offset`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `offset_buffer_`

```
        current_doc_id += doc_id_buffer_[current_cursor];
        current_offset += offset_buffer_[current_cursor];
        if (has_tf_list_) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `offset_encoder`

```
        {
            const Int32Encoder *offset_encoder = GetSkipListEncoder();
            u32 len_num = offset_encoder->Decode(static_cast<u32 *>(o...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `offset_num`

```
            if (len_num != doc_num) {
                UnrecoverableError(fmt::format("SKipList decode error, doc_num = {} offset_num = {}", doc_num, l...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## P

### `PostingByteSlice`

```

SkipListReaderPostingByteSlice::~SkipListReaderPostingByteSlice() {
    delete skiplist_buffer_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `pair`

```

std::pair<int, bool> SkipListReaderByteSlice::LoadBuffer() {
    u32 end = byte_slice_reader_.Tell();
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `point`

```
            prev_ttf_ = local_prev_ttf;
            // point to next block
            current_cursor_ = current_cursor + 1;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `posting_buffer`

```

void SkipListReaderPostingByteSlice::Load(const PostingByteSlice *posting_buffer) {
    PostingByteSlice *skiplist_buffer = new PostingByteSlice();
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `posting_field`

```
import :status;
import :posting_field;
import :flush_info;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `prev_doc_id`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `prev_doc_id_`

```
            }
            prev_doc_id = prev_doc_id_ = local_prev_doc_id;
            offset = prev_offset_ = local_prev_offset;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `prev_offset_`

```
            prev_doc_id = prev_doc_id_ = local_prev_doc_id;
            offset = prev_offset_ = local_prev_offset;
            delta = offset_buffer_[...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `prev_ttf_`

```
            delta = offset_buffer_[current_cursor];
            prev_ttf_ = local_prev_ttf;
            // point to next block
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## Q

### `query_doc_id`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## R

### `ret`

```
        if (current_cursor >= num_in_buffer) {
            auto [status, ret] = LoadBuffer();
            //            assert(status == 0);
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `return`

```
            current_cursor_ = current_cursor + 1;
            return true;
        }
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## S

### `SKIP_LIST_BUFFER_SIZE`

```
        const Int32Encoder *doc_id_encoder = GetSkipListEncoder();
        u32 doc_num = doc_id_encoder->Decode(static_cast<u32 *>(doc_id_buffer_), SK...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `SKipList`

```
            if (ttf_num != doc_num) {
                UnrecoverableError(fmt::format("SKipList decode error, doc_num = {} ttf_num = {}", doc_num, ttf_...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `Seek`

```
    byte_slice_reader_.Open(const_cast<ByteSliceList *>(byte_slice_list));
    byte_slice_reader_.Seek(start);
}
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `SkipListReader`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `SkipListReaderByteSlice`

```

void SkipListReaderByteSlice::Load(const ByteSliceList *byte_slice_list, u32 start, u32 end) {
    if (start > byte_slice_list->GetTotalSize()) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `SkipListReaderPostingByteSlice`

```

SkipListReaderPostingByteSlice::~SkipListReaderPostingByteSlice() {
    delete skiplist_buffer_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `SkipTo`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `SnapShot`

```
    PostingByteSlice *skiplist_buffer = new PostingByteSlice();
    posting_buffer->SnapShot(skiplist_buffer);

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `segment`

```
            if (!ret) {
                // current segment is exhausted
                // skip current block
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `size_`

```
void SkipListReaderByteSlice::Load(ByteSlice *byte_slice, u32 start, u32 end) {
    if (start > byte_slice->size_) {
        UnrecoverableError("start...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `size_t`

```
std::pair<int, bool> SkipListReaderPostingByteSlice::LoadBuffer() {
    size_t flush_count = skiplist_buffer_->GetTotalCount();
    FlushInfo flush_in...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `skip`

```
module infinity_core:skiplist_reader.impl;

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `skiplist_buffer`

```
SkipListReaderPostingByteSlice::~SkipListReaderPostingByteSlice() {
    delete skiplist_buffer_;
    skiplist_buffer_ = nullptr;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `skiplist_buffer_`

```
SkipListReaderPostingByteSlice::~SkipListReaderPostingByteSlice() {
    delete skiplist_buffer_;
    skiplist_buffer_ = nullptr;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `skiplist_reader`

```
module infinity_core:skiplist_reader.impl;

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `skiplist_reader_`

```
    skiplist_buffer_ = skiplist_buffer;
    skiplist_reader_.Open(skiplist_buffer_);
}
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `skipped_item_count`

```
    u32 current_cursor = current_cursor_;
    i32 skipped_item_count = skipped_item_count_;
    u32 num_in_buffer = num_in_buffer_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `skipped_item_count_`

```
    u32 current_cursor = current_cursor_;
    i32 skipped_item_count = skipped_item_count_;
    u32 num_in_buffer = num_in_buffer_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `start`

```

void SkipListReaderByteSlice::Load(const ByteSliceList *byte_slice_list, u32 start, u32 end) {
    if (start > byte_slice_list->GetTotalSize()) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `start_`

```
    }
    start_ = start;
    end_ = end;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `static_cast`

```
        const Int32Encoder *doc_id_encoder = GetSkipListEncoder();
        u32 doc_num = doc_id_encoder->Decode(static_cast<u32 *>(doc_id_buffer_), SK...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `status`

```
import :byte_slice;
import :status;
import :posting_field;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `std`

```

std::pair<int, bool> SkipListReaderByteSlice::LoadBuffer() {
    u32 end = byte_slice_reader_.Tell();
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## T

### `Tell`

```
std::pair<int, bool> SkipListReaderByteSlice::LoadBuffer() {
    u32 end = byte_slice_reader_.Tell();
    if (end < end_) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `tf_encoder`

```
        if (has_tf_list_) {
            const Int32Encoder *tf_encoder = GetSkipListEncoder();
            u32 ttf_num = tf_encoder->Decode(ttf_buffer...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `tf_percentage_encoder`

```
            }
            const Int16Encoder *tf_percentage_encoder = GetTermPercentageEncoder();
            u32 tf_percentage_num = tf_percentage_en...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `tf_percentage_num`

```
            const Int16Encoder *tf_percentage_encoder = GetTermPercentageEncoder();
            u32 tf_percentage_num = tf_percentage_encoder->Decode(...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `true`

```
            current_cursor_ = current_cursor + 1;
            return true;
        }
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `ttf_buffer_`

```
        if (has_tf_list_) {
            current_ttf += ttf_buffer_[current_cursor];
        }
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `ttf_num`

```
            const Int32Encoder *tf_encoder = GetSkipListEncoder();
            u32 ttf_num = tf_encoder->Decode(ttf_buffer_.get(), SKIP_LIST_BUFFER_SI...
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## U

### `UnrecoverableError`

```
    if (start > byte_slice_list->GetTotalSize()) {
        UnrecoverableError("start > byte_slice_list->GetTotalSize().");
    }
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)

### `u32`

```

bool SkipListReader::SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta) {
    u32 current_doc_id = current_doc_id_;
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


## V

### `void`

```

void SkipListReaderByteSlice::Load(const ByteSliceList *byte_slice_list, u32 start, u32 end) {
    if (start > byte_slice_list->GetTotalSize()) {
```

[↑ Back to docs](skiplist_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
