# Keywords Index: bmp_index_file_worker_impl.cpp

**Source:** `src/storage/buffer/file_worker/bmp_index_file_worker_impl.cpp`
**Total Keywords:** 155

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `AllocateInMemory`

```

void BMPIndexFileWorker::AllocateInMemory() {
    if (data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `allocated`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `already`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `auto`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `BMPHandler`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr());
}
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `BMPHandlerPtr`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr());
}
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `BMPIndexFileWorker`

```

BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> tem...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `bmp_alg`

```
import :bmp_util;
import :bmp_alg;
import :bmp_handler;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `bmp_handler`

```
import :bmp_alg;
import :bmp_handler;
import :virtual_store;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `bmp_index_file_worker`

```

module infinity_core:bmp_index_file_worker.impl;

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `bmp_util`

```
import :infinity_exception;
import :bmp_util;
import :bmp_alg;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `bool`

```

bool BMPIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `ColumnDef`

```
                                       std::shared_ptr<IndexBase> index_base,
                                       std::shared_ptr<ColumnDef> column...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `catalog`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `char`

```
    auto *bmp_handler = reinterpret_cast<BMPHandlerPtr *>(mmap_data_);
    (*bmp_handler)->LoadFromPtr(static_cast<const char *>(ptr), size);
    retu...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `checkpoint`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import internal_types;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `column_def_`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr(BMPHandler::Make(index_base_.get(), column_def_.get()).release()));
    auto *bmp_handler = re...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `const`

```

bool BMPIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `ctx`

```

bool BMPIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## D

### `Data`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `data`

```

BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> tem...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `data_`

```

BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> tem...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `data_dir`

```

BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> tem...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `delete`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `deleted`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `else`

```
        (*bmp_handler)->Save(*file_handle_);
    } else {
        (*bmp_handler)->SaveToPtr(*file_handle_);
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## F

### `FileAccessMode`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `FileSize`

```
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
            index_size = file_h...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `FileWorkerSaveCtx`

```

bool BMPIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `FreeFromMmapImpl`

```
    if (mmap_data_ != nullptr) {
        FreeFromMmapImpl();
        mmap_data_ = nullptr;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `FreeInMemory`

```
    if (data_ != nullptr) {
        FreeInMemory();
        data_ = nullptr;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `false`

```
    }
    mmap_data_ = reinterpret_cast<u8 *>(new BMPHandlerPtr(BMPHandler::Make(index_base_.get(), column_def_.get(), false).release()));
    auto *b...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `file_dir`

```
                                       std::shared_ptr<std::string> temp_dir,
                                       std::shared_ptr<std::string> file...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `file_handle`

```
import :persistence_manager;
import :local_file_handle;

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `file_handle_`

```
    if (to_spill) {
        (*bmp_handler)->Save(*file_handle_);
    } else {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `file_name`

```
                                       std::shared_ptr<std::string> file_dir,
                                       std::shared_ptr<std::string> file...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `file_size`

```

void BMPIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `from_spill`

```

void BMPIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## G

### `GetFilePath`

```
    if (index_size == 0) {
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAcc...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `get`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr(BMPHandler::Make(index_base_.get(), column_def_.get()).release()));
    auto *bmp_handler = re...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `IndexBase`

```
                                       std::shared_ptr<std::string> file_name,
                                       std::shared_ptr<IndexBase> index...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `IndexFileWorker`

```

BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> tem...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `import`

```

import :bmp_index_file_worker;
import :index_bmp;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `index_base`

```
                                       std::shared_ptr<std::string> file_name,
                                       std::shared_ptr<IndexBase> index...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `index_base_`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr(BMPHandler::Make(index_base_.get(), column_def_.get()).release()));
    auto *bmp_handler = re...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `index_bmp`

```
import :bmp_index_file_worker;
import :index_bmp;
import :infinity_exception;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `index_path`

```
    if (index_size == 0) {
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAcc...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `index_size`

```
                                       PersistenceManager *persistence_manager,
                                       size_t index_size)
    : IndexF...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `index_size_`

```
    }
    index_size_ = index_size;
}
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:bmp_index_file_worker.impl;

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:bmp_index_file_worker.impl;

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `infinity_exception`

```
import :index_bmp;
import :infinity_exception;
import :bmp_util;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `internal_types`

```
import column_def;
import internal_types;

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `Load`

```
    if (from_spill) {
        (*bmp_handler)->Load(*file_handle_);
    } else {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `LoadFromPtr`

```
    } else {
        (*bmp_handler)->LoadFromPtr(*file_handle_, file_size);
    }
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `local_file_handle`

```
import :persistence_manager;
import :local_file_handle;

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## M

### `Make`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr(BMPHandler::Make(index_base_.get(), column_def_.get()).release()));
    auto *bmp_handler = re...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `mmap_data_`

```
    }
    if (mmap_data_ != nullptr) {
        FreeFromMmapImpl();
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `move`

```
                                       size_t index_size)
    : IndexFileWorker(std::move(data_dir),
                      std::move(temp_dir),
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `new`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr());
}
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `nullptr`

```
BMPIndexFileWorker::~BMPIndexFileWorker() {
    if (data_ != nullptr) {
        FreeInMemory();
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## O

### `Open`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## P

### `PersistenceManager`

```
                                       std::shared_ptr<ColumnDef> column_def,
                                       PersistenceManager *persistence_m...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `persistence_manager`

```
import :virtual_store;
import :persistence_manager;
import :local_file_handle;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `prepare_success`

```

bool BMPIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `ptr`

```

BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> tem...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## R

### `ReadFromFileImpl`

```

void BMPIndexFileWorker::ReadFromFileImpl(size_t file_size, bool from_spill) {
    if (data_ != nullptr) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `ReadFromMmapImpl`

```

bool BMPIndexFileWorker::ReadFromMmapImpl(const void *ptr, size_t size) {
    if (mmap_data_ != nullptr) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `read`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `recovered`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `recovery`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `reinterpret_cast`

```
    }
    auto *bmp_handler = reinterpret_cast<BMPHandlerPtr *>(data_);
    delete *bmp_handler;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `release`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr(BMPHandler::Make(index_base_.get(), column_def_.get()).release()));
    auto *bmp_handler = re...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `replay`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `return`

```
    prepare_success = true;
    return true;
}
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## S

### `Save`

```

bool BMPIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `SaveToPtr`

```
    } else {
        (*bmp_handler)->SaveToPtr(*file_handle_);
    }
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `shared_ptr`

```

BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> tem...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `size`

```
                                       PersistenceManager *persistence_manager,
                                       size_t index_size)
    : IndexF...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `size_t`

```
                                       PersistenceManager *persistence_manager,
                                       size_t index_size)
    : IndexF...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `static_cast`

```
    }
    data_ = static_cast<void *>(new BMPHandlerPtr());
}
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `status`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `string`

```

BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> tem...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## T

### `temp_dir`

```
BMPIndexFileWorker::BMPIndexFileWorker(std::shared_ptr<std::string> data_dir,
                                       std::shared_ptr<std::string> temp...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `to_spill`

```

bool BMPIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `true`

```
    }
    prepare_success = true;
    return true;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (data_) {
        UnrecoverableError("Data is already allocated.");
    }
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `VirtualStore`

```
        std::string index_path = GetFilePath();
        auto [file_handle, status] = VirtualStore::Open(index_path, FileAccessMode::kRead);
        if...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `virtual_store`

```
import :bmp_handler;
import :virtual_store;
import :persistence_manager;
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `void`

```

void BMPIndexFileWorker::AllocateInMemory() {
    if (data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `When`

```
        if (status.ok()) {
            // When replay by checkpoint, the data is deleted, but catalog is recovered. Do not read file in recovery.
    ...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `WriteToFileImpl`

```

bool BMPIndexFileWorker::WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) {
    if (!data_) {
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bmp_index_file_worker_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
