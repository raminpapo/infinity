# Keywords Index: expression_binder_impl.cpp

**Source:** `src/planner/expression_binder_impl.cpp`
**Total Keywords:** 500

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AddCaseCheck`

```
            std::shared_ptr<BaseExpression> then_expr_ptr = BuildExpression(*(when_then_expr->then_), bind_context_ptr, depth, false);
            cas...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AddCastToType`

```
                std::string name = arguments[idx]->Name();
                arguments[idx] = CastExpression::AddCastToType(arguments[idx], scalar_funct...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AddCorrelatedColumnExpr`

```
        LOG_TRACE(fmt::format("Has correlated expr {}", column_expr->column_name()));
        bind_context_ptr->AddCorrelatedColumnExpr(column_expr);
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AddElseExpr`

```
    }
    case_expression_ptr->AddElseExpr(else_expr_ptr);

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AggregateExpression`

```
            AggregateFunction aggregate_function = aggregate_function_set_ptr->GetMostMatchFunction(arguments[0]);
            auto aggregate_function...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AggregateFunction`

```
        case FunctionType::kAggregate: {
            // std::shared_ptr<AggregateFunctionSet> aggregate_function_set_ptr
            auto aggregate_fu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AggregateFunctionSet`

```
        case FunctionType::kAggregate: {
            // std::shared_ptr<AggregateFunctionSet> aggregate_function_set_ptr
            auto aggregate_fu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Any`

```
        }
        case SubqueryType::kAny: {
            UnrecoverableError("Not implement: Any");
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AppendToTensorArray`

```
                            embedding_data.reset(reinterpret_cast<double *>(embedding_data_ptr));
                            value.AppendToTensorArra...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `AppendValue`

```
                    element_column_vector->Initialize(ColumnVectorType::kFlat, DEFAULT_VECTOR_SIZE);
                    element_column_vector->Append...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Array`

```
        }
        case LiteralType::kIntegerArray: {
            Value value = Value::MakeEmbedding(expr.long_array_);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ArrayInfo`

```
            }
            Value value = Value::MakeArray(std::move(element_values), ArrayInfo::Make(std::move(common_element_type)));
            retu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `accept`

```
        case EmbeddingDataType::kElemBit: {
            // accept all query embedding types
            return query_embedding_type != EmbeddingDataTy...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `actual`

```

        // Create a placeholder embedding - the actual embedding will be computed at execution time
        EmbeddingT query_embedding(static_cast<ch...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `add`

```
                // check if the argument types are matched to the scalar function parameter types
                // if not match, add the cast functi...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `adjust`

```

            // Special handling for FDE function - adjust return type based on target dimension parameter
            if (scalar_function.name() == "...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `aggregate_expression`

```
import :base_expression;
import :aggregate_expression;
import :column_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `aggregate_function`

```
import :function;
import :aggregate_function;
import :aggregate_function_set;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `aggregate_function_ptr`

```
            AggregateFunction aggregate_function = aggregate_function_set_ptr->GetMostMatchFunction(arguments[0]);
            auto aggregate_function...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `aggregate_function_set`

```
import :aggregate_function;
import :aggregate_function_set;
import :column_identifier;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `aggregate_function_set_ptr`

```
        case FunctionType::kAggregate: {
            // std::shared_ptr<AggregateFunctionSet> aggregate_function_set_ptr
            auto aggregate_fu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `alias`

```

    if (!expr.alias_.empty()) {
        result->alias_ = expr.alias_;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `alias_`

```

    if (!expr.alias_.empty()) {
        result->alias_ = expr.alias_;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `all`

```
std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call impl...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `allow_distance`

```
            case SpecialType::kDistance: {
                if (!bind_context_ptr->allow_distance) {
                    RecoverableError(Status::Synta...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `allow_score`

```
            case SpecialType::kScore: {
                if (!bind_context_ptr->allow_score) {
                    RecoverableError(Status::SyntaxError...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `allow_similarity`

```
            case SpecialType::kSimilarity: {
                if (!bind_context_ptr->allow_similarity) {
                    RecoverableError(Status::S...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `allowed`

```
                    RecoverableError(Status::SyntaxError(
                        "DISTANCE() / DISTANCE_FACTORS() needs to be allowed only when there...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `alpha`

```
                for (auto &param : match_sparse.opt_params_) {
                    if (param->param_name_ != "alpha" and param->param_name_ != "beta" ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `already`

```
                        if (have_double) {
                            // skip the check if already have double
                            continue;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `also`

```
        case EmbeddingDataType::kElemBFloat16: {
            // expect query embedding to be also float type
            switch (query_embedding_type)...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `and_func`

```

    std::string and_func = "and";
    std::vector<std::shared_ptr<BaseExpression>> arguments;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `arg_expr`

```
        arguments.reserve(expr.arguments_->size());
        for (const auto *arg_expr : *expr.arguments_) {
            // The argument expression isn...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `argument`

```
        std::string left_func = ">";
        std::vector<std::shared_ptr<BaseExpression>> arguments;
        arguments.reserve(2);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `argument_column_vector`

```

        std::shared_ptr<ColumnVector> argument_column_vector = std::make_shared<ColumnVector>(arguments_type);
        argument_column_vector->Initia...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `argument_count`

```

    size_t argument_count = expr.arguments_->size();
    std::vector<std::shared_ptr<BaseExpression>> arguments;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `arguments`

```
        std::string left_func = ">";
        std::vector<std::shared_ptr<BaseExpression>> arguments;
        arguments.reserve(2);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `arguments_`

```
    if (function_set_ptr->name() == "COUNT") {
        if (!expr.arguments_ || expr.arguments_->empty()) {
            RecoverableError(Status::Syntax...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `arguments_type`

```
    // in operator, all data type shouhld be the same
    std::shared_ptr<DataType> arguments_type = nullptr;

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `array`

```
import sparse_info;
import array_info;
import parsed_expr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `array_info`

```
import sparse_info;
import array_info;
import parsed_expr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `auto`

```
        case ParsedExprType::kFunction: {
            auto &func_expr = static_cast<const FunctionExpr &>(expr);
            if (IsUnnestedFunction(fu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BetweenExpr`

```
        case ParsedExprType::kBetween: {
            return BuildBetweenExpr(static_cast<const BetweenExpr &>(expr), bind_context_ptr, depth, root);
 ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BigIntT`

```
                    if (target_dim_value.type().type() == LogicalType::kBigInt) {
                        i32 target_dimension = static_cast<i32>(targ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Bind`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BindContext`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BindSelect`

```
            QueryBinder query_binder(this->query_context_, subquery_binding_context_ptr);
            std::unique_ptr<BoundSelectStatement> bound_stat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BoundCastFunc`

```
                    // cast
                    BoundCastFunc cast = CastFunction::GetBoundFunc(element.type(), common_element_type);
                ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BoundSelectStatement`

```
            QueryBinder query_binder(this->query_context_, subquery_binding_context_ptr);
            std::unique_ptr<BoundSelectStatement> bound_stat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildBetweenExpr`

```
        case ParsedExprType::kBetween: {
            return BuildBetweenExpr(static_cast<const BetweenExpr &>(expr), bind_context_ptr, depth, root);
 ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildCaseExpr`

```
        case ParsedExprType::kCase: {
            return BuildCaseExpr(static_cast<const CaseExpr &>(expr), bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildCastExpr`

```
            // cast function expression
            return BuildCastExpr(static_cast<const CastExpr &>(expr), bind_context_ptr, depth, root);
        ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildColExpr`

```
        case ParsedExprType::kColumn: {
            return BuildColExpr(static_cast<const ColumnExpr &>(expr), bind_context_ptr, depth, root);
       ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildExpression`

```
std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call impl...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildFilterFulltextExpression`

```
            case SpecialType::kFilterFullText: {
                return FilterFulltextExpression::BuildFilterFulltextExpression(expr);
            }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildFuncExpr`

```
            }
            return BuildFuncExpr(func_expr, bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildInExpr`

```
        case ParsedExprType::kIn: {
            return BuildInExpr(static_cast<const InExpr &>(expr), bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildKnnExpr`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildKnnExpr(const KnnExpr &parsed_knn_expr, BindContext *bind_context_ptr, i64 depth, bool) {
    ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildMatchSparseExpr`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildMatchSparseExpr(MatchSparseExpr &&expr, BindContext *bind_context_ptr, i64 depth, bool root) {...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildMatchTensorExpr`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildMatchTensorExpr(const MatchTensorExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildMatchTextExpr`

```
        case ParsedExprType::kMatch: {
            return BuildMatchTextExpr(static_cast<const MatchExpr &>(expr), bind_context_ptr, depth, root);
   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildSearchExpr`

```
        case ParsedExprType::kSearch: {
            return BuildSearchExpr(static_cast<const SearchExpr &>(expr), bind_context_ptr, depth, root);
    ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildSearchSubExprOptionalFilter`

```

auto BuildSearchSubExprOptionalFilter(ExpressionBinder *src_this, const ParsedExpr *filter_expr, BindContext *bind_context_ptr, const i64 depth) {
  ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildSubquery`

```
            const SubqueryExpr &sub_expr = static_cast<const SubqueryExpr &>(expr);
            return BuildSubquery(sub_expr, bind_context_ptr, sub_e...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildUnnestExpr`

```
            if (IsUnnestedFunction(func_expr.func_name_)) {
                return BuildUnnestExpr(func_expr, bind_context_ptr, depth, root);
        ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `BuildValueExpr`

```
        case ParsedExprType::kConstant: {
            return BuildValueExpr(static_cast<const ConstantExpr &>(expr), bind_context_ptr, depth, root);
 ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `base_expression`

```
import :value;
import :base_expression;
import :aggregate_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `based`

```

            // Special handling for FDE function - adjust return type based on target dimension parameter
            if (scalar_function.name() == "...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `basic`

```
template <typename T>
char *GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const u32 tensor_column_basic_embedding_dim, u32 &query_total_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `basic_embedding_dim`

```
template <typename T>
char *GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const u32 tensor_column_basic_embedding_dim, u32 &query_total_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `basic_u8_dim`

```
    auto output_data = std::make_unique<u8[]>(query_total_dimension / 8);
    const u32 basic_u8_dim = tensor_column_basic_embedding_dim / 8;
    for ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `beta`

```
                for (auto &param : match_sparse.opt_params_) {
                    if (param->param_name_ != "alpha" and param->param_name_ != "beta" ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `between`

```
import cast_expr;
import between_expr;
import subquery_expr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `between_expr`

```
import cast_expr;
import between_expr;
import subquery_expr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bind`

```

module infinity_core:expression_binder.impl;

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bind_context`

```
import :infinity_exception;
import :bind_context;
import :value;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bind_context_ptr`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `binding_by_name_`

```
                    std::string &table_name = bind_context_ptr->table_names_[0];
                    TableInfo *table_info = bind_context_ptr->binding...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bool`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bool_value_`

```
        case LiteralType::kBoolean: {
            Value value = Value::MakeBool(expr.bool_value_);
            return std::make_shared<ValueExpression...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `boolean`

```
                                         const BaseExpression *original_filter = nullptr) {
    // expect the optional filter to be a boolean expressi...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound`

```
import :query_binder;
import :bound_select_statement;
import :function_set;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_argument_expr`

```
        }
        auto bound_argument_expr = BuildExpression(*expr.arguments_->at(idx), bind_context_ptr, depth, false);

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_cast_func`

```
import :cast_function;
import :bound_cast_func;
import :status;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_func_expr`

```
        // Bind the function expression and add it to arguments
        auto bound_func_expr = Bind(*parsed_knn_expr.query_embedding_expr_, bind_conte...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_knn_expr`

```

        std::shared_ptr<KnnExpression> bound_knn_expr = std::make_shared<KnnExpression>(embedding_data_type,
                                        ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_left_expr`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildInExpr(const InExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    auto bound_lef...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_match_sparse_expr`

```
    auto optional_filter = BuildSearchSubExprOptionalFilter(this, expr.filter_expr_.get(), bind_context_ptr, depth);
    auto bound_match_sparse_expr ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_match_tensor_expr`

```
    auto optional_filter = BuildSearchSubExprOptionalFilter(this, expr.filter_expr_.get(), bind_context_ptr, depth);
    auto bound_match_tensor_expr ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_search_expr`

```
    }
    std::shared_ptr<SearchExpression> bound_search_expr = std::make_shared<SearchExpression>(match_exprs, fusion_exprs);
    bound_search_expr->...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_select_statement`

```
import :query_binder;
import :bound_select_statement;
import :function_set;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `bound_statement_ptr`

```
            QueryBinder query_binder(this->query_context_, subquery_binding_context_ptr);
            std::unique_ptr<BoundSelectStatement> bound_stat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `break`

```
                            have_double = true;
                            break;
                        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## C

### `CASE`

```
    // two kinds of case statement, please check:
    // https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/CASE-statement.html

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_CREATE`

```
                                              column_name,
                                              COLUMN_IDENTIFIER_CREATE,
                   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `COLUMN_IDENTIFIER_DELETE`

```
                                              column_name,
                                              COLUMN_IDENTIFIER_DELETE,
                   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `COUNT`

```
    // Check if it is count(*)
    if (function_set_ptr->name() == "COUNT") {
        if (!expr.arguments_ || expr.arguments_->empty()) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Call`

```
std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call impl...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CanCast`

```
        }
    } else if (CastExpression::CanCast(*arguments_type, bound_left_expr->Type())) {
        // cast
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Cannot`

```
            Status status = Status::SyntaxError(
                fmt::format("Cannot query on column with embedding data type: {}.", EmbeddingInfo::Em...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CaseExpr`

```
        case ParsedExprType::kCase: {
            return BuildCaseExpr(static_cast<const CaseExpr &>(expr), bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CaseExpression`

```

    std::shared_ptr<CaseExpression> case_expression_ptr = std::make_shared<CaseExpression>();
    // two kinds of case statement, please check:
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CastExpr`

```
            // cast function expression
            return BuildCastExpr(static_cast<const CastExpr &>(expr), bind_context_ptr, depth, root);
        ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CastExpression`

```
                std::string name = arguments[idx]->Name();
                arguments[idx] = CastExpression::AddCastToType(arguments[idx], scalar_funct...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CastFunction`

```
                    try {
                        CastFunction::GetBoundFunc(element.type(), common_element_type);
                    } catch (...) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CastParameters`

```
                    cast_column_vector->Initialize(ColumnVectorType::kFlat, DEFAULT_VECTOR_SIZE);
                    CastParameters cast_parameters;
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Check`

```
        std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, left_func);
        CheckFuncType(function_set_ptr->...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `CheckFuncType`

```
        std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, left_func);
        CheckFuncType(function_set_ptr->...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ColumnExpr`

```
        case ParsedExprType::kColumn: {
            return BuildColExpr(static_cast<const ColumnExpr &>(expr), bind_context_ptr, depth, root);
       ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ColumnExpression`

```
    ColumnIdentifier column_identifier = ColumnIdentifier::MakeColumnIdentifier(query_context_, expr);
    std::shared_ptr<ColumnExpression> column_ex...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ColumnIdentifier`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    ColumnIde...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ColumnVector`

```
                    BoundCastFunc cast = CastFunction::GetBoundFunc(element.type(), common_element_type);
                    auto element_column_vect...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ColumnVectorType`

```
                    auto element_column_vector = std::make_shared<ColumnVector>(std::make_shared<DataType>(element.type()));
                    eleme...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ConstantExpr`

```
template <typename T>
char *GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const u32 tensor_column_basic_embedding_dim, u32 &query_total_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Construct`

```
        for (const WhenThen *when_then_expr : *expr.case_check_array_) {
            // Construct when expression: left_expr = value_expr
            ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Correlated`

```
    std::shared_ptr<ColumnExpression> column_expr = bind_context_ptr->ResolveColumnId(column_identifier, depth);
    if (column_expr.get() != nullptr ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Create`

```
                        i32 target_dimension = static_cast<i32>(target_dim_value.GetValue<BigIntT>());
                        // Create the correct r...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `can`

```
    }
    // can use: column, cast, constant, function, in, match_text, filter_fulltext
    switch (optional_filter->type()) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `case`

```
import :cast_expression;
import :case_expression;
import :function_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `case_check_array_`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildCaseExpr(const CaseExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    if (!expr....
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `case_expr`

```
import :cast_expression;
import :case_expression;
import :function_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `case_expression`

```
import :cast_expression;
import :case_expression;
import :function_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `case_expression_ptr`

```

    std::shared_ptr<CaseExpression> case_expression_ptr = std::make_shared<CaseExpression>();
    // two kinds of case statement, please check:
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `cast`

```
import :knn_expression;
import :cast_expression;
import :case_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `cast_column_vector`

```
                    element_column_vector->AppendValue(element);
                    auto cast_column_vector = std::make_shared<ColumnVector>(std::mak...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `cast_expr`

```
import :knn_expression;
import :cast_expression;
import :case_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `cast_expression`

```
import :knn_expression;
import :cast_expression;
import :case_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `cast_function`

```
import :special_function;
import :cast_function;
import :bound_cast_func;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `cast_parameters`

```
                    cast_column_vector->Initialize(ColumnVectorType::kFlat, DEFAULT_VECTOR_SIZE);
                    CastParameters cast_parameters;
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `cast_val`

```
                    cast.function(element_column_vector, cast_column_vector, 1, cast_parameters);
                    Value cast_val = cast_column_vec...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `casting`

```

                // Special handling for FDE function - skip casting for embedding/tensor types with different dimensions
                if (scalar_f...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `catalog`

```
import :column_vector;
import :new_catalog;

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `catch`

```
                        CastFunction::GetBoundFunc(element.type(), common_element_type);
                    } catch (...) {
                        t...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `char`

```
template <typename T>
char *GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const u32 tensor_column_basic_embedding_dim, u32 &query_total_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `check`

```
                        if (have_double) {
                            // skip the check if already have double
                            continue;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `child`

```
                    }
                    const auto &grand_child_ptr = expr.sub_array_array_[0]->sub_array_array_[0];
                    const u32 b...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `child_expr`

```

    std::shared_ptr<BaseExpression> child_expr = ExpressionBinder::BuildExpression(*(*expr.arguments_)[0], bind_context_ptr, depth, root);
    DataTy...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `child_tensor_total_dim`

```
                        for (const auto &sub_array : expr.sub_array_array_) {
                            u32 child_tensor_total_dim = 0;
            ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `children`

```
    }
    // check all children
    for (const auto &child : optional_filter->arguments()) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `clear`

```
                    TableInfo *table_info = bind_context_ptr->binding_by_name_[table_name]->table_info_.get();
                    col_expr->names_.cl...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `col_expr`

```
            if ((*expr.arguments_)[0]->type_ == ParsedExprType::kColumn) {
                auto *col_expr = static_cast<ColumnExpr *>((*expr.arguments...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column`

```
import :aggregate_expression;
import :column_expression;
import :in_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_count_`

```
                                              column_name,
                                              table_info->column_count_ + special_function_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_data_type`

```
    auto expr_ptr = BuildColExpr(static_cast<ColumnExpr &>(*expr.column_expr_.get()), bind_context_ptr, depth, false);
    auto column_data_type = exp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_embedding_type`

```

inline bool EmbeddingEmbeddingQueryTypeValidated(const EmbeddingDataType column_embedding_type, const EmbeddingDataType query_embedding_type) {
    s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_expr`

```
import :aggregate_expression;
import :column_expression;
import :in_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_expr_`

```
    // Bind query column
    if (parsed_knn_expr.column_expr_->type_ != ParsedExprType::kColumn) {
        UnrecoverableError("Knn expression expect a...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_expression`

```
import :aggregate_expression;
import :column_expression;
import :in_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_identifier`

```
import :aggregate_function_set;
import :column_identifier;
import :query_binder;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_name`

```
        // Correlated column expression
        LOG_TRACE(fmt::format("Has correlated expr {}", column_expr->column_name()));
        bind_context_ptr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `column_vector`

```
import :meta_info;
import :column_vector;
import :new_catalog;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `common_element_type`

```
            // check types
            DataType common_element_type{LogicalType::kInvalid};
            for (const auto &element : element_values) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `compatibility`

```
        }
        // For function expressions, we'll validate compatibility at execution time
    }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `computed`

```

        // Create a placeholder embedding - the actual embedding will be computed at execution time
        EmbeddingT query_embedding(static_cast<ch...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `conflicts`

```
        if (parsed_knn_expr.ignore_index_ && !parsed_knn_expr.index_name_.empty()) {
            Status status = Status::SyntaxError(fmt::format("Forc...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `const`

```
import function_expr;
import constant_expr;
import column_expr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `const_cast`

```
            case ParsedExprType::kMatchSparse: {
                auto &match_sparse = const_cast<MatchSparseExpr &>(*static_cast<const MatchSparseExpr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `constant`

```
import function_expr;
import constant_expr;
import column_expr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `constant_expr`

```
import function_expr;
import constant_expr;
import column_expr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `constexpr`

```
    }
    if constexpr (std::is_same_v<T, bool>) {
        auto *embedding_data_ptr = new u8[query_total_dimension / 8]();
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `contains`

```
    std::string expr_name = expr.GetName();
    if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
        i64 group_index = bind_conte...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `context`

```
import :infinity_exception;
import :bind_context;
import :value;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `continue`

```
                            // skip the check if already have double
                            continue;
                        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `correct`

```
                        i32 target_dimension = static_cast<i32>(target_dim_value.GetValue<BigIntT>());
                        // Create the correct r...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `correlated`

```
        RecoverableError(status);
        // Maybe the correlated expression, trying to bind it in the parent context.
        // result = Bind(expr, ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `correlated_column_exprs_`

```
            in_subquery_expr->left_ = bound_left_expr;
            in_subquery_expr->correlated_columns = bind_context_ptr->correlated_column_exprs_;
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `correlated_columns`

```
            in_subquery_expr->left_ = bound_left_expr;
            in_subquery_expr->correlated_columns = bind_context_ptr->correlated_column_exprs_;
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `count`

```

    // Check if it is count(*)
    if (function_set_ptr->name() == "COUNT") {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `create`

```

        // create optional filter
        auto optional_filter = BuildSearchSubExprOptionalFilter(this, parsed_knn_expr.filter_expr_.get(), bind_cont...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `curly_brackets_array_`

```
            std::vector<Value> element_values;
            for (const auto &element : expr.curly_brackets_array_) {
                const auto elem_ex...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## D

### `DEFAULT_VECTOR_SIZE`

```
                    auto element_column_vector = std::make_shared<ColumnVector>(std::make_shared<DataType>(element.type()));
                    eleme...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `DISTANCE`

```
                    RecoverableError(Status::SyntaxError(
                        "DISTANCE() / DISTANCE_FACTORS() needs to be allowed only when there...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `DISTANCE_FACTORS`

```
                    RecoverableError(Status::SyntaxError(
                        "DISTANCE() / DISTANCE_FACTORS() needs to be allowed only when there...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `DISTINCT`

```
    if (expr.distinct_) {
        RecoverableError(Status::SyntaxError("DISTINCT is not applicable to UNNEST()."));
        return nullptr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `DataType`

```
        case LiteralType::kString: {
            auto data_type = DataType(LogicalType::kVarchar);
            Value value = Value::MakeVarchar(expr.s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `DateT`

```
            size_t date_str_len = std::strlen(expr.date_value_);
            DateT date_value;
            date_value.FromString(expr.date_value_, dat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `DateTimeT`

```
            size_t date_str_len = std::strlen(expr.date_value_);
            DateTimeT date_value;
            date_value.FromString(expr.date_value_,...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Dimension`

```
            if (is_multi_vector) {
                if (parsed_knn_expr.dimension_ % static_cast<i64>(embedding_info->Dimension()) != 0) {
            ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `DoubleArray`

```
        }
        case LiteralType::kDoubleArray: {
            Value value = Value::MakeEmbedding(expr.double_array_);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `data`

```
import fusion_expr;
import data_type;
import embedding_info;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `data_array`

```
template <typename T, typename U>
void FillConcatenatedTensorData(T *output_ptr, const std::vector<U> &data_array, const u32 expect_dim) {
    if (dat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `data_type`

```
import fusion_expr;
import data_type;
import embedding_info;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `data_type_`

```
    std::shared_ptr<BaseExpression> source_expr_ptr = BuildExpression(*expr.expr_, bind_context_ptr, depth, false);
    return CastExpression::AddCast...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `database`

```
    // two kinds of case statement, please check:
    // https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/CASE-statement.html

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `date_str_len`

```
        case LiteralType::kDate: {
            size_t date_str_len = std::strlen(expr.date_value_);
            DateT date_value;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `date_value`

```
        case LiteralType::kDate: {
            size_t date_str_len = std::strlen(expr.date_value_);
            DateT date_value;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `date_value_`

```
        case LiteralType::kDate: {
            size_t date_str_len = std::strlen(expr.date_value_);
            DateT date_value;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `default`

```
import :expression_binder;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `default_values`

```
import :expression_binder;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `depth`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `determined`

```

        // Use placeholder dimension - will be determined at execution time
        dimension = 0;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `different`

```

                // Special handling for FDE function - skip casting for embedding/tensor types with different dimensions
                if (scalar_f...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `dimension`

```
template <typename T>
char *GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const u32 tensor_column_basic_embedding_dim, u32 &query_total_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `dimension_`

```
            if (is_multi_vector) {
                if (parsed_knn_expr.dimension_ % static_cast<i64>(embedding_info->Dimension()) != 0) {
            ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `dimensions`

```

                // Special handling for FDE function - skip casting for embedding/tensor types with different dimensions
                if (scalar_f...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `distance`

```
                                                                                        dimension,
                                                   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `distance_type_`

```
                                                                                        dimension,
                                                   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `distinct_`

```
    }
    if (expr.distinct_) {
        RecoverableError(Status::SyntaxError("DISTINCT is not applicable to UNNEST()."));
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `docs`

```
    // two kinds of case statement, please check:
    // https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/CASE-statement.html

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `doesn`

```
            for (size_t idx = 0; idx < arguments.size(); ++idx) {
                // Check if the argument is an embedding type but the function doesn...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `double`

```
        case LiteralType::kDouble: {
            Value value = Value::MakeDouble(expr.double_value_);
            return std::make_shared<ValueExpress...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `double_array_`

```
        case LiteralType::kDoubleArray: {
            Value value = Value::MakeEmbedding(expr.double_array_);
            return std::make_shared<Valu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `double_sparse_array_`

```
        case LiteralType::kDoubleSparseArray: {
            Value value = Value::MakeSparse(expr.double_sparse_array_);
            return std::make_s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `double_value_`

```
        case LiteralType::kDouble: {
            Value value = Value::MakeDouble(expr.double_value_);
            return std::make_shared<ValueExpress...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `dynamic_cast`

```
                const auto elem_expr = BuildValueExpr(*element, nullptr, 0, false);
                auto *val_expr = dynamic_cast<const ValueExpressio...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## E

### `ElemType`

```
            auto *array_info = static_cast<ArrayInfo *>(child_expr->Type().type_info().get());
            return_type = DataType(array_info->ElemType...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `EmbeddingDataType`

```
                        embedding_data.reset(reinterpret_cast<double *>(embedding_data_ptr));
                        auto type_info_ptr = EmbeddingIn...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `EmbeddingDataTypeToString`

```
            RecoverableError(Status::SyntaxError(fmt::format("Query embedding with data type: {} which doesn't match with column embedding type {}.",
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `EmbeddingEmbeddingQueryTypeValidated`

```

inline bool EmbeddingEmbeddingQueryTypeValidated(const EmbeddingDataType column_embedding_type, const EmbeddingDataType query_embedding_type) {
    s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `EmbeddingInfo`

```
                        embedding_data.reset(reinterpret_cast<double *>(embedding_data_ptr));
                        auto type_info_ptr = EmbeddingIn...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `EmbeddingT`

```
        // Create a placeholder embedding - the actual embedding will be computed at execution time
        EmbeddingT query_embedding(static_cast<cha...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Empty`

```
            if (expr.sub_array_array_.size() == 0) {
                UnrecoverableError("Empty subarray array");
            }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Expect`

```
    if (type_info == nullptr or type_info->type() != TypeInfoType::kEmbedding) {
        RecoverableError(Status::SyntaxError("Expect the column searc...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ExpressionBinder`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ExpressionType`

```
                // Extract target dimension from the second argument if it's a constant
                if (arguments[1]->type() == ExpressionType::kV...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Expressions`

```
        if (arguments_type != nullptr && bound_argument_expr->Type() != *arguments_type) {
            RecoverableError(Status::SyntaxError("Expressio...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Extract`

```
            if (scalar_function.name() == "FDE" && arguments.size() >= 2) {
                // Extract target dimension from the second argument if it...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `elem_expr`

```
            for (const auto &element : expr.curly_brackets_array_) {
                const auto elem_expr = BuildValueExpr(*element, nullptr, 0, false...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `element`

```
        case LiteralType::kCurlyBracketsArray: {
            std::vector<Value> element_values;
            for (const auto &element : expr.curly_brac...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `element_column_vector`

```
                    BoundCastFunc cast = CastFunction::GetBoundFunc(element.type(), common_element_type);
                    auto element_column_vect...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `element_values`

```
        case LiteralType::kCurlyBracketsArray: {
            std::vector<Value> element_values;
            for (const auto &element : expr.curly_brac...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `elements`

```
                        } catch (...) {
                            RecoverableError(Status::SyntaxError(fmt::format("Array elements have incompatible...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `else`

```
                        return std::make_shared<ValueExpression>(std::move(value));
                    } else {
                        u32 tensor_to...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `else_expr_`

```
    // Construct else expression
    std::shared_ptr<BaseExpression> else_expr_ptr;
    if (expr.else_expr_ != nullptr) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `else_expr_ptr`

```
    // Construct else expression
    std::shared_ptr<BaseExpression> else_expr_ptr;
    if (expr.else_expr_ != nullptr) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `embedding`

```
import type_info;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `embedding_data`

```
                        u32 tensor_total_dim = 0;
                        const auto embedding_data_ptr = GetConcatenatedTensorData<double>(&expr, bas...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `embedding_data_ptr`

```
                        u32 tensor_total_dim = 0;
                        const auto embedding_data_ptr = GetConcatenatedTensorData<double>(&expr, bas...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `embedding_data_ptr_`

```
        // Create query embedding from array data
        EmbeddingT query_embedding((char *)parsed_knn_expr.embedding_data_ptr_, false);

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `embedding_data_type`

```
            }
            if (const auto column_embedding_type = embedding_info->Type(), query_embedding_type = parsed_knn_expr.embedding_data_type_;
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `embedding_data_type_`

```
            }
            if (const auto column_embedding_type = embedding_info->Type(), query_embedding_type = parsed_knn_expr.embedding_data_type_;
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `embedding_data_type_str_`

```
        // Try to infer embedding data type from string, default to float
        if (parsed_knn_expr.embedding_data_type_str_ == "float") {
         ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `embedding_info`

```
import type_info;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `emplace_back`

```
        arguments.reserve(2);
        arguments.emplace_back(value_ptr);
        arguments.emplace_back(lower_ptr);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `empty`

```

    if (!expr.alias_.empty()) {
        result->alias_ = expr.alias_;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `equal_function`

```
            arguments.emplace_back(value_expr);
            ScalarFunction equal_function = scalar_function_set_ptr->GetMostMatchFunction(arguments);
...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `error_info`

```
                        if (sub_array->literal_type_ != LiteralType::kSubArrayArray) {
                            const auto error_info = "Invalid Te...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `evaluated`

```
        // For function expressions (like FDE), skip dimension validation at parse time
        // The dimension will be validated at execution time w...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `execution`

```
        // For function expressions (like FDE), skip dimension validation at parse time
        // The dimension will be validated at execution time w...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expect`

```
        default: {
            UnrecoverableError(fmt::format("ExpressionBinder::BuildExpression: Unexpected ParsedExprType for ParsedExpr: {}.", expr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expect_dim`

```
template <typename T, typename U>
void FillConcatenatedTensorData(T *output_ptr, const std::vector<U> &data_array, const u32 expect_dim) {
    if (dat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expr_`

```
template <typename T>
char *GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const u32 tensor_column_basic_embedding_dim, u32 &query_total_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expr_name`

```
    }
    std::string expr_name = expr.GetName();
    if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expr_ptr`

```
            // The argument expression isn't root expression.
            // std::shared_ptr<BaseExpression> expr_ptr
            auto expr_ptr = Buil...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expression`

```

module infinity_core:expression_binder.impl;

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expression_binder`

```

module infinity_core:expression_binder.impl;

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expression_type`

```
import :query_context;
import :expression_type;
import :meta_info;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `expressions`

```
                fmt::format("SearchSubExprOptionalFilter: Invalid subexpression '{}' for filter expression '{}'."
                            "Now can...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `extra_idx`

```
                                              column_name,
                                              table_info->column_count_ + special_function_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## F

### `FDE`

```

                // Special handling for FDE function - skip casting for embedding/tensor types with different dimensions
                if (scalar_f...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Fail`

```
    if (result.get() == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Fail to bind the expression: {}", expr.GetName()));
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FillConcatenatedTensorData`

```
template <typename T, typename U>
void FillConcatenatedTensorData(T *output_ptr, const std::vector<U> &data_array, const u32 expect_dim) {
    if (dat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FillConcatenatedTensorDataBit`

```
template <typename T, typename U>
void FillConcatenatedTensorDataBit(T *output_ptr, const std::vector<U> &data_array, const u32 expect_dim) {
    stat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FilterFulltextExpression`

```
            case SpecialType::kFilterFullText: {
                return FilterFulltextExpression::BuildFilterFulltextExpression(expr);
            }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `For`

```
                     scalar_function.parameter_types_[idx].type() == LogicalType::kTensor)) {
                    // For FDE function, skip casting be...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Force`

```
        if (parsed_knn_expr.ignore_index_ && !parsed_knn_expr.index_name_.empty()) {
            Status status = Status::SyntaxError(fmt::format("Forc...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FromString`

```
            DateT date_value;
            date_value.FromString(expr.date_value_, date_str_len);
            Value value = Value::MakeDate(date_value)...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Function`

```
        }
        case ParsedExprType::kFunction: {
            auto &func_expr = static_cast<const FunctionExpr &>(expr);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FunctionExpr`

```
        case ParsedExprType::kFunction: {
            auto &func_expr = static_cast<const FunctionExpr &>(expr);
            if (IsUnnestedFunction(fu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FunctionExpression`

```
    NewCatalog *catalog = query_context_->storage()->new_catalog();
    std::shared_ptr<FunctionExpression> left_function_expr{nullptr}, right_functio...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FunctionSet`

```
        arguments.emplace_back(lower_ptr);
        std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, left_func...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FunctionType`

```
    switch (function_set_ptr->type_) {
        case FunctionType::kScalar: {
            // std::shared_ptr<ScalarFunctionSet> scalar_function_set_ptr
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Fusion`

```
    std::vector<std::shared_ptr<BaseExpression>> match_exprs;
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs;
    bool have_filter_in...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FusionExpr`

```
    std::vector<std::shared_ptr<BaseExpression>> match_exprs;
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs;
    bool have_filter_in...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `FusionExpression`

```
    std::vector<std::shared_ptr<BaseExpression>> match_exprs;
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs;
    bool have_filter_in...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `false`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildBetweenExpr(const BetweenExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    auto...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `fields_`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildMatchTextExpr(const MatchExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    auto...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `filter`

```
import :match_sparse_expression;
import :filter_fulltext_expression;
import :unnest_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `filter_expr`

```

auto BuildSearchSubExprOptionalFilter(ExpressionBinder *src_this, const ParsedExpr *filter_expr, BindContext *bind_context_ptr, const i64 depth) {
  ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `filter_expr_`

```
        // create optional filter
        auto optional_filter = BuildSearchSubExprOptionalFilter(this, parsed_knn_expr.filter_expr_.get(), bind_conte...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `filter_fulltext`

```
import :match_sparse_expression;
import :filter_fulltext_expression;
import :unnest_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `filter_fulltext_expression`

```
import :match_sparse_expression;
import :filter_fulltext_expression;
import :unnest_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `flag`

```
        if (parsed_knn_expr.ignore_index_ && !parsed_knn_expr.index_name_.empty()) {
            Status status = Status::SyntaxError(fmt::format("Forc...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `float`

```
        case EmbeddingDataType::kElemBFloat16: {
            // expect query embedding to be also float type
            switch (query_embedding_type)...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `fmt`

```
    if (result.get() == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Fail to bind the expression: {}", expr.GetName()));
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `format`

```
    if (result.get() == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Fail to bind the expression: {}", expr.GetName()));
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `found`

```
        if (!expr.arguments_ || expr.arguments_->empty()) {
            RecoverableError(Status::SyntaxError("No arguments for COUNT function found.")...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `from`

```
            if (scalar_function.name() == "FDE" && arguments.size() >= 2) {
                // Extract target dimension from the second argument if it...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `func_`

```
        case ParsedExprType::kFunction: {
            auto &func_expr = static_cast<const FunctionExpr &>(expr);
            if (IsUnnestedFunction(fu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `func_expr`

```
        case ParsedExprType::kFunction: {
            auto &func_expr = static_cast<const FunctionExpr &>(expr);
            if (IsUnnestedFunction(fu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `func_name_`

```
            auto &func_expr = static_cast<const FunctionExpr &>(expr);
            if (IsUnnestedFunction(func_expr.func_name_)) {
                ret...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `function`

```
import :case_expression;
import :function_expression;
import :value_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `function_expr`

```
import :case_expression;
import :function_expression;
import :value_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `function_expr_ptr`

```

            std::shared_ptr<FunctionExpression> function_expr_ptr = std::make_shared<FunctionExpression>(scalar_function, arguments);

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `function_expression`

```
import :case_expression;
import :function_expression;
import :value_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `function_name`

```

        std::string function_name = "=";
        NewCatalog *catalog = query_context_->storage()->new_catalog();
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `function_set`

```
import :aggregate_function;
import :aggregate_function_set;
import :column_identifier;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `function_set_ptr`

```
        arguments.emplace_back(lower_ptr);
        std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, left_func...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `fusion_expr`

```
import :value_expression;
import :fusion_expression;
import :search_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `fusion_expression`

```
import :value_expression;
import :fusion_expression;
import :search_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `fusion_exprs`

```
    std::vector<std::shared_ptr<BaseExpression>> match_exprs;
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs;
    bool have_filter_in...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `fusion_exprs_`

```
    }
    for (FusionExpr *fusion_expr : expr.fusion_exprs_) {
        auto output_expr = std::make_shared<FusionExpression>(fusion_expr->method_, fus...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## G

### `GenerateTableIndex`

```

    u64 table_index = bind_context_ptr->GenerateTableIndex();
    std::string table_name = fmt::format("unnest{:d}", table_index);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetBoundFunc`

```
                    try {
                        CastFunction::GetBoundFunc(element.type(), common_element_type);
                    } catch (...) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetColumnDefByID`

```
                    col_expr->names_.clear();
                    col_expr->names_.emplace_back(table_info->GetColumnDefByID(0)->name_);
             ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetConcatenatedTensorData`

```
template <typename T>
char *GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const u32 tensor_column_basic_embedding_dim, u32 &query_total_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetConcatenatedTensorDataFromSubArray`

```
template <typename T>
char *GetConcatenatedTensorDataFromSubArray(const std::vector<std::shared_ptr<ConstantExpr>> &sub_array_array,
                 ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetFunctionSet`

```
        arguments.emplace_back(lower_ptr);
        std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, left_func...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetFunctionSetByName`

```
        arguments.emplace_back(lower_ptr);
        std::shared_ptr<FunctionSet> function_set_ptr = NewCatalog::GetFunctionSetByName(catalog, left_func...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetMostMatchFunction`

```
        auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
        ScalarFunction scalar_function = scalar_funct...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetName`

```
    if (result.get() == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Fail to bind the expression: {}", expr.GetName()));
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetSpecialFunctionByNameNoExcept`

```
ExpressionBinder::TryBuildSpecialFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth) {
    auto [special_function_ptr, status...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetValue`

```
                auto *val_expr = dynamic_cast<const ValueExpression *>(elem_expr.get());
                element_values.emplace_back(val_expr->GetValu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `GetValueByIndex`

```
                    cast.function(element_column_vector, cast_column_vector, 1, cast_parameters);
                    Value cast_val = cast_column_vec...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `get`

```
    std::shared_ptr<BaseExpression> result = BuildExpression(expr, bind_context_ptr, depth, root);
    if (result.get() == nullptr) {
        Status s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `got`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Expect the column search is an tensor / tensorarray column, but got: {}", colum...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `grand_child_ptr`

```
                    }
                    const auto &grand_child_ptr = expr.sub_array_array_[0]->sub_array_array_[0];
                    const u32 b...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `greater`

```
        std::string topn = std::to_string(parsed_knn_expr.topn_);
        RecoverableError(Status::InvalidParameterValue("topn", topn, "topn should be...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `group_by_table_index_`

```
                                                                            bind_context_ptr->group_by_table_name_,
                                  ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `group_by_table_name_`

```
        std::shared_ptr<ColumnExpression> col_expr = ColumnExpression::Make(group_expr->Type(),
                                                      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `group_expr`

```
        i64 group_index = bind_context_ptr->group_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &group_expr = bind_context_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `group_exprs_`

```
        i64 group_index = bind_context_ptr->group_index_by_name_[expr_name];
        const std::shared_ptr<BaseExpression> &group_expr = bind_context_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `group_index`

```
    std::string expr_name = expr.GetName();
    if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
        i64 group_index = bind_conte...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `group_index_by_name_`

```
    std::string expr_name = expr.GetName();
    if (bind_context_ptr->group_index_by_name_.contains(expr_name)) {
        i64 group_index = bind_conte...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## H

### `Handle`

```

    // Handle query embedding - either from array or function expression
    EmbeddingDataType embedding_data_type;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Has`

```
        // Correlated column expression
        LOG_TRACE(fmt::format("Has correlated expr {}", column_expr->column_name()));
        bind_context_ptr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `handle`

```
                     scalar_function.parameter_types_[idx].type() == LogicalType::kTensor)) {
                    // For FDE function, skip casting be...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `handling`

```

                // Special handling for FDE function - skip casting for embedding/tensor types with different dimensions
                if (scalar_f...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `has_value`

```

    if (special_function.has_value()) {
        return special_function.value();
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `have`

```
                    const u32 basic_embedding_dim = expr.sub_array_array_[0]->long_array_.size() + expr.sub_array_array_[0]->double_array_.size();
   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `have_double`

```
                    const u32 basic_embedding_dim = expr.sub_array_array_[0]->long_array_.size() + expr.sub_array_array_[0]->double_array_.size();
   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `have_filter_in_subsearch`

```
    std::vector<std::shared_ptr<FusionExpression>> fusion_exprs;
    bool have_filter_in_subsearch = false;
    for (const ParsedExpr *match_expr : ex...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `have_filter_in_subsearch_`

```
    std::shared_ptr<SearchExpression> bound_search_expr = std::make_shared<SearchExpression>(match_exprs, fusion_exprs);
    bound_search_expr->have_f...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `here`

```
            // IntervalT should be a struct including the type of the value and an value of the interval
            // It will be bound into a ValueE...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `html`

```
    // two kinds of case statement, please check:
    // https://docs.oracle.com/en/database/oracle/oracle-database/21/lnpls/CASE-statement.html

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## I

### `Ignore`

```
        if (parsed_knn_expr.ignore_index_ && !parsed_knn_expr.index_name_.empty()) {
            Status status = Status::SyntaxError(fmt::format("Forc...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `InExpr`

```
        case ParsedExprType::kIn: {
            return BuildInExpr(static_cast<const InExpr &>(expr), bind_context_ptr, depth, root);
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `InExpression`

```

    std::shared_ptr<InExpression> in_expression_ptr = std::make_shared<InExpression>(in_type, bound_left_expr, arguments);

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `InType`

```

    InType in_type{InType::kIn};
    if (expr.in_) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Initialize`

```
                    auto element_column_vector = std::make_shared<ColumnVector>(std::make_shared<DataType>(element.type()));
                    eleme...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Inner`

```
                    RecoverableError(Status::SyntaxError("SIMILARITY() / SIMILARITY_FACTORS() needs to be allowed only when there is only MATCH "
    ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `IntegerArray`

```
        }
        case LiteralType::kIntegerArray: {
            Value value = Value::MakeEmbedding(expr.long_array_);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `IntervalT`

```
        case LiteralType::kInterval: {
            // IntervalT should be a struct including the type of the value and an value of the interval
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Invalid`

```
            IntervalT interval_value(expr.integer_value_);
            if (expr.interval_type_ == TimeUnit::kInvalidUnit) {
                Unrecovera...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `InvalidFilterExpression`

```
        RecoverableError(
            Status::InvalidFilterExpression(fmt::format("SearchSubExprOptionalFilter: Invalid expression type {} for filter ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `InvalidParameterValue`

```
        std::string topn = std::to_string(parsed_knn_expr.topn_);
        RecoverableError(Status::InvalidParameterValue("topn", topn, "topn should be...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `IsCorrelated`

```
    std::shared_ptr<ColumnExpression> column_expr = bind_context_ptr->ResolveColumnId(column_identifier, depth);
    if (column_expr.get() != nullptr ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `IsUnnestedFunction`

```
            auto &func_expr = static_cast<const FunctionExpr &>(expr);
            if (IsUnnestedFunction(func_expr.func_name_)) {
                ret...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `i32`

```
                    if (target_dim_value.type().type() == LogicalType::kBigInt) {
                        i32 target_dimension = static_cast<i32>(targ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `i64`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `idx`

```

            for (size_t idx = 0; idx < arguments.size(); ++idx) {
                // Check if the argument is an embedding type but the function does...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ignore_index_`

```

        if (parsed_knn_expr.ignore_index_ && !parsed_knn_expr.index_name_.empty()) {
            Status status = Status::SyntaxError(fmt::format("For...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `implement`

```
std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call impl...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `implemented`

```
std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call impl...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `import`

```

import :expression_binder;
import :default_values;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `in_`

```
import :column_expression;
import :in_expression;
import :subquery_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `in_expr`

```
import :column_expression;
import :in_expression;
import :subquery_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `in_expression`

```
import :column_expression;
import :in_expression;
import :subquery_expression;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `in_expression_ptr`

```

    std::shared_ptr<InExpression> in_expression_ptr = std::make_shared<InExpression>(in_type, bound_left_expr, arguments);

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `in_subquery_expr`

```

            std::shared_ptr<SubqueryExpression> in_subquery_expr =
                std::make_shared<SubqueryExpression>(std::move(bound_statement_ptr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `in_type`

```

    InType in_type{InType::kIn};
    if (expr.in_) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `including`

```
        case LiteralType::kInterval: {
            // IntervalT should be a struct including the type of the value and an value of the interval
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `incompatible`

```
                        } catch (...) {
                            RecoverableError(Status::SyntaxError(fmt::format("Array elements have incompatible...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `index`

```

        if (parsed_knn_expr.ignore_index_ && !parsed_knn_expr.index_name_.empty()) {
            Status status = Status::SyntaxError(fmt::format("For...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `index_name_`

```

        if (parsed_knn_expr.ignore_index_ && !parsed_knn_expr.index_name_.empty()) {
            Status status = Status::SyntaxError(fmt::format("For...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `infer`

```

        // Try to infer embedding data type from string, default to float
        if (parsed_knn_expr.embedding_data_type_str_ == "float") {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:expression_binder.impl;

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:expression_binder.impl;

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;
import :bind_context;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `inline`

```

inline bool EmbeddingEmbeddingQueryTypeValidated(const EmbeddingDataType column_embedding_type, const EmbeddingDataType query_embedding_type) {
    s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `inner_used_depth`

```
void ValidateSearchSubExprOptionalFilter(BaseExpression *optional_filter,
                                         const int inner_used_depth = 0,
   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `KNN`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildKnnExpr(const KnnExpr &parsed_knn_expr, BindContext *bind_context_ptr, i64 depth, bool) {
    /...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Knn`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildKnnExpr(const KnnExpr &parsed_knn_expr, BindContext *bind_context_ptr, i64 depth, bool) {
    ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `KnnExpr`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildKnnExpr(const KnnExpr &parsed_knn_expr, BindContext *bind_context_ptr, i64 depth, bool) {
    ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `KnnExpression`

```

        std::shared_ptr<KnnExpression> bound_knn_expr = std::make_shared<KnnExpression>(embedding_data_type,
                                        ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `LOG_TRACE`

```
        // Correlated column expression
        LOG_TRACE(fmt::format("Has correlated expr {}", column_expr->column_name()));
        bind_context_ptr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `LiteralType`

```
    switch (expr.literal_type_) {
        case LiteralType::kInteger: {
            Value value = Value::MakeBigInt(expr.integer_value_);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `LogicalType`

```
        case LiteralType::kString: {
            auto data_type = DataType(LogicalType::kVarchar);
            Value value = Value::MakeVarchar(expr.s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## M

### `MATCH`

```
                    RecoverableError(Status::SyntaxError(
                        "DISTANCE() / DISTANCE_FACTORS() needs to be allowed only when there...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Make`

```
        case LiteralType::kInteger: {
            Value value = Value::MakeBigInt(expr.integer_value_);
            return std::make_shared<ValueExpre...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeArray`

```
            }
            Value value = Value::MakeArray(std::move(element_values), ArrayInfo::Make(std::move(common_element_type)));
            retu...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeBigInt`

```
        case LiteralType::kInteger: {
            Value value = Value::MakeBigInt(expr.integer_value_);
            return std::make_shared<ValueExpre...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeBool`

```
        case LiteralType::kBoolean: {
            Value value = Value::MakeBool(expr.bool_value_);
            return std::make_shared<ValueExpression...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeColumnIdentifier`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildColExpr(const ColumnExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    ColumnIde...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeDate`

```
            date_value.FromString(expr.date_value_, date_str_len);
            Value value = Value::MakeDate(date_value);
            return std::make...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeDateTime`

```
            date_value.FromString(expr.date_value_, date_str_len);
            Value value = Value::MakeDateTime(date_value);
            return std::...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeDouble`

```
        case LiteralType::kDouble: {
            Value value = Value::MakeDouble(expr.double_value_);
            return std::make_shared<ValueExpress...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeEmbedding`

```
        case LiteralType::kIntegerArray: {
            Value value = Value::MakeEmbedding(expr.long_array_);
            return std::make_shared<Value...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeEmptyArray`

```
        case LiteralType::kEmptyArray: {
            Value value = Value::MakeEmptyArray();
            return std::make_shared<ValueExpression>(value...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeInterval`

```
            interval_value.unit = expr.interval_type_;
            Value value = Value::MakeInterval(interval_value);
            return std::make_sha...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeNull`

```
        case LiteralType::kNull: {
            Value value = Value::MakeNull();
            return std::make_shared<ValueExpression>(value);
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeSparse`

```
        case LiteralType::kLongSparseArray: {
            Value value = Value::MakeSparse(expr.long_sparse_array_);
            return std::make_share...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeTensor`

```
                        auto type_info_ptr = EmbeddingInfo::Make(EmbeddingDataType::kElemDouble, basic_embedding_dim);
                        Value v...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeTensorArray`

```
                        auto type_info_ptr = EmbeddingInfo::Make(EmbeddingDataType::kElemDouble, basic_embedding_dim);
                        Value v...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeTime`

```
            date_value.FromString(expr.date_value_, date_str_len);
            Value value = Value::MakeTime(date_value);
            return std::make...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeTimestamp`

```
            date_value.FromString(expr.date_value_, date_str_len);
            Value value = Value::MakeTimestamp(date_value);
            return std:...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MakeVarchar`

```
            auto data_type = DataType(LogicalType::kVarchar);
            Value value = Value::MakeVarchar(expr.str_value_);
            return std::m...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MatchExpr`

```
        case ParsedExprType::kMatch: {
            return BuildMatchTextExpr(static_cast<const MatchExpr &>(expr), bind_context_ptr, depth, root);
   ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MatchExpression`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildMatchTextExpr(const MatchExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    auto...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MatchSparse`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildMatchSparseExpr(MatchSparseExpr &&expr, BindContext *bind_context_ptr, i64 depth, bool root) {...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MatchSparseExpr`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildMatchSparseExpr(MatchSparseExpr &&expr, BindContext *bind_context_ptr, i64 depth, bool root) {...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MatchSparseExpression`

```
    auto optional_filter = BuildSearchSubExprOptionalFilter(this, expr.filter_expr_.get(), bind_context_ptr, depth);
    auto bound_match_sparse_expr ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MatchTensor`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildMatchTensorExpr(const MatchTensorExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MatchTensorExpr`

```

std::shared_ptr<BaseExpression> ExpressionBinder::BuildMatchTensorExpr(const MatchTensorExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MatchTensorExpression`

```
    auto optional_filter = BuildSearchSubExprOptionalFilter(this, expr.filter_expr_.get(), bind_context_ptr, depth);
    auto bound_match_tensor_expr ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `MaxDataType`

```
            case_expression_ptr->AddCaseCheck(when_expr_ptr, then_expr_ptr);
            return_type.MaxDataType(then_expr_ptr->Type());
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Maybe`

```
        RecoverableError(status);
        // Maybe the correlated expression, trying to bind it in the parent context.
        // result = Bind(expr, ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Mismatch`

```
        RecoverableError(
            Status::SyntaxError(fmt::format("Mismatch in tensor member dimension, expect: {}, but got: {}", expect_dim, data...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## N

### `Name`

```
    if (result.get() == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Fail to bind the expression: {}", expr.GetName()));
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `NewCatalog`

```

    NewCatalog *catalog = query_context_->storage()->new_catalog();
    std::shared_ptr<FunctionExpression> left_function_expr{nullptr}, right_functi...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Not`

```
    } else {
        in_type = InType::kNotIn;
    }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `NotSupportedTypeConversion`

```
    } else {
        RecoverableError(Status::NotSupportedTypeConversion(arguments_type->ToString(), bound_left_expr->Type().ToString()));
    }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Now`

```
                fmt::format("SearchSubExprOptionalFilter: Invalid subexpression '{}' for filter expression '{}'."
                            "Now can...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## P

### `ParsedExpr`

```

std::shared_ptr<BaseExpression> ExpressionBinder::Bind(const ParsedExpr &expr, BindContext *bind_context_ptr, i64 depth, bool root) {
    // Call imp...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ParsedExprType`

```
    switch (expr.type_) {
        case ParsedExprType::kConstant: {
            return BuildValueExpr(static_cast<const ConstantExpr &>(expr), bind_co...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## Q

### `Query`

```

inline bool EmbeddingEmbeddingQueryTypeValidated(const EmbeddingDataType column_embedding_type, const EmbeddingDataType query_embedding_type) {
    s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `QueryBinder`

```
            std::shared_ptr<BindContext> subquery_binding_context_ptr = BindContext::Make(bind_context_ptr);
            QueryBinder query_binder(this...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::SyntaxError(fmt::format("Fail to bind the expression: {}", expr.GetName()));
        RecoverableError(status);
       ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ResolveColumnId`

```
    ColumnIdentifier column_identifier = ColumnIdentifier::MakeColumnIdentifier(query_context_, expr);
    std::shared_ptr<ColumnExpression> column_ex...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## S

### `SCORE`

```
                if (!bind_context_ptr->allow_score) {
                    RecoverableError(Status::SyntaxError("SCORE() / SCORE_FACTORS() requires Fus...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SCORE_FACTORS`

```
                if (!bind_context_ptr->allow_score) {
                    RecoverableError(Status::SyntaxError("SCORE() / SCORE_FACTORS() requires Fus...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SIMILARITY`

```
                if (!bind_context_ptr->allow_similarity) {
                    RecoverableError(Status::SyntaxError("SIMILARITY() / SIMILARITY_FACTORS...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SIMILARITY_FACTORS`

```
                if (!bind_context_ptr->allow_similarity) {
                    RecoverableError(Status::SyntaxError("SIMILARITY() / SIMILARITY_FACTORS...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ScalarFunction`

```
        CheckFuncType(function_set_ptr->type_);
        auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
     ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ScalarFunctionSet`

```
        CheckFuncType(function_set_ptr->type_);
        auto scalar_function_set_ptr = static_pointer_cast<ScalarFunctionSet>(function_set_ptr);
     ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SearchExpr`

```
        case ParsedExprType::kSearch: {
            return BuildSearchExpr(static_cast<const SearchExpr &>(expr), bind_context_ptr, depth, root);
    ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SearchExpression`

```
    }
    std::shared_ptr<SearchExpression> bound_search_expr = std::make_shared<SearchExpression>(match_exprs, fusion_exprs);
    bound_search_expr->...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SearchSubExprOptionalFilter`

```

void ValidateSearchSubExprOptionalFilter(BaseExpression *optional_filter,
                                         const int inner_used_depth = 0,
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Searched`

```
    } else {
        // Searched case
        for (const WhenThen *when_then_expr : *expr.case_check_array_) {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SetReturnType`

```

    case_expression_ptr->SetReturnType(return_type);
    return case_expression_ptr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Simple`

```
    if (expr.expr_) {
        // Simple case
        std::shared_ptr<BaseExpression> left_expr_ptr = BuildExpression(*expr.expr_, bind_context_ptr, de...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Special`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    auto s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SpecialType`

```
        switch (special_function_ptr->special_type()) {
            case SpecialType::kDistanceFactors:
            case SpecialType::kDistance: {
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Status`

```
    if (result.get() == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Fail to bind the expression: {}", expr.GetName()));
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SubqueryExpr`

```
            // subquery expression
            const SubqueryExpr &sub_expr = static_cast<const SubqueryExpr &>(expr);
            return BuildSubquer...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SubqueryExpression`

```
// Bind subquery expression.
std::shared_ptr<SubqueryExpression>
ExpressionBinder::BuildSubquery(const SubqueryExpr &expr, BindContext *bind_context_p...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SubqueryType`

```
std::shared_ptr<SubqueryExpression>
ExpressionBinder::BuildSubquery(const SubqueryExpr &expr, BindContext *bind_context_ptr, SubqueryType subquery_typ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `SyntaxError`

```
    if (result.get() == nullptr) {
        Status status = Status::SyntaxError(fmt::format("Fail to bind the expression: {}", expr.GetName()));
      ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## T

### `TENSOR`

```
                if (!bind_context_ptr->allow_score) {
                    RecoverableError(Status::SyntaxError("SCORE() / SCORE_FACTORS() requires Fus...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TEXT`

```
                if (!bind_context_ptr->allow_score) {
                    RecoverableError(Status::SyntaxError("SCORE() / SCORE_FACTORS() requires Fus...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TODO`

```
        case EmbeddingDataType::kElemInt64: {
            // TODO: not supported yet
            Status status = Status::SyntaxError(
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Table`

```
                    std::string &table_name = bind_context_ptr->table_names_[0];
                    TableInfo *table_info = bind_context_ptr->binding...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TableInfo`

```
                    std::string &table_name = bind_context_ptr->table_names_[0];
                    TableInfo *table_info = bind_context_ptr->binding...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Tensor`

```
template <typename T>
char *GetConcatenatedTensorData(const ConstantExpr *tensor_expr_, const u32 tensor_column_basic_embedding_dim, u32 &query_total_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TensorArray`

```
                        if (sub_array->literal_type_ != LiteralType::kSubArrayArray) {
                            const auto error_info = "Invalid Te...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `The`

```
        for (const auto *arg_expr : *expr.arguments_) {
            // The argument expression isn't root expression.
            // std::shared_ptr<B...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TimeT`

```
            size_t date_str_len = std::strlen(expr.date_value_);
            TimeT date_value;
            date_value.FromString(expr.date_value_, dat...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TimeUnit`

```
            IntervalT interval_value(expr.integer_value_);
            if (expr.interval_type_ == TimeUnit::kInvalidUnit) {
                Unrecovera...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TimestampT`

```
            size_t date_str_len = std::strlen(expr.date_value_);
            TimestampT date_value;
            date_value.FromString(expr.date_value_...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ToString`

```
        default: {
            UnrecoverableError(fmt::format("ExpressionBinder::BuildExpression: Unexpected ParsedExprType for ParsedExpr: {}.", expr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Traditional`

```
        if (!parsed_knn_expr.query_embedding_expr_) {
            // Traditional array case - validate dimension
            bool is_multi_vector = ex...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Try`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    auto s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TryBuildSpecialFuncExpr`

```
std::shared_ptr<BaseExpression> ExpressionBinder::BuildFuncExpr(const FunctionExpr &expr, BindContext *bind_context_ptr, i64 depth, bool) {
    auto s...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TryPut`

```
            Value val = val_expr->GetValue();
            in_expression_ptr->TryPut(std::move(val));
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Type`

```
    switch (expr.type_) {
        case ParsedExprType::kConstant: {
            return BuildValueExpr(static_cast<const ConstantExpr &>(expr), bind_co...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TypeInfo`

```
    auto expr_ptr = BuildColExpr(static_cast<ColumnExpr &>(*parsed_knn_expr.column_expr_), bind_context_ptr, depth, false);
    TypeInfo *type_info = ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `TypeInfoType`

```
    TypeInfo *type_info = expr_ptr->Type().type_info().get();
    if (type_info == nullptr or type_info->type() != TypeInfoType::kEmbedding) {
       ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## U

### `UNNEST`

```
    if (depth > 0) {
        RecoverableError(Status::SyntaxError("UNNEST() for correlated expression is not supported."));
        return nullptr;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Unexpected`

```
        default: {
            UnrecoverableError(fmt::format("ExpressionBinder::BuildExpression: Unexpected ParsedExprType for ParsedExpr: {}.", expr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Unknown`

```
        default: {
            UnrecoverableError(fmt::format("Unknown function type: {}", function_set_ptr->name()));
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `UnnestExpression`

```

    std::shared_ptr<BaseExpression> unnest_expr = std::make_shared<UnnestExpression>(child_expr);

```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Unreachable`

```

    UnrecoverableError("Unreachable");
}
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError(fmt::format("ExpressionBinder::BuildExpression: Unexpected ParsedExprType for ParsedExpr: {}.", expr...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Unsupported`

```
                        param->param_name_ != "threshold") {
                        RecoverableError(Status::SyntaxError(fmt::format("Unsupported opt...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Update`

```
                        auto target_return_type = DataType(LogicalType::kEmbedding, target_embedding_info);
                        // Update the scal...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Use`

```

        // Use placeholder dimension - will be determined at execution time
        dimension = 0;
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## V

### `VECTOR`

```
                    auto element_column_vector = std::make_shared<ColumnVector>(std::make_shared<DataType>(element.type()));
                    eleme...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ValidateSearchSubExprOptionalFilter`

```

void ValidateSearchSubExprOptionalFilter(BaseExpression *optional_filter,
                                         const int inner_used_depth = 0,
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Value`

```
        case ParsedExprType::kConstant: {
            return BuildValueExpr(static_cast<const ConstantExpr &>(expr), bind_context_ptr, depth, root);
 ...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `ValueExpression`

```
            Value value = Value::MakeBigInt(expr.integer_value_);
            return std::make_shared<ValueExpression>(value);
        }
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)

### `WhenThen`

```

        for (const WhenThen *when_then_expr : *expr.case_check_array_) {
            // Construct when expression: left_expr = value_expr
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](expression_binder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
