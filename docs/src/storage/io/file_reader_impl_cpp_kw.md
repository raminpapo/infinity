# Keywords Index: file_reader_impl.cpp

**Source:** `src/storage/io/file_reader_impl.cpp`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `already_read_size_`

```
    }
    already_read_size_ = tmp_read_size;
    if (already_read_size_ == 0) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `assert`

```

#include <cassert>
#include <unistd.h>
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `auto`

```
    }
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!status.ok()) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `bool`

```

bool FileReader::Finished() const { return buffer_start_ + buffer_offset_ >= file_size_; }

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `buffer`

```

FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_si...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `buffer_length_`

```
    buffer_start_ += buffer_offset_;
    buffer_offset_ = buffer_length_ = 0;

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `buffer_offset_`

```
FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_siz...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `buffer_size`

```

FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_si...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `buffer_size_`

```
FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_siz...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `buffer_start_`

```
FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_siz...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>
#include <unistd.h>
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `char`

```
    if (buffer_size != 0) {
        data_ = std::make_unique<char[]>(buffer_size);
    }
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `const`

```

FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_si...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `current_offset`

```
#ifndef NDEBUG
    auto current_offset = lseek(file_handle_->FileDescriptor(), 0, SEEK_CUR);
    assert(buffer_start_ == static_cast<size_t>(current_o...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## D

### `DataCorrupted`

```
    if (already_read_size_ == 0) {
        RecoverableError(Status::DataCorrupted(file_handle_->Path()));
    }
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `DataIOError`

```
        if (already_read_size_ != read_size) {
            RecoverableError(Status::DataIOError(fmt::format("No enough data reading from {}", file_han...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `data`

```
FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_siz...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `data_`

```
FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_siz...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `else`

```
        buffer_length_ = file_size_ - buffer_start_;
    else
        buffer_length_ = buffer_size_;
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `endif`

```
    assert(buffer_start_ == static_cast<size_t>(current_offset));
#endif
    auto [tmp_read_size, status] = file_handle_->Read(data_.get(), buffer_len...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `enough`

```
        if (already_read_size_ != read_size) {
            RecoverableError(Status::DataIOError(fmt::format("No enough data reading from {}", file_han...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `exception`

```
import :status;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## F

### `FileAccessMode`

```
    }
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!status.ok()) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `FileDescriptor`

```
#ifndef NDEBUG
    auto current_offset = lseek(file_handle_->FileDescriptor(), 0, SEEK_CUR);
    assert(buffer_start_ == static_cast<size_t>(current_o...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `FileReader`

```

FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_si...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `FileSize`

```
    file_handle_ = std::move(file_handle);
    file_size_ = file_handle_->FileSize();
}
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `Finished`

```

bool FileReader::Finished() const { return buffer_start_ + buffer_offset_ >= file_size_; }

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `Fixme`

```
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_size_(buffer_size) {
    // Fixme: These two functions might throw exce...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `file_handle`

```
    }
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!status.ok()) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `file_handle_`

```

    file_handle_ = std::move(file_handle);
    file_size_ = file_handle_->FileSize();
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `file_reader`

```

module infinity_core:file_reader.impl;

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `file_size_`

```
    file_handle_ = std::move(file_handle);
    file_size_ = file_handle_->FileSize();
}
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `fmt`

```
        if (already_read_size_ != read_size) {
            RecoverableError(Status::DataIOError(fmt::format("No enough data reading from {}", file_han...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `format`

```
        if (already_read_size_ != read_size) {
            RecoverableError(Status::DataIOError(fmt::format("No enough data reading from {}", file_han...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `from`

```
        if (already_read_size_ != read_size) {
            RecoverableError(Status::DataIOError(fmt::format("No enough data reading from {}", file_han...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `functions`

```
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_size_(buffer_size) {
    // Fixme: These two functions might throw exce...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## G

### `GetFilePointer`

```

u64 FileReader::GetFilePointer() const { return buffer_start_ + buffer_offset_; }

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `get`

```
#endif
    auto [tmp_read_size, status] = file_handle_->Read(data_.get(), buffer_length_);
    if (!status.ok()) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `ifndef`

```
        buffer_length_ = buffer_size_;
#ifndef NDEBUG
    auto current_offset = lseek(file_handle_->FileDescriptor(), 0, SEEK_CUR);
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `import`

```

import :file_reader;
import :status;
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `include`

```

#include <cassert>
#include <unistd.h>
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:file_reader.impl;

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:file_reader.impl;

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `lseek`

```
#ifndef NDEBUG
    auto current_offset = lseek(file_handle_->FileDescriptor(), 0, SEEK_CUR);
    assert(buffer_start_ == static_cast<size_t>(current_o...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## M

### `make_unique`

```
    if (buffer_size != 0) {
        data_ = std::make_unique<char[]>(buffer_size);
    }
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `memcpy`

```
        if (read_size <= (buffer_length_ - buffer_offset_)) {
            std::memcpy(buffer, data_.get() + buffer_offset_, read_size);
            bu...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `might`

```
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_size_(buffer_size) {
    // Fixme: These two functions might throw exce...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `move`

```

    file_handle_ = std::move(file_handle);
    file_size_ = file_handle_->FileSize();
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## N

### `NDEBUG`

```
        buffer_length_ = buffer_size_;
#ifndef NDEBUG
    auto current_offset = lseek(file_handle_->FileDescriptor(), 0, SEEK_CUR);
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `nullptr`

```
FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_siz...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## O

### `Open`

```
    }
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!status.ok()) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## P

### `Path`

```
    if (already_read_size_ == 0) {
        RecoverableError(Status::DataCorrupted(file_handle_->Path()));
    }
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `path`

```

FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_si...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `path_`

```
FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_siz...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `pos`

```

void FileReader::Seek(const u64 pos) {
    if (pos >= buffer_start_ && pos < (buffer_start_ + buffer_length_)) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## R

### `ReFill`

```

void FileReader::ReFill() {
    buffer_start_ += buffer_offset_;
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `Read`

```

FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_si...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `read_size`

```
#endif
    auto [tmp_read_size, status] = file_handle_->Read(data_.get(), buffer_length_);
    if (!status.ok()) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `reading`

```
        if (already_read_size_ != read_size) {
            RecoverableError(Status::DataIOError(fmt::format("No enough data reading from {}", file_han...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `return`

```

bool FileReader::Finished() const { return buffer_start_ + buffer_offset_ >= file_size_; }

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## S

### `SEEK_CUR`

```
#ifndef NDEBUG
    auto current_offset = lseek(file_handle_->FileDescriptor(), 0, SEEK_CUR);
    assert(buffer_start_ == static_cast<size_t>(current_o...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `Seek`

```

void FileReader::Seek(const u64 pos) {
    if (pos >= buffer_start_ && pos < (buffer_start_ + buffer_length_)) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `Status`

```
    if (already_read_size_ == 0) {
        RecoverableError(Status::DataCorrupted(file_handle_->Path()));
    }
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `size_t`

```

FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_si...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `start`

```
FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_siz...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `static_cast`

```
    auto current_offset = lseek(file_handle_->FileDescriptor(), 0, SEEK_CUR);
    assert(buffer_start_ == static_cast<size_t>(current_offset));
#endif
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `status`

```
import :file_reader;
import :status;
import :infinity_exception;
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `std`

```
#include <cassert>
#include <unistd.h>

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `string`

```

FileReader::FileReader(const std::string &path, size_t buffer_size)
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_si...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## T

### `These`

```
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_size_(buffer_size) {
    // Fixme: These two functions might throw exce...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `throw`

```
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_size_(buffer_size) {
    // Fixme: These two functions might throw exce...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `tmp_read_size`

```
#endif
    auto [tmp_read_size, status] = file_handle_->Read(data_.get(), buffer_length_);
    if (!status.ok()) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `two`

```
    : path_(path), data_{nullptr}, buffer_offset_(0), buffer_start_(0), buffer_size_(buffer_size) {
    // Fixme: These two functions might throw exce...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `u64`

```
        } else {
            u64 start = buffer_length_ - buffer_offset_;
            if (start > 0) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `unistd`

```
#include <cassert>
#include <unistd.h>

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `VirtualStore`

```
    }
    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!status.ok()) {
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;

```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `void`

```

void FileReader::ReFill() {
    buffer_start_ += buffer_offset_;
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
