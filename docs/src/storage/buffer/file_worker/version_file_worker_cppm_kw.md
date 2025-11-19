# Keywords Index: version_file_worker.cppm

**Source:** `src/storage/buffer/file_worker/version_file_worker.cppm`
**Total Keywords:** 111

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `AllocateInMemory`

```
public:
    void AllocateInMemory() override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `bool`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `buffer_obj`

```
import :file_worker_type;
import :buffer_obj;
import :persistence_manager;
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `capacity`

```
                               std::shared_ptr<std::string> file_name,
                               size_t capacity,
                               ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `capacity_`

```
private:
    size_t capacity_{};
};
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `checkpoint_ts`

```
export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpoi...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `checkpoint_ts_`

```
export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpoi...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `class`

```

export class VersionFileWorker : public FileWorker {
public:
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `const`

```

    size_t GetMemoryCost() const override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `ctx`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## D

### `data_dir`

```
public:
    explicit VersionFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `data_size`

```
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_t row_cnt, ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `explicit`

```
public:
    explicit VersionFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `export`

```

export module infinity_core:version_file_worker;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## F

### `FileWorker`

```

export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpo...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `FileWorkerSaveCtx`

```

export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpo...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `FileWorkerType`

```

    FileWorkerType Type() const override { return FileWorkerType::kVersionDataFile; }

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `FreeInMemory`

```

    void FreeInMemory() override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `file_dir`

```
                               std::shared_ptr<std::string> temp_dir,
                               std::shared_ptr<std::string> file_dir,
          ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `file_name`

```
                               std::shared_ptr<std::string> file_dir,
                               std::shared_ptr<std::string> file_name,
         ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `file_size`

```

    void ReadFromFileImpl(size_t file_size, bool from_spill) override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `file_worker`

```

export module infinity_core:version_file_worker;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `file_worker_type`

```
import :file_worker;
import :file_worker_type;
import :buffer_obj;
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `from_spill`

```

    void ReadFromFileImpl(size_t file_size, bool from_spill) override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## G

### `GetMemoryCost`

```

    size_t GetMemoryCost() const override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `import`

```

import :file_worker;
import :file_worker_type;
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `infinity`

```

export module infinity_core:version_file_worker;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:version_file_worker;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `module`

```

export module infinity_core:version_file_worker;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `override`

```

    virtual ~VersionFileWorker() override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## P

### `PersistenceManager`

```
                               size_t capacity,
                               PersistenceManager *persistence_manager);

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `persistence_manager`

```
import :buffer_obj;
import :persistence_manager;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `prepare_success`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `private`

```

private:
    size_t capacity_{};
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `protected`

```

protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `public`

```

export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpo...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## R

### `ReadFromFileImpl`

```

    void ReadFromFileImpl(size_t file_size, bool from_spill) override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `return`

```

    FileWorkerType Type() const override { return FileWorkerType::kVersionDataFile; }

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `row_cnt`

```
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_t row_cnt, ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit VersionFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `size_t`

```
                               std::shared_ptr<std::string> file_name,
                               size_t capacity,
                               ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `std`

```
public:
    explicit VersionFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `string`

```
public:
    explicit VersionFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `struct`

```

export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpo...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## T

### `TxnTimeStamp`

```
export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpoi...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `Type`

```

    FileWorkerType Type() const override { return FileWorkerType::kVersionDataFile; }

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `temp_dir`

```
    explicit VersionFileWorker(std::shared_ptr<std::string> data_dir,
                               std::shared_ptr<std::string> temp_dir,
          ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `to_spill`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `VersionFileWorker`

```

export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpo...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `VersionFileWorkerSaveCtx`

```

export struct VersionFileWorkerSaveCtx : public FileWorkerSaveCtx {
    VersionFileWorkerSaveCtx(TxnTimeStamp checkpoint_ts) : checkpoint_ts_(checkpo...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `version_file_worker`

```

export module infinity_core:version_file_worker;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `virtual`

```

    virtual ~VersionFileWorker() override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `void`

```
public:
    void AllocateInMemory() override;

```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `WriteSnapshotFileImpl`

```
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_t row_cnt, ...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `WriteToFileImpl`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](version_file_worker_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](version_file_worker_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
