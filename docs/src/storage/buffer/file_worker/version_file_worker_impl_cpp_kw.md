# Keywords Index: version_file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/version_file_worker_impl.cpp`
**Total Keywords:** 138

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `AllocateInMemory`

```

void VersionFileWorker::AllocateInMemory() {
    if (data_ != nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `allocated`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `already`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `auto`

```
    }
    auto *data = new BlockVersion(capacity_);
    data_ = static_cast<void *>(data);
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `BlockVersion`

```
    }
    auto *data = new BlockVersion(capacity_);
    data_ = static_cast<void *>(data);
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `base_ctx`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `block_version`

```
import :file_worker;
import :block_version;
import :infinity_exception;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `bool`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `Capacity`

```
    if (capacity_ == 0) {
        UnrecoverableError("Capacity is 0.");
    }
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `capacity`

```
                                     std::shared_ptr<std::string> file_name,
                                     size_t capacity,
                   ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `capacity_`

```
                                     PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(fil...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `checkpoint_ts_`

```
        const auto &ctx = static_cast<const VersionFileWorkerSaveCtx &>(base_ctx);
        bool is_full = data->SaveToFile(ctx.checkpoint_ts_, *file_h...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `const`

```
// FIXME
size_t VersionFileWorker::GetMemoryCost() const { return capacity_ * sizeof(TxnTimeStamp); }

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `ctx`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## D

### `Data`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `data`

```

VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_di...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `data_`

```

VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_di...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `data_dir`

```

VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_di...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `data_size`

```

bool VersionFileWorker::WriteSnapshotFileImpl(size_t row_cnt, size_t data_size, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    return Wri...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `delete`

```
    auto *data = static_cast<BlockVersion *>(data_);
    delete data;
    data_ = nullptr;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `else`

```
        return true;
    } else {
        const auto &ctx = static_cast<const VersionFileWorkerSaveCtx &>(base_ctx);
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## F

### `FIXME`

```

// FIXME
size_t VersionFileWorker::GetMemoryCost() const { return capacity_ * sizeof(TxnTimeStamp); }
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `FileWorker`

```

VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_di...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `FileWorkerSaveCtx`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `FreeInMemory`

```
    if (data_ != nullptr) {
        FreeInMemory();
        data_ = nullptr;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `false`

```
    }
    return false;
}
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `file_dir`

```
                                     std::shared_ptr<std::string> temp_dir,
                                     std::shared_ptr<std::string> file_dir...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `file_handle_`

```
    if (to_spill) {
        data->SpillToFile(file_handle_.get());
        return true;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `file_name`

```
                                     std::shared_ptr<std::string> file_dir,
                                     std::shared_ptr<std::string> file_nam...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `file_size`

```

void VersionFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `file_worker`

```

module infinity_core:version_file_worker.impl;

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `fmt`

```
        if (is_full) {
            LOG_TRACE(fmt::format("Version file is full: {}", GetFilePath()));
            // if the version file is full, retu...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `format`

```
        if (is_full) {
            LOG_TRACE(fmt::format("Version file is full: {}", GetFilePath()));
            // if the version file is full, retu...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `freed`

```
    if (data_ == nullptr) {
        UnrecoverableError("Data is already freed.");
    }
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `from_spill`

```

void VersionFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `full`

```
        const auto &ctx = static_cast<const VersionFileWorkerSaveCtx &>(base_ctx);
        bool is_full = data->SaveToFile(ctx.checkpoint_ts_, *file_h...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## G

### `GetFilePath`

```
        if (is_full) {
            LOG_TRACE(fmt::format("Version file is full: {}", GetFilePath()));
            // if the version file is full, retu...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `GetMemoryCost`

```
// FIXME
size_t VersionFileWorker::GetMemoryCost() const { return capacity_ * sizeof(TxnTimeStamp); }

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `get`

```
    if (to_spill) {
        data->SpillToFile(file_handle_.get());
        return true;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `import`

```

import :version_file_worker;
import :file_worker;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:version_file_worker.impl;

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:version_file_worker.impl;

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :block_version;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `is_full`

```
        const auto &ctx = static_cast<const VersionFileWorkerSaveCtx &>(base_ctx);
        bool is_full = data->SaveToFile(ctx.checkpoint_ts_, *file_h...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `LOG_TRACE`

```
        if (is_full) {
            LOG_TRACE(fmt::format("Version file is full: {}", GetFilePath()));
            // if the version file is full, retu...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `LoadFromFile`

```
    }
    auto *data = BlockVersion::LoadFromFile(file_handle_.get()).release();
    data_ = static_cast<void *>(data);
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :persistence_manager;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `module`

```

module infinity_core:version_file_worker.impl;

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `move`

```
                                     PersistenceManager *persistence_manager)
    : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(fil...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `new`

```
    }
    auto *data = new BlockVersion(capacity_);
    data_ = static_cast<void *>(data);
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `nullptr`

```
VersionFileWorker::~VersionFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## P

### `PersistenceManager`

```
                                     size_t capacity,
                                     PersistenceManager *persistence_manager)
    : FileWorker(s...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `persistence_manager`

```
import :logger;
import :persistence_manager;

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `prepare_success`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## R

### `ReadFromFileImpl`

```

void VersionFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `release`

```
    }
    auto *data = BlockVersion::LoadFromFile(file_handle_.get()).release();
    data_ = static_cast<void *>(data);
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `return`

```
// FIXME
size_t VersionFileWorker::GetMemoryCost() const { return capacity_ * sizeof(TxnTimeStamp); }

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `row_cnt`

```

bool VersionFileWorker::WriteSnapshotFileImpl(size_t row_cnt, size_t data_size, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    return Wri...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## S

### `SaveToFile`

```
        const auto &ctx = static_cast<const VersionFileWorkerSaveCtx &>(base_ctx);
        bool is_full = data->SaveToFile(ctx.checkpoint_ts_, *file_h...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `SpillToFile`

```
    if (to_spill) {
        data->SpillToFile(file_handle_.get());
        return true;
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `shared_ptr`

```

VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_di...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `size_t`

```
                                     std::shared_ptr<std::string> file_name,
                                     size_t capacity,
                   ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `sizeof`

```
// FIXME
size_t VersionFileWorker::GetMemoryCost() const { return capacity_ * sizeof(TxnTimeStamp); }

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `spill`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `static_cast`

```
    auto *data = new BlockVersion(capacity_);
    data_ = static_cast<void *>(data);
}
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `std`

```

VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_di...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `string`

```

VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_di...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `success`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## T

### `TxnTimeStamp`

```
// FIXME
size_t VersionFileWorker::GetMemoryCost() const { return capacity_ * sizeof(TxnTimeStamp); }

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `temp_dir`

```
VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_dir...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `to_spill`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `true`

```

    // if spill to file, return true if success
    if (to_spill) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_ != nullptr) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `VersionFileWorker`

```

VersionFileWorker::VersionFileWorker(std::shared_ptr<std::string> data_dir,
                                     std::shared_ptr<std::string> temp_di...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `VersionFileWorkerSaveCtx`

```
    } else {
        const auto &ctx = static_cast<const VersionFileWorkerSaveCtx &>(base_ctx);
        bool is_full = data->SaveToFile(ctx.checkpoint...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `version`

```

module infinity_core:version_file_worker.impl;

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `version_file_worker`

```

module infinity_core:version_file_worker.impl;

```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `void`

```

void VersionFileWorker::AllocateInMemory() {
    if (data_ != nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `WriteSnapshotFileImpl`

```

bool VersionFileWorker::WriteSnapshotFileImpl(size_t row_cnt, size_t data_size, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    return Wri...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```

bool VersionFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &base_ctx) {
    if (data_ == nullptr) {
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
