# Keywords Index: apply_fast_rough_filter_impl.cpp

**Source:** `src/planner/optimizer/apply_fast_rough_filter_impl.cpp`
**Total Keywords:** 161

---


## A

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `ApplyFastRoughFilter`

```

class ApplyFastRoughFilterMethod {
public:
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `ApplyFastRoughFilterMethod`

```

class ApplyFastRoughFilterMethod {
public:
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `ApplyToPlan`

```

void ApplyFastRoughFilter::ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) {
    ApplyFastRoughFilterMethod::VisitNode(logica...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `after`

```
                    // warn
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has bee...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `also`

```
            case LogicalNodeType::kMatch: {
                // also need to apply filter
                auto &match = static_cast<LogicalMatch &>(*op...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `apply`

```

module infinity_core:apply_fast_rough_filter.impl;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `apply_fast_rough_filter`

```

module infinity_core:apply_fast_rough_filter.impl;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `auto`

```
            case LogicalNodeType::kFilter: {
                auto &filter = static_cast<LogicalFilter &>(*op);
                auto &filter_expression...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `BuildSecondaryIndexScan`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `been`

```
                    // warn
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has bee...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `before`

```
            case LogicalNodeType::kIndexScan: {
                UnrecoverableError("ApplyFastRoughFilterMethod: IndexScan optimizer should not happen ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `break`

```
                }
                break;
            }
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `build`

```
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has been removed.");
              ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `case`

```
        switch (op->operator_type()) {
            case LogicalNodeType::kFilter: {
                auto &filter = static_cast<LogicalFilter &>(*op);
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `child`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `children`

```
        }
        // visit children after handling current node
        VisitNode(op->left_node());
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `class`

```

class ApplyFastRoughFilterMethod {
public:
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `common_query_filter_`

```
                auto &match = static_cast<LogicalMatch &>(*op);
                match.common_query_filter_->TryApplyFastRoughFilterOptimizer();
      ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `condition`

```
                    // warn
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has bee...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `current`

```
        }
        // visit children after handling current node
        VisitNode(op->left_node());
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## D

### `default`

```
            }
            default: {
                break;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## E

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `else`

```
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn't have right child.");
                } else if (op->lef...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `exist`

```
                    // warn
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has bee...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `expression`

```
import :infinity_exception;
import :filter_expression_push_down;
import :fast_rough_filter;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## F

### `Filter`

```

class ApplyFastRoughFilterMethod {
public:
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `FilterExpressionPushDown`

```
                    auto &table_scan = static_cast<LogicalTableScan &>(*(op->left_node()));
                    table_scan.fast_rough_filter_evaluator...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `fast_rough_filter`

```

module infinity_core:apply_fast_rough_filter.impl;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `fast_rough_filter_evaluator_`

```
                    auto &table_scan = static_cast<LogicalTableScan &>(*(op->left_node()));
                    table_scan.fast_rough_filter_evaluator...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `filter`

```

module infinity_core:apply_fast_rough_filter.impl;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `filter_expression`

```
import :infinity_exception;
import :filter_expression_push_down;
import :fast_rough_filter;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `filter_expression_push_down`

```
import :infinity_exception;
import :filter_expression_push_down;
import :fast_rough_filter;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `followed`

```
                } else {
                    LOG_WARN("ApplyFastRoughFilterMethod: Filter node should be followed by TableScan or IndexScan.");
      ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `from`

```
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has been removed.");
              ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `fusion`

```
import :logical_match;
import :logical_fusion;
import :query_context;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## G

### `get`

```
                auto &filter_expression = filter.expression();
                if (op->right_node().get() != nullptr) {
                    Unrecovera...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## H

### `handling`

```
        }
        // visit children after handling current node
        VisitNode(op->left_node());
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `happen`

```
            case LogicalNodeType::kIndexScan: {
                UnrecoverableError("ApplyFastRoughFilterMethod: IndexScan optimizer should not happen ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `has`

```
                    // warn
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has bee...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `have`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `IndexScan`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `impl`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `import`

```

import :apply_fast_rough_filter;
import :logical_node;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `index_scan`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_knn_scan;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:apply_fast_rough_filter.impl;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:apply_fast_rough_filter.impl;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `infinity_exception`

```
import :logical_node_visitor;
import :infinity_exception;
import :filter_expression_push_down;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `inline`

```
public:
    inline static void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LOG_WARN`

```
                    // warn
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has bee...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `Logical`

```
public:
    inline static void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LogicalFilter`

```
            case LogicalNodeType::kFilter: {
                auto &filter = static_cast<LogicalFilter &>(*op);
                auto &filter_expression...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LogicalFusion`

```
        if (op->operator_type() == LogicalNodeType::kFusion) {
            for (auto &fusion = static_cast<LogicalFusion &>(*op); auto &child : fusion...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LogicalIndexScan`

```
                    // still build from remaining filter condition
                    auto &index_scan = static_cast<LogicalIndexScan &>(*(op->left_n...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LogicalMatch`

```
                // also need to apply filter
                auto &match = static_cast<LogicalMatch &>(*op);
                match.common_query_filter...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LogicalMatchScanBase`

```
            case LogicalNodeType::kMatchSparseScan: {
                auto &match = static_cast<LogicalMatchScanBase &>(*op);
                match.co...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LogicalNode`

```
public:
    inline static void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LogicalNodeType`

```
        switch (op->operator_type()) {
            case LogicalNodeType::kFilter: {
                auto &filter = static_cast<LogicalFilter &>(*op);
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `LogicalTableScan`

```
                } else if (op->left_node()->operator_type() == LogicalNodeType::kTableScan) {
                    auto &table_scan = static_cast<Logic...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `left_node`

```
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn't have right child.");
                } else if (op->lef...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_filter`

```
import :logical_node_type;
import :logical_filter;
import :logical_table_scan;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_fusion`

```
import :logical_match;
import :logical_fusion;
import :query_context;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_index_scan`

```
import :logical_table_scan;
import :logical_index_scan;
import :logical_knn_scan;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_knn_scan`

```
import :logical_index_scan;
import :logical_knn_scan;
import :logical_match_tensor_scan;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_match`

```
import :logical_knn_scan;
import :logical_match_tensor_scan;
import :logical_match;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_match_scan_base`

```
import :fast_rough_filter;
import :logical_match_scan_base;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_match_tensor_scan`

```
import :logical_knn_scan;
import :logical_match_tensor_scan;
import :logical_match;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_node`

```
import :apply_fast_rough_filter;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :logical_filter;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_node_visitor`

```
import :query_context;
import :logical_node_visitor;
import :infinity_exception;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_plan`

```

void ApplyFastRoughFilter::ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) {
    ApplyFastRoughFilterMethod::VisitNode(logica...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `logical_table_scan`

```
import :logical_filter;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## M

### `match`

```
import :logical_knn_scan;
import :logical_match_tensor_scan;
import :logical_match;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `module`

```

module infinity_core:apply_fast_rough_filter.impl;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `need`

```
            case LogicalNodeType::kMatch: {
                // also need to apply filter
                auto &match = static_cast<LogicalMatch &>(*op...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `node`

```
import :apply_fast_rough_filter;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `nullptr`

```
                auto &filter_expression = filter.expression();
                if (op->right_node().get() != nullptr) {
                    Unrecovera...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `operator_type`

```
        }
        switch (op->operator_type()) {
            case LogicalNodeType::kFilter: {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `optimizer`

```
            case LogicalNodeType::kIndexScan: {
                UnrecoverableError("ApplyFastRoughFilterMethod: IndexScan optimizer should not happen ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `other_children_`

```
        if (op->operator_type() == LogicalNodeType::kFusion) {
            for (auto &fusion = static_cast<LogicalFusion &>(*op); auto &child : fusion...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## P

### `PushDownToFastRoughFilter`

```
                    auto &table_scan = static_cast<LogicalTableScan &>(*(op->left_node()));
                    table_scan.fast_rough_filter_evaluator...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `part`

```
import std;
import third_party;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `public`

```
class ApplyFastRoughFilterMethod {
public:
    inline static void VisitNode(std::shared_ptr<LogicalNode> &op) {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void ApplyFastRoughFilter::ApplyToPlan(QueryContext *, std::shared_ptr<LogicalNode> &logical_plan) {
    ApplyFastRoughFilterMethod::VisitNode(logica...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `query_context`

```
import :logical_fusion;
import :query_context;
import :logical_node_visitor;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## R

### `remaining`

```
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has been removed.");
              ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `removed`

```
                    // warn
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has bee...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `return`

```
        if (!op) {
            return;
        }
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `right`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `right_node`

```
                auto &filter_expression = filter.expression();
                if (op->right_node().get() != nullptr) {
                    Unrecovera...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `shared_ptr`

```
public:
    inline static void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `should`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `shouldn`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `static`

```
public:
    inline static void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `static_cast`

```
            case LogicalNodeType::kFilter: {
                auto &filter = static_cast<LogicalFilter &>(*op);
                auto &filter_expression...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `still`

```
                    LOG_WARN("ApplyFastRoughFilterMethod: IndexScan exist after Filter. A part of filter condition has been removed.");
              ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `switch`

```
        }
        switch (op->operator_type()) {
            case LogicalNodeType::kFilter: {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## T

### `TableScan`

```
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn't have right child.");
                } else if (op->lef...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `TryApplyFastRoughFilterOptimizer`

```
                auto &match = static_cast<LogicalMatch &>(*op);
                match.common_query_filter_->TryApplyFastRoughFilterOptimizer();
      ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `table_scan`

```
import :logical_filter;
import :logical_table_scan;
import :logical_index_scan;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `UnrecoverableError`

```
                if (op->right_node().get() != nullptr) {
                    UnrecoverableError("BuildSecondaryIndexScan: Logical filter node shouldn'...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `VisitNode`

```
public:
    inline static void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `visit`

```
import :query_context;
import :logical_node_visitor;
import :infinity_exception;
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `void`

```
public:
    inline static void VisitNode(std::shared_ptr<LogicalNode> &op) {
        if (!op) {
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `warn`

```
                } else if (op->left_node()->operator_type() == LogicalNodeType::kIndexScan) {
                    // warn
                    LOG_WARN...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](apply_fast_rough_filter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
