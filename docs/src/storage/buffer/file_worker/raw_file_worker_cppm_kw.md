# Keywords Index: raw_file_worker.cppm

**Source:** `src/storage/buffer/file_worker/raw_file_worker.cppm`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `AllocateInMemory`

```
public:
    void AllocateInMemory() override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `bool`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `buffer`

```
// - There's no file header nor footer.
// - The buffer size is just the file size.
// - The file size is consistant since creation.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `buffer_size_`

```

    size_t GetMemoryCost() const override { return buffer_size_; }

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `class`

```
// - The file size is consistant since creation.
export class RawFileWorker : public FileWorker {
public:
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `consistant`

```
// - The buffer size is just the file size.
// - The file size is consistant since creation.
export class RawFileWorker : public FileWorker {
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `const`

```

    size_t GetMemoryCost() const override { return buffer_size_; }

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `creation`

```
// - The buffer size is just the file size.
// - The file size is consistant since creation.
export class RawFileWorker : public FileWorker {
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `ctx`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## D

### `data_dir`

```
public:
    explicit RawFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `explicit`

```
public:
    explicit RawFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `export`

```

export module infinity_core:raw_file_worker;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## F

### `FileWorker`

```

// RawFileWorker is FileWorker for raw file:
// - There's no file header nor footer.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `FileWorkerSaveCtx`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `FileWorkerType`

```

    FileWorkerType Type() const override { return FileWorkerType::kRawFile; }

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `FreeInMemory`

```

    void FreeInMemory() override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `file_dir`

```
                           std::shared_ptr<std::string> temp_dir,
                           std::shared_ptr<std::string> file_dir,
                  ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `file_name`

```
                           std::shared_ptr<std::string> file_dir,
                           std::shared_ptr<std::string> file_name,
                 ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `file_size`

```
                           std::shared_ptr<std::string> file_name,
                           u32 file_size,
                           PersistenceMan...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `file_worker`

```

export module infinity_core:raw_file_worker;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `file_worker_type`

```
import :file_worker;
import :file_worker_type;
import :persistence_manager;
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `footer`

```
// RawFileWorker is FileWorker for raw file:
// - There's no file header nor footer.
// - The buffer size is just the file size.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `from_spill`

```

    void ReadFromFileImpl(size_t file_size, bool from_spill) override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## G

### `GetMemoryCost`

```

    size_t GetMemoryCost() const override { return buffer_size_; }

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## H

### `header`

```
// RawFileWorker is FileWorker for raw file:
// - There's no file header nor footer.
// - The buffer size is just the file size.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `import`

```

import :file_worker;
import :file_worker_type;
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `infinity`

```

export module infinity_core:raw_file_worker;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:raw_file_worker;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## J

### `just`

```
// - There's no file header nor footer.
// - The buffer size is just the file size.
// - The file size is consistant since creation.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `module`

```

export module infinity_core:raw_file_worker;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `nor`

```
// RawFileWorker is FileWorker for raw file:
// - There's no file header nor footer.
// - The buffer size is just the file size.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `override`

```

    virtual ~RawFileWorker() override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## P

### `PersistenceManager`

```
                           u32 file_size,
                           PersistenceManager *persistence_manager);

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `persistence_manager`

```
import :file_worker_type;
import :persistence_manager;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `prepare_success`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `private`

```

private:
    size_t buffer_size_;
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `protected`

```

protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `public`

```
// - The file size is consistant since creation.
export class RawFileWorker : public FileWorker {
public:
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## R

### `RawFileWorker`

```

// RawFileWorker is FileWorker for raw file:
// - There's no file header nor footer.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `ReadFromFileImpl`

```

    void ReadFromFileImpl(size_t file_size, bool from_spill) override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `raw`

```

export module infinity_core:raw_file_worker;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `raw_file_worker`

```

export module infinity_core:raw_file_worker;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `return`

```

    size_t GetMemoryCost() const override { return buffer_size_; }

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit RawFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `since`

```
// - The buffer size is just the file size.
// - The file size is consistant since creation.
export class RawFileWorker : public FileWorker {
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `size`

```
// - There's no file header nor footer.
// - The buffer size is just the file size.
// - The file size is consistant since creation.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `size_t`

```

    size_t GetMemoryCost() const override { return buffer_size_; }

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `std`

```
public:
    explicit RawFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `string`

```
public:
    explicit RawFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## T

### `The`

```
// RawFileWorker is FileWorker for raw file:
// - There's no file header nor footer.
// - The buffer size is just the file size.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `There`

```
// RawFileWorker is FileWorker for raw file:
// - There's no file header nor footer.
// - The buffer size is just the file size.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `Type`

```

    FileWorkerType Type() const override { return FileWorkerType::kRawFile; }

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `temp_dir`

```
    explicit RawFileWorker(std::shared_ptr<std::string> data_dir,
                           std::shared_ptr<std::string> temp_dir,
                  ...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `to_spill`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `u32`

```
                           std::shared_ptr<std::string> file_name,
                           u32 file_size,
                           PersistenceMan...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `virtual`

```

    virtual ~RawFileWorker() override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `void`

```
public:
    void AllocateInMemory() override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `WriteToFileImpl`

```
protected:
    bool WriteToFileImpl(bool to_spill, bool &prepare_success, const FileWorkerSaveCtx &ctx) override;

```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](raw_file_worker_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
