# Keywords Index: buffer_obj_impl.cpp

**Source:** `src/storage/buffer/buffer_obj_impl.cpp`
**Total Keywords:** 239

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `AddBufferSize`

```

bool BufferObj::AddBufferSize(size_t add_size) {
    if (file_worker_->Type() != FileWorkerType::kVarFile) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `AddCacheMissCount`

```
        case BufferStatus::kFreed: {
            buffer_mgr_->AddCacheMissCount();

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `AddObjRc`

```

void BufferObj::AddObjRc() {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `AddRequestCount`

```
BufferHandle BufferObj::Load() {
    buffer_mgr_->AddRequestCount();
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `AddTemp`

```
            }
            buffer_mgr_->AddTemp(this);
            break;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `AddToCleanList`

```
        file_worker_->Munmap();
        buffer_mgr_->AddToCleanList(this, false /*do_free*/);
        status_ = BufferStatus::kClean;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `AllocateInMemory`

```
            }
            file_worker_->AllocateInMemory();
            LOG_TRACE(fmt::format("Allocated memory {}", buffer_size));
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Allocated`

```
            file_worker_->AllocateInMemory();
            LOG_TRACE(fmt::format("Allocated memory {}", buffer_size));
            break;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `add_size`

```

bool BufferObj::AddBufferSize(size_t add_size) {
    if (file_worker_->Type() != FileWorkerType::kVarFile) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `all_save`

```
            type_ = BufferType::kTemp;
            bool all_save = file_worker_->WriteToFile(true);
            if (!all_save) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `allow`

```
        // when insert data into table with index, the index buffer_obj
        // will remain BufferStatus::kNew, so we should allow this situation
 ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `attempt`

```
            if (!buffer_mgr_->RemoveFromGCQueue(this)) {
                UnrecoverableError(fmt::format("attempt to buffer: {} status is UNLOADED, but...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `auto`

```
            assert(new_file_worker->Type() == FileWorkerType::kVarFile);
            auto *var_file_worker = static_cast<VarFileWorker *>(file_worker_...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Buffer`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `BufferHandle`

```

BufferHandle BufferObj::Load() {
    buffer_mgr_->AddRequestCount();
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `BufferManager`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `BufferObj`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `BufferStatus`

```
        type_ = BufferType::kEphemeral;
        status_ = BufferStatus::kNew;
    } else {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `BufferStatusToString`

```
            default: {
                UnrecoverableError(fmt::format("Invalid status: {}", BufferStatusToString(status_)));
            }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `BufferType`

```
    if (is_ephemeral) {
        type_ = BufferType::kEphemeral;
        status_ = BufferStatus::kNew;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `BufferTypeToString`

```
        default: {
            UnrecoverableError(fmt::format("Invalid buffer type: {}", BufferTypeToString(type_)));
        }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `begin`

```
    std::unique_lock<std::mutex> locker(w_locker_);
    LOG_TRACE(fmt::format("BufferObj::Save begin, type_: {}, status_: {}, file: {}", int(type_), i...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `bool`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `break`

```
            var_file_worker->SetBufferSize(new_var_file_worker->GetBufferSize());
            break;
        }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `buffer`

```

module infinity_core:buffer_obj.impl;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `buffer_handle`

```
import :file_worker;
import :buffer_handle;
import :buffer_manager;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `buffer_manager`

```
import :buffer_handle;
import :buffer_manager;
import :infinity_exception;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `buffer_mgr`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `buffer_mgr_`

```
BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fil...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `buffer_obj`

```

module infinity_core:buffer_obj.impl;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `buffer_size`

```

            size_t buffer_size = GetBufferSize();
            LOG_TRACE(fmt::format("Request memory {}", buffer_size));
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `CheckState`

```

void BufferObj::CheckState() const {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `CleanupFile`

```

Status BufferObj::CleanupFile() const {
    if (status_ != BufferStatus::kClean) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `CleanupTempFile`

```

void BufferObj::CleanupTempFile() const {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `case`

```
    switch (file_worker_->Type()) {
        case FileWorkerType::kVarFile: {
            assert(new_file_worker->Type() == FileWorkerType::kVarFile);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `cleaning`

```
    if (!locker.try_lock()) {
        return false; // when other thread is loading or cleaning, return false
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `const`

```

bool BufferObj::Save(const FileWorkerSaveCtx &ctx) {
    bool write = false;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `ctx`

```

bool BufferObj::Save(const FileWorkerSaveCtx &ctx) {
    bool write = false;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `current`

```
    if (!free_success) {
        LOG_WARN(fmt::format("Request memory {} failed, current memory usage: {}", add_size, buffer_mgr_->memory_usage()));
 ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::DecrObjectCount("BufferObj");
#endif
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `data`

```
        ++rc_;
        void *data = file_worker_->GetMmapData();
        return BufferHandle(this, data);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `data_size`

```
                             size_t row_cnt,
                             size_t data_size) {
    LOG_TRACE(fmt::format("BufferObj::SaveSnapshot, type...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            break;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `defer_lock`

```
bool BufferObj::Free() {
    std::unique_lock<std::mutex> locker(w_locker_, std::defer_lock);
    if (!locker.try_lock()) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `do_free`

```
        file_worker_->Munmap();
        buffer_mgr_->AddToCleanList(this, false /*do_free*/);
        status_ = BufferStatus::kClean;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `else`

```
        status_ = BufferStatus::kNew;
    } else {
        type_ = BufferType::kPersistent;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `end`

```
    GlobalResourceUsage::IncrObjectCount("BufferObj");
#endif
}
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("BufferObj");
#endif
}
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## F

### `FileWorker`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `FileWorkerSaveCtx`

```

bool BufferObj::Save(const FileWorkerSaveCtx &ctx) {
    bool write = false;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `FileWorkerType`

```
    switch (file_worker_->Type()) {
        case FileWorkerType::kVarFile: {
            assert(new_file_worker->Type() == FileWorkerType::kVarFile);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Free`

```
        type_ = BufferType::kPersistent;
        status_ = BufferStatus::kFreed;
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `FreeInMemory`

```
    }
    file_worker_->FreeInMemory();
    status_ = BufferStatus::kFreed;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `FreeUnloadBuffer`

```
            file_worker_->FreeInMemory();
            buffer_mgr_->FreeUnloadBuffer(this);
            status_ = BufferStatus::kFreed;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `failed`

```
            if (!all_save) {
                UnrecoverableError(fmt::format("Spill to file failed: {}", GetFilename()));
            }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `fallthrough`

```
        case BufferType::kTemp:
            [[fallthrough]];
        case BufferType::kPersistent: {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `false`

```
    if (!locker.try_lock()) {
        return false; // when other thread is loading or cleaning, return false
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `file_worker`

```
import :buffer_obj;
import :file_worker;
import :buffer_handle;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `file_worker_`

```
import :logger;
import :file_worker_type;
import :var_file_worker;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `file_worker_type`

```
import :logger;
import :file_worker_type;
import :var_file_worker;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `fmt`

```
            default: {
                UnrecoverableError(fmt::format("Invalid status: {}", BufferStatusToString(status_)));
            }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `format`

```
            default: {
                UnrecoverableError(fmt::format("Invalid status: {}", BufferStatusToString(status_)));
            }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `free`

```
            LOG_TRACE(fmt::format("Request memory {}", buffer_size));
            bool free_success = buffer_mgr_->RequestSpace(buffer_size);
        ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `free_success`

```
            LOG_TRACE(fmt::format("Request memory {}", buffer_size));
            bool free_success = buffer_mgr_->RequestSpace(buffer_size);
        ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `freed`

```
    if (file_worker_->GetData() != nullptr) {
        UnrecoverableError("Buffer is not freed.");
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `from_spill`

```

            bool from_spill = type_ != BufferType::kPersistent;
            file_worker_->ReadFromFile(from_spill);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## G

### `GetBufferSize`

```
            auto *new_var_file_worker = static_cast<VarFileWorker *>(new_file_worker.get());
            var_file_worker->SetBufferSize(new_var_file_w...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `GetData`

```
    ++rc_;
    void *data = file_worker_->GetData();
    return BufferHandle(this, data);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `GetFilename`

```
            if (!buffer_mgr_->RemoveFromGCQueue(this)) {
                UnrecoverableError(fmt::format("attempt to buffer: {} status is UNLOADED, but...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `GetMmapData`

```
        ++rc_;
        void *data = file_worker_->GetMmapData();
        return BufferHandle(this, data);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `GetMutPointer`

```

void *BufferObj::GetMutPointer() {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BufferObj");
#endif
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `get`

```
            assert(new_file_worker->Type() == FileWorkerType::kVarFile);
            auto *var_file_worker = static_cast<VarFileWorker *>(file_worker_...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```
    }
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BufferObj");
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BufferObj");
#endif
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Invalid`

```
            default: {
                UnrecoverableError(fmt::format("Invalid status: {}", BufferStatusToString(status_)));
            }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `id_`

```
BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fil...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `ifdef`

```
    }
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("BufferObj");
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `import`

```

import :buffer_obj;
import :file_worker;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `index`

```
    switch (status_) {
        // when insert data into table with index, the index buffer_obj
        // will remain BufferStatus::kNew, so we should...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:buffer_obj.impl;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:buffer_obj.impl;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `infinity_exception`

```
import :buffer_manager;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `insert`

```
    switch (status_) {
        // when insert data into table with index, the index buffer_obj
        // will remain BufferStatus::kNew, so we should...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `int`

```
    std::unique_lock<std::mutex> locker(w_locker_);
    LOG_TRACE(fmt::format("BufferObj::Save begin, type_: {}, status_: {}, file: {}", int(type_), i...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `into`

```
    switch (status_) {
        // when insert data into table with index, the index buffer_obj
        // will remain BufferStatus::kNew, so we should...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `is_ephemeral`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `kv_store`

```
import :var_file_worker;
import :kv_store;
import :status;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `LOG_INFO`

```
    if (obj_rc_ > 0) {
        LOG_INFO(fmt::format("BufferObj::PickForCleanup: obj_rc_ is {}, buffer: {}", obj_rc_, GetFilename()));
        return;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `LOG_TRACE`

```
            size_t buffer_size = GetBufferSize();
            LOG_TRACE(fmt::format("Request memory {}", buffer_size));
            bool free_success ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (!free_success) {
        LOG_WARN(fmt::format("Request memory {} failed, current memory usage: {}", add_size, buffer_mgr_->memory_usage()));
 ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Load`

```

BufferHandle BufferObj::Load() {
    buffer_mgr_->AddRequestCount();
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `LoadInner`

```

void BufferObj::LoadInner() {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `loading`

```
    if (!locker.try_lock()) {
        return false; // when other thread is loading or cleaning, return false
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `locker`

```
    buffer_mgr_->AddRequestCount();
    std::unique_lock<std::mutex> locker(w_locker_);
    if (type_ == BufferType::kMmap) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :file_worker_type;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## M

### `Mmap`

```
    std::unique_lock<std::mutex> locker(w_locker_);
    if (type_ == BufferType::kMmap) {
        switch (status_) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `MmapNotNeed`

```
        } else if (type_ == BufferType::kMmap) {
            file_worker_->MmapNotNeed();
            status_ = BufferStatus::kUnloaded;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Move`

```
            case BufferStatus::kFreed: {
                LOG_TRACE(fmt::format("BufferObj::Move file: {}", GetFilename()));
                file_worke...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `MoveFile`

```
                LOG_TRACE(fmt::format("BufferObj::Move file: {}", GetFilename()));
                file_worker_->MoveFile();
                break;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `MoveTemp`

```
        LOG_TRACE(fmt::format("BufferObj::Move file: {}", GetFilename()));
        buffer_mgr_->MoveTemp(this);
        file_worker_->MoveFile();
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Munmap`

```
    if (type_ == BufferType::kMmap) {
        file_worker_->Munmap();
        buffer_mgr_->AddToCleanList(this, false /*do_free*/);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `memory`

```
            size_t buffer_size = GetBufferSize();
            LOG_TRACE(fmt::format("Request memory {}", buffer_size));
            bool free_success ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `memory_usage`

```
    if (!free_success) {
        LOG_WARN(fmt::format("Request memory {} failed, current memory usage: {}", add_size, buffer_mgr_->memory_usage()));
 ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `move`

```
BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fil...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `mutex`

```
    buffer_mgr_->AddRequestCount();
    std::unique_lock<std::mutex> locker(w_locker_);
    if (type_ == BufferType::kMmap) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `new_file_worker`

```

void BufferObj::UpdateFileWorkerInfo(std::unique_ptr<FileWorker> new_file_worker) {
    switch (file_worker_->Type()) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `new_var_file_worker`

```
            auto *var_file_worker = static_cast<VarFileWorker *>(file_worker_.get());
            auto *new_var_file_worker = static_cast<VarFileWorke...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `nothing`

```
        case BufferType::kPersistent: {
            // do nothing
            break;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `nullptr`

```
        case BufferStatus::kNew: {
            if (file_worker_->GetData() != nullptr) {
                file_worker_->FreeInMemory();
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## O

### `Out`

```
            if (!free_success) {
                UnrecoverableError("Out of memory.");
            }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `obj_rc_`

```
    std::unique_lock<std::mutex> locker(w_locker_);
    if (obj_rc_ == 0) {
        UnrecoverableError(fmt::format("SubObjRc: obj_rc_ is 0, buffer: {}...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `object`

```
    if (status_ != BufferStatus::kUnloaded) {
        UnrecoverableError(fmt::format("attempt to free {} buffer object", BufferStatusToString(status_)...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `other`

```
    if (!locker.try_lock()) {
        return false; // when other thread is loading or cleaning, return false
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## P

### `PickForCleanup`

```

void BufferObj::PickForCleanup() {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `PushGCQueue`

```
                file_worker_->AllocateInMemory();
                buffer_mgr_->PushGCQueue(this);
                status_ = BufferStatus::kUnloaded;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## Q

### `queue`

```
            if (!buffer_mgr_->RemoveFromGCQueue(this)) {
                UnrecoverableError(fmt::format("attempt to buffer: {} status is UNLOADED, but...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## R

### `ReadFromFile`

```
            bool from_spill = type_ != BufferType::kPersistent;
            file_worker_->ReadFromFile(from_spill);

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `RemoveFromGCQueue`

```
        case BufferStatus::kUnloaded: {
            if (!buffer_mgr_->RemoveFromGCQueue(this)) {
                UnrecoverableError(fmt::format("attem...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `RemoveTemp`

```
    if (type_ == BufferType::kTemp) {
        buffer_mgr_->RemoveTemp(this);
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Request`

```
BufferHandle BufferObj::Load() {
    buffer_mgr_->AddRequestCount();
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `RequestSpace`

```
            LOG_TRACE(fmt::format("Request memory {}", buffer_size));
            bool free_success = buffer_mgr_->RequestSpace(buffer_size);
        ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `rc_`

```
        status_ = BufferStatus::kLoaded;
        ++rc_;
        void *data = file_worker_->GetMmapData();
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `remain`

```
        // when insert data into table with index, the index buffer_obj
        // will remain BufferStatus::kNew, so we should allow this situation
 ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `return`

```
        void *data = file_worker_->GetMmapData();
        return BufferHandle(this, data);
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `row_cnt`

```
                             const FileWorkerSaveCtx &ctx,
                             size_t row_cnt,
                             size_t data_size)...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## S

### `Save`

```

bool BufferObj::Save(const FileWorkerSaveCtx &ctx) {
    bool write = false;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `SaveSnapshot`

```

bool BufferObj::SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                             bool use_memory,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `SetBufferSize`

```
            auto *new_var_file_worker = static_cast<VarFileWorker *>(new_file_worker.get());
            var_file_worker->SetBufferSize(new_var_file_w...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `SetData`

```

void BufferObj::SetData(void *data) {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `SetDataSize`

```

void BufferObj::SetDataSize(size_t size) {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `SetStatus`

```

void BufferObj::SetStatus(BufferStatus status) {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `SetType`

```

void BufferObj::SetType(BufferType type) {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Spill`

```
            if (!all_save) {
                UnrecoverableError(fmt::format("Spill to file failed: {}", GetFilename()));
            }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Status`

```
        type_ = BufferType::kEphemeral;
        status_ = BufferStatus::kNew;
    } else {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `SubObjRc`

```
    if (obj_rc_ == 0) {
        UnrecoverableError(fmt::format("SubObjRc: obj_rc_ is 0, buffer: {}", GetFilename()));
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `shared_ptr`

```

bool BufferObj::SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                             bool use_memory,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `should`

```
        // when insert data into table with index, the index buffer_obj
        // will remain BufferStatus::kNew, so we should allow this situation
 ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `situation`

```
        // when insert data into table with index, the index buffer_obj
        // will remain BufferStatus::kNew, so we should allow this situation
 ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `size`

```

            size_t buffer_size = GetBufferSize();
            LOG_TRACE(fmt::format("Request memory {}", buffer_size));
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `size_t`

```

            size_t buffer_size = GetBufferSize();
            LOG_TRACE(fmt::format("Request memory {}", buffer_size));
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `static_cast`

```
            assert(new_file_worker->Type() == FileWorkerType::kVarFile);
            auto *var_file_worker = static_cast<VarFileWorker *>(file_worker_...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `status`

```
import :kv_store;
import :status;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `status_`

```
        type_ = BufferType::kEphemeral;
        status_ = BufferStatus::kNew;
    } else {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `std`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `switch`

```
void BufferObj::UpdateFileWorkerInfo(std::unique_ptr<FileWorker> new_file_worker) {
    switch (file_worker_->Type()) {
        case FileWorkerType::k...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## T

### `TableSnapshotInfo`

```

bool BufferObj::SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                             bool use_memory,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `ToMmap`

```

void BufferObj::ToMmap() {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Type`

```
    if (is_ephemeral) {
        type_ = BufferType::kEphemeral;
        status_ = BufferStatus::kNew;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `table`

```

bool BufferObj::SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                             bool use_memory,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `table_snapshot_info`

```

bool BufferObj::SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                             bool use_memory,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `thread`

```
    if (!locker.try_lock()) {
        return false; // when other thread is loading or cleaning, return false
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `true`

```
            type_ = BufferType::kTemp;
            bool all_save = file_worker_->WriteToFile(true);
            if (!all_save) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `try_lock`

```
    std::unique_lock<std::mutex> locker(w_locker_, std::defer_lock);
    if (!locker.try_lock()) {
        return false; // when other thread is loadi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `type`

```
import :logger;
import :file_worker_type;
import :var_file_worker;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `type_`

```
    if (is_ephemeral) {
        type_ = BufferType::kEphemeral;
        status_ = BufferStatus::kNew;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## U

### `UNLOADED`

```
            if (!buffer_mgr_->RemoveFromGCQueue(this)) {
                UnrecoverableError(fmt::format("attempt to buffer: {} status is UNLOADED, but...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `UnloadInner`

```

void BufferObj::UnloadInner() {
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `UnrecoverableError`

```
            default: {
                UnrecoverableError(fmt::format("Invalid status: {}", BufferStatusToString(status_)));
            }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `UpdateFileWorkerInfo`

```

void BufferObj::UpdateFileWorkerInfo(std::unique_ptr<FileWorker> new_file_worker) {
    switch (file_worker_->Type()) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `u32`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `unique_lock`

```
    buffer_mgr_->AddRequestCount();
    std::unique_lock<std::mutex> locker(w_locker_);
    if (type_ == BufferType::kMmap) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `unique_ptr`

```

BufferObj::BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker> file_worker, u32 id)
    : buffer_mgr_(buffer_mgr), fi...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `usage`

```

import global_resource_usage;

```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `use_memory`

```
bool BufferObj::SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                             bool use_memory,
            ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## V

### `VarFileWorker`

```
            assert(new_file_worker->Type() == FileWorkerType::kVarFile);
            auto *var_file_worker = static_cast<VarFileWorker *>(file_worker_...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `var_file_worker`

```
import :file_worker_type;
import :var_file_worker;
import :kv_store;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `void`

```

void BufferObj::UpdateFileWorkerInfo(std::unique_ptr<FileWorker> new_file_worker) {
    switch (file_worker_->Type()) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `WriteSnapshotFile`

```
                std::unique_lock<std::mutex> locker(w_locker_);
                file_worker_->WriteSnapshotFile(table_snapshot_info, true, ctx, row_cn...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `WriteToFile`

```
            type_ = BufferType::kTemp;
            bool all_save = file_worker_->WriteToFile(true);
            if (!all_save) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `w_locker_`

```
    buffer_mgr_->AddRequestCount();
    std::unique_lock<std::mutex> locker(w_locker_);
    if (type_ == BufferType::kMmap) {
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `when`

```
    if (!locker.try_lock()) {
        return false; // when other thread is loading or cleaning, return false
    }
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `will`

```
        // when insert data into table with index, the index buffer_obj
        // will remain BufferStatus::kNew, so we should allow this situation
 ...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `worker`

```
import :buffer_obj;
import :file_worker;
import :buffer_handle;
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `write`

```
bool BufferObj::Save(const FileWorkerSaveCtx &ctx) {
    bool write = false;
    std::unique_lock<std::mutex> locker(w_locker_);
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
