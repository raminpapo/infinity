# Keywords Index: data_file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/data_file_worker_impl.cpp`
**Total Keywords:** 193

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `AllocateInMemory`

```

void DataFileWorker::AllocateInMemory() {
    if (data_ != nullptr) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Append`

```
    u64 magic_number = 0x00dd3344;
    Status status = file_handle_->Append(&magic_number, sizeof(magic_number));
    if (!status.ok()) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `allocated`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `already`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `auto`

```
    u64 magic_number{0};
    auto [nbytes1, status1] = file_handle_->Read(&magic_number, sizeof(magic_number));
    if (!status1.ok()) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Buffer`

```
    if (buffer_size_ == 0) {
        UnrecoverableError("Buffer size is 0.");
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `been`

```
    if (data_ == nullptr) {
        UnrecoverableError("Data has not been set.");
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `body`

```

    // file body
    data_ = static_cast<void *>(new char[buffer_size_]);
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `bool`

```
// FIXME: to_spill
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File structure:
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `buffer`

```
                               std::shared_ptr<std::string> file_name,
                               size_t buffer_size,
                            ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `buffer_size`

```
                               std::shared_ptr<std::string> file_name,
                               size_t buffer_size,
                            ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `buffer_size_`

```
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(file_dir), std::move(file_name), persistence_manager),
      buffer_size_(buffer_...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `bytes`

```
        hex_stream << std::setw(2) << static_cast<unsigned int>(static_cast<const u8 *>(data_)[i]);
        if ((i + 1) % 8 == 0 && i + 1 < log_size) ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `char`

```
    }
    data_ = static_cast<void *>(new char[buffer_size_]{});
}
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `checksum`

```
    // - data buffer
    // - footer: checksum

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `const`

```
// FIXME: to_spill
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File structure:
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `const_cast`

```

    status = file_handle_->Append(const_cast<size_t *>(&buffer_size_), sizeof(buffer_size_));
    if (!status.ok()) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `ctx`

```
// FIXME: to_spill
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File structure:
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## D

### `Data`

```

DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `DataFileWorker`

```

DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `DataIOError`

```
    if (file_size < sizeof(u64) * 3) {
        Status status = Status::DataIOError(fmt::format("Incorrect file length {}.", file_size));
        Recov...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `data`

```

module infinity_core:data_file_worker.impl;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `data_`

```

module infinity_core:data_file_worker.impl;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `data_dir`

```

DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `data_file_worker`

```

module infinity_core:data_file_worker.impl;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `data_size`

```

    size_t data_size = data_size_.load();
    status = file_handle_->Append(data_, data_size);
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `data_size_`

```

    size_t data_size = data_size_.load();
    status = file_handle_->Append(data_, data_size);
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `defer_fn`

```
    }
    prepare_success = true; // Not run defer_fn
    return true;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `delete`

```
    }
    delete[] static_cast<char *>(data_);
    data_ = nullptr;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## E

### `Expect`

```
    if (nbytes3 != buffer_size_) {
        Status status = Status::DataIOError(fmt::format("Expect to read buffer with size: {}, but {} bytes is read"...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `error`

```
    if (magic_number != 0x00dd3344) {
        Status status = Status::DataIOError(fmt::format("Read magic error, {} != 0x00dd3344.", magic_number));
 ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `every`

```
        hex_stream << std::setw(2) << static_cast<unsigned int>(static_cast<const u8 *>(data_)[i]);
        if ((i + 1) % 8 == 0 && i + 1 < log_size) ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## F

### `FIXME`

```

// FIXME: to_spill
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `File`

```

DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `FileWorker`

```

DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `FileWorkerSaveCtx`

```
// FIXME: to_spill
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File structure:
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `FreeFromMmapImpl`

```

void DataFileWorker::FreeFromMmapImpl() {}

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `FreeInMemory`

```
    if (data_ != nullptr) {
        FreeInMemory();
        data_ = nullptr;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `file_dir`

```
                               std::shared_ptr<std::string> temp_dir,
                               std::shared_ptr<std::string> file_dir,
          ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `file_handle_`

```
    u64 magic_number = 0x00dd3344;
    Status status = file_handle_->Append(&magic_number, sizeof(magic_number));
    if (!status.ok()) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `file_name`

```
                               std::shared_ptr<std::string> file_dir,
                               std::shared_ptr<std::string> file_name,
         ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `file_size`

```

void DataFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `fmt`

```
    }
    LOG_TRACE(fmt::format("DataFileWorker::WriteToFileImpl data: data_={:p}, size={}, hex={}", data_, data_size, hex_stream.str()));

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `footer`

```
    // - data buffer
    // - footer: checksum

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `format`

```
    }
    LOG_TRACE(fmt::format("DataFileWorker::WriteToFileImpl data: data_={:p}, size={}, hex={}", data_, data_size, hex_stream.str()));

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `freed`

```
    if (data_ == nullptr) {
        UnrecoverableError("Data is already freed.");
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `from_spill`

```

void DataFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## H

### `has`

```
    if (data_ == nullptr) {
        UnrecoverableError("Data has not been set.");
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `header`

```
    // File structure:
    // - header: magic number
    // - header: buffer size
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `hex`

```
    // Record data_[:min(512,data_size)] to log
    std::ostringstream hex_stream;
    hex_stream << std::hex << std::setfill('0');
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `hex_stream`

```
    // Record data_[:min(512,data_size)] to log
    std::ostringstream hex_stream;
    hex_stream << std::hex << std::setfill('0');
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Incorrect`

```
    if (file_size < sizeof(u64) * 3) {
        Status status = Status::DataIOError(fmt::format("Incorrect file length {}.", file_size));
        Recov...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `import`

```

import :data_file_worker;
import :infinity_exception;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:data_file_worker.impl;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:data_file_worker.impl;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :data_file_worker;
import :infinity_exception;
import :status;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `insert`

```
        hex_stream << std::setw(2) << static_cast<unsigned int>(static_cast<const u8 *>(data_)[i]);
        if ((i + 1) % 8 == 0 && i + 1 < log_size) ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `int`

```
    for (size_t i = 0; i < log_size; ++i) {
        hex_stream << std::setw(2) << static_cast<unsigned int>(static_cast<const u8 *>(data_)[i]);
      ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `isn`

```
    if (nbytes1 != sizeof(magic_number)) {
        Status status = Status::DataIOError(fmt::format("Read magic number which length isn't {}.", nbytes1...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `LOG_TRACE`

```
    }
    LOG_TRACE(fmt::format("DataFileWorker::WriteToFileImpl data: data_={:p}, size={}, hex={}", data_, data_size, hex_stream.str()));

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `length`

```
    if (file_size < sizeof(u64) * 3) {
        Status status = Status::DataIOError(fmt::format("Incorrect file length {}.", file_size));
        Recov...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `load`

```

    size_t data_size = data_size_.load();
    status = file_handle_->Append(data_, data_size);
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `local_file_handle`

```
import :persistence_manager;
import :local_file_handle;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `log`

```
import :status;
import :logger;
import :persistence_manager;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `log_size`

```
    hex_stream << std::hex << std::setfill('0');
    size_t log_size = std::min(data_size, static_cast<size_t>(512));
    for (size_t i = 0; i < log_s...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :persistence_manager;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## M

### `magic`

```
    // File structure:
    // - header: magic number
    // - header: buffer size
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `magic_number`

```

    u64 magic_number = 0x00dd3344;
    Status status = file_handle_->Append(&magic_number, sizeof(magic_number));
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `matched`

```
    if (nbytes2 != sizeof(buffer_size_)) {
        Status status = Status::DataIOError(fmt::format("Unmatched buffer length: {} / {}", nbytes2, buffer...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `maybe_unused`

```
    ptr += buffer_size;
    [[maybe_unused]] u64 checksum = ReadBufAdv<u64>(ptr);
    return true;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `min`

```

    // Record data_[:min(512,data_size)] to log
    std::ostringstream hex_stream;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `mmap_data_`

```
    }
    mmap_data_ = const_cast<u8 *>(reinterpret_cast<const u8 *>(ptr));
    ptr += buffer_size;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `module`

```

module infinity_core:data_file_worker.impl;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `move`

```
                               PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(file_dir)...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## N

### `Not`

```
    }
    prepare_success = true; // Not run defer_fn
    return true;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `nbytes1`

```
    u64 magic_number{0};
    auto [nbytes1, status1] = file_handle_->Read(&magic_number, sizeof(magic_number));
    if (!status1.ok()) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `nbytes2`

```
    u64 buffer_size_{};
    auto [nbytes2, status2] = file_handle_->Read(&buffer_size_, sizeof(buffer_size_));
    if (nbytes2 != sizeof(buffer_size_)...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `nbytes3`

```
    data_ = static_cast<void *>(new char[buffer_size_]);
    auto [nbytes3, status3] = file_handle_->Read(data_, buffer_size_);
    if (nbytes3 != buf...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `nbytes4`

```
    u64 checksum{0};
    auto [nbytes4, status4] = file_handle_->Read(&checksum, sizeof(checksum));
    if (nbytes4 != sizeof(checksum)) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `new`

```
    }
    data_ = static_cast<void *>(new char[buffer_size_]{});
}
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `nullptr`

```
DataFileWorker::~DataFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `number`

```
    // File structure:
    // - header: magic number
    // - header: buffer size
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `ostringstream`

```
    // Record data_[:min(512,data_size)] to log
    std::ostringstream hex_stream;
    hex_stream << std::hex << std::setfill('0');
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## P

### `PersistenceManager`

```
                               size_t buffer_size,
                               PersistenceManager *persistence_manager)
    : FileWorker(std::move(...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `persistence_manager`

```
import :logger;
import :persistence_manager;
import :local_file_handle;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `prepare_success`

```
// FIXME: to_spill
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File structure:
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `ptr`

```

DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## R

### `Read`

```

void DataFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `ReadBufAdv`

```
    const char *ptr = static_cast<const char *>(p);
    u64 magic_number = ReadBufAdv<u64>(ptr);
    if (magic_number != 0x00dd3344) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `ReadFromFileImpl`

```

void DataFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `ReadFromMmapImpl`

```

bool DataFileWorker::ReadFromMmapImpl(const void *p, size_t file_size) {
    const char *ptr = static_cast<const char *>(p);
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Record`

```

    // Record data_[:min(512,data_size)] to log
    std::ostringstream hex_stream;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `read`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `reinterpret_cast`

```
    }
    mmap_data_ = const_cast<u8 *>(reinterpret_cast<const u8 *>(ptr));
    ptr += buffer_size;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `return`

```
    prepare_success = true; // Not run defer_fn
    return true;
}
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `row_cnt`

```

bool DataFileWorker::WriteSnapshotFileImpl(size_t row_cnt, size_t data_size, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File struc...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `run`

```
    if (data_size > log_size) {
        hex_stream << "... (truncated)";
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `SetDataSize`

```

void DataFileWorker::SetDataSize(size_t size) {
    if (data_ == nullptr) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Status`

```
    u64 magic_number = 0x00dd3344;
    Status status = file_handle_->Append(&magic_number, sizeof(magic_number));
    if (!status.ok()) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `serialize`

```

import serialize;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `set`

```
    std::ostringstream hex_stream;
    hex_stream << std::hex << std::setfill('0');
    size_t log_size = std::min(data_size, static_cast<size_t>(512)...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `setfill`

```
    std::ostringstream hex_stream;
    hex_stream << std::hex << std::setfill('0');
    size_t log_size = std::min(data_size, static_cast<size_t>(512)...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `setw`

```
    for (size_t i = 0; i < log_size; ++i) {
        hex_stream << std::setw(2) << static_cast<unsigned int>(static_cast<const u8 *>(data_)[i]);
      ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `shared_ptr`

```

DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `size`

```
                               std::shared_ptr<std::string> file_name,
                               size_t buffer_size,
                            ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `size_t`

```
                               std::shared_ptr<std::string> file_name,
                               size_t buffer_size,
                            ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `sizeof`

```
    u64 magic_number = 0x00dd3344;
    Status status = file_handle_->Append(&magic_number, sizeof(magic_number));
    if (!status.ok()) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `static_cast`

```
    }
    data_ = static_cast<void *>(new char[buffer_size_]{});
}
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import :logger;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `status1`

```
    u64 magic_number{0};
    auto [nbytes1, status1] = file_handle_->Read(&magic_number, sizeof(magic_number));
    if (!status1.ok()) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `status2`

```
    u64 buffer_size_{};
    auto [nbytes2, status2] = file_handle_->Read(&buffer_size_, sizeof(buffer_size_));
    if (nbytes2 != sizeof(buffer_size_)...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `status3`

```
    data_ = static_cast<void *>(new char[buffer_size_]);
    auto [nbytes3, status3] = file_handle_->Read(data_, buffer_size_);
    if (nbytes3 != buf...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `status4`

```
    u64 checksum{0};
    auto [nbytes4, status4] = file_handle_->Read(&checksum, sizeof(checksum));
    if (nbytes4 != sizeof(checksum)) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `store`

```
    }
    data_size_.store(size);
}
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `string`

```

DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `structure`

```
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File structure:
    // - header: mag...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## T

### `temp_dir`

```
DataFileWorker::DataFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
          ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `to_spill`

```

// FIXME: to_spill
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `true`

```
    }
    prepare_success = true; // Not run defer_fn
    return true;
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `truncated`

```
    if (data_size > log_size) {
        hex_stream << "... (truncated)";
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `Unmatched`

```
    if (nbytes2 != sizeof(buffer_size_)) {
        Status status = Status::DataIOError(fmt::format("Unmatched buffer length: {} / {}", nbytes2, buffer...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `u64`

```

    u64 magic_number = 0x00dd3344;
    Status status = file_handle_->Append(&magic_number, sizeof(magic_number));
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `u8`

```
    for (size_t i = 0; i < log_size; ++i) {
        hex_stream << std::setw(2) << static_cast<unsigned int>(static_cast<const u8 *>(data_)[i]);
      ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `unsigned`

```
    for (size_t i = 0; i < log_size; ++i) {
        hex_stream << std::setw(2) << static_cast<unsigned int>(static_cast<const u8 *>(data_)[i]);
      ...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `unused_size`

```

    size_t unused_size = buffer_size_ - data_size;
    if (unused_size > 0) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `void`

```

void DataFileWorker::AllocateInMemory() {
    if (data_ != nullptr) {
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `WriteSnapshotFileImpl`

```

bool DataFileWorker::WriteSnapshotFileImpl(size_t row_cnt, size_t data_size, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File struc...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```
// FIXME: to_spill
bool DataFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    // File structure:
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `which`

```
    if (nbytes1 != sizeof(magic_number)) {
        Status status = Status::DataIOError(fmt::format("Read magic number which length isn't {}.", nbytes1...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](data_file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
