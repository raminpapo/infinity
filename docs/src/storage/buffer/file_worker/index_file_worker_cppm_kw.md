# Keywords Index: index_file_worker.cppm

**Source:** `src/storage/buffer/file_worker/index_file_worker.cppm`
**Total Keywords:** 97

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `ColumnDef`

```
protected:
    std::shared_ptr<ColumnDef> column_def_{};
    std::shared_ptr<IndexBase> index_base_{};
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `class`

```

export class IndexFileWorker : public FileWorker {
protected:
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `column_def_`

```
protected:
    std::shared_ptr<ColumnDef> column_def_{};
    std::shared_ptr<IndexBase> index_base_{};
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `const`

```

    size_t GetMemoryCost() const override { return 0; }

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## D

### `data_dir`

```
public:
    explicit IndexFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `default`

```

    ~IndexFileWorker() override = default;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `explicit`

```
public:
    explicit IndexFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `export`

```

export module infinity_core:index_file_worker;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## F

### `FileWorker`

```

export class IndexFileWorker : public FileWorker {
protected:
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `FileWorkerType`

```

    FileWorkerType Type() const override { return FileWorkerType::kIndexFile; }

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `file_dir`

```
                             std::shared_ptr<std::string> temp_dir,
                             std::shared_ptr<std::string> file_dir,
              ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `file_name`

```
                             std::shared_ptr<std::string> file_dir,
                             std::shared_ptr<std::string> file_name,
             ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `file_worker`

```

export module infinity_core:index_file_worker;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `file_worker_type`

```
import :file_worker;
import :file_worker_type;
import :persistence_manager;
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## G

### `GetMemoryCost`

```

    size_t GetMemoryCost() const override { return 0; }

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `IndexBase`

```
    std::shared_ptr<ColumnDef> column_def_{};
    std::shared_ptr<IndexBase> index_base_{};

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `IndexFileWorker`

```

export class IndexFileWorker : public FileWorker {
protected:
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `import`

```

import :index_base;
import :file_worker;
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `index_base`

```

import :index_base;
import :file_worker;
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `index_base_`

```
    std::shared_ptr<ColumnDef> column_def_{};
    std::shared_ptr<IndexBase> index_base_{};

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `index_file_worker`

```

export module infinity_core:index_file_worker;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `infinity`

```

export module infinity_core:index_file_worker;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:index_file_worker;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `move`

```
                             PersistenceManager *persistence_manager)
        : FileWorker(std::move(data_dir), std::move(temp_dir), std::move(file_di...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `override`

```

    size_t GetMemoryCost() const override { return 0; }

```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## P

### `PersistenceManager`

```
                             std::shared_ptr<ColumnDef> column_def,
                             PersistenceManager *persistence_manager)
        : Fi...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `persistence_manager`

```
import :file_worker_type;
import :persistence_manager;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `protected`

```
export class IndexFileWorker : public FileWorker {
protected:
    std::shared_ptr<ColumnDef> column_def_{};
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `public`

```

export class IndexFileWorker : public FileWorker {
protected:
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `return`

```

    size_t GetMemoryCost() const override { return 0; }

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `SetIndexDef`

```

    void SetIndexDef(std::shared_ptr<IndexBase> index_base) { index_base_ = std::move(index_base); }
};
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `shared_ptr`

```
protected:
    std::shared_ptr<ColumnDef> column_def_{};
    std::shared_ptr<IndexBase> index_base_{};
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `size_t`

```

    size_t GetMemoryCost() const override { return 0; }

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `string`

```
public:
    explicit IndexFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## T

### `Type`

```

    FileWorkerType Type() const override { return FileWorkerType::kIndexFile; }

```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `temp_dir`

```
    explicit IndexFileWorker(std::shared_ptr<std::string> data_dir,
                             std::shared_ptr<std::string> temp_dir,
              ...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `void`

```

    void SetIndexDef(std::shared_ptr<IndexBase> index_base) { index_base_ = std::move(index_base); }
};
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_file_worker_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_file_worker_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
