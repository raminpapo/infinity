# Keywords Index: buffer_obj.cppm

**Source:** `src/storage/buffer/buffer_obj.cppm`
**Total Keywords:** 198

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `AddBufferSize`

```

    bool AddBufferSize(size_t add_size);

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `AddObjRc`

```

    void AddObjRc();

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Allocate`

```
public:
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<Fi...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `add_size`

```

    bool AddBufferSize(size_t add_size);

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferHandle`

```
    // called by ObjectHandle when load first time for that ObjectHandle
    BufferHandle Load();

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferManager`

```

export class BufferManager;
export class VarBuffer;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferMgr`

```
public:
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<Fi...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferObj`

```

export struct BufferObjectInfo {
    std::string object_path_{};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferObjectInfo`

```

export struct BufferObjectInfo {
    std::string object_path_{};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferStatus`

```

export enum class BufferStatus {
    kLoaded,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferStatusToString`

```

export std::string BufferStatusToString(BufferStatus status) {
    switch (status) {
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferType`

```

export enum class BufferType {
    kPersistent,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `BufferTypeToString`

```

export std::string BufferTypeToString(BufferType buffer_type) {
    switch (buffer_type) {
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `bool`

```
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `buffer_handle`

```
import :file_worker;
import :buffer_handle;
import :file_worker_type;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `buffer_mgr`

```
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `buffer_mgr_`

```

    BufferManager *buffer_mgr_;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `buffer_obj`

```

export module infinity_core:buffer_obj;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `buffer_type`

```

export std::string BufferTypeToString(BufferType buffer_type) {
    switch (buffer_type) {
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `buffered_status_`

```
    std::string object_path_{};
    BufferStatus buffered_status_{BufferStatus::kNew};
    BufferType buffered_type_{BufferType::kTemp};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `buffered_type_`

```
    BufferStatus buffered_status_{BufferStatus::kNew};
    BufferType buffered_type_{BufferType::kTemp};
    FileWorkerType file_type_{FileWorkerType:...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `CheckState`

```
    // check the invalid state, only used in tests.
    void CheckState() const;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Clean`

```
    kFreed,
    kClean,
    kNew,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `CleanupFile`

```

    Status CleanupFile() const;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `CleanupTempFile`

```

    void CleanupTempFile() const;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `called`

```
public:
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<Fi...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `case`

```
    switch (status) {
        case BufferStatus::kLoaded:
            return "Loaded";
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `check`

```

    // called when checkpoint. or in "IMPORT" operator.
    bool Save(const FileWorkerSaveCtx &ctx = {});
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `checkpoint`

```

    // called when checkpoint. or in "IMPORT" operator.
    bool Save(const FileWorkerSaveCtx &ctx = {});
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `class`

```

export class BufferManager;
export class VarBuffer;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `const`

```

    BufferObj(const BufferObj &) = delete;
    BufferObj &operator=(const BufferObj &) = delete;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `ctx`

```
    // called when checkpoint. or in "IMPORT" operator.
    bool Save(const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## D

### `data`

```
                      size_t row_cnt = 0,
                      size_t data_size = 0);

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `data_size`

```
                      size_t row_cnt = 0,
                      size_t data_size = 0);

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `decrease`

```

    // called when BufferHandle destructs, to decrease rc_ by 1.
    void UnloadInner();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `delete`

```

    BufferObj(const BufferObj &) = delete;
    BufferObj &operator=(const BufferObj &) = delete;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `destructs`

```

    // called when BufferHandle destructs, to decrease rc_ by 1.
    void UnloadInner();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## E

### `Ephemeral`

```
    kPersistent,
    kEphemeral,
    kTemp,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `encapsulate`

```
private:
    // Friend to encapsulate `Unload` interface and to increase `rc_`.
    friend class BufferHandle;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `enum`

```

export enum class BufferStatus {
    kLoaded,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `explicit`

```
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `export`

```

export module infinity_core:buffer_obj;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## F

### `FileWorker`

```
    BufferType buffered_type_{BufferType::kTemp};
    FileWorkerType file_type_{FileWorkerType::kInvalid};
    size_t object_size_{};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `FileWorkerSaveCtx`

```
    // called when checkpoint. or in "IMPORT" operator.
    bool Save(const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `FileWorkerType`

```
    BufferType buffered_type_{BufferType::kTemp};
    FileWorkerType file_type_{FileWorkerType::kInvalid};
    size_t object_size_{};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Free`

```
    kUnloaded,
    kFreed,
    kClean,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Freed`

```
    kUnloaded,
    kFreed,
    kClean,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Friend`

```
private:
    // Friend to encapsulate `Unload` interface and to increase `rc_`.
    friend class BufferHandle;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `file_type_`

```
    BufferType buffered_type_{BufferType::kTemp};
    FileWorkerType file_type_{FileWorkerType::kInvalid};
    size_t object_size_{};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `file_worker`

```

import :file_worker;
import :buffer_handle;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `file_worker_`

```
import :buffer_handle;
import :file_worker_type;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `file_worker_type`

```
import :buffer_handle;
import :file_worker_type;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `first`

```
public:
    // called by ObjectHandle when load first time for that ObjectHandle
    BufferHandle Load();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `friend`

```
    // Friend to encapsulate `Unload` interface and to increase `rc_`.
    friend class BufferHandle;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## G

### `Get`

```
public:
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<Fi...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `GetBufferSize`

```

    size_t GetBufferSize() const { return file_worker_->GetMemoryCost(); }

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `GetFilePath`

```

    std::string GetFilename() const { return file_worker_->GetFilePath(); }

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `GetFilename`

```

    std::string GetFilename() const { return file_worker_->GetFilePath(); }

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `GetMemoryCost`

```

    size_t GetBufferSize() const { return file_worker_->GetMemoryCost(); }

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `GetMutPointer`

```
    // called when BufferHandle needs mutable pointer.
    void *GetMutPointer();

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `get`

```

    const FileWorker *file_worker() const { return file_worker_.get(); }

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## I

### `IMPORT`

```

    // called when checkpoint. or in "IMPORT" operator.
    bool Save(const FileWorkerSaveCtx &ctx = {});
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `id_`

```
    u64 rc() const { return rc_; }
    u32 id() const { return id_; }

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `import`

```

import :file_worker;
import :buffer_handle;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `increase`

```
private:
    // Friend to encapsulate `Unload` interface and to increase `rc_`.
    friend class BufferHandle;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `infinity`

```

export module infinity_core:buffer_obj;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:buffer_obj;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `interface`

```
private:
    // Friend to encapsulate `Unload` interface and to increase `rc_`.
    friend class BufferHandle;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `invalid`

```

    // check the invalid state, only used in tests.
    void CheckState() const;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `is_ephemeral`

```
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `KVInstance`

```
export class VarBuffer;
class KVInstance;
class Status;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Load`

```
export enum class BufferStatus {
    kLoaded,
    kUnloaded,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `LoadInner`

```

    void LoadInner();

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Loaded`

```
export enum class BufferStatus {
    kLoaded,
    kUnloaded,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `load`

```
    kLoaded,
    kUnloaded,
    kFreed,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `locker`

```
    BufferStatus status() const {
        std::unique_lock<std::mutex> locker(w_locker_);
        return status_;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## M

### `Mmap`

```
    kTemp,
    kToMmap,
    kMmap,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `module`

```

export module infinity_core:buffer_obj;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `mutable`

```

    // called when BufferHandle needs mutable pointer.
    void *GetMutPointer();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `mutex`

```
    BufferStatus status() const {
        std::unique_lock<std::mutex> locker(w_locker_);
        return status_;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## N

### `New`

```
    kClean,
    kNew,
};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `needs`

```

    // called when BufferHandle needs mutable pointer.
    void *GetMutPointer();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## O

### `ObjectHandle`

```
public:
    // called by ObjectHandle when load first time for that ObjectHandle
    BufferHandle Load();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `obj_rc_`

```

    u32 obj_rc_ = 0;
};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `object_path_`

```
export struct BufferObjectInfo {
    std::string object_path_{};
    BufferStatus buffered_status_{BufferStatus::kNew};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `object_size_`

```
    FileWorkerType file_type_{FileWorkerType::kInvalid};
    size_t object_size_{};
};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `only`

```

    // check the invalid state, only used in tests.
    void CheckState() const;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `operator`

```
    BufferObj(const BufferObj &) = delete;
    BufferObj &operator=(const BufferObj &) = delete;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## P

### `Persistent`

```
export enum class BufferType {
    kPersistent,
    kEphemeral,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `PickForCleanup`

```

    void PickForCleanup();

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `pointer`

```

    // called when BufferHandle needs mutable pointer.
    void *GetMutPointer();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `private`

```

private:
    // Friend to encapsulate `Unload` interface and to increase `rc_`.
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `process`

```

    // called by BufferMgr in GC process.
    bool Free();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `protected`

```

protected:
    mutable std::mutex w_locker_{};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `public`

```
export class BufferObj {
public:
    // called by BufferMgr::Get or BufferMgr::Allocate
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## R

### `rc_`

```
private:
    // Friend to encapsulate `Unload` interface and to increase `rc_`.
    friend class BufferHandle;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `return`

```
        case BufferStatus::kLoaded:
            return "Loaded";
        case BufferStatus::kUnloaded:
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `row_cnt`

```
                      const FileWorkerSaveCtx &ctx = {},
                      size_t row_cnt = 0,
                      size_t data_size = 0);
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## S

### `Save`

```
    // called when checkpoint. or in "IMPORT" operator.
    bool Save(const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `SaveSnapshot`

```

    bool SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                      bool use_memory,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `SetData`

```

    void SetData(void *data);
    void SetDataSize(size_t size);
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `SetDataSize`

```
    void SetData(void *data);
    void SetDataSize(size_t size);
    void SetType(BufferType type);
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `SetStatus`

```
    void SetType(BufferType type);
    void SetStatus(BufferStatus status);

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `SetType`

```
    void SetDataSize(size_t size);
    void SetType(BufferType type);
    void SetStatus(BufferStatus status);
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Status`

```
class KVInstance;
class Status;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `SubObjRc`

```

    void SubObjRc();

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `shared_ptr`

```

    bool SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                      bool use_memory,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `size`

```
    FileWorkerType file_type_{FileWorkerType::kInvalid};
    size_t object_size_{};
};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `size_t`

```
    FileWorkerType file_type_{FileWorkerType::kInvalid};
    size_t object_size_{};
};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `state`

```

    // check the invalid state, only used in tests.
    void CheckState() const;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `status`

```
    std::string object_path_{};
    BufferStatus buffered_status_{BufferStatus::kNew};
    BufferType buffered_type_{BufferType::kTemp};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `status_`

```
    std::string object_path_{};
    BufferStatus buffered_status_{BufferStatus::kNew};
    BufferType buffered_type_{BufferType::kTemp};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `std`

```
export struct BufferObjectInfo {
    std::string object_path_{};
    BufferStatus buffered_status_{BufferStatus::kNew};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `string`

```
export struct BufferObjectInfo {
    std::string object_path_{};
    BufferStatus buffered_status_{BufferStatus::kNew};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `struct`

```

export struct BufferObjectInfo {
    std::string object_path_{};
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `switch`

```
export std::string BufferStatusToString(BufferStatus status) {
    switch (status) {
        case BufferStatus::kLoaded:
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## T

### `TableSnapshotInfo`

```

    bool SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                      bool use_memory,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Temporary`

```
        case BufferType::kTemp:
            return "Temporary";
        case BufferType::kToMmap:
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `ToMmap`

```
    kTemp,
    kToMmap,
    kMmap,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `table_snapshot_info`

```

    bool SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                      bool use_memory,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `test`

```
public:
    // interface for unit test
    BufferStatus status() const {
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `tests`

```

    // check the invalid state, only used in tests.
    void CheckState() const;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `that`

```
public:
    // called by ObjectHandle when load first time for that ObjectHandle
    BufferHandle Load();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `time`

```
public:
    // called by ObjectHandle when load first time for that ObjectHandle
    BufferHandle Load();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `type`

```
import :buffer_handle;
import :file_worker_type;

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `type_`

```
    BufferStatus buffered_status_{BufferStatus::kNew};
    BufferType buffered_type_{BufferType::kTemp};
    FileWorkerType file_type_{FileWorkerType:...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Unload`

```
    kLoaded,
    kUnloaded,
    kFreed,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `UnloadInner`

```
    // called when BufferHandle destructs, to decrease rc_ by 1.
    void UnloadInner();

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Unloaded`

```
    kLoaded,
    kUnloaded,
    kFreed,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `UpdateFileWorkerInfo`

```

    void UpdateFileWorkerInfo(std::unique_ptr<FileWorker> file_worker);

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `u32`

```
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `u64`

```
    BufferType type() const { return type_; }
    u64 rc() const { return rc_; }
    u32 id() const { return id_; }
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `unique_lock`

```
    BufferStatus status() const {
        std::unique_lock<std::mutex> locker(w_locker_);
        return status_;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `unique_ptr`

```
    // called by BufferMgr::Get or BufferMgr::Allocate
    explicit BufferObj(BufferManager *buffer_mgr, bool is_ephemeral, std::unique_ptr<FileWorker...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `unit`

```
public:
    // interface for unit test
    BufferStatus status() const {
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `use_memory`

```
    bool SaveSnapshot(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                      bool use_memory,
                      cons...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `used`

```

    // check the invalid state, only used in tests.
    void CheckState() const;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## V

### `VarBuffer`

```
export class BufferManager;
export class VarBuffer;
class KVInstance;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `virtual`

```

    virtual ~BufferObj();

```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `void`

```

    void UpdateFileWorkerInfo(std::unique_ptr<FileWorker> file_worker);

```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `w_locker_`

```
    BufferStatus status() const {
        std::unique_lock<std::mutex> locker(w_locker_);
        return status_;
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `when`

```
public:
    // called by ObjectHandle when load first time for that ObjectHandle
    BufferHandle Load();
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_obj_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_obj_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
