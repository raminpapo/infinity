# Keywords Index: lazy_load_impl.cpp

**Source:** `src/planner/optimizer/lazy_load_impl.cpp`
**Total Keywords:** 239

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `add_row_id_`

```
            table_scan.base_table_ref_->RetainColumnByIndices(project_idxs);
            table_scan.add_row_id_ = true;
            break;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `all`

```
            });
            // get all children's load_metas
            if (op.load_metas() && !op.load_metas()->empty()) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `apply_func`

```
            // now fusion has only search node children
            auto apply_to_fusion_children = [&fusion](auto &&apply_func) {
                if ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `apply_to_fusion_children`

```
            // now fusion has only search node children
            auto apply_to_fusion_children = [&fusion](auto &&apply_func) {
                if ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `auto`

```
        case LogicalNodeType::kTableScan: {
            auto &table_scan = static_cast<LogicalTableScan &>(op);

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> RefencecColumnCollection::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special_type =...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `BaseTableRef`

```

std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `base`

```
import :column_binding;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `base_expression`

```
import :column_binding;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `base_table_ref`

```
import :logical_unnest;
import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `base_table_ref_`

```

            return table_scan.base_table_ref_.get();
        }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `begin`

```
        scan_bindings_.insert({table_idx, scan_bindings});
        unloaded_bindings_.insert(scan_bindings.begin(), scan_bindings.end());
    }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `binding`

```
import :logical_node;
import :column_binding;
import :base_expression;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `binding_`

```
    for (size_t i = 0; i < load_metas->size(); i++) {
        auto binding = (*load_metas)[i].binding_;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `break`

```
            unloaded_bindings_.insert(removed_bindings.begin(), removed_bindings.end());
            break;
        }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `CleanScan`

```

std::shared_ptr<BaseExpression> CleanScan::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) { return expression; }

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `CleanScanVisitBaseTableRefNode`

```
template <typename LogicalNodeSubType>
inline void CleanScanVisitBaseTableRefNode(LogicalNode &op,
                                           std::sha...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `ColumnExpression`

```

std::shared_ptr<BaseExpression> RefencecColumnCollection::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special_type =...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `can`

```
import :logical_node_type;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `case`

```
    switch (op.operator_type()) {
        case LogicalNodeType::kTableScan: {
            auto &table_scan = static_cast<LogicalTableScan &>(op);
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `check`

```
            if (op.left_node()->operator_type() == LogicalNodeType::kFusion) {
                // check fusion child
                if (op.right_node...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `child`

```
            if (op.left_node()->operator_type() == LogicalNodeType::kFusion) {
                // check fusion child
                if (op.right_node...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `children`

```
                // check fusion child
                if (op.right_node() || !fusion.other_children_.empty()) {
                    UnrecoverableError...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `children_columns`

```
            }
            std::vector<LoadMeta> children_columns;
            apply_to_fusion_children([&children_columns](LogicalNode &node) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `clear`

```
    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
}
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `column_binding`

```
import :logical_node;
import :column_binding;
import :base_expression;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `column_expression`

```
import :base_expression;
import :column_expression;
import :logical_node_type;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `column_ids`

```
std::vector<size_t> LoadedColumn(const std::vector<LoadMeta> *load_metas, BaseTableRef *table_ref) {
    std::vector<size_t> column_ids;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `column_names`

```
        auto &column_types = base_table_ref.value()->column_types_;
        auto &column_names = base_table_ref.value()->column_names_;
        auto s...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `column_names_`

```
        auto &column_types = base_table_ref.value()->column_types_;
        auto &column_names = base_table_ref.value()->column_names_;
        auto s...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `column_types`

```
        auto table_idx = base_table_ref.value()->table_index_;
        auto &column_types = base_table_ref.value()->column_types_;
        auto &colum...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `column_types_`

```
        auto table_idx = base_table_ref.value()->table_index_;
        auto &column_types = base_table_ref.value()->column_types_;
        auto &colum...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `columns`

```
    // node base table ref has two parts:
    // 1. the columns used by next operator
    // 2. the columns used by filter expression in node
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `common_base_table_ref`

```
            // make sure that children share same base_table_ref_
            BaseTableRef *common_base_table_ref = nullptr;
            apply_to_fusi...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<BaseExpression> RefencecColumnCollection::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special_type =...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `contains`

```
            if (auto scan_binding = scan_bindings[idx]; expression->binding() == scan_binding) {
                if (unloaded_bindings_.contains(scan_...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## D

### `default`

```
        }
        default: {
            return std::nullopt;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `different`

```
                    } else if (common_base_table_ref != base_table_ref.value()) {
                        UnrecoverableError("Internal error: Fusion c...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## E

### `edit`

```
                                   children_columns.end());
            // edit children's base_table_ref_
            scan_table_indexes_.push_back(c...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `else`

```
                        common_base_table_ref = base_table_ref.value();
                    } else if (common_base_table_ref != base_table_ref.value()...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `emplace_back`

```
                    auto names = column_names_[scan_binding.table_idx].get();
                    load_metas_.emplace_back(scan_binding, idx, (*types)...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `empty`

```
    std::vector<LoadMeta> node_columns = std::move(node_load_metas);
    node_load_metas.clear(); // need to set load_metas of node to empty vector
  ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `end`

```
        scan_bindings_.insert({table_idx, scan_bindings});
        unloaded_bindings_.insert(scan_bindings.begin(), scan_bindings.end());
    }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `erase`

```
                    load_metas_.emplace_back(scan_binding, idx, (*types)[idx], (*names)[idx]);
                    unloaded_bindings_.erase(scan_bindi...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `error`

```
            if (!op.left_node()) {
                UnrecoverableError("Internal error: Fusion has no left node.");
            }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `expression`

```
import :column_binding;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## F

### `Fusion`

```
        }
        case LogicalNodeType::kFusion: {
            last_op_load_metas_ = op.load_metas();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `filter`

```
    // 1. the columns used by next operator
    // 2. the columns used by filter expression in node
    auto &node_load_metas = *node.load_metas();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `filtered_metas`

```
            if (!scan_table_indexes_.empty()) {
                std::vector<LoadMeta> filtered_metas;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `fmt`

```
                } else {
                    UnrecoverableError(fmt::format("Internal error: Fusion child {} has no base_table_ref_.", node.name()));
...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `format`

```
                } else {
                    UnrecoverableError(fmt::format("Internal error: Fusion child {} has no base_table_ref_.", node.name()));
...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `fusion`

```
import :logical_match_scan_base;
import :logical_fusion;
import :logical_unnest;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```
        auto &column_names = base_table_ref.value()->column_names_;
        auto scan_bindings = op.GetColumnBindings();

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `GetScanTableRef`

```

std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `get`

```

            return table_scan.base_table_ref_.get();
        }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## H

### `has`

```
    auto base_table_ref = GetScanTableRef(op);
    if (base_table_ref.has_value()) {
        auto table_idx = base_table_ref.value()->table_index_;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `has_value`

```
    auto base_table_ref = GetScanTableRef(op);
    if (base_table_ref.has_value()) {
        auto table_idx = base_table_ref.value()->table_index_;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `have`

```
                    } else if (common_base_table_ref != base_table_ref.value()) {
                        UnrecoverableError("Internal error: Fusion c...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `Internal`

```
            if (!op.left_node()) {
                UnrecoverableError("Internal error: Fusion has no left node.");
            }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `idx`

```
    if (base_table_ref.has_value()) {
        auto table_idx = base_table_ref.value()->table_index_;
        auto &column_types = base_table_ref.value...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `import`

```

import :lazy_load;
import :logical_node;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `index_`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_knn_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `index_scan`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_knn_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:lazy_load.impl;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:lazy_load.impl;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `infinity_exception`

```
import :special_function;
import :infinity_exception;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `inline`

```
template <typename LogicalNodeSubType>
inline void CleanScanVisitBaseTableRefNode(LogicalNode &op,
                                           std::sha...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `insert`

```

        column_types_.insert({table_idx, column_types});
        column_names_.insert({table_idx, column_names});
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LoadMeta`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LoadedColumn`

```

std::vector<size_t> LoadedColumn(const std::vector<LoadMeta> *load_metas, BaseTableRef *table_ref) {
    std::vector<size_t> column_ids;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalFusion`

```
            last_op_node_id_ = op.node_id();
            const auto &fusion = static_cast<const LogicalFusion &>(op);
            if (!op.left_node())...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalIndexScan`

```
        case LogicalNodeType::kIndexScan: {
            auto &index_scan = static_cast<LogicalIndexScan &>(op);

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalMatch`

```
        case LogicalNodeType::kKnnScan: {
            auto &match_base = static_cast<LogicalMatchScanBase &>(op);

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalMatchScanBase`

```
        case LogicalNodeType::kKnnScan: {
            auto &match_base = static_cast<LogicalMatchScanBase &>(op);

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalNode`

```

std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalNodeSubType`

```

template <typename LogicalNodeSubType>
inline void CleanScanVisitBaseTableRefNode(LogicalNode &op,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalNodeType`

```
    switch (op.operator_type()) {
        case LogicalNodeType::kTableScan: {
            auto &table_scan = static_cast<LogicalTableScan &>(op);
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalTableScan`

```
        case LogicalNodeType::kTableScan: {
            auto &table_scan = static_cast<LogicalTableScan &>(op);

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `LogicalUnnest`

```
        case LogicalNodeType::kUnnest: {
            auto &unnest = static_cast<LogicalUnnest &>(op);
            auto removed_bindings = unnest.Remov...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `last_op_load_metas`

```
inline void CleanScanVisitBaseTableRefNode(LogicalNode &op,
                                           std::shared_ptr<std::vector<LoadMeta>> &last_op...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `last_op_load_metas_`

```
inline void CleanScanVisitBaseTableRefNode(LogicalNode &op,
                                           std::shared_ptr<std::vector<LoadMeta>> &last_op...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `last_op_node_id_`

```
            last_op_load_metas_ = op.load_metas();
            last_op_node_id_ = op.node_id();
            const auto &fusion = static_cast<const Log...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `lazy_load`

```

module infinity_core:lazy_load.impl;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `left`

```
            const auto &fusion = static_cast<const LogicalFusion &>(op);
            if (!op.left_node()) {
                UnrecoverableError("Intern...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `left_node`

```
            const auto &fusion = static_cast<const LogicalFusion &>(op);
            if (!op.left_node()) {
                UnrecoverableError("Intern...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `load_meta`

```
import :base_table_ref;
import :load_meta;
import :special_function;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `load_metas`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `load_metas_`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_fusion`

```
import :logical_match_scan_base;
import :logical_fusion;
import :logical_unnest;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_index_scan`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_knn_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :logical_index_scan;
import :logical_knn_scan;
import :logical_match;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_match`

```
import :logical_knn_scan;
import :logical_match;
import :logical_match_tensor_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_match_scan_base`

```
import :logical_match_tensor_scan;
import :logical_match_scan_base;
import :logical_fusion;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_match;
import :logical_match_tensor_scan;
import :logical_match_scan_base;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_node`

```
import :lazy_load;
import :logical_node;
import :column_binding;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_node_type`

```
import :column_expression;
import :logical_node_type;
import :logical_table_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_table_scan`

```
import :logical_node_type;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `logical_unnest`

```
import :logical_fusion;
import :logical_unnest;
import :base_table_ref;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## M

### `make`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `make_move_iterator`

```
                children_columns.insert(children_columns.end(),
                                        std::make_move_iterator(node_load_metas.begin(...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `make_shared`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `match`

```
import :logical_knn_scan;
import :logical_match;
import :logical_match_tensor_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `match_base`

```
        case LogicalNodeType::kKnnScan: {
            auto &match_base = static_cast<LogicalMatchScanBase &>(op);

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `module`

```

module infinity_core:lazy_load.impl;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `move`

```
            auto &unnest = static_cast<LogicalUnnest &>(op);
            auto removed_bindings = unnest.RemoveColumnBindings();
            unloaded_b...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `names`

```

namespace infinity {

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `need`

```
    std::vector<LoadMeta> node_columns = std::move(node_load_metas);
    node_load_metas.clear(); // need to set load_metas of node to empty vector
  ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `next`

```
    // node base table ref has two parts:
    // 1. the columns used by next operator
    // 2. the columns used by filter expression in node
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `node`

```
import :lazy_load;
import :logical_node;
import :column_binding;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `node_columns`

```
    auto &node_load_metas = *node.load_metas();
    std::vector<LoadMeta> node_columns = std::move(node_load_metas);
    node_load_metas.clear(); // n...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `node_id`

```
            last_op_load_metas_ = op.load_metas();
            last_op_node_id_ = op.node_id();
            const auto &fusion = static_cast<const Log...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `node_load_metas`

```
    // 2. the columns used by filter expression in node
    auto &node_load_metas = *node.load_metas();
    std::vector<LoadMeta> node_columns = std::...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `nodes`

```
            };
            // make sure that children can only be search nodes
            apply_to_fusion_children([](const LogicalNode &node) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `now`

```
            }
            // now fusion has only search node children
            auto apply_to_fusion_children = [&fusion](auto &&apply_func) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `nullopt`

```
        default: {
            return std::nullopt;
        }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `nullptr`

```
            // make sure that children share same base_table_ref_
            BaseTableRef *common_base_table_ref = nullptr;
            apply_to_fusi...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `only`

```
            }
            // now fusion has only search node children
            auto apply_to_fusion_children = [&fusion](auto &&apply_func) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `operator`

```
std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op) {
    switch (op.operator_type()) {
        case LogicalNodeType::kTableScan: {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `operator_type`

```
std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op) {
    switch (op.operator_type()) {
        case LogicalNodeType::kTableScan: {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `optional`

```

std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `other`

```
                // check fusion child
                if (op.right_node() || !fusion.other_children_.empty()) {
                    UnrecoverableError...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `other_children_`

```
                // check fusion child
                if (op.right_node() || !fusion.other_children_.empty()) {
                    UnrecoverableError...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `output`

```
            auto &index_scan = static_cast<LogicalIndexScan &>(op);
            std::vector<size_t> project_idxs; // empty output
            index_sc...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## P

### `parts`

```
    auto &node = static_cast<LogicalNodeSubType &>(op);
    // node base table ref has two parts:
    // 1. the columns used by next operator
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `project_idxs`

```
    node_columns.insert(node_columns.end(), last_op_load_metas.begin(), last_op_load_metas.end());
    std::vector<size_t> project_idxs = LoadedColumn...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `push_back`

```
        if (binding.table_idx == table_ref->table_index_) {
            column_ids.push_back((*load_metas)[i].index_);
        }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## R

### `RefencecColumnCollection`

```

void RefencecColumnCollection::VisitNode(LogicalNode &op) {
    auto base_table_ref = GetScanTableRef(op);
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `RemoveColumnBindings`

```
            auto &unnest = static_cast<LogicalUnnest &>(op);
            auto removed_bindings = unnest.RemoveColumnBindings();
            unloaded_b...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `RetainColumnByIndices`

```
    scan_table_indexes_.push_back(node.base_table_ref_->table_index_);
    node.base_table_ref_->RetainColumnByIndices(project_idxs);
}
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `ref`

```
import :logical_unnest;
import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `removed_bindings`

```
            auto &unnest = static_cast<LogicalUnnest &>(op);
            auto removed_bindings = unnest.RemoveColumnBindings();
            unloaded_b...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `return`

```

            return table_scan.base_table_ref_.get();
        }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `right_node`

```
                // check fusion child
                if (op.right_node() || !fusion.other_children_.empty()) {
                    UnrecoverableError...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `Skip`

```
        case LogicalNodeType::kLimit: {
            // Skip
            VisitNodeChildren(op);
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `SpecialType`

```
        switch (*special_type) {
            case SpecialType::kRowID:
            case SpecialType::kDistance:
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `same`

```
            });
            // make sure that children share same base_table_ref_
            BaseTableRef *common_base_table_ref = nullptr;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `scan_binding`

```
        auto &column_names = base_table_ref.value()->column_names_;
        auto scan_bindings = op.GetColumnBindings();

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `scan_bindings`

```
        auto &column_names = base_table_ref.value()->column_names_;
        auto scan_bindings = op.GetColumnBindings();

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `scan_bindings_`

```
        column_names_.insert({table_idx, column_names});
        scan_bindings_.insert({table_idx, scan_bindings});
        unloaded_bindings_.insert(...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `scan_table_indexes_`

```
                                           std::shared_ptr<std::vector<LoadMeta>> &last_op_load_metas_,
                                           std...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `search`

```
            }
            // now fusion has only search node children
            auto apply_to_fusion_children = [&fusion](auto &&apply_func) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `set`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `set_load_metas`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `share`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> RefencecColumnCollection::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special_type =...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `size`

```
    for (auto &[_, scan_bindings] : scan_bindings_) {
        for (size_t idx = 0; idx < scan_bindings.size(); ++idx) {
            if (auto scan_bind...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `size_t`

```
    for (auto &[_, scan_bindings] : scan_bindings_) {
        for (size_t idx = 0; idx < scan_bindings.size(); ++idx) {
            if (auto scan_bind...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `sort`

```
            });
            // sort and unique children_columns
            std::sort(children_columns.begin(), children_columns.end(), [](const LoadM...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `special`

```
import :load_meta;
import :special_function;
import :infinity_exception;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `special_function`

```
import :load_meta;
import :special_function;
import :infinity_exception;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `special_type`

```
std::shared_ptr<BaseExpression> RefencecColumnCollection::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special_type = ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `static_cast`

```
        case LogicalNodeType::kTableScan: {
            auto &table_scan = static_cast<LogicalTableScan &>(op);

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `sure`

```
            };
            // make sure that children can only be search nodes
            apply_to_fusion_children([](const LogicalNode &node) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `switch`

```
std::optional<BaseTableRef *> GetScanTableRef(LogicalNode &op) {
    switch (op.operator_type()) {
        case LogicalNodeType::kTableScan: {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## T

### `table`

```
import :logical_node_type;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `table_idx`

```
    if (base_table_ref.has_value()) {
        auto table_idx = base_table_ref.value()->table_index_;
        auto &column_types = base_table_ref.value...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `table_index_`

```
    if (base_table_ref.has_value()) {
        auto table_idx = base_table_ref.value()->table_index_;
        auto &column_types = base_table_ref.value...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `table_ref`

```
import :logical_unnest;
import :base_table_ref;
import :load_meta;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `table_scan`

```
import :logical_node_type;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `template`

```

template <typename LogicalNodeSubType>
inline void CleanScanVisitBaseTableRefNode(LogicalNode &op,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `that`

```
            };
            // make sure that children can only be search nodes
            apply_to_fusion_children([](const LogicalNode &node) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `true`

```
            table_scan.base_table_ref_->RetainColumnByIndices(project_idxs);
            table_scan.add_row_id_ = true;
            break;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `two`

```
    auto &node = static_cast<LogicalNodeSubType &>(op);
    // node base table ref has two parts:
    // 1. the columns used by next operator
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `typename`

```

template <typename LogicalNodeSubType>
inline void CleanScanVisitBaseTableRefNode(LogicalNode &op,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `types`

```
        auto table_idx = base_table_ref.value()->table_index_;
        auto &column_types = base_table_ref.value()->column_types_;
        auto &colum...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `UnrecoverableError`

```
            if (!op.left_node()) {
                UnrecoverableError("Internal error: Fusion has no left node.");
            }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `unique`

```
            });
            // sort and unique children_columns
            std::sort(children_columns.begin(), children_columns.end(), [](const LoadM...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `unloaded_bindings_`

```
        scan_bindings_.insert({table_idx, scan_bindings});
        unloaded_bindings_.insert(scan_bindings.begin(), scan_bindings.end());
    }
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `unnest`

```
import :logical_fusion;
import :logical_unnest;
import :base_table_ref;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `used`

```
    // node base table ref has two parts:
    // 1. the columns used by next operator
    // 2. the columns used by filter expression in node
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `VisitNode`

```

void RefencecColumnCollection::VisitNode(LogicalNode &op) {
    auto base_table_ref = GetScanTableRef(op);
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `VisitNodeChildren`

```
    }
    VisitNodeChildren(op);
    VisitNodeExpression(op);
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `VisitNodeExpression`

```
    VisitNodeChildren(op);
    VisitNodeExpression(op);
    switch (op.operator_type()) {
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `VisitReplace`

```

std::shared_ptr<BaseExpression> RefencecColumnCollection::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special_type =...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `value`

```
    auto base_table_ref = GetScanTableRef(op);
    if (base_table_ref.has_value()) {
        auto table_idx = base_table_ref.value()->table_index_;
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `vector`

```

    op.set_load_metas(std::make_shared<std::vector<LoadMeta>>(std::move(load_metas_)));
    load_metas_.clear();
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `void`

```

void RefencecColumnCollection::VisitNode(LogicalNode &op) {
    auto base_table_ref = GetScanTableRef(op);
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](lazy_load_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
