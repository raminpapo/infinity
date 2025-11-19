# Keywords Index: index_scan_builder_impl.cpp

**Source:** `src/planner/optimizer/index_scan_builder_impl.cpp`
**Total Keywords:** 201

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `ApplyToPlan`

```

void IndexScanBuilder::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    BuildIndexScan visitor(query_co...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `accepts`

```

// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `after`

```
        }
        // visit children after handling current node
        VisitNode(op->left_node());
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `auto`

```
                } else {
                    auto &filter = static_cast<LogicalFilter &>(*op);
                    auto &filter_expression = filter.ex...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `BaseTableRef`

```
    QueryContext *query_context_ = nullptr;
    const BaseTableRef *scan_table_ref_ptr_ = nullptr;
};
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `BuildFilterFulltextExpression`

```
            const auto &proj = static_cast<LogicalProject &>(*op);
            FilterExpressionPushDown::BuildFilterFulltextExpression(query_context_,...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `BuildIndexScan`

```
// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
public:
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `BuildSecondaryIndexScan`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `base_table_ref`

```
import :filter_expression_push_down;
import :base_table_ref;
import :lazy_load;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `base_table_ref_`

```
                    auto &table_scan = static_cast<LogicalTableScan &>(*(op->left_node()));
                    auto &base_table_ref_ptr = table_scan....
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `base_table_ref_ptr`

```
                    auto &table_scan = static_cast<LogicalTableScan &>(*(op->left_node()));
                    auto &base_table_ref_ptr = table_scan....
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `break`

```
                }
                break;
            }
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `Cannot`

```
                } else if (op->left_node()->operator_type() != LogicalNodeType::kTableScan) {
                    LOG_INFO("BuildSecondaryIndexScan: T...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `can`

```

module infinity_core:index_scan_builder.impl;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `case`

```
        switch (op->operator_type()) {
            case LogicalNodeType::kFilter: {
                if (op->right_node().get() != nullptr) {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `check`

```
                    auto &fast_rough_filter_evaluator = table_scan.fast_rough_filter_evaluator_;
                    // check if the filter can be pus...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `child`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `children`

```
        }
        // visit children after handling current node
        VisitNode(op->left_node());
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `class`

```
// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
public:
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `common_query_filter_`

```
                auto &match_base = static_cast<LogicalMatchScanBase &>(*op);
                match_base.common_query_filter_->TryApplyIndexFilterOptim...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `condition`

```
                    if (!index_filter) {
                        // no qualified index filter condition, keep the table scan
                        L...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `const`

```
        // handle filter_fulltext expression for projection
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
          ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `current`

```
        }
        // visit children after handling current node
        VisitNode(op->left_node());
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## D

### `Different`

```

// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                break;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `down`

```
import :infinity_exception;
import :filter_expression_push_down;
import :base_table_ref;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `else`

```
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn't have right child.");
                } else if (op->lef...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `explicit`

```
public:
    explicit BuildIndexScan(QueryContext *query_context_ptr) : query_context_(query_context_ptr) {}

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `expression`

```
import :infinity_exception;
import :filter_expression_push_down;
import :base_table_ref;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `expressions_`

```
            const auto &proj = static_cast<LogicalProject &>(*op);
            FilterExpressionPushDown::BuildFilterFulltextExpression(query_context_,...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## F

### `FilterExpressionPushDown`

```
                    auto [index_filter, leftover_filter, index_filter_evaluator] =
                        FilterExpressionPushDown::PushDownToIndexSc...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `fast_rough_filter_evaluator`

```
                    auto &base_table_ref_ptr = table_scan.base_table_ref_;
                    auto &fast_rough_filter_evaluator = table_scan.fast_rou...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `fast_rough_filter_evaluator_`

```
                    auto &base_table_ref_ptr = table_scan.base_table_ref_;
                    auto &fast_rough_filter_evaluator = table_scan.fast_rou...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `filter`

```
import :logical_node_type;
import :logical_filter;
import :logical_table_scan;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `filter_expression`

```
import :infinity_exception;
import :filter_expression_push_down;
import :base_table_ref;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `filter_expression_push_down`

```
import :infinity_exception;
import :filter_expression_push_down;
import :base_table_ref;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `filter_fulltext`

```
        }
        // handle filter_fulltext expression for projection
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `fix`

```
                } else if (op->left_node()->operator_type() != LogicalNodeType::kTableScan) {
                    LOG_INFO("BuildSecondaryIndexScan: T...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `from`

```

// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `fusion`

```
import :logical_project;
import :logical_fusion;
import :query_context;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## G

### `GetNextNodeID`

```
                        // replace logical table scan with logical index scan
                        auto index_scan = std::make_shared<LogicalIndexS...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `GetScanTableRef`

```
        // handle filter_fulltext expression for projection
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
          ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `get`

```
            case LogicalNodeType::kFilter: {
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSec...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## H

### `handle`

```
        }
        // handle filter_fulltext expression for projection
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `handling`

```
        }
        // visit children after handling current node
        VisitNode(op->left_node());
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `has_value`

```
        // handle filter_fulltext expression for projection
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
          ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `have`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `IndexScanBuilder`

```

void IndexScanBuilder::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    BuildIndexScan visitor(query_co...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `import`

```

import :index_scan_builder;
import :logical_node;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `index`

```

module infinity_core:index_scan_builder.impl;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `index_filter`

```
                    // check if the filter can be pushed down to the table scan
                    auto [index_filter, leftover_filter, index_filter_...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `index_filter_evaluator`

```
                    // check if the filter can be pushed down to the table scan
                    auto [index_filter, leftover_filter, index_filter_...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `index_scan`

```

module infinity_core:index_scan_builder.impl;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `index_scan_builder`

```

module infinity_core:index_scan_builder.impl;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:index_scan_builder.impl;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:index_scan_builder.impl;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `infinity_exception`

```
import :logical_node_visitor;
import :infinity_exception;
import :filter_expression_push_down;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `input`

```

// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `Keep`

```
                        // no qualified index filter condition, keep the table scan
                        LOG_TRACE("BuildSecondaryIndexScan: No qua...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `keep`

```
                    if (!index_filter) {
                        // no qualified index filter condition, keep the table scan
                        L...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LOG_INFO`

```
                } else if (op->left_node()->operator_type() != LogicalNodeType::kTableScan) {
                    LOG_INFO("BuildSecondaryIndexScan: T...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LOG_TRACE`

```
                        // no qualified index filter condition, keep the table scan
                        LOG_TRACE("BuildSecondaryIndexScan: No qua...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `Logical`

```

// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalFilter`

```
                } else {
                    auto &filter = static_cast<LogicalFilter &>(*op);
                    auto &filter_expression = filter.ex...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalFusion`

```
        if (op->operator_type() == LogicalNodeType::kFusion) {
            for (auto &fusion = static_cast<LogicalFusion &>(*op); auto &child : fusion...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalIndexScan`

```
                        // replace logical table scan with logical index scan
                        auto index_scan = std::make_shared<LogicalIndexS...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalMatch`

```
            case LogicalNodeType::kMatchTensorScan: {
                auto &match_base = static_cast<LogicalMatchScanBase &>(*op);
                mat...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalMatchScanBase`

```
            case LogicalNodeType::kMatchTensorScan: {
                auto &match_base = static_cast<LogicalMatchScanBase &>(*op);
                mat...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalNode`

```

// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalNodeType`

```
        switch (op->operator_type()) {
            case LogicalNodeType::kFilter: {
                if (op->right_node().get() != nullptr) {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalNodeVisitor`

```

// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalProject`

```
        if (op->operator_type() == LogicalNodeType::kProjection) {
            const auto &proj = static_cast<LogicalProject &>(*op);
            Filt...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `LogicalTableScan`

```
                    auto &filter_expression = filter.expression();
                    auto &table_scan = static_cast<LogicalTableScan &>(*(op->left_n...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `lazy_load`

```
import :base_table_ref;
import :lazy_load;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `left`

```
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn't have right child.");
                } else if (op->lef...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `left_node`

```
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn't have right child.");
                } else if (op->lef...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `leftover_filter`

```
                    // check if the filter can be pushed down to the table scan
                    auto [index_filter, leftover_filter, index_filter_...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical`

```
import :index_scan_builder;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_filter`

```
import :logical_node_type;
import :logical_filter;
import :logical_table_scan;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_fusion`

```
import :logical_project;
import :logical_fusion;
import :query_context;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_index_scan`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_knn_scan;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :logical_index_scan;
import :logical_knn_scan;
import :logical_match;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_match`

```
import :logical_knn_scan;
import :logical_match;
import :logical_match_tensor_scan;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_match_scan_base`

```
import :logical_match_tensor_scan;
import :logical_match_scan_base;
import :logical_project;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_match;
import :logical_match_tensor_scan;
import :logical_match_scan_base;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_node`

```
import :index_scan_builder;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :logical_filter;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_node_visitor`

```
import :query_context;
import :logical_node_visitor;
import :infinity_exception;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_plan`

```

void IndexScanBuilder::ApplyToPlan(QueryContext *query_context_ptr, std::shared_ptr<LogicalNode> &logical_plan) {
    BuildIndexScan visitor(query_co...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_project`

```
import :logical_match_scan_base;
import :logical_project;
import :logical_fusion;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `logical_table_scan`

```
import :logical_filter;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## M

### `make_shared`

```
                        // replace logical table scan with logical index scan
                        auto index_scan = std::make_shared<LogicalIndexS...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `match`

```
import :logical_knn_scan;
import :logical_match;
import :logical_match_tensor_scan;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `match_base`

```
            case LogicalNodeType::kMatchTensorScan: {
                auto &match_base = static_cast<LogicalMatchScanBase &>(*op);
                mat...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `module`

```

module infinity_core:index_scan_builder.impl;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `move`

```
                        auto index_scan = std::make_shared<LogicalIndexScan>(query_context_->GetNextNodeID(),
                                        ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## N

### `Need`

```
                } else if (op->left_node()->operator_type() != LogicalNodeType::kTableScan) {
                    LOG_INFO("BuildSecondaryIndexScan: T...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `node`

```
import :index_scan_builder;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `nullptr`

```
            case LogicalNodeType::kFilter: {
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSec...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `operator_type`

```
        }
        switch (op->operator_type()) {
            case LogicalNodeType::kFilter: {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `other_children_`

```
        if (op->operator_type() == LogicalNodeType::kFusion) {
            for (auto &fusion = static_cast<LogicalFusion &>(*op); auto &child : fusion...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## P

### `Push`

```
                    auto [index_filter, leftover_filter, index_filter_evaluator] =
                        FilterExpressionPushDown::PushDownToIndexSc...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `PushDownToIndexScan`

```
                    auto [index_filter, leftover_filter, index_filter_evaluator] =
                        FilterExpressionPushDown::PushDownToIndexSc...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `parent`

```
                    } else {
                        // Remove the filter node. Need to get parent node
                        std::shared_ptr<Logica...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `private`

```

private:
    QueryContext *query_context_ = nullptr;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `proj`

```
import :logical_match_scan_base;
import :logical_project;
import :logical_fusion;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `projection`

```
        }
        // handle filter_fulltext expression for projection
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `public`

```
class BuildIndexScan {
public:
    explicit BuildIndexScan(QueryContext *query_context_ptr) : query_context_(query_context_ptr) {}
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `push`

```
import :infinity_exception;
import :filter_expression_push_down;
import :base_table_ref;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `pushed`

```
                    auto &fast_rough_filter_evaluator = table_scan.fast_rough_filter_evaluator_;
                    // check if the filter can be pus...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## Q

### `QueryContext`

```
public:
    explicit BuildIndexScan(QueryContext *query_context_ptr) : query_context_(query_context_ptr) {}

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `qualified`

```
                    if (!index_filter) {
                        // no qualified index filter condition, keep the table scan
                        L...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `query_context`

```
import :logical_fusion;
import :query_context;
import :logical_node_visitor;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `query_context_`

```
public:
    explicit BuildIndexScan(QueryContext *query_context_ptr) : query_context_(query_context_ptr) {}

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `query_context_ptr`

```
public:
    explicit BuildIndexScan(QueryContext *query_context_ptr) : query_context_(query_context_ptr) {}

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## R

### `Remove`

```
                    } else {
                        // Remove the filter node. Need to get parent node
                        std::shared_ptr<Logica...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `Replace`

```
                        op->set_left_node(std::move(index_scan));
                        LOG_TRACE("BuildSecondaryIndexScan: Push down the qualified ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `remaining`

```
                    }
                    // 2. check the remaining filter expression
                    if (leftover_filter) {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `replace`

```
                        // try to push down the qualified index filter condition to the scan
                        // replace logical table scan wit...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `return`

```
        if (!op) {
            return;
        }
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `right`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `right_node`

```
            case LogicalNodeType::kFilter: {
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSec...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `scan`

```

module infinity_core:index_scan_builder.impl;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `scan_ref`

```
        // handle filter_fulltext expression for projection
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
          ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `scan_table_ref_ptr_`

```
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
            scan_table_ref_ptr_ = scan_ref.value();
        }
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `set_left_node`

```
                                                                             true);
                        op->set_left_node(std::move(index_scan));
...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `shared_ptr`

```

// Different from LogicalNodeVisitor, this visitor accepts shared_ptr<LogicalNode> as input.
class BuildIndexScan {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `shouldn`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `static_cast`

```
                } else {
                    auto &filter = static_cast<LogicalFilter &>(*op);
                    auto &filter_expression = filter.ex...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `switch`

```
        }
        switch (op->operator_type()) {
            case LogicalNodeType::kFilter: {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## T

### `The`

```
                } else if (op->left_node()->operator_type() != LogicalNodeType::kTableScan) {
                    LOG_INFO("BuildSecondaryIndexScan: T...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `TryApplyIndexFilterOptimizer`

```
                auto &match_base = static_cast<LogicalMatchScanBase &>(*op);
                match_base.common_query_filter_->TryApplyIndexFilterOptim...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `table`

```
import :logical_filter;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `table_scan`

```
import :logical_filter;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `true`

```
                                                                             std::move(fast_rough_filter_evaluator),
                                 ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `try`

```
                    } else {
                        // try to push down the qualified index filter condition to the scan
                        // r...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `UnrecoverableError`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `VisitNode`

```

    void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `value`

```
        // handle filter_fulltext expression for projection
        if (const auto scan_ref = GetScanTableRef(*op); scan_ref.has_value()) {
          ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `visit`

```
import :query_context;
import :logical_node_visitor;
import :infinity_exception;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `visitor`

```
import :query_context;
import :logical_node_visitor;
import :infinity_exception;
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `void`

```

    void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_scan_builder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
