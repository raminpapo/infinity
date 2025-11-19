# Keywords Index: file_writer_impl.cpp

**Source:** `src/storage/io/file_writer_impl.cpp`
**Total Keywords:** 126

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `Append`

```
    }
    file_handle_->Append(data_.get(), offset_);
    total_written_ += offset_;
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `auto`

```
    // Fixme: Open file out of constructor
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `buffer`

```

FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), tota...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `buffer_size`

```

FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), tota...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `buffer_size_`

```
FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `byte_count1`

```
    while (start_pos < end_pos) {
        i64 byte_count1 = end_pos - start_pos;
        i64 byte_count2 = buffer_size_ - offset_;
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `byte_count2`

```
        i64 byte_count1 = end_pos - start_pos;
        i64 byte_count2 = buffer_size_ - offset_;
        i64 to_write = std::min(byte_count1, byte_cou...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `bytes_count`

```

void FileWriter::Write(const char *buffer, size_t bytes_count) {
    auto *start_pos = const_cast<char *>(buffer);
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `char`

```
FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `const`

```

FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), tota...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `const_cast`

```
void FileWriter::Write(const char *buffer, size_t bytes_count) {
    auto *start_pos = const_cast<char *>(buffer);
    char *end_pos = start_pos + byt...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `constructor`

```
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total_written_(0), buffer_size_(buffer_size) {
    // Fixme: Open file ou...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## D

### `data_`

```
FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `end_pos`

```
    auto *start_pos = const_cast<char *>(buffer);
    char *end_pos = start_pos + bytes_count;
    while (start_pos < end_pos) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## F

### `FileAccessMode`

```
    // Fixme: Open file out of constructor
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `FileSize`

```

i64 FileWriter::GetFileSize() { return file_handle_->FileSize() + offset_; }

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `FileWriter`

```

FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), tota...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `Fixme`

```
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total_written_(0), buffer_size_(buffer_size) {
    // Fixme: Open file ou...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `Flush`

```
    if (offset_ == buffer_size_) {
        Flush();
    }
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `file_handle_`

```
    }
    file_handle_ = std::move(file_handle);
}
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `file_writer`

```

module infinity_core:file_writer.impl;

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## G

### `GetFileSize`

```

i64 FileWriter::GetFileSize() { return file_handle_->FileSize() + offset_; }

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `get`

```
        i64 to_write = std::min(byte_count1, byte_count2);
        std::memcpy(data_.get() + offset_, start_pos, to_write);
        offset_ += to_writ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `i16`

```

void FileWriter::WriteShort(const i16 i) {
    WriteByte(static_cast<u8>(i >> 8));
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `i32`

```

void FileWriter::WriteInt(const i32 i) {
    WriteByte((u8)(i >> 24));
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `i64`

```

void FileWriter::WriteLong(const i64 i) {
    WriteInt((i32)(i >> 32));
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `import`

```

import :file_writer;
import :virtual_store;
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:file_writer.impl;

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:file_writer.impl;

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `infinity_exception`

```
import :local_file_handle;
import :infinity_exception;

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;
import :infinity_exception;
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## M

### `make_unique`

```
FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `memcpy`

```
        i64 to_write = std::min(byte_count1, byte_count2);
        std::memcpy(data_.get() + offset_, start_pos, to_write);
        offset_ += to_writ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `min`

```
        i64 byte_count2 = buffer_size_ - offset_;
        i64 to_write = std::min(byte_count1, byte_count2);
        std::memcpy(data_.get() + offset_...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `module`

```

module infinity_core:file_writer.impl;

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `move`

```
    }
    file_handle_ = std::move(file_handle);
}
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## O

### `Open`

```
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total_written_(0), buffer_size_(buffer_size) {
    // Fixme: Open file ou...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `offset_`

```
FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `out`

```
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total_written_(0), buffer_size_(buffer_size) {
    // Fixme: Open file ou...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## P

### `path`

```

FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), tota...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `path_`

```
FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `return`

```
    if (offset_ == 0) {
        return;
    }
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `Sync`

```

void FileWriter::Sync() {
    Flush();
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `size_t`

```

FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), tota...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `start_pos`

```
void FileWriter::Write(const char *buffer, size_t bytes_count) {
    auto *start_pos = const_cast<char *>(buffer);
    char *end_pos = start_pos + byt...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `static_cast`

```
void FileWriter::WriteShort(const i16 i) {
    WriteByte(static_cast<u8>(i >> 8));
    WriteByte(static_cast<u8>(i));
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `status`

```
    // Fixme: Open file out of constructor
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `string`

```

FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), tota...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## T

### `TotalWrittenBytes`

```

size_t FileWriter::TotalWrittenBytes() const { return total_written_ + offset_; }

```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `to_write`

```
        i64 byte_count2 = buffer_size_ - offset_;
        i64 to_write = std::min(byte_count1, byte_count2);
        std::memcpy(data_.get() + offset_...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `total_written_`

```
FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), total...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `u32`

```
void FileWriter::WriteVInt(const i32 vi) {
    u32 i = vi;
    while ((i & ~0x7F) != 0) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `u64`

```
void FileWriter::WriteVLong(const i64 vi) {
    u64 i = vi;
    while ((i & ~0x7F) != 0) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `u8`

```

void FileWriter::WriteByte(const u8 b) {
    if (offset_ == buffer_size_) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `VirtualStore`

```
    // Fixme: Open file out of constructor
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `virtual_store`

```
import :file_writer;
import :virtual_store;
import :local_file_handle;
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `void`

```

void FileWriter::WriteByte(const u8 b) {
    if (offset_ == buffer_size_) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `Write`

```

FileWriter::FileWriter(const std::string &path, size_t buffer_size)
    : path_(path), data_(std::make_unique<char[]>(buffer_size)), offset_(0), tota...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `WriteByte`

```

void FileWriter::WriteByte(const u8 b) {
    if (offset_ == buffer_size_) {
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `WriteInt`

```

void FileWriter::WriteInt(const i32 i) {
    WriteByte((u8)(i >> 24));
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `WriteLong`

```

void FileWriter::WriteLong(const i64 i) {
    WriteInt((i32)(i >> 32));
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `WriteShort`

```

void FileWriter::WriteShort(const i16 i) {
    WriteByte(static_cast<u8>(i >> 8));
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `WriteVInt`

```

void FileWriter::WriteVInt(const i32 vi) {
    u32 i = vi;
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `WriteVLong`

```

void FileWriter::WriteVLong(const i64 vi) {
    u64 i = vi;
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `while`

```
    u32 i = vi;
    while ((i & ~0x7F) != 0) {
        WriteByte((u8)((i & 0x7f) | 0x80));
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_writer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
