# Keywords Index: logical_match_scan_base_impl.cpp

**Source:** `src/planner/node/logical_match_scan/logical_match_scan_base_impl.cpp`
**Total Keywords:** 168

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `alias`

```

std::string LogicalMatchScanBase::TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `alias_`

```

std::string LogicalMatchScanBase::TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space != 0) {
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `auto`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `BaseExpression`

```
                                           std::shared_ptr<BaseTableRef> base_table_ref,
                                           std::shared_ptr<Ba...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `BaseTableRef`

```
                                           LogicalNodeType node_type,
                                           std::shared_ptr<BaseTableRef> base_ta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `base_table_ref`

```
import :logical_match_scan_base;
import :base_table_ref;
import :column_binding;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `base_table_ref_`

```
                                           std::shared_ptr<BaseExpression> query_expression)
    : LogicalNode(node_id, node_type), base_table_ref_(ba...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## C

### `COLUMN_NAME_ROW_ID`

```
    result_names->emplace_back(COLUMN_NAME_SCORE);
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
    return result_names;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `COLUMN_NAME_SCORE`

```
    }
    result_names->emplace_back(COLUMN_NAME_SCORE);
    result_names->emplace_back(COLUMN_NAME_ROW_ID);
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalMatchScanBase::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `col_id`

```
    result.reserve(column_ids.size());
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `column_binding`

```
import :base_table_ref;
import :column_binding;
import :logical_node_type;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `column_count`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    const size_t column_count = base_table_...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `column_ids`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `column_ids_`

```
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `column_names_`

```
    std::shared_ptr<std::vector<std::string>> result_names = std::make_shared<std::vector<std::string>>();
    const size_t column_count = base_table_...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `column_types_`

```
    result_types->reserve(column_count + 2);
    for (auto &type : *base_table_ref_->column_types_) {
        result_types->emplace_back(type);
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `columns`

```

    // Output columns
    std::string output_columns = std::string(space, ' ');
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `common_query_filter_`

```
        ss << filter_s << '\n';
        if (common_query_filter_) {
            ss << std::string(space, ' ');
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `const`

```

std::vector<ColumnBinding> LogicalMatchScanBase::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `const_cast`

```
    }
    arrow_str += const_cast<LogicalMatchScanBase *>(this)->name();
    arrow_str += fmt::format(" ({})", this->node_id());
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalMatchScanBase::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_pt...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `data_type`

```

import data_type;
import logical_type;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `db_name_`

```
    table_name += "(";
    table_name += *base_table_ref_->table_info_->db_name_;
    table_name += ".";
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `default_values`

```
import :match_tensor_expression;
import :default_values;
import :explain_logical_plan;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## E

### `Explain`

```
        std::string filter_s;
        ExplainLogicalPlan::Explain(filter_expression_.get(), filter_s);
        ss << filter_s << '\n';
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `ExplainLogicalPlan`

```
        std::string filter_s;
        ExplainLogicalPlan::Explain(filter_expression_.get(), filter_s);
        ss << filter_s << '\n';
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `else`

```
                ss << filter_str << '\n';
            } else {
                ss << "None\n";
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `emplace_back`

```
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
    }
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `endl`

```
    arrow_str += fmt::format(" ({})", this->node_id());
    ss << arrow_str << std::endl;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `explain_logical_plan`

```
import :default_values;
import :explain_logical_plan;
import :infinity_exception;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `expression`

```
import :logical_node_type;
import :match_tensor_expression;
import :default_values;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `filter`

```

    // filter expression
    if (filter_expression_.get() != nullptr) {
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `filter_expression_`

```
    // filter expression
    if (filter_expression_.get() != nullptr) {
        ss << std::string(space, ' ');
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `filter_s`

```
        ss << " - filter: ";
        std::string filter_s;
        ExplainLogicalPlan::Explain(filter_expression_.get(), filter_s);
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `filter_str`

```
            if (common_query_filter_->index_filter_) {
                std::string filter_str;
                ExplainLogicalPlan::Explain(common_quer...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `fmt`

```
    arrow_str += const_cast<LogicalMatchScanBase *>(this)->name();
    arrow_str += fmt::format(" ({})", this->node_id());
    ss << arrow_str << std:...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `format`

```
    arrow_str += const_cast<LogicalMatchScanBase *>(this)->name();
    arrow_str += fmt::format(" ({})", this->node_id());
    ss << arrow_str << std:...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalMatchScanBase::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalMatchScanBase::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names =...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalMatchScanBase::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_pt...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `get`

```

TableInfo *LogicalMatchScanBase::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `i64`

```

std::string LogicalMatchScanBase::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `idx`

```
    size_t column_count = output_names->size();
    for (size_t idx = 0; idx < column_count; ++idx) {
        if (idx != 0)
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `import`

```

import :logical_match_scan_base;
import :base_table_ref;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `index`

```
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
    }
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `index_filter_`

```
            ss << " - filter with index: ";
            if (common_query_filter_->index_filter_) {
                std::string filter_str;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_match_scan_base.impl;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_match_scan_base.impl;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `infinity_exception`

```
import :explain_logical_plan;
import :infinity_exception;
import :status;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import search_options;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `LogicalMatchScanBase`

```

LogicalMatchScanBase::LogicalMatchScanBase(u64 node_id,
                                           LogicalNodeType node_type,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `LogicalNode`

```
LogicalMatchScanBase::LogicalMatchScanBase(u64 node_id,
                                           LogicalNodeType node_type,
                        ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `LogicalNodeType`

```
LogicalMatchScanBase::LogicalMatchScanBase(u64 node_id,
                                           LogicalNodeType node_type,
                        ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `LogicalType`

```
    result_types->emplace_back(std::make_shared<DataType>(query_expression_->Type()));
    result_types->emplace_back(std::make_shared<DataType>(Logic...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `leftover_filter_`

```
            ss << " - filter without index: ";
            if (common_query_filter_->leftover_filter_) {
                std::string filter_str;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `logical_match_scan_base`

```

module infinity_core:logical_match_scan_base.impl;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `logical_node_type`

```
import :column_binding;
import :logical_node_type;
import :match_tensor_expression;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import internal_types;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> LogicalMatchScanBase::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names = ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `match`

```

module infinity_core:logical_match_scan_base.impl;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `match_info`

```

    std::string match_info = std::string(space, ' ');
    match_info += " - match tensor expression: " + query_expression_->ToString();
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `match_tensor_expression`

```
import :logical_node_type;
import :match_tensor_expression;
import :default_values;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_match_scan_base.impl;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## N

### `None`

```
            } else {
                ss << "None\n";
            }
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `node_id`

```

LogicalMatchScanBase::LogicalMatchScanBase(u64 node_id,
                                           LogicalNodeType node_type,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `node_type`

```
import :column_binding;
import :logical_node_type;
import :match_tensor_expression;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `nullptr`

```
    // filter expression
    if (filter_expression_.get() != nullptr) {
        ss << std::string(space, ' ');
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## O

### `Output`

```

std::shared_ptr<std::vector<std::string>> LogicalMatchScanBase::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names =...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `output`

```
    // Output columns
    std::string output_columns = std::string(space, ' ');
    output_columns += " - output columns: [";
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `output_columns`

```
    // Output columns
    std::string output_columns = std::string(space, ' ');
    output_columns += " - output columns: [";
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `output_names`

```
    output_columns += " - output columns: [";
    std::shared_ptr<std::vector<std::string>> output_names = this->GetOutputNames();
    size_t column_c...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## Q

### `query_expression`

```
                                           std::shared_ptr<BaseTableRef> base_table_ref,
                                           std::shared_ptr<Ba...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `query_expression_`

```
                                           std::shared_ptr<BaseExpression> query_expression)
    : LogicalNode(node_id, node_type), base_table_ref_(ba...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `result`

```
std::vector<ColumnBinding> LogicalMatchScanBase::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
    auto &column_ids = base_table_...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `result_names`

```
std::shared_ptr<std::vector<std::string>> LogicalMatchScanBase::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names = ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `result_types`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalMatchScanBase::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `search_options`

```
import internal_types;
import search_options;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `shared_ptr`

```
                                           LogicalNodeType node_type,
                                           std::shared_ptr<BaseTableRef> base_ta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `size`

```
    auto &column_ids = base_table_ref_->column_ids_;
    result.reserve(column_ids.size());
    for (size_t col_id : column_ids) {
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `size_t`

```
    result.reserve(column_ids.size());
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> LogicalMatchScanBase::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result_names =...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalMatchScanBase::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## T

### `Table`

```
                                           LogicalNodeType node_type,
                                           std::shared_ptr<BaseTableRef> base_ta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `TableAlias`

```

std::string LogicalMatchScanBase::TableAlias() const { return base_table_ref_->alias_; }

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `TableIndex`

```

u64 LogicalMatchScanBase::TableIndex() const { return base_table_ref_->table_index_; }

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `TableInfo`

```

TableInfo *LogicalMatchScanBase::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `ToString`

```

std::string LogicalMatchScanBase::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `Type`

```
LogicalMatchScanBase::LogicalMatchScanBase(u64 node_id,
                                           LogicalNodeType node_type,
                        ...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `table`

```
import :logical_match_scan_base;
import :base_table_ref;
import :column_binding;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `table_index`

```
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
    }
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `table_index_`

```
    for (size_t col_id : column_ids) {
        result.emplace_back(base_table_ref_->table_index_, col_id);
    }
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `table_info`

```

TableInfo *LogicalMatchScanBase::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `table_info_`

```

TableInfo *LogicalMatchScanBase::table_info() const { return base_table_ref_->table_info_.get(); }

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `table_name`

```
    // Table alias and name
    std::string table_name = std::string(space, ' ');
    table_name += " - table name: ";
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `table_name_`

```
    table_name += ".";
    table_name += *base_table_ref_->table_info_->table_name_;
    table_name += ")";
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `tensor`

```
import :logical_node_type;
import :match_tensor_expression;
import :default_values;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `to_string`

```
    table_index += " - table index: #";
    table_index += std::to_string(this->TableIndex());
    ss << table_index << std::endl;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `type`

```
import :column_binding;
import :logical_node_type;
import :match_tensor_expression;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `u64`

```

LogicalMatchScanBase::LogicalMatchScanBase(u64 node_id,
                                           LogicalNodeType node_type,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `vector`

```

std::vector<ColumnBinding> LogicalMatchScanBase::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `without`

```
            ss << std::string(space, ' ');
            ss << " - filter without index: ";
            if (common_query_filter_->leftover_filter_) {
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_match_scan_base_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
