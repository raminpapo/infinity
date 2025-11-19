# Keywords Index: var_file_worker.cppm

**Source:** `src/storage/buffer/file_worker/var_file_worker.cppm`
**Total Keywords:** 116

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `AllocateInMemory`

```

    void AllocateInMemory() override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `BufferObj`

```
public:
    void SetBufferObj(BufferObj *buffer_obj) { buffer_obj_ = buffer_obj; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `bool`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `buffer_obj`

```
import :file_worker_type;
import :buffer_obj;
import :persistence_manager;
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `buffer_obj_`

```
public:
    void SetBufferObj(BufferObj *buffer_obj) { buffer_obj_ = buffer_obj; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `buffer_size`

```
                           std::shared_ptr<std::string> file_name,
                           size_t buffer_size,
                           Persisten...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `buffer_size_`

```

    size_t GetBufferSize() const { return buffer_size_; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `class`

```

export class VarFileWorker : public FileWorker {
public:
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `const`

```

    size_t GetMemoryCost() const override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `ctx`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## D

### `data_dir`

```
public:
    explicit VarFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `data_size`

```
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_t row_cnt, ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `explicit`

```
public:
    explicit VarFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `export`

```

export module infinity_core:var_file_worker;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## F

### `FileWorker`

```

export class VarFileWorker : public FileWorker {
public:
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `FileWorkerSaveCtx`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `FileWorkerType`

```

    FileWorkerType Type() const override { return FileWorkerType::kVarFile; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `FreeFromMmapImpl`

```

    void FreeFromMmapImpl() override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `FreeInMemory`

```

    void FreeInMemory() override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `file_dir`

```
                           std::shared_ptr<std::string> temp_dir,
                           std::shared_ptr<std::string> file_dir,
                  ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `file_name`

```
                           std::shared_ptr<std::string> file_dir,
                           std::shared_ptr<std::string> file_name,
                 ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `file_size`

```

    void ReadFromFileImpl(size_t file_size, bool from_spill) override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `file_worker`

```

export module infinity_core:var_file_worker;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `file_worker_type`

```
import :file_worker;
import :file_worker_type;
import :buffer_obj;
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `from_spill`

```

    void ReadFromFileImpl(size_t file_size, bool from_spill) override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## G

### `GetBufferSize`

```

    size_t GetBufferSize() const { return buffer_size_; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `GetMemoryCost`

```

    size_t GetMemoryCost() const override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `import`

```

import :file_worker;
import :file_worker_type;
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `infinity`

```

export module infinity_core:var_file_worker;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:var_file_worker;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `module`

```

export module infinity_core:var_file_worker;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `nullptr`

```
    size_t buffer_size_ = 0;
    BufferObj *buffer_obj_ = nullptr;
};
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `override`

```

    virtual ~VarFileWorker() override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## P

### `PersistenceManager`

```
                           size_t buffer_size,
                           PersistenceManager *persistence_manager);

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `persistence_manager`

```
import :buffer_obj;
import :persistence_manager;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `prepare_success`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `private`

```

private:
    size_t buffer_size_ = 0;
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `protected`

```

protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `ptr`

```
public:
    explicit VarFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `public`

```

export class VarFileWorker : public FileWorker {
public:
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## R

### `ReadFromFileImpl`

```

    void ReadFromFileImpl(size_t file_size, bool from_spill) override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `ReadFromMmapImpl`

```

    bool ReadFromMmapImpl(const void *ptr, size_t size) override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `return`

```

    size_t GetBufferSize() const { return buffer_size_; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `row_cnt`

```
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_t row_cnt, ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `SetBufferObj`

```
public:
    void SetBufferObj(BufferObj *buffer_obj) { buffer_obj_ = buffer_obj; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `SetBufferSize`

```

    void SetBufferSize(size_t buffer_size) { buffer_size_ = buffer_size; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit VarFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `size`

```
                           std::shared_ptr<std::string> file_name,
                           size_t buffer_size,
                           Persisten...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `size_t`

```
                           std::shared_ptr<std::string> file_name,
                           size_t buffer_size,
                           Persisten...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `std`

```
public:
    explicit VarFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `string`

```
public:
    explicit VarFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## T

### `Type`

```

    FileWorkerType Type() const override { return FileWorkerType::kVarFile; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `temp_dir`

```
    explicit VarFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
                  ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `to_spill`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## V

### `VarFileWorker`

```

export class VarFileWorker : public FileWorker {
public:
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `var_file_worker`

```

export module infinity_core:var_file_worker;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `virtual`

```

    virtual ~VarFileWorker() override;

```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `void`

```
public:
    void SetBufferObj(BufferObj *buffer_obj) { buffer_obj_ = buffer_obj; }

```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `WriteSnapshotFileImpl`

```
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_t row_cnt, ...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `WriteToFileImpl`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
    bool WriteSnapshotFileImpl(size_...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_file_worker_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_file_worker_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
