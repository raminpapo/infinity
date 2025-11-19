# Keywords Index: logical_match_scan_base.cppm

**Source:** `src/planner/node/logical_match_scan/logical_match_scan_base.cppm`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `BaseExpression`

```
                         std::shared_ptr<BaseTableRef> base_table_ref,
                         std::shared_ptr<BaseExpression> query_expression);

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `BaseTableRef`

```
                         LogicalNodeType node_type,
                         std::shared_ptr<BaseTableRef> base_table_ref,
                         st...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `base_expression`

```
import :logical_node;
import :base_expression;
import :base_table_ref;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `base_table_ref`

```
import :base_expression;
import :base_table_ref;
import :meta_info;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `base_table_ref_`

```
public:
    std::shared_ptr<BaseTableRef> base_table_ref_{};

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `CommonQueryFilter`

```

    std::shared_ptr<CommonQueryFilter> common_query_filter_{};
};
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `class`

```

export class LogicalMatchScanBase : public LogicalNode {
public:
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `common_query_filter`

```
import :fast_rough_filter;
import :common_query_filter;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `common_query_filter_`

```

    std::shared_ptr<CommonQueryFilter> common_query_filter_{};
};
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `export`

```

export module infinity_core:logical_match_scan_base;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## F

### `fast_rough_filter`

```
import :meta_info;
import :fast_rough_filter;
import :common_query_filter;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `filter_expression_`

```

    std::shared_ptr<BaseExpression> filter_expression_{};

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_match_scan_base;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_match_scan_base;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `LogicalMatchScanBase`

```

export class LogicalMatchScanBase : public LogicalNode {
public:
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `LogicalNode`

```

export class LogicalMatchScanBase : public LogicalNode {
public:
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `LogicalNodeType`

```
    LogicalMatchScanBase(u64 node_id,
                         LogicalNodeType node_type,
                         std::shared_ptr<BaseTableRef> base_...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `logical_match_scan_base`

```

export module infinity_core:logical_match_scan_base;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `meta_info`

```
import :base_table_ref;
import :meta_info;
import :fast_rough_filter;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `module`

```

export module infinity_core:logical_match_scan_base;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `node_id`

```
public:
    LogicalMatchScanBase(u64 node_id,
                         LogicalNodeType node_type,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `node_type`

```

import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `override`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `public`

```

export class LogicalMatchScanBase : public LogicalNode {
public:
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## Q

### `query_expression`

```
                         std::shared_ptr<BaseTableRef> base_table_ref,
                         std::shared_ptr<BaseExpression> query_expression);

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `query_expression_`

```

    std::shared_ptr<BaseExpression> query_expression_{};

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `shared_ptr`

```
                         LogicalNodeType node_type,
                         std::shared_ptr<BaseTableRef> base_table_ref,
                         st...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `std`

```
                         LogicalNodeType node_type,
                         std::shared_ptr<BaseTableRef> base_table_ref,
                         st...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## T

### `TableAlias`

```

    [[nodiscard]] std::string TableAlias() const;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `TableIndex`

```

    [[nodiscard]] u64 TableIndex() const;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `TableInfo`

```

    [[nodiscard]] TableInfo *table_info() const;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `table_info`

```

    [[nodiscard]] TableInfo *table_info() const;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `u64`

```
public:
    LogicalMatchScanBase(u64 node_id,
                         LogicalNodeType node_type,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `vector`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const override;

```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
