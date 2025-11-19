# Keywords Index: bind_context.cppm

**Source:** `src/planner/bind_context.cppm`
**Total Keywords:** 277

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddBindContext`

```
    // Merge input bind context into this bind context
    void AddBindContext(const std::shared_ptr<BindContext> &other_ptr);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddBinding`

```
private:
    void AddBinding(const std::shared_ptr<Binding> &binding);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddCTEBinding`

```

    void AddCTEBinding(const std::string &name,
                       u64 table_index,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddCorrelatedColumnExpr`

```

    void AddCorrelatedColumnExpr(const std::shared_ptr<ColumnExpression> &correlated_column);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddLeftChild`

```
public:
    void AddLeftChild(const std::shared_ptr<BindContext> &left_child);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddRightChild`

```

    void AddRightChild(const std::shared_ptr<BindContext> &right_child);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddSubqueryBinding`

```

    void AddSubqueryBinding(const std::string &name,
                            u64 table_index,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddTableBinding`

```

    void AddTableBinding(const std::string &name,
                         u64 table_index,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `AddViewBinding`

```

    void AddViewBinding(const std::string &name,
                        u64 table_index,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `aggregate`

```
    std::unordered_map<i64, i64> select_index_to_group_by_index_;  // select index -> group by index
    std::unordered_map<i64, i64> select_index_to_...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `aggregate_by_name_`

```
    std::vector<std::shared_ptr<BaseExpression>> aggregate_exprs_;
    //    std::unordered_map<std::string, std::shared_ptr<BaseExpression>> aggregat...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `aggregate_exprs_`

```
    std::string aggregate_table_name_{};
    std::vector<std::shared_ptr<BaseExpression>> aggregate_exprs_;
    //    std::unordered_map<std::string, ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `aggregate_index_by_name_`

```
    //    std::unordered_map<std::string, std::shared_ptr<BaseExpression>> aggregate_by_name_;
    std::unordered_map<std::string, i64> aggregate_inde...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `aggregate_table_index_`

```
    // Bound aggregate function expr
    u64 aggregate_table_index_{0};
    std::string aggregate_table_name_{};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `aggregate_table_name_`

```
    u64 aggregate_table_index_{0};
    std::string aggregate_table_name_{};
    std::vector<std::shared_ptr<BaseExpression>> aggregate_exprs_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `alias`

```
export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `alias_`

```
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::string> masked_name_set)
        : alias_(std::...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `alias_name`

```
    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sele...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `all`

```

    // Binding, all bindings include subquery, cte, view, table ...
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `allow_distance`

```

    bool allow_distance = false;
    bool allow_similarity = false;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `allow_score`

```
    bool allow_similarity = false;
    bool allow_score = false;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `allow_similarity`

```
    bool allow_distance = false;
    bool allow_similarity = false;
    bool allow_score = false;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `BaseExpression`

```
    //    std::vector<std::string> group_names_;
    std::vector<std::shared_ptr<BaseExpression>> group_exprs_;
    //    std::unordered_map<std::stri...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Below`

```
public:
    // !!! TODO: Below need to be refactored !!!

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `BindContext`

```

export class BindContext {
public:
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Binder`

```
struct BlockIndex;
export class ExpressionBinder;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Binding`

```
    explicit BindContext(const std::shared_ptr<BindContext> &parent) : parent_(parent.get()) {
        binding_context_id_ = GenerateBindingContextInd...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `BlockIndex`

```

struct BlockIndex;
export class ExpressionBinder;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Bound`

```

    // Bound expr in group by list
    u64 group_by_table_index_{0};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `BoundCTE`

```

    void BoundCTE(const std::shared_ptr<CommonTableExpressionInfo> &cte) { bound_cte_set_.insert(cte); }

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `BoundSearch`

```

    void BoundSearch(ParsedExpr *expr);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `BoundTable`

```

    void BoundTable(const std::string &table_name) { bound_table_set_.insert(table_name); }

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `BoundView`

```

    void BoundView(const std::string &view_name) { bound_view_set_.insert(view_name); }

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `base`

```
import :binding;
import :base_expression;
import :meta_info;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `base_expression`

```
import :binding;
import :base_expression;
import :meta_info;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `behavior`

```
public:
    // Binder, different binder have different expression build behavior.
    std::shared_ptr<ExpressionBinder> expression_binder_{nullptr};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `bind`

```

export module infinity_core:bind_context;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `bind_context`

```

export module infinity_core:bind_context;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `binder`

```
public:
    // Binder, different binder have different expression build behavior.
    std::shared_ptr<ExpressionBinder> expression_binder_{nullptr};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `binding`

```

import :column_binding;
import :infinity_exception;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `binding_by_name_`

```
    // Binding, all bindings include subquery, cte, view, table ...
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
  ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `binding_context_id_`

```
    explicit BindContext(const std::shared_ptr<BindContext> &parent) : parent_(parent.get()) {
        binding_context_id_ = GenerateBindingContextInd...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `binding_name`

```
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
    std::unordered_map<std::string, std::vector<std::string>> binding_...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `binding_names_by_column_`

```
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
    std::unordered_map<std::string, std::vector<std::string>> binding_...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `bindings`

```

    // Binding, all bindings include subquery, cte, view, table ...
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `block_index`

```
                         std::shared_ptr<std::vector<std::string>> column_names,
                         std::shared_ptr<BlockIndex> block_index);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `bool`

```

    bool single_row = false;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `bound_cte_set_`

```
    // Bound CTE
    std::unordered_set<std::shared_ptr<CommonTableExpressionInfo>> bound_cte_set_{};

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `bound_subquery_set_`

```
    // Bound subquery (TODO: How to get the subquery name?)
    std::unordered_set<std::string> bound_subquery_set_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `bound_table_set_`

```
    // Bound Table (base table)
    std::unordered_set<std::string> bound_table_set_{};

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `bound_view_set_`

```
    // Bound View
    std::unordered_set<std::string> bound_view_set_{};

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `build`

```
public:
    // Binder, different binder have different expression build behavior.
    std::shared_ptr<ExpressionBinder> expression_binder_{nullptr};
```

[↑ Back to docs](bind_context_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `CTE`

```

    // CTE from CTE alias -> CTE statement
    std::unordered_map<std::string, std::shared_ptr<CommonTableExpressionInfo>> CTE_map_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `CTE_map_`

```
    // CTE from CTE alias -> CTE statement
    std::unordered_map<std::string, std::shared_ptr<CommonTableExpressionInfo>> CTE_map_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `ColumnBinding`

```
    std::vector<std::shared_ptr<ColumnExpression>> correlated_column_exprs_;
    std::unordered_map<ColumnBinding, size_t> correlated_column_map_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `ColumnExpression`

```
    // Bound correlated column
    std::vector<std::shared_ptr<ColumnExpression>> correlated_column_exprs_;
    std::unordered_map<ColumnBinding, size...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `ColumnIdentifier`

```

    std::shared_ptr<ColumnExpression> ResolveColumnId(const ColumnIdentifier &column_identifier, i64 depth);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `CommonTableExpressionInfo`

```

export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::stri...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `child`

```

    // Left and right child bind context
    std::shared_ptr<BindContext> left_child_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `class`

```
struct BlockIndex;
export class ExpressionBinder;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `column`

```

import :column_binding;
import :infinity_exception;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `column_binding`

```

import :column_binding;
import :infinity_exception;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `column_expression`

```
import :infinity_exception;
import :column_expression;
import :column_identifier;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `column_identifier`

```
import :column_expression;
import :column_identifier;
import :binding;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `column_names`

```
                            std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types,
                            std::shared_ptr<std::vec...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `column_types`

```
                            u64 table_index,
                            std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types,
       ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `const`

```
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_shared<BindContext>(parent)...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `context`

```

export module infinity_core:bind_context;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `correlated`

```

    // Bound correlated column
    std::vector<std::shared_ptr<ColumnExpression>> correlated_column_exprs_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `correlated_column`

```
    // Bound correlated column
    std::vector<std::shared_ptr<ColumnExpression>> correlated_column_exprs_;
    std::unordered_map<ColumnBinding, size...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `correlated_column_exprs_`

```
    // Bound correlated column
    std::vector<std::shared_ptr<ColumnExpression>> correlated_column_exprs_;
    std::unordered_map<ColumnBinding, size...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `correlated_column_map_`

```
    std::vector<std::shared_ptr<ColumnExpression>> correlated_column_exprs_;
    std::unordered_map<ColumnBinding, size_t> correlated_column_map_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `cte`

```

    // Binding, all bindings include subquery, cte, view, table ...
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
```

[↑ Back to docs](bind_context_cppm_docs.md)


## D

### `DataType`

```
                            u64 table_index,
                            std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types,
       ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Destroy`

```

    void Destroy();

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `data_type`

```
import search_expr;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `depth`

```

    std::shared_ptr<ColumnExpression> ResolveColumnId(const ColumnIdentifier &column_identifier, i64 depth);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `different`

```
public:
    // Binder, different binder have different expression build behavior.
    std::shared_ptr<ExpressionBinder> expression_binder_{nullptr};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bind_context_cppm_docs.md)


## E

### `ExpressionBinder`

```
struct BlockIndex;
export class ExpressionBinder;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `empty`

```

    inline bool HasCorrelatedColumn() const { return !correlated_column_exprs_.empty(); }

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("BindContext");
#endif
    }
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `explicit`

```
public:
    explicit BindContext(const std::shared_ptr<BindContext> &parent) : parent_(parent.get()) {
        binding_context_id_ = GenerateBindingCo...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `export`

```

export module infinity_core:bind_context;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `expression`

```
import :infinity_exception;
import :column_expression;
import :column_identifier;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `expression_binder_`

```
    // Binder, different binder have different expression build behavior.
    std::shared_ptr<ExpressionBinder> expression_binder_{nullptr};
};
```

[↑ Back to docs](bind_context_cppm_docs.md)


## F

### `Following`

```

    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sel...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `false`

```

    bool single_row = false;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `free`

```
    // Select list
    std::vector<ParsedExpr *> select_expression_; // ParsedExpr won't be free here.

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `from`

```

    // CTE from CTE alias -> CTE statement
    std::unordered_map<std::string, std::shared_ptr<CommonTableExpressionInfo>> CTE_map_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `function`

```

    // Bound aggregate function expr
    u64 aggregate_table_index_{0};
```

[↑ Back to docs](bind_context_cppm_docs.md)


## G

### `GenerateBindingContextIndex`

```
    explicit BindContext(const std::shared_ptr<BindContext> &parent) : parent_(parent.get()) {
        binding_context_id_ = GenerateBindingContextInd...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `GenerateTableIndex`

```

    u64 GenerateTableIndex();

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `GetBindingFromCurrentOrParentByName`

```

    const Binding *GetBindingFromCurrentOrParentByName(const std::string &binding_name) const;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `GetCTE`

```

    [[nodiscard]] std::shared_ptr<CommonTableExpressionInfo> GetCTE(const std::string &name) const;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `GetNewLogicalNodeId`

```

    u64 GetNewLogicalNodeId();

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BindContext");
#endif
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `get`

```
public:
    explicit BindContext(const std::shared_ptr<BindContext> &parent) : parent_(parent.get()) {
        binding_context_id_ = GenerateBindingCo...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `global_resource_usage`

```
import data_type;
import global_resource_usage;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `group`

```

    std::unordered_map<i64, i64> select_index_to_group_by_index_;  // select index -> group by index
    std::unordered_map<i64, i64> select_index_to...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `group_by_name_`

```
    std::vector<std::shared_ptr<BaseExpression>> group_exprs_;
    //    std::unordered_map<std::string, std::shared_ptr<BaseExpression>> group_by_nam...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `group_by_table_index_`

```
    // Bound expr in group by list
    u64 group_by_table_index_{0};
    std::string group_by_table_name_{};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `group_by_table_name_`

```
    u64 group_by_table_index_{0};
    std::string group_by_table_name_{};
    //    std::vector<std::string> group_names_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `group_exprs_`

```
    //    std::vector<std::string> group_names_;
    std::vector<std::shared_ptr<BaseExpression>> group_exprs_;
    //    std::unordered_map<std::stri...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `group_index_by_name_`

```
    //    std::unordered_map<std::string, std::shared_ptr<BaseExpression>> group_by_name_;
    std::unordered_map<std::string, i64> group_index_by_nam...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `group_names_`

```
    std::string group_by_table_name_{};
    //    std::vector<std::string> group_names_;
    std::vector<std::shared_ptr<BaseExpression>> group_exprs_...
```

[↑ Back to docs](bind_context_cppm_docs.md)


## H

### `HasCorrelatedColumn`

```

    inline bool HasCorrelatedColumn() const { return !correlated_column_exprs_.empty(); }

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `How`

```

    // Bound subquery (TODO: How to get the subquery name?)
    std::unordered_set<std::string> bound_subquery_set_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `has`

```
    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sele...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `have`

```
public:
    // Binder, different binder have different expression build behavior.
    std::shared_ptr<ExpressionBinder> expression_binder_{nullptr};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `here`

```
    // Select list
    std::vector<ParsedExpr *> select_expression_; // ParsedExpr won't be free here.

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        binding_context_id_ = GenerateBindingContextIndex();
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BindContext");
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BindContext");
#endif
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `IsCTEBound`

```

    [[nodiscard]] bool IsCTEBound(const std::shared_ptr<CommonTableExpressionInfo> &cte) const;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `IsTableBound`

```

    [[nodiscard]] bool IsTableBound(const std::string &table_name) const;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `IsViewBound`

```

    [[nodiscard]] bool IsViewBound(const std::string &view_name) const;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `i64`

```
    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sele...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `ifdef`

```
        binding_context_id_ = GenerateBindingContextIndex();
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BindContext");
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `import`

```

import :column_binding;
import :infinity_exception;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `include`

```

    // Binding, all bindings include subquery, cte, view, table ...
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `index`

```
    std::vector<std::string> table_names_;
    std::unordered_map<std::string, u64> table_name2table_index_;
    std::unordered_map<u64, std::string> ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `infinity`

```

export module infinity_core:bind_context;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bind_context;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `infinity_exception`

```
import :column_binding;
import :infinity_exception;
import :column_expression;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `initialized`

```

    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sel...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `inline`

```
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_shared<BindContext>(parent)...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `input`

```

    // Merge input bind context into this bind context
    void AddBindContext(const std::shared_ptr<BindContext> &other_ptr);
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `insert`

```

    void BoundCTE(const std::shared_ptr<CommonTableExpressionInfo> &cte) { bound_cte_set_.insert(cte); }

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `internal_types`

```

import internal_types;
import select_statement;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `into`

```

    // Merge input bind context into this bind context
    void AddBindContext(const std::shared_ptr<BindContext> &other_ptr);
```

[↑ Back to docs](bind_context_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `knn_table_index_`

```

    u64 knn_table_index_{};

```

[↑ Back to docs](bind_context_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Left`

```

    // Left and right child bind context
    std::shared_ptr<BindContext> left_child_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `left_child`

```
    // Left and right child bind context
    std::shared_ptr<BindContext> left_child_;
    std::shared_ptr<BindContext> right_child_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `left_child_`

```
    // Left and right child bind context
    std::shared_ptr<BindContext> left_child_;
    std::shared_ptr<BindContext> right_child_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `list`

```

    // Select list
    std::vector<ParsedExpr *> select_expression_; // ParsedExpr won't be free here.
```

[↑ Back to docs](bind_context_cppm_docs.md)


## M

### `Make`

```
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_shared<BindContext>(parent)...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Merge`

```

    // Merge input bind context into this bind context
    void AddBindContext(const std::shared_ptr<BindContext> &other_ptr);
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `make_shared`

```
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_shared<BindContext>(parent)...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `masked_name_set`

```
export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `masked_name_set_`

```
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::string> masked_name_set)
        : alias_(std::...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `meta_info`

```
import :base_expression;
import :meta_info;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `module`

```

export module infinity_core:bind_context;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `move`

```
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::string> masked_name_set)
        : alias_(std::...
```

[↑ Back to docs](bind_context_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `need`

```
public:
    // !!! TODO: Below need to be refactored !!!

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `next_bind_context_index_`

```
    size_t next_logical_node_id_{1};
    size_t next_bind_context_index_{1};
    size_t next_table_index_{1};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `next_logical_node_id_`

```
private:
    size_t next_logical_node_id_{1};
    size_t next_bind_context_index_{1};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `next_table_index_`

```
    size_t next_bind_context_index_{1};
    size_t next_table_index_{1};

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::shared_ptr<CommonTableExpressionInfo> GetCTE(const std::string &name) const;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `nullptr`

```
    // Parent bind context
    BindContext *parent_{nullptr};

```

[↑ Back to docs](bind_context_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `other_ptr`

```
    // Merge input bind context into this bind context
    void AddBindContext(const std::shared_ptr<BindContext> &other_ptr);

```

[↑ Back to docs](bind_context_cppm_docs.md)


## P

### `Parent`

```

    // Parent bind context
    BindContext *parent_{nullptr};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `ParsedExpr`

```
    // Select list
    std::vector<ParsedExpr *> select_expression_; // ParsedExpr won't be free here.

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `parent`

```
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_shared<BindContext>(parent)...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `parent_`

```
public:
    explicit BindContext(const std::shared_ptr<BindContext> &parent) : parent_(parent.get()) {
        binding_context_id_ = GenerateBindingCo...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `parsed_expr`

```
import select_statement;
import parsed_expr;
import search_expr;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `private`

```

private:
    void AddBinding(const std::shared_ptr<Binding> &binding);
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `project_by_name_`

```
    //    std::vector<std::string> project_names_;
    //    std::unordered_map<std::string, std::shared_ptr<BaseExpression>> project_by_name_;
    u6...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `project_exprs_`

```
    std::string project_table_name_{};
    std::vector<std::shared_ptr<BaseExpression>> project_exprs_;
    std::unordered_map<std::string, i64> proje...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `project_index_by_name_`

```
    std::vector<std::shared_ptr<BaseExpression>> project_exprs_;
    std::unordered_map<std::string, i64> project_index_by_name_;
    //    std::vecto...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `project_names_`

```
    std::unordered_map<std::string, i64> project_index_by_name_;
    //    std::vector<std::string> project_names_;
    //    std::unordered_map<std::...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `project_table_index_`

```
    // Bound expr in select list
    u64 project_table_index_{0};
    std::string project_table_name_{};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `project_table_name_`

```
    u64 project_table_index_{0};
    std::string project_table_name_{};
    std::vector<std::shared_ptr<BaseExpression>> project_exprs_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `public`

```
export class BindContext {
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_...
```

[↑ Back to docs](bind_context_cppm_docs.md)


## R

### `ResolveColumnId`

```

    std::shared_ptr<ColumnExpression> ResolveColumnId(const ColumnIdentifier &column_identifier, i64 depth);

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `refactored`

```
public:
    // !!! TODO: Below need to be refactored !!!

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `result_index_`

```
    //    std::unordered_map<std::string, std::shared_ptr<BaseExpression>> project_by_name_;
    u64 result_index_{0};

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `return`

```
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_shared<BindContext>(parent)...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `right_child`

```
    std::shared_ptr<BindContext> left_child_;
    std::shared_ptr<BindContext> right_child_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `right_child_`

```
    std::shared_ptr<BindContext> left_child_;
    std::shared_ptr<BindContext> right_child_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bind_context_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Select`

```
export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `SelectStatement`

```
export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Some`

```
    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sele...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `search_expr`

```
import parsed_expr;
import search_expr;
import data_type;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select`

```
import internal_types;
import select_statement;
import parsed_expr;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select_alias2index_`

```
    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sele...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select_expr_name2index_`

```
    std::unordered_map<std::string, i64> select_alias2index_;     // Some select expr has alias, alias_name -> index
    std::unordered_map<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select_expression_`

```
    // Select list
    std::vector<ParsedExpr *> select_expression_; // ParsedExpr won't be free here.

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select_index_to_aggregate_index_`

```
    std::unordered_map<i64, i64> select_index_to_group_by_index_;  // select index -> group by index
    std::unordered_map<i64, i64> select_index_to_...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select_index_to_group_by_index_`

```

    std::unordered_map<i64, i64> select_index_to_group_by_index_;  // select index -> group by index
    std::unordered_map<i64, i64> select_index_to...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select_statement`

```
import internal_types;
import select_statement;
import parsed_expr;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select_statement_`

```
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::string> masked_name_set)
        : alias_(std::...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `select_stmt`

```
export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `sequence`

```

    // An sequence id
    u64 binding_context_id_{0};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `shared_ptr`

```
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_shared<BindContext>(parent)...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `single_row`

```

    bool single_row = false;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `size_t`

```
    std::vector<std::shared_ptr<ColumnExpression>> correlated_column_exprs_;
    std::unordered_map<ColumnBinding, size_t> correlated_column_map_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `statement`

```
import internal_types;
import select_statement;
import parsed_expr;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `static`

```
public:
    static inline std::shared_ptr<BindContext> Make(const std::shared_ptr<BindContext> &parent) { return std::make_shared<BindContext>(parent)...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `std`

```
export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `step`

```

    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sel...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `string`

```
export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `struct`

```

struct BlockIndex;
export class ExpressionBinder;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `subquery`

```

    // Binding, all bindings include subquery, cte, view, table ...
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
```

[↑ Back to docs](bind_context_cppm_docs.md)


## T

### `TODO`

```

    // Bound subquery (TODO: How to get the subquery name?)
    std::unordered_set<std::string> bound_subquery_set_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `Table`

```

export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::stri...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `TableInfo`

```
                         u64 table_index,
                         std::shared_ptr<TableInfo> table_info,
                         std::shared_ptr<std...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `table`

```

    // Binding, all bindings include subquery, cte, view, table ...
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `table_index`

```
    std::vector<std::string> table_names_;
    std::unordered_map<std::string, u64> table_name2table_index_;
    std::unordered_map<u64, std::string> ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `table_info`

```
                         u64 table_index,
                         std::shared_ptr<TableInfo> table_info,
                         std::shared_ptr<std...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `table_name`

```
    // Binding Table
    std::vector<std::string> table_names_;
    std::unordered_map<std::string, u64> table_name2table_index_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `table_name2table_index_`

```
    std::vector<std::string> table_names_;
    std::unordered_map<std::string, u64> table_name2table_index_;
    std::unordered_map<u64, std::string> ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `table_names_`

```
    // Binding Table
    std::vector<std::string> table_names_;
    std::unordered_map<std::string, u64> table_name2table_index_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `table_table_index2table_name_`

```
    std::unordered_map<std::string, u64> table_name2table_index_;
    std::unordered_map<u64, std::string> table_table_index2table_name_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `u64`

```
    std::vector<std::string> table_names_;
    std::unordered_map<std::string, u64> table_name2table_index_;
    std::unordered_map<u64, std::string> ...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `unnest_exprs_`

```
    std::string unnest_table_name_{};
    std::vector<std::shared_ptr<BaseExpression>> unnest_exprs_;
    std::unordered_map<std::string, i64> unnest_...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `unnest_index_by_name_`

```
    std::vector<std::shared_ptr<BaseExpression>> unnest_exprs_;
    std::unordered_map<std::string, i64> unnest_index_by_name_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `unnest_table_index_`

```

    u64 unnest_table_index_{0};
    std::string unnest_table_name_{};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `unnest_table_name_`

```
    u64 unnest_table_index_{0};
    std::string unnest_table_name_{};
    std::vector<std::shared_ptr<BaseExpression>> unnest_exprs_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `unordered_map`

```
    // CTE from CTE alias -> CTE statement
    std::unordered_map<std::string, std::shared_ptr<CommonTableExpressionInfo>> CTE_map_;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `unordered_set`

```
export struct CommonTableExpressionInfo {
    CommonTableExpressionInfo(std::string alias, SelectStatement *select_stmt, std::unordered_set<std::strin...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `View`

```

    // Bound View
    std::unordered_set<std::string> bound_view_set_{};
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `vector`

```
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
    std::unordered_map<std::string, std::vector<std::string>> binding_...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `view`

```

    // Binding, all bindings include subquery, cte, view, table ...
    std::unordered_map<std::string, std::shared_ptr<Binding>> binding_by_name_;
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `view_name`

```

    [[nodiscard]] bool IsViewBound(const std::string &view_name) const;

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `virtual`

```

    virtual ~BindContext();

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `void`

```

    void Destroy();

```

[↑ Back to docs](bind_context_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `will`

```

    // Following will be initialized at step 5 of bind select statement
    std::unordered_map<std::string, i64> select_alias2index_;     // Some sel...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `won`

```
    // Select list
    std::vector<ParsedExpr *> select_expression_; // ParsedExpr won't be free here.

```

[↑ Back to docs](bind_context_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bind_context_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bind_context_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bind_context_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
