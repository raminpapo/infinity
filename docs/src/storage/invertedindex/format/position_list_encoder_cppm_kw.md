# Keywords Index: position_list_encoder.cppm

**Source:** `src/storage/invertedindex/format/position_list_encoder.cppm`
**Total Keywords:** 77

---


## A

### `AddPosSkipListItem`

```
    std::shared_ptr<SkipListWriter> GetPosSkipListWriter();
    void AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush)...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `AddPosition`

```

    void AddPosition(pos_t pos);
    void EndDocument();
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `and`

```

    mutable std::shared_mutex rw_mutex_; // Protect total_pos_count_ and pos_skiplist_writer_
    u32 total_pos_count_;                // 4byte
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## B

### `ByteSliceList`

```

    const ByteSliceList *GetPositionList() const { return pos_list_buffer_.GetByteSliceList(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `bool`

```
    void Flush();
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
    void Load(const std::shared_ptr<FileReader> &file);
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `byte_slice`

```

import :byte_slice;
import :byte_slice_writer;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `byte_slice_writer`

```
import :byte_slice;
import :byte_slice_writer;
import :file_writer;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## C

### `class`

```

export class PositionListEncoder {
public:
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `compressed_pos_size`

```
    std::shared_ptr<SkipListWriter> GetPosSkipListWriter();
    void AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush)...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `const`

```
public:
    PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format = nullptr);

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## D

### `Dump`

```
    void Flush();
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
    void Load(const std::shared_ptr<FileReader> &file);
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## E

### `EndDocument`

```
    void AddPosition(pos_t pos);
    void EndDocument();
    void Flush();
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `export`

```
export module infinity_core:position_list_encoder;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## F

### `FileReader`

```
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
    void Load(const std::shared_ptr<FileReader> &file);
    u32 GetDumpLen...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `FileWriter`

```
    void Flush();
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
    void Load(const std::shared_ptr<FileReader> &file);
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `Flush`

```
    void EndDocument();
    void Flush();
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `FlushPositionBuffer`

```
    void AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush);
    void FlushPositionBuffer();

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `false`

```
    void Flush();
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
    void Load(const std::shared_ptr<FileReader> &file);
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `file`

```
import :byte_slice_writer;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :index_defines;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `file_writer`

```
import :byte_slice_writer;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `format_option`

```
import :skiplist_writer;
import :position_list_format_option;
import :posting_list_format;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `format_option_`

```
    pos_t last_pos_in_cur_doc_; // 4byte
    PostingFormatOption format_option_;
    bool is_own_format_; // 1byte
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## G

### `GetBufferedByteSlice`

```

    const PostingByteSlice *GetBufferedByteSlice() const { return &pos_list_buffer_; }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `GetByteSliceList`

```

    const ByteSliceList *GetPositionList() const { return pos_list_buffer_.GetByteSliceList(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `GetDumpLength`

```
    void Load(const std::shared_ptr<FileReader> &file);
    u32 GetDumpLength() const;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `GetInMemPositionListDecoder`

```

    InMemPositionListDecoder *GetInMemPositionListDecoder() const;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `GetPosSkipListWriter`

```
private:
    std::shared_ptr<SkipListWriter> GetPosSkipListWriter();
    void AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool ne...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `GetPositionList`

```

    const ByteSliceList *GetPositionList() const { return pos_list_buffer_.GetByteSliceList(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `GetPositionListFormat`

```

    const PositionListFormat *GetPositionListFormat() const { return pos_list_format_; }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `GetSizeInBytes`

```

    inline size_t GetSizeInBytes() const { return pos_list_buffer_.GetSizeInBytes() + pos_skiplist_writer_->GetSizeInBytes(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## I

### `InMemPositionListDecoder`

```

    InMemPositionListDecoder *GetInMemPositionListDecoder() const;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `import`

```

import :byte_slice;
import :byte_slice_writer;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `index_defines`

```
import :file_reader;
import :index_defines;
import :posting_byte_slice;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `infinity`

```
export module infinity_core:position_list_encoder;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:position_list_encoder;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `infinity_type`

```
import :inmem_position_list_decoder;
import :infinity_type;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `inline`

```

    inline size_t GetSizeInBytes() const { return pos_list_buffer_.GetSizeInBytes() + pos_skiplist_writer_->GetSizeInBytes(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `inmem_position_list_decoder`

```
import :posting_list_format;
import :inmem_position_list_decoder;
import :infinity_type;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `is_own_format_`

```
    PostingFormatOption format_option_;
    bool is_own_format_; // 1byte
    const PositionListFormat *pos_list_format_;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## L

### `Load`

```
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
    void Load(const std::shared_ptr<FileReader> &file);
    u32 GetDumpLen...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `last_pos_in_cur_doc_`

```
    PostingByteSlice pos_list_buffer_;
    pos_t last_pos_in_cur_doc_; // 4byte
    PostingFormatOption format_option_;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## M

### `module`

```
export module infinity_core:position_list_encoder;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `mutable`

```

    mutable std::shared_mutex rw_mutex_; // Protect total_pos_count_ and pos_skiplist_writer_
    u32 total_pos_count_;                // 4byte
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `need_flush`

```
    std::shared_ptr<SkipListWriter> GetPosSkipListWriter();
    void AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush)...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `nullptr`

```
public:
    PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format = nullptr);

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## P

### `PositionListEncoder`

```

export class PositionListEncoder {
public:
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `PositionListFormat`

```
public:
    PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format = nullptr);

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `PostingByteSlice`

```

    const PostingByteSlice *GetBufferedByteSlice() const { return &pos_list_buffer_; }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `PostingFormatOption`

```
public:
    PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format = nullptr);

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `Protect`

```

    mutable std::shared_mutex rw_mutex_; // Protect total_pos_count_ and pos_skiplist_writer_
    u32 total_pos_count_;                // 4byte
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `pos`

```
export module infinity_core:position_list_encoder;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `pos_list_buffer_`

```

    const ByteSliceList *GetPositionList() const { return pos_list_buffer_.GetByteSliceList(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `pos_list_format`

```
public:
    PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format = nullptr);

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `pos_list_format_`

```

    const PositionListFormat *GetPositionListFormat() const { return pos_list_format_; }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `pos_skiplist_writer_`

```

    inline size_t GetSizeInBytes() const { return pos_list_buffer_.GetSizeInBytes() + pos_skiplist_writer_->GetSizeInBytes(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `pos_t`

```

    void AddPosition(pos_t pos);
    void EndDocument();
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `position_list_encoder`

```
export module infinity_core:position_list_encoder;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `position_list_format_option`

```
import :skiplist_writer;
import :position_list_format_option;
import :posting_list_format;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `posting_byte_slice`

```
import :index_defines;
import :posting_byte_slice;
import :skiplist_writer;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `posting_list_format`

```
import :position_list_format_option;
import :posting_list_format;
import :inmem_position_list_decoder;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<SkipListWriter> GetPosSkipListWriter();
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `public`

```
export class PositionListEncoder {
public:
    PositionListEncoder(const PostingFormatOption &format_option, const PositionListFormat *pos_list_format...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## R

### `return`

```

    const ByteSliceList *GetPositionList() const { return pos_list_buffer_.GetByteSliceList(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `rw_mutex_`

```

    mutable std::shared_mutex rw_mutex_; // Protect total_pos_count_ and pos_skiplist_writer_
    u32 total_pos_count_;                // 4byte
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## S

### `SkipListWriter`

```
private:
    std::shared_ptr<SkipListWriter> GetPosSkipListWriter();
    void AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool ne...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `shared_mutex`

```

    mutable std::shared_mutex rw_mutex_; // Protect total_pos_count_ and pos_skiplist_writer_
    u32 total_pos_count_;                // 4byte
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `shared_ptr`

```
    void Flush();
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
    void Load(const std::shared_ptr<FileReader> &file);
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `size_t`

```

    inline size_t GetSizeInBytes() const { return pos_list_buffer_.GetSizeInBytes() + pos_skiplist_writer_->GetSizeInBytes(); }

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `skiplist_writer`

```
import :posting_byte_slice;
import :skiplist_writer;
import :position_list_format_option;
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `spill`

```
    void Flush();
    void Dump(const std::shared_ptr<FileWriter> &file, bool spill = false);
    void Load(const std::shared_ptr<FileReader> &file);
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## T

### `total_pos_count`

```
    std::shared_ptr<SkipListWriter> GetPosSkipListWriter();
    void AddPosSkipListItem(u32 total_pos_count, u32 compressed_pos_size, bool need_flush)...
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)

### `total_pos_count_`

```

    mutable std::shared_mutex rw_mutex_; // Protect total_pos_count_ and pos_skiplist_writer_
    u32 total_pos_count_;                // 4byte
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## U

### `u32`

```
    void Load(const std::shared_ptr<FileReader> &file);
    u32 GetDumpLength() const;

```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


## V

### `void`

```

    void AddPosition(pos_t pos);
    void EndDocument();
```

[↑ Back to docs](position_list_encoder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
