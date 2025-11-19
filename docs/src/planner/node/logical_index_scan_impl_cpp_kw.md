# Keywords Index: logical_index_scan_impl.cpp

**Source:** `src/planner/node/logical_index_scan_impl.cpp`
**Total Keywords:** 138

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `add_row_id`

```
                                   std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                                   bool ad...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `add_row_id_`

```
      index_filter_evaluator_(std::move(index_filter_evaluator)), fast_rough_filter_evaluator_(std::move(fast_rough_filter_evaluator)),
      add_row_...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `alias_`

```

std::string LogicalIndexScan::TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `auto`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `BaseExpression`

```
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
                                   std::shared_ptr<BaseExpression> ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `BaseTableRef`

```
LogicalIndexScan::LogicalIndexScan(u64 node_id,
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
                   ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `base_expression`

```
import :default_values;
import :base_expression;
import :function_expression;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `base_table_ref`

```
import :column_binding;
import :base_table_ref;
import :default_values;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `base_table_ref_`

```
                                   bool add_row_id)
    : LogicalNode(node_id, LogicalNodeType::kIndexScan), base_table_ref_(std::move(base_table_ref)...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `bool`

```
                                   std::unique_ptr<FastRoughFilterEvaluator> &&fast_rough_filter_evaluator,
                                   bool ad...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## C

### `COLUMN_NAME_ROW_ID`

```
    if (add_row_id_) {
        result_names->emplace_back(COLUMN_NAME_ROW_ID);
    }
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalIndexScan::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `cast_expression`

```
import :function_expression;
import :cast_expression;
import :column_expression;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `col_id`

```
    result.reserve(column_ids.size());
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `column_binding`

```
import :logical_node;
import :column_binding;
import :base_table_ref;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `column_expression`

```
import :cast_expression;
import :column_expression;

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `column_ids`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `column_ids_`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `const`

```

std::vector<ColumnBinding> LogicalIndexScan::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalIndexScan::GetOutputTypes() const {
    auto result_types = std::make_shared<std::vect...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `data_type`

```
import logical_type;
import data_type;

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `default_values`

```
import :base_table_ref;
import :default_values;
import :base_expression;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `emplace_back`

```
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
    }
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `expression`

```
import :default_values;
import :base_expression;
import :function_expression;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## F

### `FastRoughFilterEvaluator`

```
                                   std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                                   std::unique_ptr<...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `fast_rough_filter_evaluator`

```
                                   std::unique_ptr<IndexFilterEvaluator> &&index_filter_evaluator,
                                   std::unique_ptr<...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `fast_rough_filter_evaluator_`

```
    : LogicalNode(node_id, LogicalNodeType::kIndexScan), base_table_ref_(std::move(base_table_ref)), index_filter_(std::move(index_filter)),
      ind...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `filter`

```
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
                                   std::shared_ptr<BaseExpression> ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `function_expression`

```
import :base_expression;
import :function_expression;
import :cast_expression;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalIndexScan::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalIndexScan::GetOutputNames() const {
    auto result_names = std::make_shared<std::vector<std::string...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalIndexScan::GetOutputTypes() const {
    auto result_types = std::make_shared<std::vect...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `get`

```

TableInfo *LogicalIndexScan::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## H

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `IndexFilterEvaluator`

```
                                   std::shared_ptr<BaseExpression> &&index_filter,
                                   std::unique_ptr<IndexFilterEvalu...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `IndexScan`

```

LogicalIndexScan::LogicalIndexScan(u64 node_id,
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `i64`

```

std::string LogicalIndexScan::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `import`

```

import :logical_index_scan;
import :logical_node_type;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `index_filter`

```
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
                                   std::shared_ptr<BaseExpression> ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `index_filter_`

```
                                   std::shared_ptr<BaseExpression> &&index_filter,
                                   std::unique_ptr<IndexFilterEvalu...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `index_filter_evaluator`

```
                                   std::shared_ptr<BaseExpression> &&index_filter,
                                   std::unique_ptr<IndexFilterEvalu...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `index_filter_evaluator_`

```
    : LogicalNode(node_id, LogicalNodeType::kIndexScan), base_table_ref_(std::move(base_table_ref)), index_filter_(std::move(index_filter)),
      ind...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_index_scan.impl;

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_index_scan.impl;

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `LogicalIndexScan`

```

LogicalIndexScan::LogicalIndexScan(u64 node_id,
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `LogicalNode`

```
                                   bool add_row_id)
    : LogicalNode(node_id, LogicalNodeType::kIndexScan), base_table_ref_(std::move(base_table_ref)...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `LogicalNodeType`

```
                                   bool add_row_id)
    : LogicalNode(node_id, LogicalNodeType::kIndexScan), base_table_ref_(std::move(base_table_ref)...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `LogicalType`

```
    if (add_row_id_) {
        result_types->emplace_back(std::make_shared<DataType>(LogicalType::kRowID));
    }
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `logical_index_scan`

```

module infinity_core:logical_index_scan.impl;

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `logical_node`

```
import :logical_index_scan;
import :logical_node_type;
import :logical_node;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_index_scan;
import :logical_node_type;
import :logical_node;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> LogicalIndexScan::GetOutputNames() const {
    auto result_names = std::make_shared<std::vector<std::string>...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_index_scan.impl;

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `move`

```
                                   bool add_row_id)
    : LogicalNode(node_id, LogicalNodeType::kIndexScan), base_table_ref_(std::move(base_table_ref)...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## N

### `Name`

```

std::shared_ptr<std::vector<std::string>> LogicalIndexScan::GetOutputNames() const {
    auto result_names = std::make_shared<std::vector<std::string...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `node_id`

```

LogicalIndexScan::LogicalIndexScan(u64 node_id,
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## R

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `reserve`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `result`

```
std::vector<ColumnBinding> LogicalIndexScan::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `result_names`

```
std::shared_ptr<std::vector<std::string>> LogicalIndexScan::GetOutputNames() const {
    auto result_names = std::make_shared<std::vector<std::string>...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `result_types`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalIndexScan::GetOutputTypes() const {
    auto result_types = std::make_shared<std::vecto...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `shared_ptr`

```
LogicalIndexScan::LogicalIndexScan(u64 node_id,
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
                   ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `size`

```
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
    for (size_t col_id : column_ids) {
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `size_t`

```
    result.reserve(column_ids.size());
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `str`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> LogicalIndexScan::GetOutputNames() const {
    auto result_names = std::make_shared<std::vector<std::string...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalIndexScan::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## T

### `TableAlias`

```

std::string LogicalIndexScan::TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `TableIndex`

```

u64 LogicalIndexScan::TableIndex() const { return base_table_ref_->table_index_; }

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `TableInfo`

```

TableInfo *LogicalIndexScan::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `ToString`

```

std::string LogicalIndexScan::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `table_index_`

```
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
    }
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `table_info`

```

TableInfo *LogicalIndexScan::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `table_info_`

```

TableInfo *LogicalIndexScan::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `table_name_`

```
    }
    ss << std::string(space, ' ') << arrow_str << "IndexScan: " << *base_table_ref_->table_info_->table_name_;
    ss << ", filter expression: "...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `u64`

```

LogicalIndexScan::LogicalIndexScan(u64 node_id,
                                   std::shared_ptr<BaseTableRef> &&base_table_ref,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `unique_ptr`

```
                                   std::shared_ptr<BaseExpression> &&index_filter,
                                   std::unique_ptr<IndexFilterEvalu...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `vector`

```

std::vector<ColumnBinding> LogicalIndexScan::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](logical_index_scan_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
