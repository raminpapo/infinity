# Keywords Index: sql_select_statement_ut.cpp

**Source:** `src/unit_test/parser/sql_select_statement_ut.cpp`
**Total Keywords:** 432

---


## A

### `AND`

```
    {
        std::string input_sql = "SELECT a, b FROM s3.t2 WHERE a BETWEEN 1 AND 4;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `AUTO`

```
        MATCH TEXT ('author^2,name^5', 'frank dune'),
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `AVG`

```
    {
        std::string input_sql = "SELECT a, AVG(b) AS c FROM t1 GROUP BY a HAVING AVG(b) < 3.2";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `aaa`

```
    {
        std::string input_sql = "SELECT * FROM t1, (SELECT a AS aa FROM aaa) AS t2, (SELECT b AS bb FROM bbb) AS t3";
        parser->Parse(inpu...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `alias_`

```
            EXPECT_EQ(table_ref->table_name_, "t1");
            EXPECT_EQ(table_ref->alias_, nullptr);

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `aligned`

```
    {
        // bit which length should be aligned with 8
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0],...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg0`

```
                EXPECT_EQ(args[0]->type_, ParsedExprType::kConstant);
                auto *arg0_expr = (ConstantExpr *)args[0];
                EXPEC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg01_expr`

```
                    {
                        auto *arg01_expr = (SubqueryExpr *)(*arg0_func_expr->arguments_)[1];
                        EXPECT_EQ(a...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg0_col_expr`

```
                    EXPECT_EQ(arg0_expr->type_, ParsedExprType::kColumn);
                    auto *arg0_col_expr = (ColumnExpr *)(arg0_expr);
       ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg0_expr`

```
                EXPECT_EQ(args[0]->type_, ParsedExprType::kConstant);
                auto *arg0_expr = (ConstantExpr *)args[0];
                EXPEC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg0_func_expr`

```
                    EXPECT_EQ(arg0_expr->type_, ParsedExprType::kFunction);
                    auto *arg0_func_expr = (FunctionExpr *)(arg0_expr);
  ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg1`

```
                EXPECT_EQ(args[1]->type_, ParsedExprType::kConstant);
                auto *arg1_expr = (ConstantExpr *)args[1];
                EXPEC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg10`

```
            EXPECT_EQ(arg1->func_name_, "-");
            CastExpr *arg10 = (CastExpr *)(*arg1->arguments_)[0];
            EXPECT_EQ(arg10->data_type...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg11`

```
            EXPECT_EQ(arg10->data_type_.type(), LogicalType::kDate);
            ConstantExpr *arg11 = (ConstantExpr *)(*arg1->arguments_)[1];
       ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg12_expr`

```
            {
                auto *arg12_expr = (ColumnExpr *)(*(arg1_expr->arguments_))[0];
                EXPECT_EQ(arg12_expr->names_[0], "a");
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg1_constant_expr`

```
                    EXPECT_EQ(arg1_expr->type_, ParsedExprType::kConstant);
                    auto *arg1_constant_expr = (ConstantExpr *)(arg1_expr)...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg1_expr`

```
                EXPECT_EQ(args[1]->type_, ParsedExprType::kConstant);
                auto *arg1_expr = (ConstantExpr *)args[1];
                EXPEC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg1_expr_expr`

```
                    EXPECT_EQ(arg1_expr->type_, ParsedExprType::kSubquery);
                    auto *arg1_expr_expr = (SubqueryExpr *)(arg1_expr);
  ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg2_expr`

```
            auto *arg1_expr = (FunctionExpr *)(*(func_expr->arguments_))[0];
            auto *arg2_expr = (ConstantExpr *)(*(func_expr->arguments_))[...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg3_constant_expr`

```
                    EXPECT_EQ(arg3_expr->type_, ParsedExprType::kConstant);
                    auto *arg3_constant_expr = (ConstantExpr *)(arg3_expr)...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg3_expr`

```
                {
                    auto *arg3_expr = between_expr->upper_bound_;
                    EXPECT_EQ(arg3_expr->type_, ParsedExprType::kC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arg_expr`

```
                EXPECT_EQ(args[0]->type_, ParsedExprType::kColumn);
                auto *arg_expr = (ColumnExpr *)args[0];
                EXPECT_EQ(...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `args`

```
                EXPECT_EQ(col1_expr->func_name_, "sum");
                auto &args = *col1_expr->arguments_;
                EXPECT_EQ(args.size(), 1...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `arguments_`

```
                EXPECT_EQ(col1_expr->func_name_, "sum");
                auto &args = *col1_expr->arguments_;
                EXPECT_EQ(args.size(), 1...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `author`

```
    SEARCH
        MATCH TEXT ('author^2,name^5', 'frank dune'),
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_sh...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `auto`

```

        for (auto &statement : *result->statements_ptr_) {
            EXPECT_EQ(statement->type_, StatementType::kSelect);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `avg`

```
                auto *child0_function_expr = (FunctionExpr *)child0_args;
                EXPECT_EQ(child0_function_expr->func_name_, "avg");
        ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `BETWEEN`

```
    {
        std::string input_sql = "SELECT a, b FROM s3.t2 WHERE a BETWEEN 1 AND 4;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `BIGINT`

```
    {
        std::string input_sql = "SELECT CAST(5.3 AS BIGINT);";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class SelectStatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `BetweenExpr`

```
                EXPECT_EQ(select_statement->where_expr_->type_, ParsedExprType::kBetween);
                auto *between_expr = (BetweenExpr *)(select...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bad`

```

TEST_F(SelectStatementParsingTest, bad_test1) {

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bad_knn_test`

```

TEST_F(SelectStatementParsingTest, bad_knn_test) {

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bad_search_test`

```

TEST_F(SelectStatementParsingTest, bad_search_test) {

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bad_test1`

```

TEST_F(SelectStatementParsingTest, bad_test1) {

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `base_statement`

```
import internal_types;
import base_statement;
import select_statement;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bbb`

```
    {
        std::string input_sql = "SELECT * FROM t1, (SELECT a AS aa FROM aaa) AS t2, (SELECT b AS bb FROM bbb) AS t3";
        parser->Parse(inpu...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `between_expr`

```
import subquery_expr;
import between_expr;
import cast_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bigint`

```
        MATCH VECTOR (c1, [1, 2], 'integer', 'l2', 3),
        MATCH VECTOR (c1, [3, 10, 1111], 'bigint', 'cosine', 3),
        MATCH VECTOR (c1, [1.0...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bit`

```
    {
        // bit which length should be aligned with 8
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0],...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bit_idx`

```
        uint8_t embedding_unit = 0;
        for (long bit_idx = 0; bit_idx < 8; ++bit_idx) {
            if (vec4[i * 8 + bit_idx] == 1) {
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `bool_value_`

```
            EXPECT_EQ(const_expr->date_value_, nullptr);
            EXPECT_EQ(const_expr->bool_value_, false);
        }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## C

### `CASE`

```
    {
        std::string input_sql = "SELECT MIN(CASE WHEN c = 'xxx' THEN d ELSE 1 END) FROM s3.tx;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `CAST`

```
    {
        std::string input_sql = "SELECT CAST(5.3 AS BIGINT);";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `CaseExpr`

```
                EXPECT_EQ((*func_expr->arguments_)[0]->type_, ParsedExprType::kCase);
                CaseExpr *case_expr = (CaseExpr *)(*func_expr->a...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `CastExpr`

```
            SelectStatement *select = (SelectStatement *)((*result->statements_ptr_)[0]);
            auto *cast_expr = (CastExpr *)(*(select->select_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `ColumnExpr`

```
            EXPECT_EQ((*select_statement->select_list_)[0]->type_, ParsedExprType::kColumn);
            auto *col_expr = (ColumnExpr *)(*select_state...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `ConstantExpr`

```
            EXPECT_EQ((*select_statement->select_list_)[0]->type_, ParsedExprType::kConstant);
            auto *const_expr = (ConstantExpr *)(*select...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `CrossProductReference`

```

            CrossProductReference *cross1 = (CrossProductReference *)(select_statement->table_ref_);
            TableReference *t1 = (TableReference...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `c_expr`

```
            EXPECT_EQ((*select_statement->select_list_)[1]->type_, ParsedExprType::kFunction);
            auto *func_expr = (FunctionExpr *)(*select_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `case_check_array_`

```
                EXPECT_EQ(case_expr->expr_, nullptr);
                WhenThen *when_then = (*case_expr->case_check_array_)[0];
                EXPECT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `case_col_expr`

```
                EXPECT_EQ(case_expr->expr_->type_, ParsedExprType::kColumn);
                auto *case_col_expr = (ColumnExpr *)(case_expr->expr_);
 ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `case_expr`

```
import search_expr;
import case_expr;
import subquery_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cast`

```
import between_expr;
import cast_expr;
import knn_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cast_expr`

```
import between_expr;
import cast_expr;
import knn_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `char`

```
        }
        EXPECT_EQ(((char *)knn_expr4->embedding_data_ptr_)[i], static_cast<char>(embedding_unit));
    }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `child0_args`

```
                EXPECT_EQ(having_expr->arguments_->size(), 2u);
                auto child0_args = (*having_expr->arguments_)[0];
                auto...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `child0_function_arg_col_expr`

```
                EXPECT_EQ(child0_function_arg_expr->type_, ParsedExprType::kColumn);
                auto *child0_function_arg_col_expr = (ColumnExpr ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `child0_function_arg_expr`

```
                EXPECT_EQ(child0_function_expr->arguments_->size(), 1u);
                auto child0_function_arg_expr = (*child0_function_expr->argum...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `child0_function_expr`

```
                EXPECT_EQ(child0_args->type_, ParsedExprType::kFunction);
                auto *child0_function_expr = (FunctionExpr *)child0_args;
  ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `child1_args`

```
                auto child0_args = (*having_expr->arguments_)[0];
                auto child1_args = (*having_expr->arguments_)[1];
                EX...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `child1_args_expr`

```
                EXPECT_EQ(child1_args->type_, ParsedExprType::kConstant);
                auto *child1_args_expr = (ConstantExpr *)child1_args;
      ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class SelectStatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `col0_expr`

```
                EXPECT_EQ((*select_statement->select_list_)[0]->type_, ParsedExprType::kColumn);
                auto *col0_expr = (ColumnExpr *)(*sel...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `col1_expr`

```
                EXPECT_EQ((*select_statement->select_list_)[1]->type_, ParsedExprType::kFunction);
                auto *col1_expr = (FunctionExpr *)(...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `col1_left`

```
                        EXPECT_EQ(func_expr->func_name_, "=");
                        ColumnExpr *col1_left = (ColumnExpr *)(*func1_expr->arguments_)...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `col1_right`

```
                        ColumnExpr *col1_left = (ColumnExpr *)(*func1_expr->arguments_)[0];
                        ColumnExpr *col1_right = (ColumnEx...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `col_expr`

```
            EXPECT_EQ((*select_statement->select_list_)[0]->type_, ParsedExprType::kColumn);
            auto *col_expr = (ColumnExpr *)(*select_state...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `col_left`

```
                    EXPECT_EQ(func_expr->func_name_, "=");
                    ColumnExpr *col_left = (ColumnExpr *)(*func_expr->arguments_)[0];
     ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `col_right`

```
                    ColumnExpr *col_left = (ColumnExpr *)(*func_expr->arguments_)[0];
                    ColumnExpr *col_right = (ColumnExpr *)(*func...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `column_alias_array_`

```
            EXPECT_STREQ(t1->alias_->alias_, "xxx");
            EXPECT_EQ((*t1->alias_->column_alias_array_)[0], "a");
            EXPECT_EQ((*t1->al...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `column_arg_expr`

```
                EXPECT_EQ(arg_expr->type_, ParsedExprType::kColumn);
                auto *column_arg_expr = (ColumnExpr *)arg_expr;
                E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `column_expr`

```
import parsed_expr;
import column_expr;
import constant_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `column_expr_`

```
    EXPECT_EQ(knn_expr0->distance_type_, KnnDistanceType::kL2);
    auto *knn0_col_expr = (ColumnExpr *)(knn_expr0->column_expr_);
    EXPECT_EQ(knn0_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `condition_`

```
                    EXPECT_EQ(join_ref_ptr->alias_, nullptr);
                    EXPECT_EQ(join_ref_ptr->condition_->type_, ParsedExprType::kFunction...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `const_expr`

```
            EXPECT_EQ((*select_statement->select_list_)[0]->type_, ParsedExprType::kConstant);
            auto *const_expr = (ConstantExpr *)(*select...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `constant_expr`

```
import column_expr;
import constant_expr;
import function_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cosine`

```
        // bit only support hamming
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0,0,1,0,1,0,1,1,0,0], 'bit...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `count`

```
    {
        std::string input_sql = "SELECT count(distinct a), count(b) AS c FROM s3.t2;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cout`

```
        parser->Parse(input_sql, result.get());
        //        std::cout << result->error_message_ << std::endl;
        EXPECT_FALSE(result->error...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cross`

```
import join_reference;
import cross_product_reference;
import subquery_reference;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cross1`

```

            CrossProductReference *cross1 = (CrossProductReference *)(select_statement->table_ref_);
            TableReference *t1 = (TableReference...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cross_left`

```
            CrossProductReference *cross = (CrossProductReference *)(select->table_ref_);
            TableReference *cross_left = (TableReference *)(...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cross_product_reference`

```
import join_reference;
import cross_product_reference;
import subquery_reference;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `cross_right`

```
            TableReference *cross_left = (TableReference *)(cross->tables_[0]);
            TableReference *cross_right = (TableReference *)(cross->ta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## D

### `DAYS`

```
    {
        std::string input_sql = "SELECT * FROM t where a = cast ('2023-01-01' as date) - INTERVAL 15 DAYS;";
        parser->Parse(input_sql, re...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `DESC`

```
    {
        std::string input_sql = "SELECT a, b FROM s3.t2 ORDER BY a, b DESC;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `data_type_`

```
            EXPECT_FLOAT_EQ(arg1_expr->double_value_, 5.3);
            EXPECT_EQ(cast_expr->data_type_.type(), LogicalType::kBigInt);
        }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `date`

```
            auto *const_expr = (ConstantExpr *)(*select_statement->select_list_)[0];
            EXPECT_EQ(const_expr->date_value_, nullptr);
        ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `date_value_`

```
            auto *const_expr = (ConstantExpr *)(*select_statement->select_list_)[0];
            EXPECT_EQ(const_expr->date_value_, nullptr);
        ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `day`

```
    {
        std::string input_sql = "select a + 3 day from t1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `days`

```
    {
        std::string input_sql = "SELECT * FROM t where a = cast ('2023-01-01' as date) - INTERVAL 15 days;";
        parser->Parse(input_sql, re...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `db_name_`

```
            auto *table_ref = (TableReference *)(select_statement->table_ref_);
            EXPECT_EQ(table_ref->db_name_, "");
            EXPECT_EQ(...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `default_field`

```
        QUERY('name:dune'),
        QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)', 'default_operator=and;default_fiel...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `default_operator`

```
        QUERY('name:dune'),
        QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)', 'default_operator=and;default_fiel...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `dimension`

```
    {
        // bad dimension type double not match hamming
        std::string input_sql = "SELECT b FROM t1 WHERE a > 0 OFFSET 3;";
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `dimension_`

```
    EXPECT_EQ(knn_expr0->column_expr_->type_, ParsedExprType::kColumn);
    EXPECT_EQ(knn_expr0->dimension_, 2);
    EXPECT_EQ(knn_expr0->embedding_da...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `distance_type_`

```
    auto *knn_expr0 = (KnnExpr *)(search_expr->match_exprs_[4]);
    EXPECT_EQ(knn_expr0->distance_type_, KnnDistanceType::kL2);
    auto *knn0_col_ex...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `distinct`

```
            EXPECT_EQ(select_statement->having_expr_, nullptr);
            EXPECT_EQ(select_statement->select_distinct_, false);
            EXPECT_N...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `distinct_`

```
            EXPECT_EQ(select_statement->having_expr_, nullptr);
            EXPECT_EQ(select_statement->select_distinct_, false);
            EXPECT_N...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `double`

```
            EXPECT_EQ(const_expr->integer_value_, 1);
            EXPECT_FLOAT_EQ(const_expr->double_value_, 0);
            EXPECT_EQ(const_expr->int...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `double_value_`

```
            EXPECT_EQ(const_expr->integer_value_, 1);
            EXPECT_FLOAT_EQ(const_expr->double_value_, 0);
            EXPECT_EQ(const_expr->int...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `duna`

```
        QUERY('name:dune'),
        QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)', 'default_operator=and;default_fiel...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `dune`

```
    SEARCH
        MATCH TEXT ('author^2,name^5', 'frank dune'),
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_sh...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## E

### `ELSE`

```
    {
        std::string input_sql = "SELECT MIN(CASE WHEN c = 'xxx' THEN d ELSE 1 END) FROM s3.tx;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `END`

```
    {
        std::string input_sql = "SELECT MIN(CASE WHEN c = 'xxx' THEN d ELSE 1 END) FROM s3.tx;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `EXISTS`

```
    {
        std::string input_sql = "SELECT * FROM s3.t2 WHERE a = (SELECT MIN(c) FROM t1) AND EXISTS (SELECT * FROM test WHERE x < y);";
        pa...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `EXPECT_EQ`

```
        for (auto &statement : *result->statements_ptr_) {
            EXPECT_EQ(statement->type_, StatementType::kSelect);
            auto *select_s...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `EXPECT_FLOAT_EQ`

```
            EXPECT_EQ(const_expr->integer_value_, 1);
            EXPECT_FLOAT_EQ(const_expr->double_value_, 0);
            EXPECT_EQ(const_expr->int...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `EXPECT_NE`

```
            EXPECT_EQ(select_statement->select_distinct_, false);
            EXPECT_NE(select_statement->select_list_, nullptr);
            EXPECT_E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
                    auto *const_expr = (ConstantExpr *)((*f_expr->arguments_)[1]);
                    EXPECT_STREQ(const_expr->str_value_, "xxx");
  ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `EXPECT_TRUE`

```

        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `EmbeddingDataType`

```
    EXPECT_EQ(knn_expr0->dimension_, 2);
    EXPECT_EQ(knn_expr0->embedding_data_type_, EmbeddingDataType::kElemInt32);
    std::vector<i32> vec0 = {1...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `else`

```
                }
                EXPECT_EQ(case_expr->else_expr_->type_, ParsedExprType::kConstant);
                {
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `else_expr_`

```
                }
                EXPECT_EQ(case_expr->else_expr_->type_, ParsedExprType::kConstant);
                {
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `embedding_data_ptr_`

```
    for (long i = 0; i < knn_expr0->dimension_; ++i) {
        EXPECT_EQ(((i32 *)knn_expr0->embedding_data_ptr_)[i], vec0[i]);
    }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `embedding_data_type_`

```
    EXPECT_EQ(knn_expr0->dimension_, 2);
    EXPECT_EQ(knn_expr0->embedding_data_type_, EmbeddingDataType::kElemInt32);
    std::vector<i32> vec0 = {1...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `embedding_size`

```
    // [1,0,1,0,1,1,0,0], 8
    long embedding_size = knn_expr4->dimension_ / 8;
    std::vector<i64> vec4 = {1, 0, 1, 0, 1, 1, 0, 0};
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `embedding_unit`

```
    for (long i = 0; i < embedding_size; ++i) {
        uint8_t embedding_unit = 0;
        for (long bit_idx = 0; bit_idx < 8; ++bit_idx) {
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `empty`

```

        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `endl`

```
        parser->Parse(input_sql, result.get());
        //        std::cout << result->error_message_ << std::endl;
        EXPECT_FALSE(result->error...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `error_message_`

```

        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `expr_`

```
            auto *select_statement = (SelectStatement *)(statement);
            EXPECT_EQ(select_statement->where_expr_, nullptr);
            EXPECT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `extract`

```
    {
        std::string input_sql = "SELECT extract('year' from date '2025-03-04'); \
		                    SELECT * FROM t1 WHERE extract('year' fr...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `extract_year`

```
            auto *func_expr = (FunctionExpr *)(*(select->select_list_))[0];
            EXPECT_EQ(func_expr->func_name_, "extract_year");
            ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## F

### `FROM`

```
    {
        std::string input_sql = "SELECT a, AVG(b) AS c FROM t1 GROUP BY a HAVING AVG(b) < 3.2";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `FUSION`

```
        MATCH VECTOR (c1, [1.00, 2.00], 'float', 'ip', 3),
        FUSION('rrf', 'rank_constant=60')
    WHERE a > 0
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `FunctionExpr`

```
                EXPECT_EQ((*select_statement->select_list_)[1]->type_, ParsedExprType::kFunction);
                auto *col1_expr = (FunctionExpr *)(...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `f32`

```
    EXPECT_EQ(knn_expr5->embedding_data_type_, EmbeddingDataType::kElemFloat);
    std::vector<f32> vec5 = {1.00, 2.00};
    for (long i = 0; i < knn_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `f64`

```
    EXPECT_EQ(knn_expr2->embedding_data_type_, EmbeddingDataType::kElemDouble);
    std::vector<f64> vec2 = {1.00, 2.00};
    for (long i = 0; i < knn...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `f_expr`

```
                {
                    auto *f_expr = (FunctionExpr *)(when_then->when_);
                    EXPECT_EQ((*f_expr->arguments_)[0]->type_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `false`

```
            EXPECT_EQ(select_statement->having_expr_, nullptr);
            EXPECT_EQ(select_statement->select_distinct_, false);
            EXPECT_N...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `fields_`

```
    auto *match_expr0 = (MatchExpr *)(search_expr->match_exprs_[0]);
    EXPECT_EQ(match_expr0->fields_, std::string("author^2,name^5"));
    EXPECT_E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `float`

```
        MATCH VECTOR (c1, [1,0,1,0,1,1,0,0], 'bit', 'hamming', 3),
        MATCH VECTOR (c1, [1.00, 2.00], 'float', 'ip', 3),
        FUSION('rrf', 'r...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `frank`

```
    SEARCH
        MATCH TEXT ('author^2,name^5', 'frank dune'),
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_sh...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `from`

```
    {
        std::string input_sql = "select a from t1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `full`

```
		                    SELECT * FROM t1 right join t2 on x = y; \
		                    SELECT * FROM t1 full join t2 on x = y; \
                     ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `func1_expr`

```
                        EXPECT_EQ(nested_join_ref->condition_->type_, ParsedExprType::kFunction);
                        auto *func1_expr = (Function...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `func_arg_col_expr`

```
            EXPECT_EQ(func_arg_expr->type_, ParsedExprType::kColumn);
            auto *func_arg_col_expr = (ColumnExpr *)func_arg_expr;
            E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `func_arg_expr`

```
                    EXPECT_EQ(func_args[0]->type_, ParsedExprType::kColumn);
                    auto *func_arg_expr = (ColumnExpr *)func_args[0];
   ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `func_args`

```

                    auto &func_args = *arg_expr->arguments_;
                    EXPECT_EQ(func_args.size(), 1u);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `func_expr`

```
            EXPECT_EQ((*select_statement->select_list_)[1]->type_, ParsedExprType::kFunction);
            auto *func_expr = (FunctionExpr *)(*select_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `func_name_`

```
                auto *col1_expr = (FunctionExpr *)(*select_statement->select_list_)[1];
                EXPECT_EQ(col1_expr->func_name_, "sum");
     ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `function`

```
import constant_expr;
import function_expr;
import knn_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `function_expr`

```
import constant_expr;
import function_expr;
import knn_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `fusion_expr`

```

    EXPECT_EQ(search_expr->fusion_exprs_.size(), 1);
    EXPECT_NE(search_expr->fusion_exprs_[0], nullptr);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `fusion_exprs_`

```

    EXPECT_EQ(search_expr->fusion_exprs_.size(), 1);
    EXPECT_NE(search_expr->fusion_exprs_[0], nullptr);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `fuzziness`

```
        MATCH TEXT ('author^2,name^5', 'frank dune'),
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## G

### `GROUP`

```
    {
        std::string input_sql = "SELECT a, AVG(b) AS c FROM t1 GROUP BY a HAVING AVG(b) < 3.2";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `get`

```
        std::string input_sql = "select a from t1;";
        parser->Parse(input_sql, result.get());

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import sql_parser;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `good_search_test`

```

TEST_F(SelectStatementParsingTest, good_search_test) {

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `good_test1`

```

TEST_F(SelectStatementParsingTest, good_test1) {
    using namespace infinity;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `good_test2`

```

TEST_F(SelectStatementParsingTest, good_test2) {
    using namespace infinity;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `good_test3`

```

TEST_F(SelectStatementParsingTest, good_test3) {
    using namespace infinity;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `good_test4`

```

TEST_F(SelectStatementParsingTest, good_test4) {
    using namespace infinity;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `group_by_list_`

```

            EXPECT_EQ(select_statement->group_by_list_, nullptr);
            EXPECT_EQ(select_statement->having_expr_, nullptr);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## H

### `HAVING`

```
    {
        std::string input_sql = "SELECT a, AVG(b) AS c FROM t1 GROUP BY a HAVING AVG(b) < 3.2";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `hamming`

```
    {
        // bad dimension type double not match hamming
        std::string input_sql = "SELECT b FROM t1 WHERE a > 0 OFFSET 3;";
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `having_expr`

```
            EXPECT_EQ(select_statement->group_by_list_, nullptr);
            EXPECT_EQ(select_statement->having_expr_, nullptr);
            EXPECT_E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `having_expr_`

```
            EXPECT_EQ(select_statement->group_by_list_, nullptr);
            EXPECT_EQ(select_statement->having_expr_, nullptr);
            EXPECT_E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## I

### `INNER`

```
    {
        std::string input_sql = "SELECT t1.a, t2.b, SUM(t2.price) FROM t3 INNER JOIN t1 ON t3.c = t1.c \
                           OUTER JOIN t...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `INT64_MAX`

```
                auto *col0_expr = (ConstantExpr *)(*select_statement->select_list_)[3];
                EXPECT_EQ(col0_expr->integer_value_, INT64_MAX...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `INT64_MIN`

```
                auto *col0_expr = (ConstantExpr *)(*select_statement->select_list_)[4];
                EXPECT_EQ(col0_expr->integer_value_, INT64_MIN...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `INTERVAL`

```
    {
        std::string input_sql = "SELECT * FROM t where a = cast ('2023-01-01' as date) - INTERVAL 15 days;";
        parser->Parse(input_sql, re...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `i32`

```
    EXPECT_EQ(knn_expr0->embedding_data_type_, EmbeddingDataType::kElemInt32);
    std::vector<i32> vec0 = {1, 2};
    for (long i = 0; i < knn_expr0-...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `i64`

```
    EXPECT_EQ(knn_expr1->embedding_data_type_, EmbeddingDataType::kElemInt64);
    std::vector<i64> vec1 = {3, 10, 1111};
    for (long i = 0; i < knn...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.sql_select_statement;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.sql_select_statement;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `inner`

```
        std::string input_sql = "SELECT * FROM t1 join t2 on x = y; \
		                    SELECT * FROM t1 inner join t2 on x = y; \
		             ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `input_sql`

```
    {
        std::string input_sql = "select a from t1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `integer`

```
            EXPECT_EQ(const_expr->str_value_, nullptr);
            EXPECT_EQ(const_expr->integer_value_, 1);
            EXPECT_FLOAT_EQ(const_expr->...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `integer_value_`

```
            EXPECT_EQ(const_expr->str_value_, nullptr);
            EXPECT_EQ(const_expr->integer_value_, 1);
            EXPECT_FLOAT_EQ(const_expr->...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import base_statement;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `interval_type_`

```
            EXPECT_FLOAT_EQ(const_expr->double_value_, 0);
            EXPECT_EQ(const_expr->interval_type_, TimeUnit::kInvalidUnit);
            EXPE...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## J

### `JOIN`

```
    {
        std::string input_sql = "SELECT t1.a, t2.b, SUM(t2.price) FROM t3 INNER JOIN t1 ON t3.c = t1.c \
                           OUTER JOIN t...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `JoinReference`

```
            {
                auto *join_ref_ptr = (JoinReference *)(select_statement->table_ref_);
                {
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `JoinType`

```
                    EXPECT_EQ(col_right->names_[1], "d");
                    EXPECT_EQ(join_ref_ptr->join_type_, JoinType::kFull);
                  ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `join`

```
import table_reference;
import join_reference;
import cross_product_reference;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `join_ref_ptr`

```
            {
                auto *join_ref_ptr = (JoinReference *)(select_statement->table_ref_);
                {
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `join_reference`

```
import table_reference;
import join_reference;
import cross_product_reference;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `join_type_`

```
                    EXPECT_EQ(col_right->names_[1], "d");
                    EXPECT_EQ(join_ref_ptr->join_type_, JoinType::kFull);
                  ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `KnnDistanceType`

```
    auto *knn_expr0 = (KnnExpr *)(search_expr->match_exprs_[4]);
    EXPECT_EQ(knn_expr0->distance_type_, KnnDistanceType::kL2);
    auto *knn0_col_ex...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `KnnExpr`

```

    auto *knn_expr0 = (KnnExpr *)(search_expr->match_exprs_[4]);
    EXPECT_EQ(knn_expr0->distance_type_, KnnDistanceType::kL2);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn0_col_expr`

```
    EXPECT_EQ(knn_expr0->distance_type_, KnnDistanceType::kL2);
    auto *knn0_col_expr = (ColumnExpr *)(knn_expr0->column_expr_);
    EXPECT_EQ(knn0_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn1_col_expr`

```
    EXPECT_EQ(knn_expr1->distance_type_, KnnDistanceType::kCosine);
    auto *knn1_col_expr = (ColumnExpr *)(knn_expr1->column_expr_);
    EXPECT_EQ(k...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn2_col_expr`

```
    EXPECT_EQ(knn_expr2->distance_type_, KnnDistanceType::kCosine);
    auto *knn2_col_expr = (ColumnExpr *)(knn_expr2->column_expr_);
    EXPECT_EQ(k...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn3_col_expr`

```
    EXPECT_EQ(knn_expr3->distance_type_, KnnDistanceType::kInnerProduct);
    auto *knn3_col_expr = (ColumnExpr *)(knn_expr3->column_expr_);
    EXPEC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn4_col_expr`

```
    EXPECT_EQ(knn_expr4->distance_type_, KnnDistanceType::kHamming);
    auto *knn4_col_expr = (ColumnExpr *)(knn_expr0->column_expr_);
    EXPECT_EQ(...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn5_col_expr`

```
    EXPECT_EQ(knn_expr5->distance_type_, KnnDistanceType::kInnerProduct);
    auto *knn5_col_expr = (ColumnExpr *)(knn_expr5->column_expr_);
    EXPEC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn_expr`

```
import function_expr;
import knn_expr;
import match_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn_expr0`

```

    auto *knn_expr0 = (KnnExpr *)(search_expr->match_exprs_[4]);
    EXPECT_EQ(knn_expr0->distance_type_, KnnDistanceType::kL2);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn_expr1`

```

    auto *knn_expr1 = (KnnExpr *)(search_expr->match_exprs_[5]);
    EXPECT_EQ(knn_expr1->distance_type_, KnnDistanceType::kCosine);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn_expr2`

```

    auto *knn_expr2 = (KnnExpr *)(search_expr->match_exprs_[6]);
    EXPECT_EQ(knn_expr2->distance_type_, KnnDistanceType::kCosine);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn_expr3`

```

    auto *knn_expr3 = (KnnExpr *)(search_expr->match_exprs_[7]);
    EXPECT_EQ(knn_expr3->distance_type_, KnnDistanceType::kInnerProduct);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn_expr4`

```

    auto *knn_expr4 = (KnnExpr *)(search_expr->match_exprs_[8]);
    EXPECT_EQ(knn_expr4->distance_type_, KnnDistanceType::kHamming);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `knn_expr5`

```

    auto *knn_expr5 = (KnnExpr *)(search_expr->match_exprs_[9]);
    EXPECT_EQ(knn_expr5->distance_type_, KnnDistanceType::kInnerProduct);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `LIMIT`

```
        // bit which length should be aligned with 8
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0], 'bit'...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `LiteralType`

```
                    auto *arg1_constant_expr = (ConstantExpr *)(arg1_expr);
                    EXPECT_EQ(arg1_constant_expr->literal_type_, LiteralTy...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `LogicalType`

```
            EXPECT_FLOAT_EQ(arg1_expr->double_value_, 5.3);
            EXPECT_EQ(cast_expr->data_type_.type(), LogicalType::kBigInt);
        }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `left`

```
                        EXPECT_EQ(arg01_expr->subquery_type_, SubqueryType::kScalar);
                        EXPECT_EQ(arg01_expr->left_, nullptr);
 ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `left_`

```
                        EXPECT_EQ(arg01_expr->subquery_type_, SubqueryType::kScalar);
                        EXPECT_EQ(arg01_expr->left_, nullptr);
 ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `left_func_arg`

```
                EXPECT_EQ(limit_func_expr->func_name_, "+");
                auto *left_func_arg = (ConstantExpr *)((*limit_func_expr->arguments_)[0])...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `left_ref_ptr`

```
                        {
                            auto *left_ref_ptr = (TableReference *)(nested_join_ref->left_);
                            EXP...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `length`

```
    {
        // bit which length should be aligned with 8
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0],...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `limit_expr_`

```
            {
                EXPECT_EQ(select->limit_expr_->type_, ParsedExprType::kFunction);
                auto *limit_func_expr = (FunctionExpr ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `limit_func_expr`

```
                EXPECT_EQ(select->limit_expr_->type_, ParsedExprType::kFunction);
                auto *limit_func_expr = (FunctionExpr *)(select->lim...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `literal_type_`

```
                    auto *arg1_constant_expr = (ConstantExpr *)(arg1_expr);
                    EXPECT_EQ(arg1_constant_expr->literal_type_, LiteralTy...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `logical_type`

```
import sql_parser;
import logical_type;
import internal_types;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `long`

```
    std::vector<i32> vec0 = {1, 2};
    for (long i = 0; i < knn_expr0->dimension_; ++i) {
        EXPECT_EQ(((i32 *)knn_expr0->embedding_data_ptr_)[i...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `lower_bound_`

```
                {
                    auto *arg1_expr = between_expr->lower_bound_;
                    EXPECT_EQ(arg1_expr->type_, ParsedExprType::kC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## M

### `MATCH`

```
        // bad dimension type double not match hamming
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1.0, 2.0], 'double'...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `MAX`

```
                auto *col0_expr = (ConstantExpr *)(*select_statement->select_list_)[3];
                EXPECT_EQ(col0_expr->integer_value_, INT64_MAX...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `MIN`

```
                auto *col0_expr = (ConstantExpr *)(*select_statement->select_list_)[4];
                EXPECT_EQ(col0_expr->integer_value_, INT64_MIN...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `MatchExpr`

```
    EXPECT_EQ(search_expr->match_exprs_.size(), 10u);
    auto *match_expr0 = (MatchExpr *)(search_expr->match_exprs_[0]);
    EXPECT_EQ(match_expr0->...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `make_shared`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `match`

```
import knn_expr;
import match_expr;
import search_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `match_expr`

```
import knn_expr;
import match_expr;
import search_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `match_expr0`

```
    EXPECT_EQ(search_expr->match_exprs_.size(), 10u);
    auto *match_expr0 = (MatchExpr *)(search_expr->match_exprs_[0]);
    EXPECT_EQ(match_expr0->...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `match_expr1`

```
    EXPECT_EQ(match_expr0->options_text_.empty(), true);
    auto *match_expr1 = (MatchExpr *)(search_expr->match_exprs_[1]);
    EXPECT_EQ(match_expr...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `match_exprs_`

```

    EXPECT_EQ(search_expr->match_exprs_.size(), 10u);
    auto *match_expr0 = (MatchExpr *)(search_expr->match_exprs_[0]);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `matching_text_`

```
    EXPECT_EQ(match_expr0->fields_, std::string("author^2,name^5"));
    EXPECT_EQ(match_expr0->matching_text_, std::string("frank dune"));
    EXPECT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `method_`

```
    auto *fusion_expr = search_expr->fusion_exprs_[0];
    EXPECT_EQ(fusion_expr->method_, std::string("rrf"));

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `min`

```
                            auto *subquery_func_expr = (FunctionExpr *)(*subquery_select->select_list_)[0];
                            EXPECT_EQ(subq...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `minimum_should_match`

```
        MATCH TEXT ('author^2,name^5', 'frank dune'),
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## N

### `name`

```

using namespace infinity;
class SelectStatementParsingTest : public BaseTest {};
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `names_`

```
            auto *col_expr = (ColumnExpr *)(*select_statement->select_list_)[0];
            EXPECT_EQ(col_expr->names_[0], "a");
            EXPECT_E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class SelectStatementParsingTest : public BaseTest {};
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `natural`

```
                            SELECT * FROM t1 outer join t2 on x = y; \
		                    SELECT * FROM t1 natural join t2; \
		                   ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `nested`

```
    {
        std::string input_sql = "select a, sum(b), function(c, nested(d)) from t1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `nested_join_ref`

```
                    EXPECT_EQ(join_ref_ptr->left_->type_, TableRefType::kJoin);
                    auto *nested_join_ref = (JoinReference *)(join_ref...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `nullptr`

```
        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## O

### `OFFSET`

```
        // bad dimension type double not match hamming
        std::string input_sql = "SELECT b FROM t1 WHERE a > 0 OFFSET 3;";
        parser->Parse...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `ORDER`

```
    {
        std::string input_sql = "SELECT a, b FROM s3.t2 ORDER BY a, b DESC;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `OUTER`

```
        std::string input_sql = "SELECT t1.a, t2.b, SUM(t2.price) FROM t3 INNER JOIN t1 ON t3.c = t1.c \
                           OUTER JOIN t2 ON t...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `OrderType`

```
            {
                EXPECT_EQ((*select_statement->order_by_list_)[0]->type_, OrderType::kAsc);
                EXPECT_EQ((*select_statement-...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `offset`

```
    {
        std::string input_sql = "SELECT * FROM t1 limit 1 + 1 offset 2 + 2; \
		                    SELECT * FROM t1 limit (SELECT MIN(x) FROM t...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `offset_expr_`

```
            {
                EXPECT_EQ(select->offset_expr_->type_, ParsedExprType::kFunction);
                auto *offset_func_expr = (FunctionExp...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `offset_func_expr`

```
                EXPECT_EQ(select->offset_expr_->type_, ParsedExprType::kFunction);
                auto *offset_func_expr = (FunctionExpr *)(select->o...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `only`

```
    {
        // bit only support hamming
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0,0,1,0,1,0,1,1,0,0]...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `operator`

```
        MATCH TEXT ('author^2,name^5', 'frank dune'),
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `options_text_`

```
    EXPECT_EQ(match_expr0->matching_text_, std::string("frank dune"));
    EXPECT_EQ(match_expr0->options_text_.empty(), true);
    auto *match_expr1 ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `order_by_list_`

```

            EXPECT_NE(select_statement->order_by_list_, nullptr);
            EXPECT_EQ(select_statement->order_by_list_->size(), 2u);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `outer`

```
		                    SELECT * FROM t1 full join t2 on x = y; \
                            SELECT * FROM t1 outer join t2 on x = y; \
		             ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## P

### `Parse`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `ParsedExprType`

```
            EXPECT_EQ(select_statement->select_list_->size(), 1u);
            EXPECT_EQ((*select_statement->select_list_)[0]->type_, ParsedExprType::...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `ParserResult`

```
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::make_shared<ParserResult>();

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `page_count`

```
        QUERY('name:dune'),
        QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)', 'default_operator=and;default_fiel...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `parsed_expr`

```
import select_statement;
import parsed_expr;
import column_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `parser`

```
import global_resource_usage;
import sql_parser;
import logical_type;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `parser_result`

```
import subquery_reference;
import parser_result;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `price`

```
    {
        std::string input_sql = "SELECT t1.a, t2.b, SUM(t2.price) FROM t3 INNER JOIN t1 ON t3.c = t1.c \
                           OUTER JOIN t...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class SelectStatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## Q

### `QUERY`

```
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_should_match=1'),
        QUERY('name:dune'),
        QUERY('_exist...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `query_expr0`

```

    auto *query_expr0 = (MatchExpr *)(search_expr->match_exprs_[2]);
    EXPECT_EQ(query_expr0->matching_text_, std::string("name:dune"));
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `query_expr1`

```
    EXPECT_EQ(query_expr0->options_text_.empty(), true);
    auto *query_expr1 = (MatchExpr *)(search_expr->match_exprs_[3]);
    EXPECT_EQ(query_expr...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## R

### `Reset`

```

        result->Reset();
    }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `rank_constant`

```
        MATCH VECTOR (c1, [1.00, 2.00], 'float', 'ip', 3),
        FUSION('rrf', 'rank_constant=60')
    WHERE a > 0
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `result`

```
import subquery_reference;
import parser_result;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `right_`

```
                    EXPECT_EQ(join_ref_ptr->join_type_, JoinType::kFull);
                    EXPECT_EQ(join_ref_ptr->right_->type_, TableRefType::kTa...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `right_func_arg`

```
                auto *left_func_arg = (ConstantExpr *)((*limit_func_expr->arguments_)[0]);
                auto *right_func_arg = (ConstantExpr *)((*l...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `right_ref_ptr`

```
                    {
                        auto *right_ref_ptr = (TableReference *)(join_ref_ptr->right_);
                        EXPECT_EQ(right_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `rrf`

```
        MATCH VECTOR (c1, [1.00, 2.00], 'float', 'ip', 3),
        FUSION('rrf', 'rank_constant=60')
    WHERE a > 0
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## S

### `SEARCH`

```
        // bad dimension type double not match hamming
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1.0, 2.0], 'double'...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SELECT`

```
    {
        std::string input_sql = "SELECT 10 - 20, 10 + -20, 10+-5.2, 9223372036854775807, -9223372036854775808";
        parser->Parse(input_sql,...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SELECt`

```
        std::string input_sql = "SELECT * FROM t1; \
                            SELECt * FROM t2; ";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SQLParser`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SUM`

```
    {
        std::string input_sql = "SELECT t1.a, t2.b, SUM(t2.price) FROM t3 INNER JOIN t1 ON t3.c = t1.c \
                           OUTER JOIN t...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SearchExpr`

```
    EXPECT_EQ(select_statement->search_expr_->type_, ParsedExprType::kSearch);
    auto *search_expr = (SearchExpr *)(select_statement->search_expr_);...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SelectStatement`

```
using namespace infinity;
class SelectStatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SelectStatementParsingTest`

```
using namespace infinity;
class SelectStatementParsingTest : public BaseTest {};

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `StatementType`

```
        for (auto &statement : *result->statements_ptr_) {
            EXPECT_EQ(statement->type_, StatementType::kSelect);
            auto *select_s...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SubqueryExpr`

```
                    {
                        auto *arg01_expr = (SubqueryExpr *)(*arg0_func_expr->arguments_)[1];
                        EXPECT_EQ(a...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SubqueryReference`

```
            EXPECT_EQ(cross1->tables_[1]->type_, TableRefType::kSubquery);
            SubqueryReference *t2 = (SubqueryReference *)(cross1->tables_[1...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `SubqueryType`

```
                        auto *arg01_expr = (SubqueryExpr *)(*arg0_func_expr->arguments_)[1];
                        EXPECT_EQ(arg01_expr->subquery_ty...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `search_expr`

```
import match_expr;
import search_expr;
import case_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `search_expr_`

```
    auto *select_statement = (SelectStatement *)(statement);
    EXPECT_NE(select_statement->search_expr_, nullptr);

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `select`

```

module infinity_core:ut.sql_select_statement;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `select1`

```

        SelectStatement *select1 = (SelectStatement *)((*result->statements_ptr_)[0]);
        EXPECT_NE(select1->table_ref_, nullptr);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `select2`

```

        SelectStatement *select2 = (SelectStatement *)((*result->statements_ptr_)[1]);
        EXPECT_NE(select2->table_ref_, nullptr);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `select_`

```

module infinity_core:ut.sql_select_statement;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `select_distinct_`

```
            EXPECT_EQ(select_statement->having_expr_, nullptr);
            EXPECT_EQ(select_statement->select_distinct_, false);
            EXPECT_N...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `select_list_`

```
            EXPECT_EQ(select_statement->select_distinct_, false);
            EXPECT_NE(select_statement->select_list_, nullptr);
            EXPECT_E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `select_statement`

```

module infinity_core:ut.sql_select_statement;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `select_statement_`

```
            EXPECT_STREQ(t2->alias_->alias_, "t2");
            SelectStatement *t2_select = (SelectStatement *)(t2->select_statement_);
            E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `shared_ptr`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `should`

```
    {
        // bit which length should be aligned with 8
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0],...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `size`

```
            EXPECT_NE(select_statement->select_list_, nullptr);
            EXPECT_EQ(select_statement->select_list_->size(), 1u);
            EXPECT_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `sql_parser`

```
import global_resource_usage;
import sql_parser;
import logical_type;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `sql_select_statement`

```

module infinity_core:ut.sql_select_statement;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `star`

```
            EXPECT_EQ(col_expr->names_[0], "a");
            EXPECT_EQ(col_expr->star_, false);
            EXPECT_EQ(col_expr->alias_.empty(), true);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `star_`

```
            EXPECT_EQ(col_expr->names_[0], "a");
            EXPECT_EQ(col_expr->star_, false);
            EXPECT_EQ(col_expr->alias_.empty(), true);
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `statement`

```

module infinity_core:ut.sql_select_statement;

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `statements_ptr_`

```
        EXPECT_TRUE(result->error_message_.empty());
        EXPECT_FALSE(result->statements_ptr_ == nullptr);

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `static_cast`

```
        }
        EXPECT_EQ(((char *)knn_expr4->embedding_data_ptr_)[i], static_cast<char>(embedding_unit));
    }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `std`

```
    using namespace infinity;
    std::shared_ptr<SQLParser> parser = std::make_shared<SQLParser>();
    std::shared_ptr<ParserResult> result = std::m...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `str_value_`

```
            EXPECT_EQ(const_expr->date_value_, nullptr);
            EXPECT_EQ(const_expr->str_value_, nullptr);
            EXPECT_EQ(const_expr->int...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `string`

```
    {
        std::string input_sql = "select a from t1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `sub_where_func_expr`

```
                        EXPECT_EQ(subquery_select->where_expr_->type_, ParsedExprType::kFunction);
                        auto *sub_where_func_expr =...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `subquery_col_expr`

```
                        EXPECT_EQ((*subquery_select->select_list_)[0]->type_, ParsedExprType::kColumn);
                        auto *subquery_col_exp...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `subquery_expr`

```
import case_expr;
import subquery_expr;
import between_expr;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `subquery_func_arg_col_expr`

```
                            EXPECT_EQ((*subquery_func_expr->arguments_)[0]->type_, ParsedExprType::kColumn);
                            auto *subquer...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `subquery_func_expr`

```
                            EXPECT_EQ((*subquery_select->select_list_)[0]->type_, ParsedExprType::kFunction);
                            auto *subque...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `subquery_reference`

```
import cross_product_reference;
import subquery_reference;
import parser_result;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `subquery_select`

```
                        EXPECT_EQ(arg01_expr->left_, nullptr);
                        auto *subquery_select = arg01_expr->select_;
                  ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `subquery_type_`

```
                        auto *arg01_expr = (SubqueryExpr *)(*arg0_func_expr->arguments_)[1];
                        EXPECT_EQ(arg01_expr->subquery_ty...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `sum`

```
    {
        std::string input_sql = "select a, sum(b), function(c, nested(d)) from t1;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `support`

```
    {
        // bit only support hamming
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0,0,1,0,1,0,1,1,0,0]...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SelectStatementParsingTest, good_test1) {
    using namespace infinity;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `TEXT`

```
    SEARCH
        MATCH TEXT ('author^2,name^5', 'frank dune'),
        MATCH TEXT ('name', 'to the star', 'operator=OR;fuzziness=AUTO:1,5;minimum_sh...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `THEN`

```
    {
        std::string input_sql = "SELECT MIN(CASE WHEN c = 'xxx' THEN d ELSE 1 END) FROM s3.tx;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `TableRefType`

```
            EXPECT_EQ(select_statement->where_expr_, nullptr);
            EXPECT_EQ(select_statement->table_ref_->type_, TableRefType::kTable);
     ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `TableReference`

```
            EXPECT_EQ(select_statement->table_ref_->type_, TableRefType::kTable);
            auto *table_ref = (TableReference *)(select_statement->t...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `TimeUnit`

```
            EXPECT_FLOAT_EQ(const_expr->double_value_, 0);
            EXPECT_EQ(const_expr->interval_type_, TimeUnit::kInvalidUnit);
            EXPE...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `t2_select`

```
            EXPECT_STREQ(t2->alias_->alias_, "t2");
            SelectStatement *t2_select = (SelectStatement *)(t2->select_statement_);
            E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `t2_table`

```
                EXPECT_EQ(col_expr->alias_, "aa");
                auto *t2_table = (TableReference *)(t2_select->table_ref_);
                EXPECT_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `t3_select`

```
            EXPECT_STREQ(t3->alias_->alias_, "t3");
            SelectStatement *t3_select = (SelectStatement *)(t3->select_statement_);
            E...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `t3_table`

```
                EXPECT_EQ(col_expr->alias_, "bb");
                auto *t3_table = (TableReference *)(t3_select->table_ref_);
                EXPECT_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `table_name_`

```
            EXPECT_EQ(table_ref->db_name_, "");
            EXPECT_EQ(table_ref->table_name_, "t1");
            EXPECT_EQ(table_ref->alias_, nullptr)...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `table_ref`

```
import knn_expr;
import table_reference;
import join_reference;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `table_ref_`

```
            EXPECT_EQ(select_statement->where_expr_, nullptr);
            EXPECT_EQ(select_statement->table_ref_->type_, TableRefType::kTable);
     ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `table_ref_ptr`

```
            {
                auto *table_ref_ptr = (TableReference *)(select_statement->table_ref_);
                EXPECT_EQ(table_ref_ptr->alias_,...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `table_reference`

```
import knn_expr;
import table_reference;
import join_reference;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `tables_`

```
            CrossProductReference *cross1 = (CrossProductReference *)(select_statement->table_ref_);
            TableReference *t1 = (TableReference ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `then_`

```
                }
                EXPECT_EQ(when_then->then_->type_, ParsedExprType::kColumn);
                {
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `topn_`

```
    }
    EXPECT_EQ(knn_expr0->topn_, 3);

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `true`

```
            EXPECT_EQ(col_expr->star_, false);
            EXPECT_EQ(col_expr->alias_.empty(), true);
        }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `type`

```
import sql_parser;
import logical_type;
import internal_types;
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `type_`

```
        for (auto &statement : *result->statements_ptr_) {
            EXPECT_EQ(statement->type_, StatementType::kSelect);
            auto *select_s...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `UnrecoverableError`

```
            } else {
                UnrecoverableError("bit value should be 0 or 1");
            }
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `uint8_t`

```
    for (long i = 0; i < embedding_size; ++i) {
        uint8_t embedding_unit = 0;
        for (long bit_idx = 0; bit_idx < 8; ++bit_idx) {
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `upper_bound_`

```
                {
                    auto *arg3_expr = between_expr->upper_bound_;
                    EXPECT_EQ(arg3_expr->type_, ParsedExprType::kC...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class SelectStatementParsingTest : public BaseTest {};
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## V

### `VECTOR`

```
        // bad dimension type double not match hamming
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1.0, 2.0], 'double'...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `value`

```
            auto *const_expr = (ConstantExpr *)(*select_statement->select_list_)[0];
            EXPECT_EQ(const_expr->date_value_, nullptr);
        ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `value_`

```
            auto *const_expr = (ConstantExpr *)(*select_statement->select_list_)[0];
            EXPECT_EQ(const_expr->date_value_, nullptr);
        ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `vec0`

```
    EXPECT_EQ(knn_expr0->embedding_data_type_, EmbeddingDataType::kElemInt32);
    std::vector<i32> vec0 = {1, 2};
    for (long i = 0; i < knn_expr0-...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `vec1`

```
    EXPECT_EQ(knn_expr1->embedding_data_type_, EmbeddingDataType::kElemInt64);
    std::vector<i64> vec1 = {3, 10, 1111};
    for (long i = 0; i < knn...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `vec2`

```
    EXPECT_EQ(knn_expr2->embedding_data_type_, EmbeddingDataType::kElemDouble);
    std::vector<f64> vec2 = {1.00, 2.00};
    for (long i = 0; i < knn...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `vec3`

```
    EXPECT_EQ(knn_expr3->embedding_data_type_, EmbeddingDataType::kElemDouble);
    std::vector<f64> vec3 = {1.00, 2.00};
    for (long i = 0; i < knn...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `vec4`

```
    long embedding_size = knn_expr4->dimension_ / 8;
    std::vector<i64> vec4 = {1, 0, 1, 0, 1, 1, 0, 0};
    for (long i = 0; i < embedding_size; ++...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `vec5`

```
    EXPECT_EQ(knn_expr5->embedding_data_type_, EmbeddingDataType::kElemFloat);
    std::vector<f32> vec5 = {1.00, 2.00};
    for (long i = 0; i < knn_...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `vector`

```
    EXPECT_EQ(knn_expr0->embedding_data_type_, EmbeddingDataType::kElemInt32);
    std::vector<i32> vec0 = {1, 2};
    for (long i = 0; i < knn_expr0-...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `WHEN`

```
    {
        std::string input_sql = "SELECT MIN(CASE WHEN c = 'xxx' THEN d ELSE 1 END) FROM s3.tx;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `WHERE`

```
    {
        std::string input_sql = "SELECT a, b FROM s3.t2 WHERE a BETWEEN 1 AND 4;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `WhenThen`

```
                EXPECT_EQ(case_expr->expr_, nullptr);
                WhenThen *when_then = (*case_expr->case_check_array_)[0];
                EXPECT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `WithExpr`

```
            SelectStatement *select = (SelectStatement *)((*result->statements_ptr_)[0]);
            WithExpr *with0 = (*select->with_exprs_)[0];
   ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `when_`

```
                EXPECT_EQ(case_expr->expr_, nullptr);
                WhenThen *when_then = (*case_expr->case_check_array_)[0];
                EXPECT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `when_then`

```
                EXPECT_EQ(case_expr->expr_, nullptr);
                WhenThen *when_then = (*case_expr->case_check_array_)[0];
                EXPECT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `where`

```
            auto *select_statement = (SelectStatement *)(statement);
            EXPECT_EQ(select_statement->where_expr_, nullptr);
            EXPECT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `where_expr_`

```
            auto *select_statement = (SelectStatement *)(statement);
            EXPECT_EQ(select_statement->where_expr_, nullptr);
            EXPECT...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `which`

```
    {
        // bit which length should be aligned with 8
        std::string input_sql = "SELECT b FROM t1 SEARCH MATCH VECTOR (c1, [1,0,1,0,1,1,0],...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `with0`

```
            SelectStatement *select = (SelectStatement *)((*result->statements_ptr_)[0]);
            WithExpr *with0 = (*select->with_exprs_)[0];
   ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `with0_select_expr`

```
            EXPECT_EQ(with0->alias_, "t1");
            ColumnExpr *with0_select_expr = (ColumnExpr *)((*((SelectStatement *)with0->select_)->select_l...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `with0_table_ref`

```
            EXPECT_EQ(with0_select_expr->names_[0], "a");
            TableReference *with0_table_ref = (TableReference *)(((SelectStatement *)with0->...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `with1`

```
            WithExpr *with0 = (*select->with_exprs_)[0];
            WithExpr *with1 = (*select->with_exprs_)[1];

```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `with1_select_expr`

```
            EXPECT_EQ(with1->alias_, "t2");
            ColumnExpr *with1_select_expr = (ColumnExpr *)((*((SelectStatement *)with1->select_)->select_l...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `with1_table_ref`

```
            EXPECT_EQ(with1_select_expr->names_[0], "b");
            TableReference *with1_table_ref = (TableReference *)(((SelectStatement *)with1->...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `with_exprs_`

```
            SelectStatement *select = (SelectStatement *)((*result->statements_ptr_)[0]);
            WithExpr *with0 = (*select->with_exprs_)[0];
   ...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## X

### `xxx`

```
    {
        std::string input_sql = "SELECT MIN(CASE WHEN c = 'xxx' THEN d ELSE 1 END) FROM s3.tx;";
        parser->Parse(input_sql, result.get());
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `year`

```
    {
        std::string input_sql = "SELECT extract('year' from date '2025-03-04'); \
		                    SELECT * FROM t1 WHERE extract('year' fr...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


## _

### `_exists_`

```
        QUERY('name:dune'),
        QUERY('_exists_:"author" AND page_count:>200 AND (name:/star./ OR name:duna~)', 'default_operator=and;default_fiel...
```

[↑ Back to docs](sql_select_statement_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
