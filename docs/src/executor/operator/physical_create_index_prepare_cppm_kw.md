# Keywords Index: physical_create_index_prepare.cppm

**Source:** `src/executor/operator/physical_create_index_prepare.cppm`
**Total Keywords:** 115

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `BaseTableRef`

```
    PhysicalCreateIndexPrepare(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `base_table_ref`

```
import :load_meta;
import :base_table_ref;
import :index_base;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `base_table_ref_`

```
public:
    const std::shared_ptr<BaseTableRef> base_table_ref_{};

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `bool`

```
                               std::shared_ptr<std::vector<LoadMeta>> load_metas,
                               bool prepare);

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `ConflictType`

```
                               std::shared_ptr<IndexBase> index_definition,
                               ConflictType conflict_type,
               ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `class`

```
namespace infinity {
export class PhysicalCreateIndexPrepare : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `conflict_type`

```
                               std::shared_ptr<IndexBase> index_definition,
                               ConflictType conflict_type,
               ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `conflict_type_`

```
    const std::shared_ptr<IndexBase> index_def_ptr_{};
    const ConflictType conflict_type_{};

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `const`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `constructed`

```

    // if prepare_ is true, then index is constructed with multiple threads
    const bool prepare_;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## D

### `DataType`

```
                               std::shared_ptr<std::vector<std::string>> output_names,
                               std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `data_type`

```
import extra_ddl_info;
import data_type;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `export`

```

export module infinity_core:physical_create_index_prepare;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `extra_ddl_info`

```
import internal_types;
import extra_ddl_info;
import data_type;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## G

### `GetOutputNames`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `GetOutputTypes`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override { return output_types_; }

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `IndexBase`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::shared_ptr<IndexBase> index_definitio...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `Init`

```
public:
    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `import`

```

import :physical_operator_type;
import :physical_operator;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `index`

```

export module infinity_core:physical_create_index_prepare;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `index_base`

```
import :base_table_ref;
import :index_base;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `index_def_ptr_`

```

    const std::shared_ptr<IndexBase> index_def_ptr_{};
    const ConflictType conflict_type_{};
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `index_definition`

```
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std::shared_ptr<IndexBase> index_definitio...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_create_index_prepare;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_create_index_prepare;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `internal_types`

```

import internal_types;
import extra_ddl_info;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `LoadMeta`

```
                               std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                               std::shared_ptr<st...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `load_meta`

```
import :operator_state;
import :load_meta;
import :base_table_ref;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `load_metas`

```
                               std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                               std::shared_ptr<st...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `module`

```

export module infinity_core:physical_create_index_prepare;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `multiple`

```

    // if prepare_ is true, then index is constructed with multiple threads
    const bool prepare_;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
export class PhysicalCreateIndexPrepare : public PhysicalOperator {
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) override;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `operator_state`

```
import :physical_operator;
import :operator_state;
import :load_meta;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `output_names`

```
                               ConflictType conflict_type,
                               std::shared_ptr<std::vector<std::string>> output_names,
    ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `output_names_`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `output_types`

```
                               std::shared_ptr<std::vector<std::string>> output_names,
                               std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `output_types_`

```

    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override { return output_types_; }

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `override`

```
public:
    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## P

### `PhysicalCreateIndexPrepare`

```
namespace infinity {
export class PhysicalCreateIndexPrepare : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `PhysicalOperator`

```
namespace infinity {
export class PhysicalCreateIndexPrepare : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `physical_create_index_prepare`

```

export module infinity_core:physical_create_index_prepare;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `physical_operator`

```

import :physical_operator_type;
import :physical_operator;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `physical_operator_type`

```

import :physical_operator_type;
import :physical_operator;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `prepare`

```

export module infinity_core:physical_create_index_prepare;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `prepare_`

```

    // if prepare_ is true, then index is constructed with multiple threads
    const bool prepare_;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `public`

```
namespace infinity {
export class PhysicalCreateIndexPrepare : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `query_context`

```
public:
    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `return`

```

    std::shared_ptr<std::vector<std::string>> GetOutputNames() const override { return output_names_; }

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `shared_ptr`

```
    PhysicalCreateIndexPrepare(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `std`

```
    PhysicalCreateIndexPrepare(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
                               std...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `string`

```
                               ConflictType conflict_type,
                               std::shared_ptr<std::vector<std::string>> output_names,
    ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `then`

```

    // if prepare_ is true, then index is constructed with multiple threads
    const bool prepare_;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `threads`

```

    // if prepare_ is true, then index is constructed with multiple threads
    const bool prepare_;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `true`

```

    // if prepare_ is true, then index is constructed with multiple threads
    const bool prepare_;
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `u64`

```
public:
    PhysicalCreateIndexPrepare(u64 id,
                               std::shared_ptr<BaseTableRef> base_table_ref,
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `vector`

```
                               ConflictType conflict_type,
                               std::shared_ptr<std::vector<std::string>> output_names,
    ...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `void`

```
public:
    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_index_prepare_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
