# Keywords Index: file_worker.cppm

**Source:** `src/storage/buffer/file_worker/file_worker.cppm`
**Total Keywords:** 162

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `AllocateInMemory`

```

    virtual void AllocateInMemory() = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `absolute`

```

    // Get an absolute file path. As key of a buffer handle.
    std::string GetFilePath() const;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `bool`

```
public:
    [[nodiscard]] bool WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `buffer`

```

    // Get an absolute file path. As key of a buffer handle.
    std::string GetFilePath() const;
```

[↑ Back to docs](file_worker_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `ChooseFileDir`

```

    std::string ChooseFileDir(bool spill) const;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `CleanupFile`

```

    Status CleanupFile() const;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `CleanupTempFile`

```

    void CleanupTempFile() const;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `class`

```

class KVInstance;
class LocalFileHandle;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `const`

```
public:
    [[nodiscard]] bool WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `ctx`

```
public:
    [[nodiscard]] bool WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](file_worker_cppm_docs.md)


## D

### `DeferFn`

```

    std::pair<std::optional<DeferFn<std::function<void()>>>, std::string> GetFilePathInner(bool spill);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `data`

```
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
                        std::shared_ptr<std::string>...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `data_`

```
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
                        std::shared_ptr<std::string>...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `data_dir`

```
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
                        std::shared_ptr<std::string>...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `data_dir_`

```
public:
    const std::shared_ptr<std::string> data_dir_{};
    const std::shared_ptr<std::string> temp_dir_{};
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `data_size`

```
                           size_t row_cnt = 0,
                           size_t data_size = 0);
    // bool WriteSnapshotFile1(const std::shared_ptr<...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `defer_op`

```
import :persistence_manager;
import :defer_op;
import :snapshot_info;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `destruct`

```

    // No destruct here
    virtual ~FileWorker();
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_worker_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `explicit`

```
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
                        std::shared_ptr<std::string>...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `export`

```

export module infinity_core:file_worker;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_cppm_docs.md)


## F

### `FileWorker`

```

export struct FileWorkerSaveCtx {};

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `FileWorkerSaveCtx`

```

export struct FileWorkerSaveCtx {};

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `FileWorkerType`

```

    virtual FileWorkerType Type() const = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `FreeFromMmapImpl`

```

    virtual void FreeFromMmapImpl();

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `FreeInMemory`

```

    virtual void FreeInMemory() = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file_dir`

```
                        std::shared_ptr<std::string> temp_dir,
                        std::shared_ptr<std::string> file_dir,
                        ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file_dir_`

```
    const std::shared_ptr<std::string> temp_dir_{};
    const std::shared_ptr<std::string> file_dir_{};
    const std::shared_ptr<std::string> file_na...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file_handle_`

```
    void *data_{nullptr};
    std::unique_ptr<LocalFileHandle> file_handle_{nullptr};

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file_name`

```
                        std::shared_ptr<std::string> file_dir,
                        std::shared_ptr<std::string> file_name,
                       ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file_name_`

```
    const std::shared_ptr<std::string> file_dir_{};
    const std::shared_ptr<std::string> file_name_{};
    PersistenceManager *persistence_manager_{...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file_size`

```

    virtual void ReadFromFileImpl(size_t file_size, bool from_spill) = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file_worker`

```

export module infinity_core:file_worker;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `file_worker_type`

```

import :file_worker_type;
import :persistence_manager;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `from_spill`

```

    void ReadFromFile(bool from_spill);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `function`

```

    std::pair<std::optional<DeferFn<std::function<void()>>>, std::string> GetFilePathInner(bool spill);

```

[↑ Back to docs](file_worker_cppm_docs.md)


## G

### `Get`

```

    virtual size_t GetMemoryCost() const = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `GetData`

```

    void *GetData() const { return data_; }

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `GetFilePath`

```
    // Get an absolute file path. As key of a buffer handle.
    std::string GetFilePath() const;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `GetFilePathInner`

```

    std::pair<std::optional<DeferFn<std::function<void()>>>, std::string> GetFilePathInner(bool spill);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `GetMemoryCost`

```

    virtual size_t GetMemoryCost() const = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `GetMmapData`

```
public:
    void *GetMmapData() const { return mmap_data_; }

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_cppm_docs.md)


## H

### `handle`

```

    // Get an absolute file path. As key of a buffer handle.
    std::string GetFilePath() const;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `here`

```
public:
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `import`

```

import :file_worker_type;
import :persistence_manager;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `infinity`

```

export module infinity_core:file_worker;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:file_worker;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `init`

```

export module infinity_core:file_worker;

```

[↑ Back to docs](file_worker_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `KVInstance`

```

class KVInstance;
class LocalFileHandle;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `key`

```

    // Get an absolute file path. As key of a buffer handle.
    std::string GetFilePath() const;
```

[↑ Back to docs](file_worker_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `LocalFileHandle`

```
class KVInstance;
class LocalFileHandle;
class Status;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](file_worker_cppm_docs.md)


## M

### `Mmap`

```
public:
    void *GetMmapData() const { return mmap_data_; }

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `MmapNotNeed`

```

    void MmapNotNeed();

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `MoveFile`

```

    void MoveFile();

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `Munmap`

```

    void Munmap();

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `maybe_unused`

```
protected:
    virtual bool ReadFromMmapImpl([[maybe_unused]] const void *ptr, [[maybe_unused]] size_t size);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `mmap_addr_`

```
protected:
    u8 *mmap_addr_{nullptr};
    u8 *mmap_data_{nullptr};
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `mmap_data_`

```
public:
    void *GetMmapData() const { return mmap_data_; }

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](file_worker_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `nodiscard`

```
public:
    [[nodiscard]] bool WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `nullptr`

```
protected:
    void *data_{nullptr};
    std::unique_ptr<LocalFileHandle> file_handle_{nullptr};
```

[↑ Back to docs](file_worker_cppm_docs.md)


## O

### `ObjAddr`

```
    PersistenceManager *persistence_manager_{};
    ObjAddr obj_addr_{};

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `obj_addr_`

```
    PersistenceManager *persistence_manager_{};
    ObjAddr obj_addr_{};

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `optional`

```

    std::pair<std::optional<DeferFn<std::function<void()>>>, std::string> GetFilePathInner(bool spill);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_cppm_docs.md)


## P

### `PersistenceManager`

```
                        std::shared_ptr<std::string> file_name,
                        PersistenceManager *persistence_manager);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `pair`

```

    std::pair<std::optional<DeferFn<std::function<void()>>>, std::string> GetFilePathInner(bool spill);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `path`

```

    // Get an absolute file path. As key of a buffer handle.
    std::string GetFilePath() const;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `persistence_manager`

```
import :file_worker_type;
import :persistence_manager;
import :defer_op;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `persistence_manager_`

```
    const std::shared_ptr<std::string> file_name_{};
    PersistenceManager *persistence_manager_{};
    ObjAddr obj_addr_{};
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `prepare_success`

```
protected:
    virtual bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx = {}) = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `protected`

```

protected:
    virtual bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx = {}) = 0;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `ptr`

```
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
                        std::shared_ptr<std::string>...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `public`

```
export class FileWorker {
public:
    // spill_dir_ is not init here
```

[↑ Back to docs](file_worker_cppm_docs.md)


## R

### `ReadFromFile`

```

    void ReadFromFile(bool from_spill);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `ReadFromFileImpl`

```

    virtual void ReadFromFileImpl(size_t file_size, bool from_spill) = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `ReadFromMmapImpl`

```
protected:
    virtual bool ReadFromMmapImpl([[maybe_unused]] const void *ptr, [[maybe_unused]] size_t size);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `return`

```

    void *GetData() const { return data_; }

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `row_cnt`

```
                           const FileWorkerSaveCtx &ctx = {},
                           size_t row_cnt = 0,
                           size_t data_si...
```

[↑ Back to docs](file_worker_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `SetData`

```

    void SetData(void *data);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `SetDataSize`

```

    virtual void SetDataSize(size_t size);

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `Status`

```
class LocalFileHandle;
class Status;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `shared_ptr`

```
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
                        std::shared_ptr<std::string>...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `size`

```
                           const FileWorkerSaveCtx &ctx = {},
                           size_t row_cnt = 0,
                           size_t data_si...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `size_t`

```
                           const FileWorkerSaveCtx &ctx = {},
                           size_t row_cnt = 0,
                           size_t data_si...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `snapshot_info`

```
import :defer_op;
import :snapshot_info;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `spill`

```
public:
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `spill_dir_`

```
public:
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `string`

```
    // spill_dir_ is not init here
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
                        std::shared_ptr<std::string>...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `struct`

```

export struct FileWorkerSaveCtx {};

```

[↑ Back to docs](file_worker_cppm_docs.md)


## T

### `TableSnapshotInfo`

```

    bool WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                           bool use_memory,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `Type`

```

    virtual FileWorkerType Type() const = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `table_snapshot_info`

```

    bool WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                           bool use_memory,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `temp_dir`

```
    explicit FileWorker(std::shared_ptr<std::string> data_dir,
                        std::shared_ptr<std::string> temp_dir,
                        ...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `temp_dir_`

```
    const std::shared_ptr<std::string> data_dir_{};
    const std::shared_ptr<std::string> temp_dir_{};
    const std::shared_ptr<std::string> file_di...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `to_spill`

```
public:
    [[nodiscard]] bool WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](file_worker_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `unique_ptr`

```
    void *data_{nullptr};
    std::unique_ptr<LocalFileHandle> file_handle_{nullptr};

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `use_memory`

```
    bool WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                           bool use_memory,
                ...
```

[↑ Back to docs](file_worker_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `virtual`

```
    // No destruct here
    virtual ~FileWorker();

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `void`

```

    void ReadFromFile(bool from_spill);

```

[↑ Back to docs](file_worker_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `WriteSnapshotFile`

```

    bool WriteSnapshotFile(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
                           bool use_memory,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `WriteSnapshotFile1`

```
                           size_t data_size = 0);
    // bool WriteSnapshotFile1(const std::shared_ptr<TableSnapshotInfo> &table_snapshot_info,
    //...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `WriteSnapshotFileImpl`

```

    virtual bool WriteSnapshotFileImpl(size_t row_cnt, size_t data_size, bool &prepare_success, const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `WriteToFile`

```
public:
    [[nodiscard]] bool WriteToFile(bool to_spill, const FileWorkerSaveCtx &ctx = {});

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `WriteToFileImpl`

```
protected:
    virtual bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx = {}) = 0;

```

[↑ Back to docs](file_worker_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_worker_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_worker_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_worker_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
