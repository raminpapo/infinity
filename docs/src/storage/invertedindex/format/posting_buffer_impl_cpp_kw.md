# Keywords Index: posting_buffer_impl.cpp

**Source:** `src/storage/invertedindex/format/posting_buffer_impl.cpp`
**Total Keywords:** 146

---


## A

### `AllocatePlan`

```
    u8 *previous_buffer = (u8 *)memory_buffer_;
    u8 expanded_capacity = AllocatePlan(previous_capacity);

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Atomic`

```

    // Atomic snapshot with consistency check
    do {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `allocated`

```

// Destructor - clean up allocated memory
PostingBuffer::~PostingBuffer() { ReleaseBuffer(memory_buffer_, column_capacity_); }
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `allocation`

```

// Static allocation planning strategy
u8 PostingBuffer::AllocatePlan(u8 current_capacity) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `atomically`

```

    // Update buffer state atomically
    buffer_validity_flag_ = false;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## B

### `BufferMemoryCopy`

```
    // Copy existing data to new buffer
    BufferMemoryCopy(expanded_buffer, expanded_capacity, (u8 *)memory_buffer_, column_capacity_, field_configu...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `between`

```

// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `bool`

```
// Reallocate buffer with larger capacity
bool PostingBuffer::Reallocate() {
    u8 previous_capacity = column_capacity_;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `buffer`

```

module infinity_core:posting_buffer.impl;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `buffer_ptr`

```
// Release allocated buffer memory
void PostingBuffer::ReleaseBuffer(u8 *buffer_ptr, u8 capacity) {
    if (buffer_ptr == nullptr || capacity == 0) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `buffer_validity_flag_`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `buffers`

```

// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## C

### `Calculate`

```

    // Calculate new buffer size
    size_t total_buffer_size = expanded_capacity * field_configuration_->GetTotalSize();
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Capture`

```

    // Capture current state for snapshot
    u8 snapshot_data_size = current_size_;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Check`

```

    // Check if expansion is possible
    if (expanded_capacity == previous_capacity) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Clear`

```

// Clear buffer contents
void PostingBuffer::Clear() { current_size_ = 0; }
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Constructor`

```

// Constructor - initialize empty buffer state
PostingBuffer::PostingBuffer()
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Copy`

```

    // Copy existing data to new buffer
    BufferMemoryCopy(expanded_buffer, expanded_capacity, (u8 *)memory_buffer_, column_capacity_, field_config...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Create`

```

// Create snapshot of current buffer state
bool PostingBuffer::SnapShot(PostingBuffer &target_buffer) const {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `capacity`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `captured_buffer`

```
    u8 captured_capacity = 0;
    u8 *captured_buffer = memory_buffer_;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `captured_capacity`

```

    u8 captured_capacity = 0;
    u8 *captured_buffer = memory_buffer_;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `case`

```

    // Handle empty buffer case
    if (memory_buffer_ == nullptr || current_size_ == 0) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `char`

```
            u8 *row_buffer = GetRow(field_index);
            output_file->Write((char *)row_buffer, (u32)current_size_ * field_info->GetSize());
    ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `check`

```

    // Atomic snapshot with consistency check
    do {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `clean`

```

// Destructor - clean up allocated memory
PostingBuffer::~PostingBuffer() { ReleaseBuffer(memory_buffer_, column_capacity_); }
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `column_capacity_`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `compatibility`

```

    // Validate row count compatibility
    if (target_buffer.GetRowCount() != field_configuration_->GetSize()) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `consistency`

```

    // Atomic snapshot with consistency check
    do {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `const`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `contents`

```

// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `count`

```

    // Validate row count compatibility
    if (target_buffer.GetRowCount() != field_configuration_->GetSize()) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `cstdlib`

```

#include <cstdlib>

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `current`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `current_capacity`

```
// Static allocation planning strategy
u8 PostingBuffer::AllocatePlan(u8 current_capacity) {
    if (current_capacity < 2) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `current_size_`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## D

### `Destructor`

```

// Destructor - clean up allocated memory
PostingBuffer::~PostingBuffer() { ReleaseBuffer(memory_buffer_, column_capacity_); }
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Dump`

```

// Dump buffer contents to file
void PostingBuffer::Dump(const std::shared_ptr<FileWriter> &output_file) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `data`

```

    // Copy existing data to new buffer
    BufferMemoryCopy(expanded_buffer, expanded_capacity, (u8 *)memory_buffer_, column_capacity_, field_config...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `dest_columns`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `destination`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `different`

```

// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## E

### `Early`

```
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_columns, const PostingFields *fields, u8 source_size) {
    ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Ensure`

```
    if (current_size_ > 0) {
        // Ensure buffer has sufficient capacity
        Reserve(column_capacity_);
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `each`

```

    // Copy each field's data
    for (u8 field_index = 0; field_index < fields->GetSize(); ++field_index) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `else`

```
        return 2;
    } else if (current_capacity < 16) {
        return 16;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `empty`

```

// Constructor - initialize empty buffer state
PostingBuffer::PostingBuffer()
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `existing`

```

    // Copy existing data to new buffer
    BufferMemoryCopy(expanded_buffer, expanded_capacity, (u8 *)memory_buffer_, column_capacity_, field_config...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `expanded_buffer`

```
    size_t total_buffer_size = expanded_capacity * field_configuration_->GetTotalSize();
    u8 *expanded_buffer = (u8 *)malloc(total_buffer_size);

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `expanded_capacity`

```
    u8 *previous_buffer = (u8 *)memory_buffer_;
    u8 expanded_capacity = AllocatePlan(previous_capacity);

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `expansion`

```

    // Check if expansion is possible
    if (expanded_capacity == previous_capacity) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## F

### `FileReader`

```
// Load buffer contents from file
void PostingBuffer::Load(const std::shared_ptr<FileReader> &input_file) {
    current_size_ = input_file->ReadVInt()...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `FileWriter`

```
// Dump buffer contents to file
void PostingBuffer::Dump(const std::shared_ptr<FileWriter> &output_file) {
    output_file->WriteVInt(current_size_);
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `false`

```
    if (expanded_capacity == previous_capacity) {
        return false;
    }
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `field`

```
import :index_defines;
import :posting_field;
import :file_writer;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `field_configuration_`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `field_index`

```
    // Copy each field's data
    for (u8 field_index = 0; field_index < fields->GetSize(); ++field_index) {
        const PostingField *field_info = ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `field_info`

```
    for (u8 field_index = 0; field_index < fields->GetSize(); ++field_index) {
        const PostingField *field_info = fields->GetValue(field_index);...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `fields`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `file`

```
import :posting_field;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `file_writer`

```
import :posting_field;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `for`

```
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_columns, const PostingFields *fields, u8 source_size) {
    ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `free`

```
    }
    free((void *)buffer_ptr);
}
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `from`

```

// Load buffer contents from file
void PostingBuffer::Load(const std::shared_ptr<FileReader> &input_file) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## G

### `GetRow`

```
        const PostingField *field_info = fields->GetValue(field_index);
        std::memcpy(GetRow(destination, dest_columns, field_info), GetRow(sour...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `GetRowCount`

```
    // Validate row count compatibility
    if (target_buffer.GetRowCount() != field_configuration_->GetSize()) {
        return false;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `GetSize`

```
    // Copy each field's data
    for (u8 field_index = 0; field_index < fields->GetSize(); ++field_index) {
        const PostingField *field_info = ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `GetTotalSize`

```
    // Calculate new buffer size
    size_t total_buffer_size = expanded_capacity * field_configuration_->GetTotalSize();
    u8 *expanded_buffer = (u...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `GetValue`

```
    for (u8 field_index = 0; field_index < fields->GetSize(); ++field_index) {
        const PostingField *field_info = fields->GetValue(field_index);...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## H

### `Handle`

```

    // Handle empty buffer case
    if (memory_buffer_ == nullptr || current_size_ == 0) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `has`

```
    if (current_size_ > 0) {
        // Ensure buffer has sufficient capacity
        Reserve(column_capacity_);
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## I

### `impl`

```

module infinity_core:posting_buffer.impl;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `import`

```

import :posting_buffer;
import :index_defines;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `include`

```

#include <cstdlib>

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `index_defines`

```
import :posting_buffer;
import :index_defines;
import :posting_field;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:posting_buffer.impl;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:posting_buffer.impl;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `initialize`

```

// Constructor - initialize empty buffer state
PostingBuffer::PostingBuffer()
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `input_file`

```
// Load buffer contents from file
void PostingBuffer::Load(const std::shared_ptr<FileReader> &input_file) {
    current_size_ = input_file->ReadVInt()...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `invalid`

```
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_columns, const PostingFields *fields, u8 source_size) {
    ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## L

### `Load`

```

// Load buffer contents from file
void PostingBuffer::Load(const std::shared_ptr<FileReader> &input_file) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `larger`

```

// Reallocate buffer with larger capacity
bool PostingBuffer::Reallocate() {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## M

### `MAX_DOC_PER_RECORD`

```
    }
    return MAX_DOC_PER_RECORD;
}
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `malloc`

```
    size_t total_buffer_size = expanded_capacity * field_configuration_->GetTotalSize();
    u8 *expanded_buffer = (u8 *)malloc(total_buffer_size);

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `memcpy`

```
        const PostingField *field_info = fields->GetValue(field_index);
        std::memcpy(GetRow(destination, dest_columns, field_info), GetRow(sour...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `memory`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `memory_buffer_`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `needed`

```

    // Calculate total memory needed
    size_t total_memory_size = required_capacity * field_configuration_->GetTotalSize();
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `new`

```

    // Calculate new buffer size
    size_t total_buffer_size = expanded_capacity * field_configuration_->GetTotalSize();
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `new_buffer_ptr`

```
    size_t total_memory_size = required_capacity * field_configuration_->GetTotalSize();
    u8 *new_buffer_ptr = (u8 *)malloc(total_memory_size);

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `nullptr`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## O

### `old`

```

    // Release old buffer
    ReleaseBuffer(previous_buffer, previous_capacity);
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `output_file`

```
// Dump buffer contents to file
void PostingBuffer::Dump(const std::shared_ptr<FileWriter> &output_file) {
    output_file->WriteVInt(current_size_);
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## P

### `PostingBuffer`

```
// Constructor - initialize empty buffer state
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), bu...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `PostingField`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `PostingFields`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `planning`

```

// Static allocation planning strategy
u8 PostingBuffer::AllocatePlan(u8 current_capacity) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `pointers`

```

    // Update buffer pointers
    memory_buffer_ = new_buffer_ptr;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `possible`

```

    // Check if expansion is possible
    if (expanded_capacity == previous_capacity) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `posting_buffer`

```

module infinity_core:posting_buffer.impl;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `posting_field`

```
import :index_defines;
import :posting_field;
import :file_writer;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `present`

```

    // Copy existing data if present
    if (memory_buffer_ != nullptr) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `previous_buffer`

```
    u8 previous_capacity = column_capacity_;
    u8 *previous_buffer = (u8 *)memory_buffer_;
    u8 expanded_capacity = AllocatePlan(previous_capacity...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `previous_capacity`

```
bool PostingBuffer::Reallocate() {
    u8 previous_capacity = column_capacity_;
    u8 *previous_buffer = (u8 *)memory_buffer_;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## R

### `Read`

```
// Load buffer contents from file
void PostingBuffer::Load(const std::shared_ptr<FileReader> &input_file) {
    current_size_ = input_file->ReadVInt()...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `ReadVInt`

```
void PostingBuffer::Load(const std::shared_ptr<FileReader> &input_file) {
    current_size_ = input_file->ReadVInt();
    column_capacity_ = input_fil...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Reallocate`

```

// Reallocate buffer with larger capacity
bool PostingBuffer::Reallocate() {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Release`

```
// Destructor - clean up allocated memory
PostingBuffer::~PostingBuffer() { ReleaseBuffer(memory_buffer_, column_capacity_); }

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `ReleaseBuffer`

```
// Destructor - clean up allocated memory
PostingBuffer::~PostingBuffer() { ReleaseBuffer(memory_buffer_, column_capacity_); }

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Reserve`

```
        // Ensure buffer has sufficient capacity
        Reserve(column_capacity_);

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `required_capacity`

```
// Reserve buffer capacity
void PostingBuffer::Reserve(u8 required_capacity) {
    // Skip if capacity is sufficient
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `return`

```
    if (expanded_capacity == previous_capacity) {
        return false;
    }
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `row`

```
            const PostingField *field_info = field_configuration_->GetValue(field_index);
            u8 *row_buffer = GetRow(field_index);
          ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `row_buffer`

```
            const PostingField *field_info = field_configuration_->GetValue(field_index);
            u8 *row_buffer = GetRow(field_index);
          ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## S

### `Skip`

```
void PostingBuffer::Reserve(u8 required_capacity) {
    // Skip if capacity is sufficient
    if (required_capacity <= 0 || (memory_buffer_ != nullptr...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `SnapShot`

```
// Create snapshot of current buffer state
bool PostingBuffer::SnapShot(PostingBuffer &target_buffer) const {
    target_buffer.Clear();
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `Static`

```

// Static allocation planning strategy
u8 PostingBuffer::AllocatePlan(u8 current_capacity) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `shared_ptr`

```
// Dump buffer contents to file
void PostingBuffer::Dump(const std::shared_ptr<FileWriter> &output_file) {
    output_file->WriteVInt(current_size_);
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `size`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `size_t`

```
    // Calculate new buffer size
    size_t total_buffer_size = expanded_capacity * field_configuration_->GetTotalSize();
    u8 *expanded_buffer = (u...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `snapshot`

```

// Create snapshot of current buffer state
bool PostingBuffer::SnapShot(PostingBuffer &target_buffer) const {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `snapshot_data_size`

```
    // Capture current state for snapshot
    u8 snapshot_data_size = current_size_;

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `source`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `source_size`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `src_columns`

```
// Copy buffer contents between different capacity buffers
void PostingBuffer::BufferMemoryCopy(u8 *destination, u8 dest_columns, u8 *source, u8 src_c...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `state`

```

// Constructor - initialize empty buffer state
PostingBuffer::PostingBuffer()
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `std`

```

#include <cstdlib>

```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `strategy`

```

// Static allocation planning strategy
u8 PostingBuffer::AllocatePlan(u8 current_capacity) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `sufficient`

```
    if (current_size_ > 0) {
        // Ensure buffer has sufficient capacity
        Reserve(column_capacity_);
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## T

### `target`

```
// Create snapshot of current buffer state
bool PostingBuffer::SnapShot(PostingBuffer &target_buffer) const {
    target_buffer.Clear();
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `target_buffer`

```
// Create snapshot of current buffer state
bool PostingBuffer::SnapShot(PostingBuffer &target_buffer) const {
    target_buffer.Clear();
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `total`

```
    // Calculate new buffer size
    size_t total_buffer_size = expanded_capacity * field_configuration_->GetTotalSize();
    u8 *expanded_buffer = (u...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `total_buffer_size`

```
    // Calculate new buffer size
    size_t total_buffer_size = expanded_capacity * field_configuration_->GetTotalSize();
    u8 *expanded_buffer = (u...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `total_memory_size`

```
    // Calculate total memory needed
    size_t total_memory_size = required_capacity * field_configuration_->GetTotalSize();
    u8 *new_buffer_ptr =...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `true`

```
PostingBuffer::PostingBuffer()
    : memory_buffer_(nullptr), column_capacity_(0), current_size_(0), buffer_validity_flag_(true), field_configuration_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## U

### `Update`

```

    // Update buffer state atomically
    buffer_validity_flag_ = false;
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `u32`

```
            u8 *row_buffer = GetRow(field_index);
            output_file->Write((char *)row_buffer, (u32)current_size_ * field_info->GetSize());
    ...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## V

### `Validate`

```

    // Validate row count compatibility
    if (target_buffer.GetRowCount() != field_configuration_->GetSize()) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `void`

```
// Release allocated buffer memory
void PostingBuffer::ReleaseBuffer(u8 *buffer_ptr, u8 capacity) {
    if (buffer_ptr == nullptr || capacity == 0) {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


## W

### `Write`

```
// Dump buffer contents to file
void PostingBuffer::Dump(const std::shared_ptr<FileWriter> &output_file) {
    output_file->WriteVInt(current_size_);
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `WriteVInt`

```
void PostingBuffer::Dump(const std::shared_ptr<FileWriter> &output_file) {
    output_file->WriteVInt(current_size_);
    output_file->WriteVInt(colum...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `while`

```
                         snapshot_data_size);
    } while (!buffer_validity_flag_ || memory_buffer_ != captured_buffer || column_capacity_ > captured_...
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)

### `with`

```

// Reallocate buffer with larger capacity
bool PostingBuffer::Reallocate() {
```

[↑ Back to docs](posting_buffer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
