# Keywords Index: raw_file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/raw_file_worker_impl.cpp`
**Total Keywords:** 132

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `AllocateInMemory`

```

void RawFileWorker::AllocateInMemory() {
    if (data_ != nullptr) {
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `Append`

```
    assert(data_ != nullptr && buffer_size_ > 0);
    auto status = file_handle_->Append(data_, buffer_size_);
    if (!status.ok()) {
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `allocated`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `already`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `auto`

```
    assert(data_ != nullptr && buffer_size_ > 0);
    auto status = file_handle_->Append(data_, buffer_size_);
    if (!status.ok()) {
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `Buffer`

```
    if (buffer_size_ == 0) {
        UnrecoverableError("Buffer size is 0.");
    }
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `bool`

```

bool RawFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    assert(data_ != nullptr && buffer_size_...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `buffer`

```
                             PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(file_dir), ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `buffer_size_`

```
                             PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(file_dir), ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `bytes`

```
    data_ = static_cast<void *>(new char[buffer_size_]);
    auto [nbytes, status1] = file_handle_->Read(data_, buffer_size_);
    if (!status1.ok()) ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `char`

```
    }
    data_ = static_cast<void *>(new char[buffer_size_]);
}
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `const`

```

bool RawFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    assert(data_ != nullptr && buffer_size_...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `ctx`

```

bool RawFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    assert(data_ != nullptr && buffer_size_...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## D

### `Data`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `DataIOError`

```
    if (nbytes != buffer_size_) {
        Status status = Status::DataIOError(fmt::format("Expect to read buffer with size: {}, but {} bytes is read",...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `data_`

```

RawFileWorker::RawFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `data_dir`

```

RawFileWorker::RawFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `defer_fn`

```
    }
    prepare_success = true; // Not run defer_fn
    return true;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `delete`

```
    }
    delete[] static_cast<char *>(data_);
    data_ = nullptr;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## E

### `Expect`

```
    if (nbytes != buffer_size_) {
        Status status = Status::DataIOError(fmt::format("Expect to read buffer with size: {}, but {} bytes is read",...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## F

### `FileSize`

```
void RawFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    buffer_size_ = file_handle_->FileSize();
    data_ = static_cast<void *>...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `FileWorker`

```

RawFileWorker::RawFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `FileWorkerSaveCtx`

```

bool RawFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    assert(data_ != nullptr && buffer_size_...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `FreeInMemory`

```
    if (data_ != nullptr) {
        FreeInMemory();
        data_ = nullptr;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `file_dir`

```
                             std::shared_ptr<std::string> temp_dir,
                             std::shared_ptr<std::string> file_dir,
              ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `file_handle_`

```
    assert(data_ != nullptr && buffer_size_ > 0);
    auto status = file_handle_->Append(data_, buffer_size_);
    if (!status.ok()) {
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `file_name`

```
                             std::shared_ptr<std::string> file_dir,
                             std::shared_ptr<std::string> file_name,
             ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `file_size`

```
                             std::shared_ptr<std::string> file_name,
                             u32 file_size,
                             Persiste...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `fmt`

```
    if (nbytes != buffer_size_) {
        Status status = Status::DataIOError(fmt::format("Expect to read buffer with size: {}, but {} bytes is read",...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `format`

```
    if (nbytes != buffer_size_) {
        Status status = Status::DataIOError(fmt::format("Expect to read buffer with size: {}, but {} bytes is read",...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `freed`

```
    if (data_ == nullptr) {
        UnrecoverableError("Data is already freed.");
    }
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `from_spill`

```

void RawFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    buffer_size_ = file_handle_->FileSize();
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `import`

```

import :raw_file_worker;
import :infinity_exception;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:raw_file_worker.impl;

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:raw_file_worker.impl;

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :raw_file_worker;
import :infinity_exception;
import :local_file_handle;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `local_file_handle`

```
import :infinity_exception;
import :local_file_handle;
import :status;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `move`

```
                             PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(file_dir), ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## N

### `Not`

```
    }
    prepare_success = true; // Not run defer_fn
    return true;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `nbytes`

```
    data_ = static_cast<void *>(new char[buffer_size_]);
    auto [nbytes, status1] = file_handle_->Read(data_, buffer_size_);
    if (!status1.ok()) ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `new`

```
    }
    data_ = static_cast<void *>(new char[buffer_size_]);
}
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `nullptr`

```
RawFileWorker::~RawFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## P

### `PersistenceManager`

```
                             u32 file_size,
                             PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir)...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `persistence_manager`

```
                             u32 file_size,
                             PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir)...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `prepare_success`

```

bool RawFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    assert(data_ != nullptr && buffer_size_...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## R

### `RawFileWorker`

```

RawFileWorker::RawFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `Read`

```

void RawFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    buffer_size_ = file_handle_->FileSize();
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `ReadFromFileImpl`

```

void RawFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    buffer_size_ = file_handle_->FileSize();
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `raw_file_worker`

```

module infinity_core:raw_file_worker.impl;

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `read`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `return`

```
    prepare_success = true; // Not run defer_fn
    return true;
}
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `run`

```
    }
    prepare_success = true; // Not run defer_fn
    return true;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `Status`

```
    if (nbytes != buffer_size_) {
        Status status = Status::DataIOError(fmt::format("Expect to read buffer with size: {}, but {} bytes is read",...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `shared_ptr`

```

RawFileWorker::RawFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `size`

```
                             std::shared_ptr<std::string> file_name,
                             u32 file_size,
                             Persiste...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `size_t`

```

void RawFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    buffer_size_ = file_handle_->FileSize();
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `static_cast`

```
    }
    data_ = static_cast<void *>(new char[buffer_size_]);
}
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `status`

```
import :local_file_handle;
import :status;
import :raw_file_worker;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `status1`

```
    data_ = static_cast<void *>(new char[buffer_size_]);
    auto [nbytes, status1] = file_handle_->Read(data_, buffer_size_);
    if (!status1.ok()) ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `string`

```

RawFileWorker::RawFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## T

### `temp_dir`

```
RawFileWorker::RawFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
              ...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `to_spill`

```

bool RawFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    assert(data_ != nullptr && buffer_size_...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `true`

```
    }
    prepare_success = true; // Not run defer_fn
    return true;
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `u32`

```
                             std::shared_ptr<std::string> file_name,
                             u32 file_size,
                             Persiste...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `void`

```

void RawFileWorker::AllocateInMemory() {
    if (data_ != nullptr) {
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```

bool RawFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    assert(data_ != nullptr && buffer_size_...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
