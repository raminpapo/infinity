# Keywords Index: posting_byte_slice.cppm

**Source:** `src/storage/invertedindex/format/posting_byte_slice.cppm`
**Total Keywords:** 153

---


## A

### `Access`

```

    // Access to underlying byte slice list
    const ByteSliceList *GetByteSliceList() const { return slice_writer_.GetByteSliceList(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `adding`

```

    // Template method for adding typed data to specific row
    template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `and`

```

// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceW...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## B

### `ByteSliceList`

```
    // Access to underlying byte slice list
    const ByteSliceList *GetByteSliceList() const { return slice_writer_.GetByteSliceList(); }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `ByteSliceWriter`

```
// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceWr...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `based`

```

    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() =...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `bool`

```
    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() ==...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `buffer`

```
import :index_defines;
import :posting_buffer;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `buffered`

```

    // Calculate total count including flushed and buffered data
    size_t GetTotalCount() const { return flush_metadata_.GetFlushCount() + data_buf...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `buffering`

```

// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceW...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `byte`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `byte_slice`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `byte_slice_writer`

```
import :byte_slice;
import :byte_slice_writer;
import :file_writer;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## C

### `Calculate`

```

    // Calculate total count including flushed and buffered data
    size_t GetTotalCount() const { return flush_metadata_.GetFlushCount() + data_buf...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Check`

```

    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() =...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Constructor`

```
public:
    // Constructor initializes empty state
    PostingByteSlice();
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Create`

```

    // Create snapshot of current state
    void SnapShot(PostingByteSlice *target_buffer) const;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `capabilities`

```

// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceW...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `class`

```
// It combines a PostingBuffer for temporary storage and ByteSliceWriter for persistent storage
export class PostingByteSlice {
protected:
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `cleanup`

```

    // Virtual destructor for proper cleanup
    virtual ~PostingByteSlice() = default;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `combines`

```
// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceWr...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `configuration`

```

    // Initialize with posting field configuration
    void Init(const PostingFields *field_config);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `const`

```
    // Initialize with posting field configuration
    void Init(const PostingFields *field_config);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `count`

```

    // Calculate total count including flushed and buffered data
    size_t GetTotalCount() const { return flush_metadata_.GetFlushCount() + data_buf...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `current`

```

    // Mark end of current push operation and validate buffer
    void EndPushBack() {
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## D

### `DataType`

```
    // Template method for adding typed data to specific row
    template <typename DataType>
    void PushBack(u8 row_index, DataType data_value);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `DoFlush`

```
    // Internal flush operation implementation
    size_t DoFlush();

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Dump`

```

    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `data`

```

// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceW...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `data_buffer_`

```
    FlushInfo flush_metadata_;
    PostingBuffer data_buffer_;
    ByteSliceWriter slice_writer_;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `data_value`

```
    template <typename DataType>
    void PushBack(u8 row_index, DataType data_value);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `default`

```
    // Virtual destructor for proper cleanup
    virtual ~PostingByteSlice() = default;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `destructor`

```

    // Virtual destructor for proper cleanup
    virtual ~PostingByteSlice() = default;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `dump`

```

    // Estimate size needed for dump operation
    size_t EstimateDumpSize() const { return slice_writer_.GetSize(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## E

### `EndPushBack`

```
    // Mark end of current push operation and validate buffer
    void EndPushBack() {
        flush_metadata_.SetIsValidPostingBuffer(true);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Estimate`

```

    // Estimate size needed for dump operation
    size_t EstimateDumpSize() const { return slice_writer_.GetSize(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `EstimateDumpSize`

```
    // Estimate size needed for dump operation
    size_t EstimateDumpSize() const { return slice_writer_.GetSize(); }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `empty`

```
public:
    // Constructor initializes empty state
    PostingByteSlice();
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `enable_spill`

```
    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `end`

```

    // Mark end of current push operation and validate buffer
    void EndPushBack() {
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `export`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## F

### `FileReader`

```
    // Load data from file
    void Load(const std::shared_ptr<FileReader> &input_file);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `FileWriter`

```
    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Flush`

```
    // Internal state management
    FlushInfo flush_metadata_;
    PostingBuffer data_buffer_;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `FlushInfo`

```
    // Internal state management
    FlushInfo flush_metadata_;
    PostingBuffer data_buffer_;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `false`

```
    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `field`

```
import :flush_info;
import :posting_field;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `field_config`

```
    // Initialize with posting field configuration
    void Init(const PostingFields *field_config);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `file`

```
import :byte_slice_writer;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :flush_info;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `file_writer`

```
import :byte_slice_writer;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `flag`

```

    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `flush`

```
import :file_reader;
import :flush_info;
import :posting_field;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `flush_info`

```
import :file_reader;
import :flush_info;
import :posting_field;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `flush_metadata_`

```
    // Internal state management
    FlushInfo flush_metadata_;
    PostingBuffer data_buffer_;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `flush_threshold`

```
    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() ==...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `flushed`

```

    // Calculate total count including flushed and buffered data
    size_t GetTotalCount() const { return flush_metadata_.GetFlushCount() + data_buf...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `flushing`

```

// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceW...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `for`

```
// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceWr...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `from`

```

    // Load data from file
    void Load(const std::shared_ptr<FileReader> &input_file);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## G

### `Get`

```
    // Access to underlying byte slice list
    const ByteSliceList *GetByteSliceList() const { return slice_writer_.GetByteSliceList(); }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetBuffer`

```
    // Access to internal buffer (read-only)
    const PostingBuffer &GetBuffer() const { return data_buffer_; }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetBufferSize`

```
    // Get current buffer size
    size_t GetBufferSize() const { return data_buffer_.Size(); }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetByteSliceList`

```
    // Access to underlying byte slice list
    const ByteSliceList *GetByteSliceList() const { return slice_writer_.GetByteSliceList(); }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetFlushCount`

```
    // Calculate total count including flushed and buffered data
    size_t GetTotalCount() const { return flush_metadata_.GetFlushCount() + data_buff...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetFlushInfo`

```
    // Get flush information
    FlushInfo GetFlushInfo() const { return flush_metadata_; }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetPostingFields`

```
    // Get posting field configuration
    const PostingFields *GetPostingFields() const { return data_buffer_.GetPostingFields(); }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetSize`

```
    // Estimate size needed for dump operation
    size_t EstimateDumpSize() const { return slice_writer_.GetSize(); }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetSizeInBytes`

```
    // Calculate total memory usage
    inline size_t GetSizeInBytes() const { return data_buffer_.GetSizeInBytes() + slice_writer_.GetSize(); }
};
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `GetTotalCount`

```
    // Calculate total count including flushed and buffered data
    size_t GetTotalCount() const { return flush_metadata_.GetFlushCount() + data_buff...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## I

### `Init`

```

    // Initialize with posting field configuration
    void Init(const PostingFields *field_config);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Initialize`

```

    // Initialize with posting field configuration
    void Init(const PostingFields *field_config);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Internal`

```
protected:
    // Internal state management
    FlushInfo flush_metadata_;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `IsPostingBufferValid`

```
    // Check buffer validity status
    bool IsPostingBufferValid() const { return flush_metadata_.IsValidPostingBuffer(); }

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `IsValidPostingBuffer`

```
    void EndPushBack() {
        flush_metadata_.SetIsValidPostingBuffer(true);
        data_buffer_.EndPushBack();
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `implementation`

```
protected:
    // Internal flush operation implementation
    size_t DoFlush();
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `import`

```

import :byte_slice;
import :byte_slice_writer;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `including`

```

    // Calculate total count including flushed and buffered data
    size_t GetTotalCount() const { return flush_metadata_.GetFlushCount() + data_buf...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `index_defines`

```
import :posting_field;
import :index_defines;
import :posting_buffer;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `infinity`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `infinity_core`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `information`

```

    // Get flush information
    FlushInfo GetFlushInfo() const { return flush_metadata_; }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `initializes`

```
public:
    // Constructor initializes empty state
    PostingByteSlice();
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `inline`

```
    // Calculate total memory usage
    inline size_t GetSizeInBytes() const { return data_buffer_.GetSizeInBytes() + slice_writer_.GetSize(); }
};
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `input_file`

```
    // Load data from file
    void Load(const std::shared_ptr<FileReader> &input_file);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `insertion`

```

// Template implementation for type-safe data insertion
template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `internal`

```

    // Access to internal buffer (read-only)
    const PostingBuffer &GetBuffer() const { return data_buffer_; }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## L

### `Load`

```

    // Load data from file
    void Load(const std::shared_ptr<FileReader> &input_file);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `list`

```

    // Access to underlying byte slice list
    const ByteSliceList *GetByteSliceList() const { return slice_writer_.GetByteSliceList(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```
    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() ==...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Mark`

```

    // Mark end of current push operation and validate buffer
    void EndPushBack() {
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `management`

```
protected:
    // Internal state management
    FlushInfo flush_metadata_;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `manages`

```

// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceW...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `memory`

```

    // Calculate total memory usage
    inline size_t GetSizeInBytes() const { return data_buffer_.GetSizeInBytes() + slice_writer_.GetSize(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `method`

```

    // Template method for adding typed data to specific row
    template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `module`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## N

### `NeedFlush`

```
    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() ==...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `needed`

```

    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() =...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## O

### `only`

```

    // Access to internal buffer (read-only)
    const PostingBuffer &GetBuffer() const { return data_buffer_; }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `operation`

```
protected:
    // Internal flush operation implementation
    size_t DoFlush();
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `optional`

```

    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `output_file`

```
    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## P

### `PostingBuffer`

```
// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceWr...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `PostingByteSlice`

```

// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceW...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `PostingFields`

```
    // Initialize with posting field configuration
    void Init(const PostingFields *field_config);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `PushBack`

```
    template <typename DataType>
    void PushBack(u8 row_index, DataType data_value);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `persistent`

```
// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceWr...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `posting`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `posting_buffer`

```
import :index_defines;
import :posting_buffer;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `posting_byte_slice`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `posting_field`

```
import :flush_info;
import :posting_field;
import :index_defines;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `proper`

```

    // Virtual destructor for proper cleanup
    virtual ~PostingByteSlice() = default;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `protected`

```
export class PostingByteSlice {
protected:
    // Internal state management
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `public`

```

public:
    // Constructor initializes empty state
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `push`

```

    // Mark end of current push operation and validate buffer
    void EndPushBack() {
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## R

### `read`

```
import :file_writer;
import :file_reader;
import :flush_info;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `return`

```
    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() ==...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `row`

```

    // Template method for adding typed data to specific row
    template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `row_index`

```
    template <typename DataType>
    void PushBack(u8 row_index, DataType data_value);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## S

### `SetIsValidPostingBuffer`

```
    void EndPushBack() {
        flush_metadata_.SetIsValidPostingBuffer(true);
        data_buffer_.EndPushBack();
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `Size`

```
    // Check if flush is needed based on buffer size
    bool NeedFlush(u8 flush_threshold = MAX_DOC_PER_RECORD) const { return data_buffer_.Size() ==...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `SnapShot`

```
    // Create snapshot of current state
    void SnapShot(PostingByteSlice *target_buffer) const;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `safe`

```

// Template implementation for type-safe data insertion
template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `shared_ptr`

```
    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `size`

```
    // Internal flush operation implementation
    size_t DoFlush();

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `size_t`

```
    // Internal flush operation implementation
    size_t DoFlush();

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `slice`

```
export module infinity_core:posting_byte_slice;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `slice_writer_`

```
    PostingBuffer data_buffer_;
    ByteSliceWriter slice_writer_;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `snapshot`

```

    // Create snapshot of current state
    void SnapShot(PostingByteSlice *target_buffer) const;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `specific`

```

    // Template method for adding typed data to specific row
    template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `spill`

```

    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `state`

```
protected:
    // Internal state management
    FlushInfo flush_metadata_;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `status`

```

    // Check buffer validity status
    bool IsPostingBufferValid() const { return flush_metadata_.IsValidPostingBuffer(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `std`

```
    // Dump data to file with optional spill flag
    void Dump(const std::shared_ptr<FileWriter> &output_file, bool enable_spill = false);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `storage`

```
// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceWr...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## T

### `Template`

```

    // Template method for adding typed data to specific row
    template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `target_buffer`

```
    // Create snapshot of current state
    void SnapShot(PostingByteSlice *target_buffer) const;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `template`

```
    // Template method for adding typed data to specific row
    template <typename DataType>
    void PushBack(u8 row_index, DataType data_value);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `temporary`

```
// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceWr...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `total`

```

    // Calculate total count including flushed and buffered data
    size_t GetTotalCount() const { return flush_metadata_.GetFlushCount() + data_buf...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `true`

```
    void EndPushBack() {
        flush_metadata_.SetIsValidPostingBuffer(true);
        data_buffer_.EndPushBack();
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `type`

```

    // Template method for adding typed data to specific row
    template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `typed`

```

    // Template method for adding typed data to specific row
    template <typename DataType>
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `typename`

```
    // Template method for adding typed data to specific row
    template <typename DataType>
    void PushBack(u8 row_index, DataType data_value);
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## U

### `underlying`

```

    // Access to underlying byte slice list
    const ByteSliceList *GetByteSliceList() const { return slice_writer_.GetByteSliceList(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `usage`

```

    // Calculate total memory usage
    inline size_t GetSizeInBytes() const { return data_buffer_.GetSizeInBytes() + slice_writer_.GetSize(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## V

### `Virtual`

```

    // Virtual destructor for proper cleanup
    virtual ~PostingByteSlice() = default;
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `validate`

```

    // Mark end of current push operation and validate buffer
    void EndPushBack() {
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `validity`

```

    // Check buffer validity status
    bool IsPostingBufferValid() const { return flush_metadata_.IsValidPostingBuffer(); }
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `virtual`

```
    // Virtual destructor for proper cleanup
    virtual ~PostingByteSlice() = default;

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)

### `void`

```
    // Initialize with posting field configuration
    void Init(const PostingFields *field_config);

```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


## W

### `with`

```

// PostingByteSlice manages posting data with buffering and flushing capabilities
// It combines a PostingBuffer for temporary storage and ByteSliceW...
```

[↑ Back to docs](posting_byte_slice_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
