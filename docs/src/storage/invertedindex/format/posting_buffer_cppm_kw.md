# Keywords Index: posting_buffer.cppm

**Source:** `src/storage/invertedindex/format/posting_buffer.cppm`
**Total Keywords:** 173

---


## A

### `AllocatePlan`

```
    // Static allocation planning
    static u8 AllocatePlan(u8 current_capacity);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `access`

```

    // Typed row access methods
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `allocation`

```
// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 row...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `and`

```
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 col...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `available`

```
    u8 row_offsets_[8];
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns ...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## B

### `Buffer`

```

// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `BufferMemoryCopy`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `bool`

```
    // State tracking
    bool volatile buffer_validity_flag_;
    const PostingFields *field_configuration_;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `buffer`

```

export module infinity_core:posting_buffer;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `buffer_ptr`

```
    bool IsFull() const { return current_size_ >= column_capacity_; }
    static u8 *GetRow(u8 *buffer_ptr, u8 capacity, const PostingField *field_inf...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `buffer_validity_flag_`

```
    // State tracking
    bool volatile buffer_validity_flag_;
    const PostingFields *field_configuration_;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## C

### `Capacity`

```

    // Capacity and size queries
    u8 Capacity() const { return column_capacity_; }
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Check`

```
inline bool PostingBuffer::PushBack(u8 row_index, DataType data_value) {
    // Check if buffer needs expansion
    if (IsFull()) {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Clear`

```
    // Buffer management operations
    void Clear();
    bool SnapShot(PostingBuffer &target_buffer) const;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Compact`

```

// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Complete`

```
//     PushBack(row_index, data_value)
//     EndPushBack() // Complete current document
//
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Configuration`

```

    // Configuration access
    const PostingFields *GetPostingFields() const { return field_configuration_; }
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Const`

```
public:
    // Constructor and destructor
    PostingBuffer();
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Constructor`

```
public:
    // Constructor and destructor
    PostingBuffer();
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Current`

```
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns used

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `calculation`

```

// Static helper for row calculation
inline u8 *PostingBuffer::GetRow(u8 *buffer_ptr, u8 capacity, const PostingField *field_info) {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `capacity`

```
    u8 row_offsets_[8];
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns ...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `class`

```
// Growth strategy: 2 -> 16 -> 128 columns
export class PostingBuffer {
private:
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `column`

```
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 col...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `column_capacity_`

```
    u8 row_offsets_[8];
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns ...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `columns`

```
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 col...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `completion`

```

    // Mark completion of current document
    void EndPushBack() { current_size_ = current_size_ + 1; }
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `configuration`

```
    bool volatile buffer_validity_flag_;
    const PostingFields *field_configuration_;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `const`

```
    bool volatile buffer_validity_flag_;
    const PostingFields *field_configuration_;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `convenient`

```

    // Operator overload for convenient access
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `current`

```
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns used

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `current_capacity`

```
    // Static allocation planning
    static u8 AllocatePlan(u8 current_capacity);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `current_size_`

```
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns used

```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## D

### `Data`

```

    // Data insertion with type safety
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `DataType`

```
    // Data insertion with type safety
    template <typename DataType>
    bool PushBack(u8 row_index, DataType data_value);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Designed`

```
// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 row...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Dump`

```
    // Persistence operations
    void Dump(const std::shared_ptr<FileWriter> &output_file);
    void Load(const std::shared_ptr<FileReader> &input_fi...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `data`

```

// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `data_value`

```
    template <typename DataType>
    bool PushBack(u8 row_index, DataType data_value);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `dest_cols`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `destination`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `destructor`

```
public:
    // Constructor and destructor
    PostingBuffer();
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `document`

```

    // Mark completion of current document
    void EndPushBack() { current_size_ = current_size_ + 1; }
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `dynamic`

```
// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 row...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## E

### `EndPushBack`

```
    // Mark completion of current document
    void EndPushBack() { current_size_ = current_size_ + 1; }

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `each`

```
// Usage pattern for document processing:
//   For each document column:
//     PushBack(row_index, data_value)
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `efficient`

```
// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 row...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `expansion`

```
inline bool PostingBuffer::PushBack(u8 row_index, DataType data_value) {
    // Check if buffer needs expansion
    if (IsFull()) {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `export`

```

export module infinity_core:posting_buffer;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## F

### `FileReader`

```
    void Dump(const std::shared_ptr<FileWriter> &output_file);
    void Load(const std::shared_ptr<FileReader> &input_file);
};
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `FileWriter`

```
    // Persistence operations
    void Dump(const std::shared_ptr<FileWriter> &output_file);
    void Load(const std::shared_ptr<FileReader> &input_fi...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `For`

```
// Usage pattern for document processing:
//   For each document column:
//     PushBack(row_index, data_value)
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `false`

```
        if (!Reallocate()) {
            return false;
        }
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `field`

```

import :posting_field;
import :file_writer;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `field_configuration_`

```
    bool volatile buffer_validity_flag_;
    const PostingFields *field_configuration_;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `field_definitions`

```
    // Initialization with field configuration
    void Init(const PostingFields *field_definitions) {
        field_configuration_ = field_definition...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `field_info`

```
    bool IsFull() const { return current_size_ >= column_capacity_; }
    static u8 *GetRow(u8 *buffer_ptr, u8 capacity, const PostingField *field_inf...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `field_offset`

```
inline u8 *PostingBuffer::GetRow(u8 *buffer_ptr, u8 capacity, const PostingField *field_info) {
    u32 field_offset = field_info->offset_;
    if (!f...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `fields`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `file_writer`

```
import :posting_field;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `for`

```

// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## G

### `Generic`

```

    // Generic row access
    u8 *GetRow(u8 row_number);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Get`

```
    bool IsFull() const { return current_size_ >= column_capacity_; }
    static u8 *GetRow(u8 *buffer_ptr, u8 capacity, const PostingField *field_inf...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `GetPostingFields`

```
    // Configuration access
    const PostingFields *GetPostingFields() const { return field_configuration_; }

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `GetRow`

```
    bool IsFull() const { return current_size_ >= column_capacity_; }
    static u8 *GetRow(u8 *buffer_ptr, u8 capacity, const PostingField *field_inf...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `GetRowCount`

```
    inline size_t GetSizeInBytes() const { return column_capacity_ * field_configuration_->GetTotalSize(); }
    u8 GetRowCount() const { return field...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `GetRowTyped`

```
    template <typename DataType>
    DataType *GetRowTyped(u8 row_number);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `GetSize`

```
        field_configuration_ = field_definitions;
        for (size_t index = 0; index < field_definitions->GetSize(); ++index) {
            row_offs...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `GetSizeInBytes`

```
    u8 Size() const { return current_size_; }
    inline size_t GetSizeInBytes() const { return column_capacity_ * field_configuration_->GetTotalSize(...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `GetTotalSize`

```
    u8 Size() const { return current_size_; }
    inline size_t GetSizeInBytes() const { return column_capacity_ * field_configuration_->GetTotalSize(...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `GetValue`

```
        for (size_t index = 0; index < field_definitions->GetSize(); ++index) {
            row_offsets_[index] = field_definitions->GetValue(index)->...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Growth`

```
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 columns
export class PostingBuffer {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## H

### `helper`

```

    // Internal helper methods
    bool Reallocate();
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## I

### `Init`

```

    // Initialization with field configuration
    void Init(const PostingFields *field_definitions) {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Initialization`

```

    // Initialization with field configuration
    void Init(const PostingFields *field_definitions) {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Internal`

```

    // Internal helper methods
    bool Reallocate();
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `IsFull`

```
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source_size);
    bool IsFull...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `implementation`

```

// Template implementation for typed row access
template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `import`

```

import :posting_field;
import :file_writer;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `index`

```
        field_configuration_ = field_definitions;
        for (size_t index = 0; index < field_definitions->GetSize(); ++index) {
            row_offs...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `infinity`

```

export module infinity_core:posting_buffer;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:posting_buffer;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `inline`

```
    u8 Size() const { return current_size_; }
    inline size_t GetSizeInBytes() const { return column_capacity_ * field_configuration_->GetTotalSize(...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `input_file`

```
    void Dump(const std::shared_ptr<FileWriter> &output_file);
    void Load(const std::shared_ptr<FileReader> &input_file);
};
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `insertion`

```

    // Data insertion with type safety
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## L

### `Load`

```
    void Dump(const std::shared_ptr<FileWriter> &output_file);
    void Load(const std::shared_ptr<FileReader> &input_file);
};
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `layout`

```
private:
    // Memory management and layout
    u8 *volatile memory_buffer_;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## M

### `Mark`

```

    // Mark completion of current document
    void EndPushBack() { current_size_ = current_size_ + 1; }
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Maximum`

```
    u8 row_offsets_[8];
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns ...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Memory`

```
private:
    // Memory management and layout
    u8 *volatile memory_buffer_;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `management`

```
private:
    // Memory management and layout
    u8 *volatile memory_buffer_;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `maximum`

```
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 col...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `memory`

```
// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 row...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `memory_buffer_`

```
    // Memory management and layout
    u8 *volatile memory_buffer_;
    u8 row_offsets_[8];
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `methods`

```

    // Internal helper methods
    bool Reallocate();
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `needs`

```
inline bool PostingBuffer::PushBack(u8 row_index, DataType data_value) {
    // Check if buffer needs expansion
    if (IsFull()) {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `number`

```
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns used

```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## O

### `Operator`

```

    // Operator overload for convenient access
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `offset_`

```
        for (size_t index = 0; index < field_definitions->GetSize(); ++index) {
            row_offsets_[index] = field_definitions->GetValue(index)->...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `operations`

```

    // Buffer management operations
    void Clear();
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `operator`

```
    template <typename DataType>
    DataType *operator[](u8 row_index) {
        return (DataType *)GetRow(row_index);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `output_file`

```
    // Persistence operations
    void Dump(const std::shared_ptr<FileWriter> &output_file);
    void Load(const std::shared_ptr<FileReader> &input_fi...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `overload`

```

    // Operator overload for convenient access
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## P

### `Persistence`

```

    // Persistence operations
    void Dump(const std::shared_ptr<FileWriter> &output_file);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `PostingBuffer`

```

// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `PostingField`

```
    bool volatile buffer_validity_flag_;
    const PostingFields *field_configuration_;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `PostingFields`

```
    bool volatile buffer_validity_flag_;
    const PostingFields *field_configuration_;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `PushBack`

```
    template <typename DataType>
    bool PushBack(u8 row_index, DataType data_value);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `pattern`

```
//////////////////////////////////////////////////////////
// Usage pattern for document processing:
//   For each document column:
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `planning`

```

    // Static allocation planning
    static u8 AllocatePlan(u8 current_capacity);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `pointer`

```

    // Get typed pointer to row data
    DataType *row_data_ptr = GetRowTyped<DataType>(row_index);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `position`

```

    // Store the value at current position
    row_data_ptr[current_size_] = data_value;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `posting`

```

export module infinity_core:posting_buffer;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `posting_buffer`

```

export module infinity_core:posting_buffer;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `posting_field`

```

import :posting_field;
import :file_writer;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `private`

```
export class PostingBuffer {
private:
    // Memory management and layout
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `processing`

```
//////////////////////////////////////////////////////////
// Usage pattern for document processing:
//   For each document column:
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `public`

```

public:
    // Constructor and destructor
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## Q

### `queries`

```

    // Capacity and size queries
    u8 Capacity() const { return column_capacity_; }
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## R

### `Reallocate`

```
    // Internal helper methods
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const P...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `ReleaseBuffer`

```
    static u8 *GetRow(u8 *buffer_ptr, u8 capacity, const PostingField *field_info);
    void ReleaseBuffer(u8 *buffer_ptr, u8 capacity);
    void Rese...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Reserve`

```
    void ReleaseBuffer(u8 *buffer_ptr, u8 capacity);
    void Reserve(u8 required_size);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `required_size`

```
    void ReleaseBuffer(u8 *buffer_ptr, u8 capacity);
    void Reserve(u8 required_size);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `return`

```
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source_size);
    bool IsFull...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `row`

```
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 col...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `row_data_ptr`

```
    // Get typed pointer to row data
    DataType *row_data_ptr = GetRowTyped<DataType>(row_index);
    if (!row_data_ptr) {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `row_index`

```
    template <typename DataType>
    bool PushBack(u8 row_index, DataType data_value);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `row_number`

```
    template <typename DataType>
    DataType *GetRowTyped(u8 row_number);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `row_offsets_`

```
    u8 *volatile memory_buffer_;
    u8 row_offsets_[8];
    u8 volatile column_capacity_; // Maximum columns available
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `rows`

```
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 col...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## S

### `Size`

```
        field_configuration_ = field_definitions;
        for (size_t index = 0; index < field_definitions->GetSize(); ++index) {
            row_offs...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `SnapShot`

```
    void Clear();
    bool SnapShot(PostingBuffer &target_buffer) const;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `State`

```

    // State tracking
    bool volatile buffer_validity_flag_;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Static`

```

    // Static allocation planning
    static u8 AllocatePlan(u8 current_capacity);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Store`

```

    // Store the value at current position
    row_data_ptr[current_size_] = data_value;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Supports`

```
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 col...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `safety`

```

    // Data insertion with type safety
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `shared_ptr`

```
    // Persistence operations
    void Dump(const std::shared_ptr<FileWriter> &output_file);
    void Load(const std::shared_ptr<FileReader> &input_fi...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `size`

```
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns used

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `size_t`

```
        field_configuration_ = field_definitions;
        for (size_t index = 0; index < field_definitions->GetSize(); ++index) {
            row_offs...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `source`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `source_size`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `src_cols`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `static`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `std`

```
    // Persistence operations
    void Dump(const std::shared_ptr<FileWriter> &output_file);
    void Load(const std::shared_ptr<FileReader> &input_fi...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `storage`

```

// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `strategy`

```
// Supports up to 8 rows and 128 columns maximum
// Growth strategy: 2 -> 16 -> 128 columns
export class PostingBuffer {
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## T

### `Template`

```

// Template implementation for typed row access
template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `Typed`

```

    // Typed row access methods
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `target_buffer`

```
    void Clear();
    bool SnapShot(PostingBuffer &target_buffer) const;

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `template`

```
    // Data insertion with type safety
    template <typename DataType>
    bool PushBack(u8 row_index, DataType data_value);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `the`

```

    // Store the value at current position
    row_data_ptr[current_size_] = data_value;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `tracking`

```

    // State tracking
    bool volatile buffer_validity_flag_;
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `true`

```
    row_data_ptr[current_size_] = data_value;
    return true;
}
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `type`

```

    // Data insertion with type safety
    template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `typed`

```

    // Get typed pointer to row data
    DataType *row_data_ptr = GetRowTyped<DataType>(row_index);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `typename`

```
    // Data insertion with type safety
    template <typename DataType>
    bool PushBack(u8 row_index, DataType data_value);
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## U

### `Usage`

```
//////////////////////////////////////////////////////////
// Usage pattern for document processing:
//   For each document column:
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `u32`

```
inline u8 *PostingBuffer::GetRow(u8 *buffer_ptr, u8 capacity, const PostingField *field_info) {
    u32 field_offset = field_info->offset_;
    if (!f...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `uncompressed`

```

// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `usage`

```
// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 row...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `used`

```
    u8 volatile column_capacity_; // Maximum columns available
    u8 volatile current_size_;    // Current number of columns used

```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## V

### `value`

```
    template <typename DataType>
    bool PushBack(u8 row_index, DataType data_value);

```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `version`

```

// Const version of typed row access
template <typename DataType>
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `void`

```
    bool Reallocate();
    static void BufferMemoryCopy(u8 *destination, u8 dest_cols, u8 *source, u8 src_cols, const PostingFields *fields, u8 source...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)

### `volatile`

```
    // Memory management and layout
    u8 *volatile memory_buffer_;
    u8 row_offsets_[8];
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


## W

### `with`

```
// PostingBuffer: Compact storage for uncompressed posting data
// Designed for efficient memory usage with dynamic allocation
// Supports up to 8 row...
```

[↑ Back to docs](posting_buffer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
