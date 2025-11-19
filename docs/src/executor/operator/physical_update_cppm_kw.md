# Keywords Index: physical_update.cppm

**Source:** `src/executor/operator/physical_update.cppm`
**Total Keywords:** 120

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `all_columns_in_table`

```
                            const std::vector<std::pair<size_t, std::shared_ptr<BaseExpression>>> &update_columns,
                            const s...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `all_columns_in_table_`

```
        : PhysicalOperator(PhysicalOperatorType::kUpdate, std::move(left), nullptr, id, std::move(load_metas)), table_info_(std::move(table_info)),
  ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `BaseExpression`

```
                            std::shared_ptr<TableInfo> table_info,
                            const std::vector<std::pair<size_t, std::shared_ptr<Bas...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `base_expression`

```
import :meta_info;
import :base_expression;
import :load_meta;
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_update_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `class`

```

export class PhysicalUpdate : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `const`

```
public:
    explicit PhysicalUpdate(const u64 id,
                            std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_update_cppm_docs.md)


## D

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `default`

```

    ~PhysicalUpdate() override = default;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalUpdate(const u64 id,
                            std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `export`

```

export module infinity_core:physical_update;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `final`

```
                            const std::vector<std::shared_ptr<BaseExpression>> &all_columns_in_table,
                            const std::vector<st...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `final_result_columns`

```
                            const std::vector<std::shared_ptr<BaseExpression>> &all_columns_in_table,
                            const std::vector<st...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `final_result_columns_`

```
        : PhysicalOperator(PhysicalOperatorType::kUpdate, std::move(left), nullptr, id, std::move(load_metas)), table_info_(std::move(table_info)),
  ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `import`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_update;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_update;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](physical_update_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `LoadMeta`

```
                            const std::vector<std::shared_ptr<BaseExpression>> &final_result_columns,
                            std::shared_ptr<std:...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `left`

```
    explicit PhysicalUpdate(const u64 id,
                            std::unique_ptr<PhysicalOperator> left,
                            std::shared_...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `load_meta`

```
import :base_expression;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `load_metas`

```
                            const std::vector<std::shared_ptr<BaseExpression>> &final_result_columns,
                            std::shared_ptr<std:...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](physical_update_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `meta_info`

```
import :physical_operator_type;
import :meta_info;
import :base_expression;
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `module`

```

export module infinity_core:physical_update;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `move`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kUpdate, std::move(lef...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `nullptr`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kUpdate, std::move(lef...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `override`

```

    ~PhysicalUpdate() override = default;

```

[↑ Back to docs](physical_update_cppm_docs.md)


## P

### `PhysicalOperator`

```

export class PhysicalUpdate : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `PhysicalOperatorType`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kUpdate, std::move(lef...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `PhysicalUpdate`

```

export class PhysicalUpdate : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `pair`

```
                            std::shared_ptr<TableInfo> table_info,
                            const std::vector<std::pair<size_t, std::shared_ptr<Bas...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :meta_info;
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `physical_update`

```

export module infinity_core:physical_update;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<std::vector<std::string>> output_names_{};
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `public`

```

export class PhysicalUpdate : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_update_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `query_context`

```

import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_update_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_update_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_update_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `shared_ptr`

```
                            std::unique_ptr<PhysicalOperator> left,
                            std::shared_ptr<TableInfo> table_info,
               ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `size_t`

```
                            std::shared_ptr<TableInfo> table_info,
                            const std::vector<std::pair<size_t, std::shared_ptr<Bas...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `std`

```
    explicit PhysicalUpdate(const u64 id,
                            std::unique_ptr<PhysicalOperator> left,
                            std::shared_...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `string`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_update_cppm_docs.md)


## T

### `TableInfo`

```
                            std::unique_ptr<PhysicalOperator> left,
                            std::shared_ptr<TableInfo> table_info,
               ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `table_info`

```
                            std::unique_ptr<PhysicalOperator> left,
                            std::shared_ptr<TableInfo> table_info,
               ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `table_info_`

```
                            std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kUpdate, std::move(lef...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalUpdate(const u64 id,
                            std::unique_ptr<PhysicalOperator> left,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `unique_ptr`

```
    explicit PhysicalUpdate(const u64 id,
                            std::unique_ptr<PhysicalOperator> left,
                            std::shared_...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `update_columns`

```
                            std::shared_ptr<TableInfo> table_info,
                            const std::vector<std::pair<size_t, std::shared_ptr<Bas...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `update_columns_`

```
        : PhysicalOperator(PhysicalOperatorType::kUpdate, std::move(left), nullptr, id, std::move(load_metas)), table_info_(std::move(table_info)),
  ...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `vector`

```
                            std::shared_ptr<TableInfo> table_info,
                            const std::vector<std::pair<size_t, std::shared_ptr<Bas...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_update_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_update_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_update_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_update_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
