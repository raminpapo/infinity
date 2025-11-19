# Keywords Index: skiplist_writer_impl.cpp

**Source:** `src/storage/invertedindex/format/skiplist_writer_impl.cpp`
**Total Keywords:** 59

---


## A

### `AddItem`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## B

### `block_max_percentage`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `block_max_tf`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `bool`

```

void SkipListWriter::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    if (spill) {
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `byte_slice`

```
import :skiplist_writer;
import :byte_slice;
import :file_writer;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## C

### `const`

```

void SkipListWriter::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    if (spill) {
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## D

### `Dump`

```

void SkipListWriter::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    if (spill) {
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## E

### `EndPushBack`

```
    PushBack(4, item_size);
    EndPushBack();
    if (NeedFlush(SKIP_LIST_BUFFER_SIZE)) {
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## F

### `FileReader`

```

void SkipListWriter::Load(const std::shared_ptr<FileReader> &file) {
    u32 size = file->ReadVInt();
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `FileWriter`

```

void SkipListWriter::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    if (spill) {
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `Flush`

```
    EndPushBack();
    if (NeedFlush(SKIP_LIST_BUFFER_SIZE)) {
        Flush();
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `failed`

```
    if ((static_cast<u32>(-1) != last_key_ && last_doc_id <= last_key_) || (static_cast<u32>(-1) != last_value1_ && total_tf <= last_value1_)) {
     ...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `file`

```
import :byte_slice;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :index_defines;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `file_writer`

```
import :byte_slice;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `fmt`

```
    if ((static_cast<u32>(-1) != last_key_ && last_doc_id <= last_key_) || (static_cast<u32>(-1) != last_value1_ && total_tf <= last_value1_)) {
     ...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `format`

```
    if ((static_cast<u32>(-1) != last_key_ && last_doc_id <= last_key_) || (static_cast<u32>(-1) != last_value1_ && total_tf <= last_value1_)) {
     ...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## G

### `GetSize`

```
    if (spill) {
        file->WriteVInt(slice_writer_.GetSize());
        if (slice_writer_.GetSize() == 0)
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## I

### `impl`

```

module infinity_core:skiplist_writer.impl;

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `import`

```

import :skiplist_writer;
import :byte_slice;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `index_defines`

```
import :file_reader;
import :index_defines;
import :posting_field;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:skiplist_writer.impl;

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:skiplist_writer.impl;

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `item_size`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## K

### `key`

```

SkipListWriter::SkipListWriter() : PostingByteSlice(), last_key_(-1), last_value1_(-1) {}

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## L

### `Load`

```

void SkipListWriter::Load(const std::shared_ptr<FileReader> &file) {
    u32 size = file->ReadVInt();
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `last_doc_id`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `last_key_`

```

SkipListWriter::SkipListWriter() : PostingByteSlice(), last_key_(-1), last_value1_(-1) {}

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `last_value1_`

```

SkipListWriter::SkipListWriter() : PostingByteSlice(), last_key_(-1), last_value1_(-1) {}

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## M

### `module`

```
module;

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `msg`

```
    if ((static_cast<u32>(-1) != last_key_ && last_doc_id <= last_key_) || (static_cast<u32>(-1) != last_value1_ && total_tf <= last_value1_)) {
     ...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## N

### `NeedFlush`

```
    EndPushBack();
    if (NeedFlush(SKIP_LIST_BUFFER_SIZE)) {
        Flush();
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## P

### `PostingByteSlice`

```

SkipListWriter::SkipListWriter() : PostingByteSlice(), last_key_(-1), last_value1_(-1) {}

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `PushBack`

```
    last_value1_ = static_cast<u32>(-1) == last_value1_ ? 0 : last_value1_;
    PushBack(0, last_doc_id - last_key_);
    PushBack(1, total_tf - last_...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `posting_byte_slice`

```
import :posting_field;
import :posting_byte_slice;
import :short_list_optimize_util;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `posting_field`

```
import :index_defines;
import :posting_field;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## R

### `ReadVInt`

```
void SkipListWriter::Load(const std::shared_ptr<FileReader> &file) {
    u32 size = file->ReadVInt();
    if (size == 0)
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `return`

```
        if (slice_writer_.GetSize() == 0)
            return;
        file->WriteVInt(last_key_);
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## S

### `SKIP_LIST_BUFFER_SIZE`

```
    EndPushBack();
    if (NeedFlush(SKIP_LIST_BUFFER_SIZE)) {
        Flush();
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `SkipListWriter`

```

SkipListWriter::SkipListWriter() : PostingByteSlice(), last_key_(-1), last_value1_(-1) {}

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `shared_ptr`

```

void SkipListWriter::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    if (spill) {
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `short_list_optimize_util`

```
import :posting_byte_slice;
import :short_list_optimize_util;

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `size`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `skiplist_writer`

```

module infinity_core:skiplist_writer.impl;

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `slice_writer_`

```
    if (spill) {
        file->WriteVInt(slice_writer_.GetSize());
        if (slice_writer_.GetSize() == 0)
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `spill`

```

void SkipListWriter::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    if (spill) {
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `static_cast`

```
void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1)...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `std`

```
    if ((static_cast<u32>(-1) != last_key_ && last_doc_id <= last_key_) || (static_cast<u32>(-1) != last_value1_ && total_tf <= last_value1_)) {
     ...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `string`

```
    if ((static_cast<u32>(-1) != last_key_ && last_doc_id <= last_key_) || (static_cast<u32>(-1) != last_value1_ && total_tf <= last_value1_)) {
     ...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## T

### `total_tf`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## U

### `UnrecoverableError`

```
                                      last_value1_);
        UnrecoverableError(msg);
    }
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `u16`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `u32`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## V

### `value1`

```

SkipListWriter::SkipListWriter() : PostingByteSlice(), last_key_(-1), last_value1_(-1) {}

```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `value2`

```

void SkipListWriter::AddItem(u32 key, u32 value1, u32 value2) {
    if ((static_cast<u32>(-1) != last_key_ && key <= last_key_) || (static_cast<u32>(...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `value_delta`

```

void SkipListWriter::AddItem(u32 value_delta) {
    last_value1_ = static_cast<u32>(-1) == last_value1_ ? 0 : last_value1_;
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)

### `void`

```

void SkipListWriter::AddItem(u32 last_doc_id, u32 total_tf, u32 block_max_tf, u16 block_max_percentage, u32 item_size) {
    if ((static_cast<u32>(-1...
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


## W

### `WriteVInt`

```
    if (spill) {
        file->WriteVInt(slice_writer_.GetSize());
        if (slice_writer_.GetSize() == 0)
```

[↑ Back to docs](skiplist_writer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
