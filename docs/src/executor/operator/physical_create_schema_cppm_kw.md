# Keywords Index: physical_create_schema.cppm

**Source:** `src/executor/operator/physical_create_schema.cppm`
**Total Keywords:** 115

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `ConflictType`

```
    explicit PhysicalCreateSchema(std::shared_ptr<std::string> schema_name,
                                  ConflictType conflict_type,
            ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `class`

```

export class PhysicalCreateSchema final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `comment`

```
                                  ConflictType conflict_type,
                                  std::shared_ptr<std::string> comment,
                ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `comment_`

```
        : PhysicalOperator(PhysicalOperatorType::kCreateDatabase, nullptr, nullptr, id, load_metas), schema_name_(std::move(schema_name)),
          c...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `conflict_type`

```
    explicit PhysicalCreateSchema(std::shared_ptr<std::string> schema_name,
                                  ConflictType conflict_type,
            ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `conflict_type_`

```
        : PhysicalOperator(PhysicalOperatorType::kCreateDatabase, nullptr, nullptr, id, load_metas), schema_name_(std::move(schema_name)),
          c...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## D

### `DataType`

```
                                  std::shared_ptr<std::vector<std::string>> output_names,
                                  std::shared_ptr<std::vecto...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `data_type`

```
import extra_ddl_info;
import data_type;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `default`

```

    ~PhysicalCreateSchema() override = default;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalCreateSchema(std::shared_ptr<std::string> schema_name,
                                  ConflictType conflict_type,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `export`

```

export module infinity_core:physical_create_schema;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `extra_ddl_info`

```
import internal_types;
import extra_ddl_info;
import data_type;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `final`

```

export class PhysicalCreateSchema final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `import`

```

import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `index_base`

```
import :physical_operator_type;
import :index_base;
import :load_meta;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_create_schema;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_create_schema;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `internal_types`

```

import internal_types;
import extra_ddl_info;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `LoadMeta`

```
                                  u64 id,
                                  std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOpera...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `load_meta`

```
import :index_base;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `load_metas`

```
                                  u64 id,
                                  std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOpera...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `module`

```

export module infinity_core:physical_create_schema;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `move`

```
                                  std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCreateDatabase,...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `nullptr`

```
                                  std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCreateDatabase,...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `operator_state`

```

import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `output_names`

```
                                  std::shared_ptr<std::string> comment,
                                  std::shared_ptr<std::vector<std::string>> ou...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `output_names_`

```
        : PhysicalOperator(PhysicalOperatorType::kCreateDatabase, nullptr, nullptr, id, load_metas), schema_name_(std::move(schema_name)),
          c...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `output_types`

```
                                  std::shared_ptr<std::vector<std::string>> output_names,
                                  std::shared_ptr<std::vecto...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `output_types_`

```
          conflict_type_(conflict_type), comment_(std::move(comment)), output_names_(std::move(output_names)),
          output_types_(std::move(outpu...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `override`

```

    ~PhysicalCreateSchema() override = default;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## P

### `PhysicalCreateSchema`

```

export class PhysicalCreateSchema final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalCreateSchema final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `PhysicalOperatorType`

```
                                  std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCreateDatabase,...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `physical_create_schema`

```

export module infinity_core:physical_create_schema;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :index_base;
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<std::string> schema_name_{};
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `public`

```

export class PhysicalCreateSchema final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `query_context`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `schema_name`

```
public:
    explicit PhysicalCreateSchema(std::shared_ptr<std::string> schema_name,
                                  ConflictType conflict_type,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `schema_name_`

```
                                  std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kCreateDatabase,...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit PhysicalCreateSchema(std::shared_ptr<std::string> schema_name,
                                  ConflictType conflict_type,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `std`

```
public:
    explicit PhysicalCreateSchema(std::shared_ptr<std::string> schema_name,
                                  ConflictType conflict_type,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `string`

```
public:
    explicit PhysicalCreateSchema(std::shared_ptr<std::string> schema_name,
                                  ConflictType conflict_type,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `u64`

```
                                  std::shared_ptr<std::vector<std::shared_ptr<DataType>>> output_types,
                                  u64 id,
    ...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `vector`

```
                                  std::shared_ptr<std::string> comment,
                                  std::shared_ptr<std::vector<std::string>> ou...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_create_schema_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
