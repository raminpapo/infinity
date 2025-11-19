# Keywords Index: column_pruner_impl.cpp

**Source:** `src/planner/optimizer/column_pruner_impl.cpp`
**Total Keywords:** 184

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Add`

```
            auto &scan = op.Cast<LogicalTableScan>();
            // FIXME: Add pushdown judgment when pushdown is supported e.g. (all_referenced_ || ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `aggr`

```
import :column_pruner;
import :logical_aggregate;
import :logical_project;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `aggregate_index_`

```
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedExpressions(aggr.aggregates_, aggr.agg...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `aggregates_`

```
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedExpressions(aggr.aggregates_, aggr.agg...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `all_referenced_`

```
        case LogicalNodeType::kAggregate: {
            if (!all_referenced_) {
                auto &aggr = op.Cast<LogicalAggregate>();
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `auto`

```
            if (!all_referenced_) {
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedEx...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> RemoveUnusedColumns::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    column_references_.inser...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `base_table_ref_`

```
            }
            std::vector<size_t> project_indices = ClearUnusedBaseTableColumns(scan.base_table_ref_->column_ids_, scan.TableIndex());

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `binding`

```
std::shared_ptr<BaseExpression> RemoveUnusedColumns::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    column_references_.insert...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `break`

```
            // TODO: Union is not supported yet
            break;
        }
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Cast`

```
            if (!all_referenced_) {
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedEx...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `ClearUnusedBaseTableColumns`

```
            }
            std::vector<size_t> project_indices = ClearUnusedBaseTableColumns(scan.base_table_ref_->column_ids_, scan.TableIndex());

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `ClearUnusedExpressions`

```
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedExpressions(aggr.aggregates_, aggr.agg...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `ColumnBinding`

```
    for (idx_t col_idx = 0; col_idx < list.size(); col_idx++) {
        auto current_binding = ColumnBinding(table_idx, col_idx);

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `ColumnExpression`

```

std::shared_ptr<BaseExpression> RemoveUnusedColumns::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    column_references_.inser...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Count`

```
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
                    // TODO: CountStar -> Count(*) is not supported yet
      ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `CountStar`

```
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
                    // TODO: CountStar -> Count(*) is not supported yet
      ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `case`

```
    switch (op.operator_type()) {
        case LogicalNodeType::kUpdate:
        case LogicalNodeType::kInsert:
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `class`

```

template <class T>
std::vector<T> RemoveUnusedColumns::ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `col_idx`

```
    items.reserve(list.size());
    for (idx_t col_idx = 0; col_idx < list.size(); col_idx++) {
        auto current_binding = ColumnBinding(table_idx...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `col_list`

```
template <class T>
std::vector<T> RemoveUnusedColumns::ClearUnusedBaseTableColumns(const std::vector<T> &col_list, const idx_t table_idx) {
    std::v...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `column_ids_`

```
            }
            std::vector<size_t> project_indices = ClearUnusedBaseTableColumns(scan.base_table_ref_->column_ids_, scan.TableIndex());

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `column_pruner`

```

module infinity_core:column_pruner.impl;

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `column_references_`

```
std::shared_ptr<BaseExpression> RemoveUnusedColumns::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    column_references_.insert...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `columns`

```
            // TODO: Scan does not currently support Filter Pushdown
            // remove the original columns of scan with the filtered columns
    ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `const`

```
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
                    // in this case we only need to project a single...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `constant`

```
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
                    // in this case we only need to project a single...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `contains`

```

        if (column_references_.contains(current_binding)) {
            items.push_back(list[col_idx]);
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `current_binding`

```
    for (idx_t col_idx = 0; col_idx < list.size(); col_idx++) {
        auto current_binding = ColumnBinding(table_idx, col_idx);

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `currently`

```
            //            auto &filter = op.Cast<LogicalFilter>();
            // TODO: Scan does not currently support Filter Prune
            break...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## D

### `default`

```
            break;
        default:
            break;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `does`

```
            //            auto &filter = op.Cast<LogicalFilter>();
            // TODO: Scan does not currently support Filter Prune
            break...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## E

### `EXISTS`

```
                    // nothing references the projected expressions
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `empty`

```
                aggr.aggregates_ = std::move(filtered_aggregates);
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
           ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `expression`

```
                auto &proj = op.Cast<LogicalProject>();
                auto filtered_expressions = ClearUnusedExpressions(proj.expressions_, proj.tab...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `expressions`

```
                auto &proj = op.Cast<LogicalProject>();
                auto filtered_expressions = ClearUnusedExpressions(proj.expressions_, proj.tab...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `expressions_`

```
                auto &proj = op.Cast<LogicalProject>();
                auto filtered_expressions = ClearUnusedExpressions(proj.expressions_, proj.tab...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## F

### `FIXME`

```
            auto &scan = op.Cast<LogicalTableScan>();
            // FIXME: Add pushdown judgment when pushdown is supported e.g. (all_referenced_ || ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `FROM`

```
                    // nothing references the projected expressions
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Filter`

```
            break;
        case LogicalNodeType::kFilter: {
            //            auto &filter = op.Cast<LogicalFilter>();
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `filter`

```
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedExpressions(aggr.aggregates_, aggr.agg...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `filtered`

```
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedExpressions(aggr.aggregates_, aggr.agg...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `filtered_aggregates`

```
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedExpressions(aggr.aggregates_, aggr.agg...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `filtered_expressions`

```
                auto &proj = op.Cast<LogicalProject>();
                auto filtered_expressions = ClearUnusedExpressions(proj.expressions_, proj.tab...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `groups_`

```
                aggr.aggregates_ = std::move(filtered_aggregates);
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
           ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## H

### `happens`

```
                    // nothing references the projected expressions
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `idx`

```
template <class T>
std::vector<T> RemoveUnusedColumns::ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx) {
    std::vector<T> items;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `idx_t`

```
template <class T>
std::vector<T> RemoveUnusedColumns::ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx) {
    std::vector<T> items;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `import`

```

import :column_pruner;
import :logical_aggregate;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_pruner.impl;

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_pruner.impl;

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `insert`

```
std::shared_ptr<BaseExpression> RemoveUnusedColumns::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    column_references_.insert...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `items`

```
std::vector<T> RemoveUnusedColumns::ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx) {
    std::vector<T> items;
    items.reserve(...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## J

### `judgment`

```
            auto &scan = op.Cast<LogicalTableScan>();
            // FIXME: Add pushdown judgment when pushdown is supported e.g. (all_referenced_ || ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalAggregate`

```
            if (!all_referenced_) {
                auto &aggr = op.Cast<LogicalAggregate>();
                auto filtered_aggregates = ClearUnusedEx...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalFilter`

```
        case LogicalNodeType::kFilter: {
            //            auto &filter = op.Cast<LogicalFilter>();
            // TODO: Scan does not current...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalIndexScan`

```
            // do not visit node expression
            auto &scan = op.Cast<LogicalIndexScan>();
            std::vector<size_t> project_indices = Cl...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalMatch`

```
            VisitNodeExpression(op);
            auto &scan = op.Cast<LogicalMatch>();
            if (all_referenced_) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalMatchScanBase`

```
            VisitNodeExpression(op);
            auto &match_base = op.Cast<LogicalMatchScanBase>();
            if (all_referenced_) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalNode`

```

void RemoveUnusedColumns::VisitNode(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalNodeType`

```
    switch (op.operator_type()) {
        case LogicalNodeType::kUpdate:
        case LogicalNodeType::kInsert:
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalNodeVisitor`

```
    }
    LogicalNodeVisitor::VisitNodeExpression(op);
    LogicalNodeVisitor::VisitNodeChildren(op);
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalProject`

```
            if (!all_referenced_) {
                auto &proj = op.Cast<LogicalProject>();
                auto filtered_expressions = ClearUnusedExp...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `LogicalTableScan`

```
            VisitNodeExpression(op);
            auto &scan = op.Cast<LogicalTableScan>();
            // FIXME: Add pushdown judgment when pushdown i...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `list`

```
template <class T>
std::vector<T> RemoveUnusedColumns::ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx) {
    std::vector<T> items;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `logical_aggregate`

```
import :column_pruner;
import :logical_aggregate;
import :logical_project;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `logical_index_scan`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_match;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `logical_match`

```
import :logical_index_scan;
import :logical_match;

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `logical_project`

```
import :logical_aggregate;
import :logical_project;
import :logical_table_scan;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `logical_table_scan`

```
import :logical_project;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## M

### `MakeInt`

```
                    // TODO: EXISTS is not supported yet
                    //                    ValueExpression value_expr(Value::MakeInt(0));
    ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `make_shared`

```
                    //                    ValueExpression value_expr(Value::MakeInt(0));
                    //                    proj.expressions_.p...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `match_base`

```
            VisitNodeExpression(op);
            auto &match_base = op.Cast<LogicalMatchScanBase>();
            if (all_referenced_) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `move`

```

void RemoveUnusedColumns::VisitNode(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `need`

```
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
                    // in this case we only need to project a single...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `node`

```
        case LogicalNodeType::kIndexScan: {
            // do not visit node expression
            auto &scan = op.Cast<LogicalIndexScan>();
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `nothing`

```
                if (proj.expressions_.empty()) {
                    // nothing references the projected expressions
                    // this happe...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `only`

```
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
                    // in this case we only need to project a single...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `operator_type`

```
void RemoveUnusedColumns::VisitNode(LogicalNode &op) {
    switch (op.operator_type()) {
        case LogicalNodeType::kUpdate:
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `original`

```
            // TODO: Scan does not currently support Filter Pushdown
            // remove the original columns of scan with the filtered columns
    ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## P

### `Prune`

```
            //            auto &filter = op.Cast<LogicalFilter>();
            // TODO: Scan does not currently support Filter Prune
            break...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Pushdown`

```

            // TODO: Scan does not currently support Filter Pushdown
            // remove the original columns of scan with the filtered columns
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `proj`

```
import :logical_aggregate;
import :logical_project;
import :logical_table_scan;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `project`

```
import :logical_aggregate;
import :logical_project;
import :logical_table_scan;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `project_indices`

```
            }
            std::vector<size_t> project_indices = ClearUnusedBaseTableColumns(scan.base_table_ref_->column_ids_, scan.TableIndex());

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `projected`

```
                if (proj.expressions_.empty()) {
                    // nothing references the projected expressions
                    // this happe...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `projection_pushdown`

```
            auto &scan = op.Cast<LogicalTableScan>();
            // FIXME: Add pushdown judgment when pushdown is supported e.g. (all_referenced_ || ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `push_back`

```
                    //                    ValueExpression value_expr(Value::MakeInt(0));
                    //                    proj.expressions_.p...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `pushdown`

```
            auto &scan = op.Cast<LogicalTableScan>();
            // FIXME: Add pushdown judgment when pushdown is supported e.g. (all_referenced_ || ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## R

### `RemoveUnusedColumns`

```

void RemoveUnusedColumns::VisitNode(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `RetainColumnByIndices`

```
            // remove the original columns of scan with the filtered columns
            scan.base_table_ref_->RetainColumnByIndices(project_indices);...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `references`

```
                if (proj.expressions_.empty()) {
                    // nothing references the projected expressions
                    // this happe...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `remove`

```
            }
            RemoveUnusedColumns remove;
            remove.VisitNodeExpression(op);
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `return`

```
            // skip
            return;
        }
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## S

### `SELECT`

```
                    // nothing references the projected expressions
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Scan`

```
            //            auto &filter = op.Cast<LogicalFilter>();
            // TODO: Scan does not currently support Filter Prune
            break...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `scan`

```
import :logical_project;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> RemoveUnusedColumns::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    column_references_.inser...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `single`

```
                    // this happens in the case of e.g. EXISTS(SELECT * FROM ...)
                    // in this case we only need to project a single...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `size`

```
            }
            std::vector<size_t> project_indices = ClearUnusedBaseTableColumns(scan.base_table_ref_->column_ids_, scan.TableIndex());

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `size_t`

```
            }
            std::vector<size_t> project_indices = ClearUnusedBaseTableColumns(scan.base_table_ref_->column_ids_, scan.TableIndex());

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `skip`

```
        case LogicalNodeType::kPrepare: {
            // skip
            return;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `std`

```

                aggr.aggregates_ = std::move(filtered_aggregates);
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `support`

```
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
                    // TODO: CountStar -> Count(*) is not supported yet
      ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `supported`

```
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
                    // TODO: CountStar -> Count(*) is not supported yet
      ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `switch`

```
void RemoveUnusedColumns::VisitNode(LogicalNode &op) {
    switch (op.operator_type()) {
        case LogicalNodeType::kUpdate:
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `TODO`

```
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
                    // TODO: CountStar -> Count(*) is not supported yet
      ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `TableIndex`

```
            }
            std::vector<size_t> project_indices = ClearUnusedBaseTableColumns(scan.base_table_ref_->column_ids_, scan.TableIndex());

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `table_idx`

```
template <class T>
std::vector<T> RemoveUnusedColumns::ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx) {
    std::vector<T> items;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `table_index_`

```
                auto &proj = op.Cast<LogicalProject>();
                auto filtered_expressions = ClearUnusedExpressions(proj.expressions_, proj.tab...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `template`

```

template <class T>
std::vector<T> RemoveUnusedColumns::ClearUnusedExpressions(const std::vector<T> &list, idx_t table_idx) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## U

### `Union`

```
        }
        case LogicalNodeType::kUnion: {
            // TODO: Union is not supported yet
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## V

### `Value`

```
                    // TODO: EXISTS is not supported yet
                    //                    ValueExpression value_expr(Value::MakeInt(0));
    ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `ValueExpression`

```
                    // TODO: EXISTS is not supported yet
                    //                    ValueExpression value_expr(Value::MakeInt(0));
    ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `VisitNode`

```

void RemoveUnusedColumns::VisitNode(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `VisitNodeChildren`

```
            remove.VisitNodeExpression(op);
            remove.VisitNodeChildren(op);
            return;
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `VisitNodeExpression`

```
            RemoveUnusedColumns remove;
            remove.VisitNodeExpression(op);
            remove.VisitNodeChildren(op);
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `VisitReplace`

```

std::shared_ptr<BaseExpression> RemoveUnusedColumns::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    column_references_.inser...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `value_expr`

```
                    // TODO: EXISTS is not supported yet
                    //                    ValueExpression value_expr(Value::MakeInt(0));
    ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `vector`

```
            }
            std::vector<size_t> project_indices = ClearUnusedBaseTableColumns(scan.base_table_ref_->column_ids_, scan.TableIndex());

```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `visit`

```
        case LogicalNodeType::kIndexScan: {
            // do not visit node expression
            auto &scan = op.Cast<LogicalIndexScan>();
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `void`

```

void RemoveUnusedColumns::VisitNode(LogicalNode &op) {
    switch (op.operator_type()) {
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `when`

```
            auto &scan = op.Cast<LogicalTableScan>();
            // FIXME: Add pushdown judgment when pushdown is supported e.g. (all_referenced_ || ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `yet`

```
                if (aggr.aggregates_.empty() && aggr.groups_.empty()) {
                    // TODO: CountStar -> Count(*) is not supported yet
      ...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_pruner_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
