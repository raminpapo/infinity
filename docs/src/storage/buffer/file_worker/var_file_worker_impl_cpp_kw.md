# Keywords Index: var_file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/var_file_worker_impl.cpp`
**Total Keywords:** 149

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `AllocateInMemory`

```

void VarFileWorker::AllocateInMemory() {
    if (data_ != nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `Append`

```

    Status status = file_handle_->Append(buffer_data.get(), data_size);
    if (!status.ok()) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `allocated`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `already`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `auto`

```
    if (mmap_data_ != nullptr) {
        auto *var_buffer = reinterpret_cast<VarBuffer *>(mmap_data_);
        delete var_buffer;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `bool`

```

bool VarFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `buffer`

```
import :infinity_exception;
import :var_buffer;
import :local_file_handle;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `buffer_data`

```
    size_t data_size = buffer->TotalSize();
    auto buffer_data = std::make_unique<char[]>(data_size);
    char *ptr = buffer_data.get();
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `buffer_obj_`

```
    }
    auto *buffer = new VarBuffer(buffer_obj_);
    data_ = static_cast<void *>(buffer);
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `buffer_size`

```
                             std::shared_ptr<std::string> file_name,
                             size_t buffer_size,
                             Per...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `buffer_size_`

```
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(file_dir), std::move(file_name), persistence_manager),
      buffer_size_(buffer_...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `bytes`

```
    auto buffer = std::make_unique<char[]>(buffer_size_);
    auto [nbytes, status] = file_handle_->Read(buffer.get(), buffer_size_);
    if (!status....
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `char`

```
    size_t data_size = buffer->TotalSize();
    auto buffer_data = std::make_unique<char[]>(data_size);
    char *ptr = buffer_data.get();
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `const`

```

size_t VarFileWorker::GetMemoryCost() const {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `ctx`

```

bool VarFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## D

### `Data`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `data_`

```

VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `data_dir`

```

VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `data_size`

```
    const auto *buffer = static_cast<const VarBuffer *>(data_);
    size_t data_size = buffer->TotalSize();
    auto buffer_data = std::make_unique<ch...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `delete`

```
        auto *var_buffer = reinterpret_cast<VarBuffer *>(mmap_data_);
        delete var_buffer;
        mmap_data_ = nullptr;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `else`

```
        UnrecoverableError(fmt::format("File: {} size {} is smaller than buffer size {}.", GetFilePath(), file_size, buffer_size_));
    } else {
    ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## F

### `File`

```

VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `FileWorker`

```

VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `FileWorkerSaveCtx`

```

bool VarFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `FreeFromMmapImpl`

```

void VarFileWorker::FreeFromMmapImpl() {
    if (mmap_data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `FreeInMemory`

```
    if (data_ != nullptr) {
        FreeInMemory();
        data_ = nullptr;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `failed`

```
    if (nbytes != buffer_size_) {
        UnrecoverableError(fmt::format("Read {} bytes from file failed, only {} bytes read.", buffer_size_, nbytes))...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `false`

```
    if (total_size == 0) {
        return false;
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `file_dir`

```
                             std::shared_ptr<std::string> temp_dir,
                             std::shared_ptr<std::string> file_dir,
              ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `file_handle_`

```

    Status status = file_handle_->Append(buffer_data.get(), data_size);
    if (!status.ok()) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `file_name`

```
                             std::shared_ptr<std::string> file_dir,
                             std::shared_ptr<std::string> file_name,
             ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `file_size`

```

void VarFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `fmt`

```
    if (file_size < buffer_size_) {
        UnrecoverableError(fmt::format("File: {} size {} is smaller than buffer size {}.", GetFilePath(), file_siz...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `format`

```
    if (file_size < buffer_size_) {
        UnrecoverableError(fmt::format("File: {} size {} is smaller than buffer size {}.", GetFilePath(), file_siz...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `freed`

```
    if (data_ == nullptr) {
        UnrecoverableError("Data is already freed.");
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `from`

```

void VarFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `from_spill`

```

void VarFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## G

### `GetFilePath`

```
    if (file_size < buffer_size_) {
        UnrecoverableError(fmt::format("File: {} size {} is smaller than buffer size {}.", GetFilePath(), file_siz...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `GetMemoryCost`

```

size_t VarFileWorker::GetMemoryCost() const {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `GetSize`

```

    auto rel_size = buffer->GetSize(row_cnt);
    Status status = file_handle_->Append(buffer_data.get(), rel_size);
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `get`

```
    auto buffer_data = std::make_unique<char[]>(data_size);
    char *ptr = buffer_data.get();
    buffer->Write(ptr);
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `import`

```

import :var_file_worker;
import :infinity_exception;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:var_file_worker.impl;

```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:var_file_worker.impl;

```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :var_file_worker;
import :infinity_exception;
import :var_buffer;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `local_file_handle`

```
import :var_buffer;
import :local_file_handle;
import :persistence_manager;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## M

### `make_unique`

```
    size_t data_size = buffer->TotalSize();
    auto buffer_data = std::make_unique<char[]>(data_size);
    char *ptr = buffer_data.get();
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `mmap_data_`

```

    if (mmap_data_ != nullptr) {
        auto *var_buffer = reinterpret_cast<VarBuffer *>(mmap_data_);
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `module`

```

module infinity_core:var_file_worker.impl;

```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `move`

```
                             PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(file_dir), ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `nbytes`

```
    auto buffer = std::make_unique<char[]>(buffer_size_);
    auto [nbytes, status] = file_handle_->Read(buffer.get(), buffer_size_);
    if (!status....
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `new`

```
    }
    auto *buffer = new VarBuffer(buffer_obj_);
    data_ = static_cast<void *>(buffer);
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `nullptr`

```
VarFileWorker::~VarFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `only`

```
    if (nbytes != buffer_size_) {
        UnrecoverableError(fmt::format("Read {} bytes from file failed, only {} bytes read.", buffer_size_, nbytes))...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## P

### `PersistenceManager`

```
                             size_t buffer_size,
                             PersistenceManager *persistence_manager)
    : FileWorker(std::move(data...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `persistence_manager`

```
import :local_file_handle;
import :persistence_manager;
import :status;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `prepare_success`

```

bool VarFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `ptr`

```

VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## R

### `Read`

```

void VarFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `ReadFromFileImpl`

```

void VarFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `ReadFromMmapImpl`

```

bool VarFileWorker::ReadFromMmapImpl(const void *ptr, size_t file_size) {
    if (file_size < buffer_size_) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `read`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `reinterpret_cast`

```
    if (mmap_data_ != nullptr) {
        auto *var_buffer = reinterpret_cast<VarBuffer *>(mmap_data_);
        delete var_buffer;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `rel_size`

```

    auto rel_size = buffer->GetSize(row_cnt);
    Status status = file_handle_->Append(buffer_data.get(), rel_size);
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `return`

```
    if (data_ == nullptr) {
        return buffer_size_;
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `row_cnt`

```

bool VarFileWorker::WriteSnapshotFileImpl(size_t row_cnt, size_t data_size, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == n...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `Status`

```

    Status status = file_handle_->Append(buffer_data.get(), data_size);
    if (!status.ok()) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `shared_ptr`

```

VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `size`

```
                             std::shared_ptr<std::string> file_name,
                             size_t buffer_size,
                             Per...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `size_t`

```
                             std::shared_ptr<std::string> file_name,
                             size_t buffer_size,
                             Per...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `smaller`

```
    if (file_size < buffer_size_) {
        UnrecoverableError(fmt::format("File: {} size {} is smaller than buffer size {}.", GetFilePath(), file_siz...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `static_cast`

```
    auto *buffer = new VarBuffer(buffer_obj_);
    data_ = static_cast<void *>(buffer);
}
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `status`

```
import :persistence_manager;
import :status;

```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `string`

```

VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## T

### `TotalSize`

```
    auto *buffer = static_cast<VarBuffer *>(data_);
    buffer_size_ = buffer->TotalSize();
    delete buffer;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `temp_dir`

```
VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
              ...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `than`

```
    if (file_size < buffer_size_) {
        UnrecoverableError(fmt::format("File: {} size {} is smaller than buffer size {}.", GetFilePath(), file_siz...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `to_spill`

```

bool VarFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `total_size`

```
    const auto *buffer = static_cast<const VarBuffer *>(data_);
    auto total_size = buffer->TotalSize();
    if (total_size == 0) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `true`

```
    }
    prepare_success = true;
    buffer_size_ = data_size;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## V

### `VarBuffer`

```
    if (mmap_data_ != nullptr) {
        auto *var_buffer = reinterpret_cast<VarBuffer *>(mmap_data_);
        delete var_buffer;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `VarFileWorker`

```

VarFileWorker::VarFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `var_buffer`

```
import :infinity_exception;
import :var_buffer;
import :local_file_handle;
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `var_file_worker`

```

module infinity_core:var_file_worker.impl;

```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `void`

```

void VarFileWorker::AllocateInMemory() {
    if (data_ != nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `Write`

```

bool VarFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `WriteSnapshotFileImpl`

```

bool VarFileWorker::WriteSnapshotFileImpl(size_t row_cnt, size_t data_size, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == n...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```

bool VarFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
