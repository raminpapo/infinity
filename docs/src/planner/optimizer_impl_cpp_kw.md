# Keywords Index: optimizer_impl.cpp

**Source:** `src/planner/optimizer_impl.cpp`
**Total Keywords:** 168

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `AddRule`

```
    // TODO: need an equivalent expression optimizer
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `ApplyFastRoughFilter`

```
    // TODO: need an equivalent expression optimizer
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `ApplyToPlan`

```
        const auto &rule = rules_[idx];
        rule->ApplyToPlan(query_context_ptr_, unoptimized_plan);
    }
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `after`

```
    if (query_context_ptr->storage()->result_cache_manager()) {
        AddRule(std::make_unique<ResultCacheGetter>()); // put after column pruner, co...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `apply_fast_rough_filter`

```
import :index_scan_builder;
import :apply_fast_rough_filter;
import :explain_logical_plan;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `auto`

```
    for (size_t idx = 0; idx < rule_count; ++idx) {
        const auto &rule = rules_[idx];
        rule->ApplyToPlan(query_context_ptr_, unoptimized_...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `base_statement`

```
import explain_statement;
import base_statement;
import global_resource_usage;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `before`

```
    // TODO: need an equivalent expression optimizer
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `bound_delete_statement`

```
import :optimizer_rule;
import :bound_delete_statement;
import :bound_update_statement;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `bound_update_statement`

```
import :bound_delete_statement;
import :bound_update_statement;
import :logical_node;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `break`

```
            ; // continue;
            break;
        }
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `ColumnPruner`

```
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder
    AddRule(std::make_unique<IndexScanBuilder>());  ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `ColumnRemapper`

```
    AddRule(std::make_unique<LazyLoad>());
    AddRule(std::make_unique<ColumnRemapper>());
    if (query_context_ptr->storage()->result_cache_manager...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `case`

```
    switch (statement_type) {
        case StatementType::kSelect:
        case StatementType::kExplain:
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `column`

```
import :logical_explain;
import :column_remapper;
import :column_pruner;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `column_pruner`

```
import :column_remapper;
import :column_pruner;
import :lazy_load;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `column_remapper`

```
import :logical_explain;
import :column_remapper;
import :column_pruner;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `const`

```
    for (size_t idx = 0; idx < rule_count; ++idx) {
        const auto &rule = rules_[idx];
        rule->ApplyToPlan(query_context_ptr_, unoptimized_...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `continue`

```
        case StatementType::kUpdate: {
            ; // continue;
            break;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## D

### `default`

```
        }
        default: {
            return;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `done`

```
void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in l...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## E

### `Explain`

```
        case StatementType::kSelect:
        case StatementType::kExplain:
        case StatementType::kDelete:
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `ExplainLogicalPlan`

```
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std::vector<std::shared_ptr<std::string>>>();
    ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `ExplainType`

```
        LogicalExplain *explain_node = (LogicalExplain *)(unoptimized_plan.get());
        if (explain_node->explain_type() == ExplainType::kOpt) {
  ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `Expression`

```
void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in l...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `emplace_back`

```

void Optimizer::AddRule(std::unique_ptr<OptimizerRule> rule) { rules_.emplace_back(std::move(rule)); }

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `endif`

```
    GlobalResourceUsage::IncrObjectCount("Optimizer");
#endif
}
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `equivalent`

```
Optimizer::Optimizer(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
    // TODO: need an equivalent expression optimizer
 ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `explain_logical_plan`

```
import :apply_fast_rough_filter;
import :explain_logical_plan;
import :optimizer_rule;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `explain_node`

```
    if (unoptimized_plan->operator_type() == LogicalNodeType::kExplain) {
        LogicalExplain *explain_node = (LogicalExplain *)(unoptimized_plan.g...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `explain_statement`

```

import explain_statement;
import base_statement;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `explain_type`

```
        LogicalExplain *explain_node = (LogicalExplain *)(unoptimized_plan.get());
        if (explain_node->explain_type() == ExplainType::kOpt) {
  ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `expression`

```
Optimizer::Optimizer(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
    // TODO: need an equivalent expression optimizer
 ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `filter_fulltext`

```
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder
    AddRule(std::make_unique<IndexScanBuilder>());  ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `folding`

```
void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in l...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## G

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Optimizer");
#endif
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `get`

```
import :logical_node;
import :result_cache_getter;

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `global_resource_usage`

```
import base_statement;
import global_resource_usage;

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```

#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Optimizer");
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Optimizer");
#endif
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `IndexScanBuilder`

```
    // TODO: need an equivalent expression optimizer
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `idx`

```
    size_t rule_count = rules_.size();
    for (size_t idx = 0; idx < rule_count; ++idx) {
        const auto &rule = rules_[idx];
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `ifdef`

```

#ifdef INFINITY_DEBUG
    GlobalResourceUsage::IncrObjectCount("Optimizer");
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `import`

```

import :optimizer;
import :logical_node_type;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `index_scan`

```
import :lazy_load;
import :index_scan_builder;
import :apply_fast_rough_filter;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `index_scan_builder`

```
import :lazy_load;
import :index_scan_builder;
import :apply_fast_rough_filter;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:optimizer.impl;

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:optimizer.impl;

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `LazyLoad`

```
    AddRule(std::make_unique<ColumnPruner>());
    AddRule(std::make_unique<LazyLoad>());
    AddRule(std::make_unique<ColumnRemapper>());
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `LogicalExplain`

```
    if (unoptimized_plan->operator_type() == LogicalNodeType::kExplain) {
        LogicalExplain *explain_node = (LogicalExplain *)(unoptimized_plan.g...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `LogicalNode`

```

void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `LogicalNodeType`

```

    if (unoptimized_plan->operator_type() == LogicalNodeType::kExplain) {
        LogicalExplain *explain_node = (LogicalExplain *)(unoptimized_plan....
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `lazy_load`

```
import :column_pruner;
import :lazy_load;
import :index_scan_builder;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `left_node`

```
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std::vector<std::shared_ptr<std::string>>>();
    ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `logical`

```
import :optimizer;
import :logical_node_type;
import :logical_explain;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `logical_explain`

```
import :logical_node_type;
import :logical_explain;
import :column_remapper;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `logical_node`

```
import :optimizer;
import :logical_node_type;
import :logical_explain;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `logical_node_type`

```
import :optimizer;
import :logical_node_type;
import :logical_explain;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## M

### `make_shared`

```
        if (explain_node->explain_type() == ExplainType::kOpt) {
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = st...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `make_unique`

```
    // TODO: need an equivalent expression optimizer
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `module`

```

module infinity_core:optimizer.impl;

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `move`

```

void Optimizer::AddRule(std::unique_ptr<OptimizerRule> rule) { rules_.emplace_back(std::move(rule)); }

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## N

### `Non`

```
    // Expression folding should be done in logical planner before optimizer
    // Non-select plan, the root node won't be project.
    switch (state...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `necessary`

```
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder
    AddRule(std::make_unique<IndexScanBuilder>());  ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `need`

```
Optimizer::Optimizer(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
    // TODO: need an equivalent expression optimizer
 ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `node`

```
import :optimizer;
import :logical_node_type;
import :logical_explain;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## O

### `Only`

```

    // Only work for select
    size_t rule_count = rules_.size();
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `Optimizer`

```

Optimizer::Optimizer(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
    // TODO: need an equivalent expression optimizer
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `OptimizerRule`

```

void Optimizer::AddRule(std::unique_ptr<OptimizerRule> rule) { rules_.emplace_back(std::move(rule)); }

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `operator_type`

```

    if (unoptimized_plan->operator_type() == LogicalNodeType::kExplain) {
        LogicalExplain *explain_node = (LogicalExplain *)(unoptimized_plan....
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `optimize`

```

module infinity_core:optimizer.impl;

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `optimizer`

```

module infinity_core:optimizer.impl;

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `optimizer_rule`

```
import :explain_logical_plan;
import :optimizer_rule;
import :bound_delete_statement;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `plan`

```
import :apply_fast_rough_filter;
import :explain_logical_plan;
import :optimizer_rule;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `planner`

```
void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in l...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `project`

```
    // Expression folding should be done in logical planner before optimizer
    // Non-select plan, the root node won't be project.
    switch (state...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `pruner`

```
import :column_remapper;
import :column_pruner;
import :lazy_load;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `put`

```
    // TODO: need an equivalent expression optimizer
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## Q

### `QueryContext`

```

Optimizer::Optimizer(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
    // TODO: need an equivalent expression optimizer
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `query_context_ptr`

```

Optimizer::Optimizer(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
    // TODO: need an equivalent expression optimizer
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `query_context_ptr_`

```

Optimizer::Optimizer(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
    // TODO: need an equivalent expression optimizer
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## R

### `ResultCacheGetter`

```
    if (query_context_ptr->storage()->result_cache_manager()) {
        AddRule(std::make_unique<ResultCacheGetter>()); // put after column pruner, co...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `remapper`

```
import :logical_explain;
import :column_remapper;
import :column_pruner;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `result_cache_getter`

```
import :logical_node;
import :result_cache_getter;

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `result_cache_manager`

```
    AddRule(std::make_unique<ColumnRemapper>());
    if (query_context_ptr->storage()->result_cache_manager()) {
        AddRule(std::make_unique<Resu...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `return`

```
        default: {
            return;
        }
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `root`

```
    // Expression folding should be done in logical planner before optimizer
    // Non-select plan, the root node won't be project.
    switch (state...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `rule`

```
import :explain_logical_plan;
import :optimizer_rule;
import :bound_delete_statement;
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `rule_count`

```
    // Only work for select
    size_t rule_count = rules_.size();
    for (size_t idx = 0; idx < rule_count; ++idx) {
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `rules_`

```

void Optimizer::AddRule(std::unique_ptr<OptimizerRule> rule) { rules_.emplace_back(std::move(rule)); }

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## S

### `SecondaryIndexScanBuilder`

```
    // TODO: need an equivalent expression optimizer
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `SetText`

```
            ExplainLogicalPlan::Explain(explain_node->left_node().get(), texts_ptr);
            explain_node->SetText(texts_ptr);
        }
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `StatementType`

```

void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `select`

```
    // Expression folding should be done in logical planner before optimizer
    // Non-select plan, the root node won't be project.
    switch (state...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `shared_ptr`

```

void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `should`

```
void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in l...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `size`

```
    // Only work for select
    size_t rule_count = rules_.size();
    for (size_t idx = 0; idx < rule_count; ++idx) {
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `size_t`

```
    // Only work for select
    size_t rule_count = rules_.size();
    for (size_t idx = 0; idx < rule_count; ++idx) {
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `statement_type`

```

void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `std`

```
    // TODO: need an equivalent expression optimizer
    AddRule(std::make_unique<ApplyFastRoughFilter>()); // put it before SecondaryIndexScanBuilder...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `storage`

```
    AddRule(std::make_unique<ColumnRemapper>());
    if (query_context_ptr->storage()->result_cache_manager()) {
        AddRule(std::make_unique<Resu...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `string`

```
        if (explain_node->explain_type() == ExplainType::kOpt) {
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = st...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `switch`

```
    // Non-select plan, the root node won't be project.
    switch (statement_type) {
        case StatementType::kSelect:
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## T

### `TODO`

```
Optimizer::Optimizer(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
    // TODO: need an equivalent expression optimizer
 ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `texts_ptr`

```
        if (explain_node->explain_type() == ExplainType::kOpt) {
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = st...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `unique_ptr`

```

void Optimizer::AddRule(std::unique_ptr<OptimizerRule> rule) { rules_.emplace_back(std::move(rule)); }

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `unoptimized_plan`

```

void Optimizer::optimize(std::shared_ptr<LogicalNode> &unoptimized_plan, StatementType statement_type) {
    // Expression folding should be done in ...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `vector`

```
        if (explain_node->explain_type() == ExplainType::kOpt) {
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = st...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `void`

```

void Optimizer::AddRule(std::unique_ptr<OptimizerRule> rule) { rules_.emplace_back(std::move(rule)); }

```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `won`

```
    // Expression folding should be done in logical planner before optimizer
    // Non-select plan, the root node won't be project.
    switch (state...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `work`

```

    // Only work for select
    size_t rule_count = rules_.size();
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](optimizer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
