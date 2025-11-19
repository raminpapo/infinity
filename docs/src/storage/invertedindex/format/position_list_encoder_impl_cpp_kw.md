# Keywords Index: position_list_encoder_impl.cpp

**Source:** `src/storage/invertedindex/format/position_list_encoder_impl.cpp`
**Total Keywords:** 110

---


## A

### `AddItem`

```
    std::shared_ptr<SkipListWriter> pos_skiplist_writer = GetPosSkipListWriter();
    pos_skiplist_writer->AddItem(total_pos_count, compressed_pos_siz...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `AddPosSkipListItem`

```

void PositionListEncoder::AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush) {
    std::shared_ptr<SkipListWriter> pos...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `AddPosition`

```

void PositionListEncoder::AddPosition(pos_t pos) {
    pos_list_buffer_.PushBack(0, pos - last_pos_in_cur_doc_);
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## B

### `bitmap`

```
    if (pos_skiplist_writer.get()) {
        // not support tf bitmap in realtime segment
        in_mem_skiplist_reader = new SkipListReaderPostingBy...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `bool`

```

void PositionListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    u32 total_pos_count;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `byte_slice_writer`

```
import :position_list_encoder;
import :byte_slice_writer;
import :file_writer;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## C

### `compressed_pos_size`

```

void PositionListEncoder::AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush) {
    std::shared_ptr<SkipListWriter> pos...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `const`

```
namespace infinity {
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
   ...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## D

### `Dump`

```

void PositionListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    u32 total_pos_count;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `decoder`

```
import :posting_list_format;
import :inmem_position_list_decoder;
import :skiplist_reader;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `delete`

```
    if (is_own_format_) {
        delete pos_list_format_;
        pos_list_format_ = nullptr;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `doclist`

```
InMemPositionListDecoder *PositionListEncoder::GetInMemPositionListDecoder() const {
    // doclist -> ttf -> pos skiplist -> poslist
    ttf_t ttf;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## E

### `EndDocument`

```

void PositionListEncoder::EndDocument() { last_pos_in_cur_doc_ = 0; }

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `EndPushBack`

```
    pos_list_buffer_.PushBack(0, pos - last_pos_in_cur_doc_);
    pos_list_buffer_.EndPushBack();

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `EstimateDumpSize`

```
        Flush();
        u32 pos_list_size = pos_list_buffer_.EstimateDumpSize();
        u32 pos_skiplist_size = 0;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `else`

```
        file->WriteVInt(total_pos_count);
    } else {
        Flush();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## F

### `FileReader`

```

void PositionListEncoder::Load(const std::shared_ptr<FileReader> &file) {
    last_pos_in_cur_doc_ = file->ReadVInt();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `FileWriter`

```

void PositionListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    u32 total_pos_count;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `Flush`

```

    if (pos_list_buffer_.NeedFlush(MAX_POS_PER_RECORD)) {
        FlushPositionBuffer();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `FlushPositionBuffer`

```
    if (pos_list_buffer_.NeedFlush(MAX_POS_PER_RECORD)) {
        FlushPositionBuffer();
    }
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `false`

```
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
    : pos_list_buffer_()...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `file`

```
import :byte_slice_writer;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :vbyte_compressor;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `file_writer`

```
import :byte_slice_writer;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `flush_size`

```

    u32 flush_size = pos_list_buffer_.Flush();
    if (flush_size > 0) {
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `format_option`

```
import :skiplist_writer;
import :position_list_format_option;
import :posting_list_format;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `format_option_`

```
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
    : pos_list_buffer_()...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## G

### `GetDumpLength`

```

u32 PositionListEncoder::GetDumpLength() const {
    u32 pos_skiplist_size = 0;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `GetInMemPositionListDecoder`

```

InMemPositionListDecoder *PositionListEncoder::GetInMemPositionListDecoder() const {
    // doclist -> ttf -> pos skiplist -> poslist
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `GetPosListFormatOption`

```
    if (!pos_list_format) {
        pos_list_format_ = new PositionListFormat(format_option_.GetPosListFormatOption());
        is_own_format_ = true;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `GetPosSkipListWriter`

```

std::shared_ptr<SkipListWriter> PositionListEncoder::GetPosSkipListWriter() {
    std::unique_lock<std::shared_mutex> lock(rw_mutex_);
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `GetPositionSkipListFormat`

```
    pos_skiplist_writer_ = std::make_shared<SkipListWriter>();
    pos_skiplist_writer_->Init(pos_list_format_->GetPositionSkipListFormat());
}
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `GetVInt32Length`

```
    u32 pos_list_size = pos_list_buffer_.EstimateDumpSize();
    return VByteCompressor::GetVInt32Length(pos_skiplist_size) + VByteCompressor::GetVInt...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `get`

```
    }
    if (pos_skiplist_writer.get()) {
        pos_skiplist_writer->Flush();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## I

### `InMemPositionListDecoder`

```

InMemPositionListDecoder *PositionListEncoder::GetInMemPositionListDecoder() const {
    // doclist -> ttf -> pos skiplist -> poslist
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `Init`

```
    }
    pos_list_buffer_.Init(pos_list_format_);
    pos_skiplist_writer_ = std::make_shared<SkipListWriter>();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `impl`

```
module infinity_core:position_list_encoder.impl;

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `import`

```

import :position_list_encoder;
import :byte_slice_writer;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `in_mem_skiplist_reader`

```

    SkipListReaderPostingByteSlice *in_mem_skiplist_reader = nullptr;
    if (pos_skiplist_writer.get()) {
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `index_defines`

```
import :vbyte_compressor;
import :index_defines;
import :posting_byte_slice;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `infinity`

```
module infinity_core:position_list_encoder.impl;

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `infinity_core`

```
module infinity_core:position_list_encoder.impl;

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `inmem_position_list_decoder`

```
import :posting_list_format;
import :inmem_position_list_decoder;
import :skiplist_reader;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `is_own_format_`

```
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
    : pos_list_buffer_()...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## L

### `Load`

```

void PositionListEncoder::Load(const std::shared_ptr<FileReader> &file) {
    last_pos_in_cur_doc_ = file->ReadVInt();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `last_pos_in_cur_doc_`

```
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
    : pos_list_buffer_()...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `lock`

```
    {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        ++total_pos_count_;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## M

### `MAX_POS_PER_RECORD`

```

    if (pos_list_buffer_.NeedFlush(MAX_POS_PER_RECORD)) {
        FlushPositionBuffer();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `make_shared`

```
    pos_list_buffer_.Init(pos_list_format_);
    pos_skiplist_writer_ = std::make_shared<SkipListWriter>();
    pos_skiplist_writer_->Init(pos_list_fo...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `module`

```
module infinity_core:position_list_encoder.impl;

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## N

### `NeedFlush`

```

    if (pos_list_buffer_.NeedFlush(MAX_POS_PER_RECORD)) {
        FlushPositionBuffer();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `need`

```

void PositionListEncoder::AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush) {
    std::shared_ptr<SkipListWriter> pos...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `need_flush`

```

void PositionListEncoder::AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush) {
    std::shared_ptr<SkipListWriter> pos...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `new`

```
    if (!pos_list_format) {
        pos_list_format_ = new PositionListFormat(format_option_.GetPosListFormatOption());
        is_own_format_ = true;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `not`

```
    if (pos_skiplist_writer.get()) {
        // not support tf bitmap in realtime segment
        in_mem_skiplist_reader = new SkipListReaderPostingBy...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `nullptr`

```
        delete pos_list_format_;
        pos_list_format_ = nullptr;
    }
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## P

### `PositionListEncoder`

```
namespace infinity {
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
   ...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `PositionListFormat`

```
namespace infinity {
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
   ...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `PostingByteSlice`

```

    SkipListReaderPostingByteSlice *in_mem_skiplist_reader = nullptr;
    if (pos_skiplist_writer.get()) {
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `PostingFormatOption`

```
namespace infinity {
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
   ...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `PushBack`

```
void PositionListEncoder::AddPosition(pos_t pos) {
    pos_list_buffer_.PushBack(0, pos - last_pos_in_cur_doc_);
    pos_list_buffer_.EndPushBack();
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos`

```
module infinity_core:position_list_encoder.impl;

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos_list_buffer_`

```
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
    : pos_list_buffer_()...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos_list_format`

```
namespace infinity {
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
   ...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos_list_format_`

```
PositionListEncoder::PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format)
    : pos_list_buffer_()...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos_list_size`

```
        Flush();
        u32 pos_list_size = pos_list_buffer_.EstimateDumpSize();
        u32 pos_skiplist_size = 0;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos_skiplist_size`

```
        u32 pos_list_size = pos_list_buffer_.EstimateDumpSize();
        u32 pos_skiplist_size = 0;
        if (pos_skiplist_writer.get()) {
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos_skiplist_writer`

```
    pos_list_buffer_.Init(pos_list_format_);
    pos_skiplist_writer_ = std::make_shared<SkipListWriter>();
    pos_skiplist_writer_->Init(pos_list_fo...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos_skiplist_writer_`

```
    pos_list_buffer_.Init(pos_list_format_);
    pos_skiplist_writer_ = std::make_shared<SkipListWriter>();
    pos_skiplist_writer_->Init(pos_list_fo...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `pos_t`

```

void PositionListEncoder::AddPosition(pos_t pos) {
    pos_list_buffer_.PushBack(0, pos - last_pos_in_cur_doc_);
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `position_list_encoder`

```
module infinity_core:position_list_encoder.impl;

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `position_list_format_option`

```
import :skiplist_writer;
import :position_list_format_option;
import :posting_list_format;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `poslist`

```
InMemPositionListDecoder *PositionListEncoder::GetInMemPositionListDecoder() const {
    // doclist -> ttf -> pos skiplist -> poslist
    ttf_t ttf;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `posting_buffer`

```
    }
    PostingByteSlice *posting_buffer = new PostingByteSlice();
    pos_list_buffer_.SnapShot(posting_buffer);
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `posting_byte_slice`

```
import :index_defines;
import :posting_byte_slice;
import :skiplist_writer;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `posting_list_format`

```
import :position_list_format_option;
import :posting_list_format;
import :inmem_position_list_decoder;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## R

### `ReadVInt`

```
void PositionListEncoder::Load(const std::shared_ptr<FileReader> &file) {
    last_pos_in_cur_doc_ = file->ReadVInt();
    total_pos_count_ = file->Re...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `realtime`

```
    if (pos_skiplist_writer.get()) {
        // not support tf bitmap in realtime segment
        in_mem_skiplist_reader = new SkipListReaderPostingBy...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `return`

```
    u32 pos_list_size = pos_list_buffer_.EstimateDumpSize();
    return VByteCompressor::GetVInt32Length(pos_skiplist_size) + VByteCompressor::GetVInt...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `rw_mutex_`

```
    {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        ++total_pos_count_;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## S

### `SkipListReaderPostingByteSlice`

```

    SkipListReaderPostingByteSlice *in_mem_skiplist_reader = nullptr;
    if (pos_skiplist_writer.get()) {
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `SkipListWriter`

```
    pos_list_buffer_.Init(pos_list_format_);
    pos_skiplist_writer_ = std::make_shared<SkipListWriter>();
    pos_skiplist_writer_->Init(pos_list_fo...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `SnapShot`

```
    PostingByteSlice *posting_buffer = new PostingByteSlice();
    pos_list_buffer_.SnapShot(posting_buffer);

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `segment`

```
    if (pos_skiplist_writer.get()) {
        // not support tf bitmap in realtime segment
        in_mem_skiplist_reader = new SkipListReaderPostingBy...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `shared_lock`

```
    {
        std::shared_lock<std::shared_mutex> lock(rw_mutex_);
        pos_skiplist_writer = pos_skiplist_writer_;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `shared_mutex`

```
    {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        ++total_pos_count_;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `shared_ptr`

```
    FlushPositionBuffer();
    std::shared_ptr<SkipListWriter> pos_skiplist_writer;
    {
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `short_list_optimize_util`

```
import :skiplist_reader;
import :short_list_optimize_util;

```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `sizeof`

```
    InMemPositionListDecoder *decoder = new InMemPositionListDecoder(format_option_);
    decoder->Init(ttf, in_mem_skiplist_reader, sizeof(SkipListRe...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `skiplist`

```
import :posting_byte_slice;
import :skiplist_writer;
import :position_list_format_option;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `skiplist_reader`

```
import :inmem_position_list_decoder;
import :skiplist_reader;
import :short_list_optimize_util;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `skiplist_writer`

```
import :posting_byte_slice;
import :skiplist_writer;
import :position_list_format_option;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `spill`

```

void PositionListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    u32 total_pos_count;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `std`

```
    pos_list_buffer_.Init(pos_list_format_);
    pos_skiplist_writer_ = std::make_shared<SkipListWriter>();
    pos_skiplist_writer_->Init(pos_list_fo...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `support`

```
    if (pos_skiplist_writer.get()) {
        // not support tf bitmap in realtime segment
        in_mem_skiplist_reader = new SkipListReaderPostingBy...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## T

### `TODO`

```
void PositionListEncoder::FlushPositionBuffer() {
    // TODO: uncompress need this
    bool need_flush = pos_list_buffer_.NeedFlush(MAX_POS_PER_RECOR...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `this`

```
void PositionListEncoder::FlushPositionBuffer() {
    // TODO: uncompress need this
    bool need_flush = pos_list_buffer_.NeedFlush(MAX_POS_PER_RECOR...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `total_pos_count`

```
    : pos_list_buffer_(), last_pos_in_cur_doc_(0), format_option_(format_option), is_own_format_(false), pos_list_format_(pos_list_format),
      tota...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `total_pos_count_`

```
    : pos_list_buffer_(), last_pos_in_cur_doc_(0), format_option_(format_option), is_own_format_(false), pos_list_format_(pos_list_format),
      tota...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `true`

```
        pos_list_format_ = new PositionListFormat(format_option_.GetPosListFormatOption());
        is_own_format_ = true;
    }
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `ttf`

```
InMemPositionListDecoder *PositionListEncoder::GetInMemPositionListDecoder() const {
    // doclist -> ttf -> pos skiplist -> poslist
    ttf_t ttf;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `ttf_t`

```
    // doclist -> ttf -> pos skiplist -> poslist
    ttf_t ttf;
    std::shared_ptr<SkipListWriter> pos_skiplist_writer;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## U

### `u32`

```
void PositionListEncoder::Dump(const std::shared_ptr<FileWriter> &file, bool spill) {
    u32 total_pos_count;
    std::shared_ptr<SkipListWriter> pos...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `uncompress`

```
void PositionListEncoder::FlushPositionBuffer() {
    // TODO: uncompress need this
    bool need_flush = pos_list_buffer_.NeedFlush(MAX_POS_PER_RECOR...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `unique_lock`

```
    {
        std::unique_lock<std::shared_mutex> lock(rw_mutex_);
        ++total_pos_count_;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## V

### `VByteCompressor`

```
    u32 pos_list_size = pos_list_buffer_.EstimateDumpSize();
    return VByteCompressor::GetVInt32Length(pos_skiplist_size) + VByteCompressor::GetVInt...
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `vbyte_compressor`

```
import :file_reader;
import :vbyte_compressor;
import :index_defines;
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)

### `void`

```

void PositionListEncoder::AddPosition(pos_t pos) {
    pos_list_buffer_.PushBack(0, pos - last_pos_in_cur_doc_);
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


## W

### `WriteVInt`

```
    if (spill) {
        file->WriteVInt(last_pos_in_cur_doc_);
        file->WriteVInt(total_pos_count);
```

[↑ Back to docs](position_list_encoder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
