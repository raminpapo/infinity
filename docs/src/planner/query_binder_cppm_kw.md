# Keywords Index: query_binder.cppm

**Source:** `src/planner/query_binder.cppm`
**Total Keywords:** 169

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BaseTableRef`

```

    std::shared_ptr<BaseTableRef> GetTableRef(const std::string &db_name, const std::string &table_name, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BaseTableReference`

```
private:
    std::shared_ptr<TableRef> BuildFromClause(QueryContext *query_context, const BaseTableReference *from_table);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BindAliasProxy`

```
                      const SelectStatement &select,
                      const std::shared_ptr<BindAliasProxy> &bind_alias_proxy,
                  ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BindCompact`

```

    std::unique_ptr<BoundCompactStatement> BindCompact(const CompactStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BindContext`

```
public:
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(qu...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BindDelete`

```

    std::unique_ptr<BoundDeleteStatement> BindDelete(const DeleteStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BindInsert`

```

    std::unique_ptr<BoundInsertStatement> BindInsert(const InsertStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BindSelect`

```

    std::unique_ptr<BoundSelectStatement> BindSelect(const SelectStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BindUpdate`

```

    std::unique_ptr<BoundUpdateStatement> BindUpdate(const UpdateStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `Binding`

```

    void GenerateColumns(const std::shared_ptr<Binding> &binding, const std::string &table_name, std::vector<ParsedExpr *> &output_select_list);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BoundCompactStatement`

```

    std::unique_ptr<BoundCompactStatement> BindCompact(const CompactStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BoundDeleteStatement`

```

    std::unique_ptr<BoundDeleteStatement> BindDelete(const DeleteStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BoundInsertStatement`

```

    std::unique_ptr<BoundInsertStatement> BindInsert(const InsertStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BoundSelectStatement`

```

    std::unique_ptr<BoundSelectStatement> BindSelect(const SelectStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BoundUpdateStatement`

```

    std::unique_ptr<BoundUpdateStatement> BindUpdate(const UpdateStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildBaseTable`

```

    std::shared_ptr<BaseTableRef> BuildBaseTable(QueryContext *query_context, const TableReference *table_reference, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildCTE`

```

    std::shared_ptr<TableRef> BuildCTE(QueryContext *query_context, const std::string &name);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildCrossProduct`

```

    std::shared_ptr<TableRef> BuildCrossProduct(QueryContext *query_context, const CrossProductReference *cross_product);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildDummyTable`

```

    std::shared_ptr<TableRef> BuildDummyTable(QueryContext *query_context);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildFromClause`

```
private:
    std::shared_ptr<TableRef> BuildFromClause(QueryContext *query_context, const BaseTableReference *from_table);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildGroupBy`

```

    void BuildGroupBy(QueryContext *query_context,
                      const SelectStatement &select,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildHaving`

```

    void BuildHaving(QueryContext *query_context,
                     const SelectStatement &select,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildJoin`

```

    std::shared_ptr<TableRef> BuildJoin(QueryContext *query_context, const JoinReference *join_reference);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildLimit`

```

    void BuildLimit(QueryContext *query_context, const SelectStatement &statement, std::unique_ptr<BoundSelectStatement> &bound_statement) const;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildOrderBy`

```

    void BuildOrderBy(QueryContext *query_context, const SelectStatement &statement, std::unique_ptr<BoundSelectStatement> &bound_statement) const;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildSelectList`

```

    void BuildSelectList(QueryContext *query_context, std::unique_ptr<BoundSelectStatement> &select_statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildSubquery`

```

    std::shared_ptr<TableRef> BuildSubquery(QueryContext *query_context, const SubqueryReference *subquery_reference);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildTable`

```

    std::shared_ptr<TableRef> BuildTable(QueryContext *query_context, const TableReference *table_reference);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `BuildView`

```

    std::shared_ptr<TableRef> BuildView(QueryContext *query_context, const TableReference *from_table);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `base_table_ref`

```
import :table_ref;
import :base_table_ref;
import :binding;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `base_table_reference`

```
import table_reference;
import base_table_reference;
import subquery_reference;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bind_alias_proxy`

```
import :binding;
import :bind_alias_proxy;
import :bound_insert_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bind_context`

```
import :bound_select_statement;
import :bind_context;
import :table_ref;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bind_context_ptr`

```
public:
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(qu...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bind_context_ptr_`

```
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(query_cont...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `binding`

```
import :base_table_ref;
import :binding;
import :bind_alias_proxy;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bool`

```

    std::shared_ptr<BaseTableRef> GetTableRef(const std::string &db_name, const std::string &table_name, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bound_compact_statement`

```
import :bound_update_statement;
import :bound_compact_statement;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bound_delete_statement`

```
import :bound_insert_statement;
import :bound_delete_statement;
import :bound_update_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bound_insert_statement`

```
import :bind_alias_proxy;
import :bound_insert_statement;
import :bound_delete_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bound_select_statement`

```
import :query_context;
import :bound_select_statement;
import :bind_context;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bound_statement`

```

    void BuildOrderBy(QueryContext *query_context, const SelectStatement &statement, std::unique_ptr<BoundSelectStatement> &bound_statement) const;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `bound_update_statement`

```
import :bound_delete_statement;
import :bound_update_statement;
import :bound_compact_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `CheckKnnAndOrderBy`

```

    static void CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type);
};
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `CompactStatement`

```

    std::unique_ptr<BoundCompactStatement> BindCompact(const CompactStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `CrossProductReference`

```

    std::shared_ptr<TableRef> BuildCrossProduct(QueryContext *query_context, const CrossProductReference *cross_product);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `class`

```

export class QueryBinder {
public:
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `compact_statement`

```
import :bound_update_statement;
import :bound_compact_statement;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `const`

```

    std::unique_ptr<BoundSelectStatement> BindSelect(const SelectStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `cross_product`

```
import join_reference;
import cross_product_reference;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `cross_product_reference`

```
import join_reference;
import cross_product_reference;

```

[↑ Back to docs](query_binder_cppm_docs.md)


## D

### `DeleteStatement`

```

    std::unique_ptr<BoundDeleteStatement> BindDelete(const DeleteStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `db_name`

```

    std::shared_ptr<BaseTableRef> GetTableRef(const std::string &db_name, const std::string &table_name, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `delete_statement`

```
import :bound_insert_statement;
import :bound_delete_statement;
import :bound_update_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `distance_type`

```

    static void CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type);
};
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `explicit`

```
public:
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(qu...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `export`

```

export module infinity_core:query_binder;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## F

### `false`

```

    std::shared_ptr<BaseTableRef> GetTableRef(const std::string &db_name, const std::string &table_name, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `from_table`

```
private:
    std::shared_ptr<TableRef> BuildFromClause(QueryContext *query_context, const BaseTableReference *from_table);

```

[↑ Back to docs](query_binder_cppm_docs.md)


## G

### `GenerateColumns`

```

    void GenerateColumns(const std::shared_ptr<Binding> &binding, const std::string &table_name, std::vector<ParsedExpr *> &output_select_list);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `GetTableRef`

```

    std::shared_ptr<BaseTableRef> GetTableRef(const std::string &db_name, const std::string &table_name, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `InsertStatement`

```

    std::unique_ptr<BoundInsertStatement> BindInsert(const InsertStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `i64`

```

    void PruneOutput(QueryContext *query_context, i64 select_column_count, std::unique_ptr<BoundSelectStatement> &bound_statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `import`

```

import :logical_node;
import :query_context;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `infinity`

```

export module infinity_core:query_binder;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:query_binder;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `input_select_list`

```
    void UnfoldStarExpression(QueryContext *query_context,
                              const std::vector<ParsedExpr *> &input_select_list,
         ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `insert_statement`

```
import :bind_alias_proxy;
import :bound_insert_statement;
import :bound_delete_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)


## J

### `JoinReference`

```

    std::shared_ptr<TableRef> BuildJoin(QueryContext *query_context, const JoinReference *join_reference);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `join_reference`

```
import subquery_reference;
import join_reference;
import cross_product_reference;
```

[↑ Back to docs](query_binder_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `KnnDistanceType`

```

    static void CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type);
};
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `knn_expr`

```
import parsed_expr;
import knn_expr;
import table_reference;
```

[↑ Back to docs](query_binder_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `logical_node`

```

import :logical_node;
import :query_context;
```

[↑ Back to docs](query_binder_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `module`

```

export module infinity_core:query_binder;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `move`

```
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(query_cont...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## O

### `OrderType`

```

    static void CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type);
};
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `order_type`

```

    static void CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type);
};
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `output_select_list`

```
                              const std::vector<ParsedExpr *> &input_select_list,
                              std::vector<ParsedExpr *> &output_sele...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## P

### `ParsedExpr`

```
    void UnfoldStarExpression(QueryContext *query_context,
                              const std::vector<ParsedExpr *> &input_select_list,
         ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `PruneOutput`

```

    void PruneOutput(QueryContext *query_context, i64 select_column_count, std::unique_ptr<BoundSelectStatement> &bound_statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `PushOrderByToProject`

```

    void PushOrderByToProject(QueryContext *query_context, const SelectStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `parsed_expr`

```
import insert_statement;
import parsed_expr;
import knn_expr;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<TableRef> BuildFromClause(QueryContext *query_context, const BaseTableReference *from_table);
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `public`

```
export class QueryBinder {
public:
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
```

[↑ Back to docs](query_binder_cppm_docs.md)


## Q

### `QueryBinder`

```

export class QueryBinder {
public:
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `QueryContext`

```
public:
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(qu...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `query_binder`

```

export module infinity_core:query_binder;

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `query_context`

```
import :logical_node;
import :query_context;
import :bound_select_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `query_context_ptr_`

```
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(query_cont...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_binder_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `SelectStatement`

```

    std::unique_ptr<BoundSelectStatement> BindSelect(const SelectStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `SubqueryReference`

```

    std::shared_ptr<TableRef> BuildSubquery(QueryContext *query_context, const SubqueryReference *subquery_reference);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `select`

```
import :query_context;
import :bound_select_statement;
import :bind_context;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `select_column_count`

```

    void PruneOutput(QueryContext *query_context, i64 select_column_count, std::unique_ptr<BoundSelectStatement> &bound_statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `select_statement`

```
import :query_context;
import :bound_select_statement;
import :bind_context;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(qu...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `statement`

```
import :query_context;
import :bound_select_statement;
import :bind_context;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `static`

```

    static void CheckKnnAndOrderBy(KnnDistanceType distance_type, OrderType order_type);
};
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `std`

```
public:
    explicit QueryBinder(QueryContext *query_context, std::shared_ptr<BindContext> bind_context_ptr)
        : query_context_ptr_(std::move(qu...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `string`

```

    std::shared_ptr<BaseTableRef> GetTableRef(const std::string &db_name, const std::string &table_name, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `subquery_reference`

```
import base_table_reference;
import subquery_reference;
import join_reference;
```

[↑ Back to docs](query_binder_cppm_docs.md)


## T

### `TableRef`

```

    std::shared_ptr<BaseTableRef> GetTableRef(const std::string &db_name, const std::string &table_name, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `TableReference`

```
private:
    std::shared_ptr<TableRef> BuildFromClause(QueryContext *query_context, const BaseTableReference *from_table);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `table_name`

```

    std::shared_ptr<BaseTableRef> GetTableRef(const std::string &db_name, const std::string &table_name, bool update = false);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `table_ref`

```
import :bind_context;
import :table_ref;
import :base_table_ref;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `table_reference`

```
import knn_expr;
import table_reference;
import base_table_reference;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## U

### `UnfoldStarExpression`

```

    void UnfoldStarExpression(QueryContext *query_context,
                              const std::vector<ParsedExpr *> &input_select_list,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `UpdateStatement`

```

    std::unique_ptr<BoundUpdateStatement> BindUpdate(const UpdateStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<BoundSelectStatement> BindSelect(const SelectStatement &statement);

```

[↑ Back to docs](query_binder_cppm_docs.md)

### `update`

```
import :bound_delete_statement;
import :bound_update_statement;
import :bound_compact_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `update_statement`

```
import :bound_delete_statement;
import :bound_update_statement;
import :bound_compact_statement;
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `vector`

```
    void UnfoldStarExpression(QueryContext *query_context,
                              const std::vector<ParsedExpr *> &input_select_list,
         ...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `void`

```

    void UnfoldStarExpression(QueryContext *query_context,
                              const std::vector<ParsedExpr *> &input_select_list,
```

[↑ Back to docs](query_binder_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_binder_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_binder_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_binder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
