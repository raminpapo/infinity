# Keywords Index: hnsw_file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/hnsw_file_worker_impl.cpp`
**Total Keywords:** 158

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `AllocateInMemory`

```

void HnswFileWorker::AllocateInMemory() {
    if (data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `allocated`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `already`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `auto`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `bool`

```

bool HnswFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `ColumnDef`

```
                               std::shared_ptr<IndexBase> index_base,
                               std::shared_ptr<ColumnDef> column_def,
          ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `catalog`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `char`

```
    auto *hnsw_handler = reinterpret_cast<HnswHandlerPtr *>(mmap_data_);
    (*hnsw_handler)->LoadFromPtr(static_cast<const char *>(ptr), size);
    r...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `checkpoint`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import logical_type;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `column_def_`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr(HnswHandler::Make(index_base_.get(), column_def_).release()));
    auto *hnsw_handler = reint...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `const`

```

bool HnswFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `create_index_info`

```
import embedding_info;
import create_index_info;
import internal_types;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `ctx`

```

bool HnswFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## D

### `Data`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `data`

```

HnswFileWorker::HnswFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `data_`

```

HnswFileWorker::HnswFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `data_dir`

```

HnswFileWorker::HnswFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `delete`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `deleted`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `else`

```
        (*hnsw_handler)->Load(*file_handle_);
    } else {
        (*hnsw_handler)->LoadFromPtr(*file_handle_, file_size);
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import create_index_info;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## F

### `FileAccessMode`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `FileSize`

```
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
            index_size = file_h...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `FileWorkerSaveCtx`

```

bool HnswFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `FreeFromMmapImpl`

```
    if (mmap_data_ != nullptr) {
        FreeFromMmapImpl();
        mmap_data_ = nullptr;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `FreeInMemory`

```
    if (data_ != nullptr) {
        FreeInMemory();
        data_ = nullptr;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `false`

```
    }
    mmap_data_ = reinterpret_cast<u8 *>(new HnswHandlerPtr(HnswHandler::Make(index_base_.get(), column_def_, false).release()));
    auto *hnsw_...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `file_dir`

```
                               std::shared_ptr<std::string> temp_dir,
                               std::shared_ptr<std::string> file_dir,
          ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `file_handle`

```
import :persistence_manager;
import :local_file_handle;

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `file_handle_`

```
    auto *hnsw_handler = reinterpret_cast<HnswHandlerPtr *>(data_);
    (*hnsw_handler)->SaveToPtr(*file_handle_);
    prepare_success = true;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `file_name`

```
                               std::shared_ptr<std::string> file_dir,
                               std::shared_ptr<std::string> file_name,
         ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `file_size`

```

void HnswFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `from_spill`

```

void HnswFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## G

### `GetFilePath`

```

        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `get`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr(HnswHandler::Make(index_base_.get(), column_def_).release()));
    auto *hnsw_handler = reint...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## H

### `HnswFileWorker`

```

HnswFileWorker::HnswFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `HnswHandler`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr());
}
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `HnswHandlerPtr`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr());
}
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `hnsw_alg`

```
import :index_file_worker;
import :hnsw_alg;
import :hnsw_common;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `hnsw_common`

```
import :hnsw_alg;
import :hnsw_common;
import :index_hnsw;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `hnsw_file_worker`

```

module infinity_core:hnsw_file_worker.impl;

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `hnsw_handler`

```
import :index_base;
import :hnsw_handler;
import :virtual_store;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `IndexBase`

```
                               std::shared_ptr<std::string> file_name,
                               std::shared_ptr<IndexBase> index_base,
         ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `IndexFileWorker`

```
                               size_t index_size)
    : IndexFileWorker(std::move(data_dir),
                      std::move(temp_dir),
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `import`

```

import :hnsw_file_worker;
import :infinity_exception;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `index_base`

```
import :index_hnsw;
import :index_base;
import :hnsw_handler;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `index_base_`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr(HnswHandler::Make(index_base_.get(), column_def_).release()));
    auto *hnsw_handler = reint...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `index_file_worker`

```
import :infinity_exception;
import :index_file_worker;
import :hnsw_alg;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `index_hnsw`

```
import :hnsw_common;
import :index_hnsw;
import :index_base;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `index_path`

```

        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `index_size`

```
                               PersistenceManager *persistence_manager,
                               size_t index_size)
    : IndexFileWorker(std::m...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `index_size_`

```
    }
    index_size_ = index_size;
}
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:hnsw_file_worker.impl;

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:hnsw_file_worker.impl;

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :hnsw_file_worker;
import :infinity_exception;
import :index_file_worker;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `internal_types`

```
import create_index_info;
import internal_types;

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `Load`

```
    if (from_spill) {
        (*hnsw_handler)->Load(*file_handle_);
    } else {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `LoadFromPtr`

```
    } else {
        (*hnsw_handler)->LoadFromPtr(*file_handle_, file_size);
    }
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `local_file_handle`

```
import :persistence_manager;
import :local_file_handle;

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `logical_type`

```
import column_def;
import logical_type;
import embedding_info;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## M

### `Make`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr(HnswHandler::Make(index_base_.get(), column_def_).release()));
    auto *hnsw_handler = reint...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `Mmap`

```
    if (mmap_data_ != nullptr) {
        FreeFromMmapImpl();
        mmap_data_ = nullptr;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `mmap_data_`

```
    }
    if (mmap_data_ != nullptr) {
        FreeFromMmapImpl();
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `module`

```

module infinity_core:hnsw_file_worker.impl;

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `move`

```
                               size_t index_size)
    : IndexFileWorker(std::move(data_dir),
                      std::move(temp_dir),
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `new`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr());
}
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `nullptr`

```
HnswFileWorker::~HnswFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## O

### `Open`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## P

### `PersistenceManager`

```
                               std::shared_ptr<ColumnDef> column_def,
                               PersistenceManager *persistence_manager,
        ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `persistence_manager`

```
import :virtual_store;
import :persistence_manager;
import :local_file_handle;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `prepare_success`

```

bool HnswFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `ptr`

```

HnswFileWorker::HnswFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## R

### `ReadFromFileImpl`

```

void HnswFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `ReadFromMmapImpl`

```

bool HnswFileWorker::ReadFromMmapImpl(const void *ptr, size_t size) {
    if (mmap_data_ != nullptr) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `read`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `recovered`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `recovery`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `reinterpret_cast`

```
    }
    auto *hnsw_handler = reinterpret_cast<HnswHandlerPtr *>(data_);
    delete *hnsw_handler;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `release`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr(HnswHandler::Make(index_base_.get(), column_def_).release()));
    auto *hnsw_handler = reint...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `replay`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `return`

```
    prepare_success = true;
    return true;
}
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## S

### `SaveToPtr`

```
    auto *hnsw_handler = reinterpret_cast<HnswHandlerPtr *>(data_);
    (*hnsw_handler)->SaveToPtr(*file_handle_);
    prepare_success = true;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `shared_ptr`

```

HnswFileWorker::HnswFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `size`

```
                               PersistenceManager *persistence_manager,
                               size_t index_size)
    : IndexFileWorker(std::m...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `size_t`

```
                               PersistenceManager *persistence_manager,
                               size_t index_size)
    : IndexFileWorker(std::m...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `static_cast`

```
    }
    data_ = static_cast<void *>(new HnswHandlerPtr());
}
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `status`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `string`

```

HnswFileWorker::HnswFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## T

### `temp_dir`

```
HnswFileWorker::HnswFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
          ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `to_spill`

```

bool HnswFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `true`

```
    (*hnsw_handler)->SaveToPtr(*file_handle_);
    prepare_success = true;
    return true;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `VirtualStore`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `virtual_store`

```
import :hnsw_handler;
import :virtual_store;
import :persistence_manager;
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `void`

```

void HnswFileWorker::AllocateInMemory() {
    if (data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `When`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```

bool HnswFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hnsw_file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
