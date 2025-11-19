# Keywords Index: logical_index_scan.cppm

**Source:** `src/planner/node/logical_index_scan.cppm`
**Total Keywords:** 117

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `add_row_id`

```
                              std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                              bool add_row_id =...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `add_row_id_`

```

    bool add_row_id_;
};
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `BaseExpression`

```
                              std::shared_ptr<BaseTableRef> &&base_table_ref,
                              std::shared_ptr<BaseExpression> &&index_fi...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `BaseTableRef`

```
    explicit LogicalIndexScan(u64 node_id,
                              std::shared_ptr<BaseTableRef> &&base_table_ref,
                             ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `base_expression`

```
import :base_table_ref;
import :base_expression;
import :default_values;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `base_table_ref`

```
import :column_binding;
import :base_table_ref;
import :base_expression;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `base_table_ref_`

```

    std::shared_ptr<BaseTableRef> base_table_ref_{};

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `bool`

```
                              std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                              bool add_row_id =...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `ColumnBinding`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `class`

```

export class LogicalIndexScan : public LogicalNode {
public:
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `column_binding`

```
import :logical_node;
import :column_binding;
import :base_table_ref;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `const`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## D

### `DataType`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `default_values`

```
import :base_expression;
import :default_values;
import :filter_expression_push_down;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `explicit`

```
public:
    explicit LogicalIndexScan(u64 node_id,
                              std::shared_ptr<BaseTableRef> &&base_table_ref,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `export`

```

export module infinity_core:logical_index_scan;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## F

### `FastRoughFilterEvaluator`

```
                              std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                              std::unique_ptr<FastRoughF...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `fast_rough_filter`

```
import :meta_info;
import :fast_rough_filter;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `fast_rough_filter_evaluator`

```
                              std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                              std::unique_ptr<FastRoughF...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `fast_rough_filter_evaluator_`

```

    std::unique_ptr<FastRoughFilterEvaluator> fast_rough_filter_evaluator_;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `filter_expression_push_down`

```
import :default_values;
import :filter_expression_push_down;
import :meta_info;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `final`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## G

### `GetColumnBindings`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `GetOutputNames`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `GetOutputTypes`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## H

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `IndexFilterEvaluator`

```
                              std::shared_ptr<BaseExpression> &&index_filter,
                              std::unique_ptr<IndexFilterEvaluator> &&in...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `i64`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `import`

```

import :logical_node_type;
import :logical_node;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `index_filter`

```
                              std::shared_ptr<BaseTableRef> &&base_table_ref,
                              std::shared_ptr<BaseExpression> &&index_fi...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `index_filter_`

```
                              std::shared_ptr<BaseExpression> &&index_filter,
                              std::unique_ptr<IndexFilterEvaluator> &&in...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `index_filter_evaluator`

```
                              std::shared_ptr<BaseExpression> &&index_filter,
                              std::unique_ptr<IndexFilterEvaluator> &&in...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `index_filter_evaluator_`

```
    std::shared_ptr<BaseExpression> index_filter_;
    std::unique_ptr<IndexFilterEvaluator> index_filter_evaluator_;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `infinity`

```

export module infinity_core:logical_index_scan;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logical_index_scan;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `inline`

```

    inline std::string name() final { return "LogicalIndexScan"; }

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `LogicalIndexScan`

```

export class LogicalIndexScan : public LogicalNode {
public:
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `LogicalNode`

```

export class LogicalIndexScan : public LogicalNode {
public:
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `logical_index_scan`

```

export module infinity_core:logical_index_scan;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `logical_node`

```

import :logical_node_type;
import :logical_node;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `logical_node_type`

```

import :logical_node_type;
import :logical_node;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## M

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `meta_info`

```
import :filter_expression_push_down;
import :meta_info;
import :fast_rough_filter;
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `module`

```

export module infinity_core:logical_index_scan;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `node_id`

```
public:
    explicit LogicalIndexScan(u64 node_id,
                              std::shared_ptr<BaseTableRef> &&base_table_ref,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `public`

```

export class LogicalIndexScan : public LogicalNode {
public:
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## R

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `return`

```

    inline std::string name() final { return "LogicalIndexScan"; }

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `shared_ptr`

```
    explicit LogicalIndexScan(u64 node_id,
                              std::shared_ptr<BaseTableRef> &&base_table_ref,
                             ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `std`

```
    explicit LogicalIndexScan(u64 node_id,
                              std::shared_ptr<BaseTableRef> &&base_table_ref,
                             ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `string`

```

    [[nodiscard]] std::shared_ptr<std::vector<std::string>> GetOutputNames() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## T

### `TableAlias`

```

    [[nodiscard]] std::string TableAlias() const;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `TableIndex`

```

    [[nodiscard]] u64 TableIndex() const;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `TableInfo`

```

    [[nodiscard]] TableInfo *table_info() const;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `ToString`

```

    std::string ToString(i64 &space) const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `table_info`

```

    [[nodiscard]] TableInfo *table_info() const;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `true`

```
                              std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                              bool add_row_id =...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `u64`

```
public:
    explicit LogicalIndexScan(u64 node_id,
                              std::shared_ptr<BaseTableRef> &&base_table_ref,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `unique_ptr`

```
                              std::shared_ptr<BaseExpression> &&index_filter,
                              std::unique_ptr<IndexFilterEvaluator> &&in...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `vector`

```

    [[nodiscard]] std::vector<ColumnBinding> GetColumnBindings() const final;

```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
