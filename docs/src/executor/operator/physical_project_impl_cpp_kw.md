# Keywords Index: physical_project_impl.cpp

**Source:** `src/executor/operator/physical_project_impl.cpp`
**Total Keywords:** 194

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `AnalyzerPool`

```
                    if (analyzer_name.find("standard") != std::string::npos) {
                        auto [analyzer, status] = AnalyzerPool::instanc...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `AppendValue`

```
                            Highlighter::instance().GetHighlightWithStemmer(query_terms, raw_content, output, analyzer.get());
                       ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `analyzer`

```
import :infinity_exception;
import :analyzer_pool;
import :value;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `analyzer_`

```
import :infinity_exception;
import :analyzer_pool;
import :value;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `analyzer_name`

```
                    std::vector<std::string> &query_terms = highlight_info->query_terms_;
                    std::string &analyzer_name = highlight_i...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `analyzer_pool`

```
import :infinity_exception;
import :analyzer_pool;
import :value;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `auto`

```
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<Column...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `back`

```
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(expr->ToString(), idx, expr->Type(), Set<ConstrainType>());
    //        columns.e...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `block_idx`

```
        size_t input_block_count = prev_op_state->data_block_array_.size();
        for (size_t block_idx = 0; block_idx < input_block_count; ++block_...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `blocks_column`

```
        for (size_t expr_idx = 0; expr_idx < expression_count; ++expr_idx) {
            //        std::vector<std::shared_ptr<ColumnVector>> blocks_c...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `bool`

```

bool PhysicalProject::Execute(QueryContext *, OperatorState *operator_state) {
    auto *project_operator_state = static_cast<ProjectionOperatorState...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `ColumnDef`

```
    //
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    for(i64 idx = 0; auto& expr: expressions_) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `ColumnVector`

```
        for (size_t expr_idx = 0; expr_idx < expression_count; ++expr_idx) {
            //        std::vector<std::shared_ptr<ColumnVector>> blocks_c...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `ColumnVectorType`

```
                    std::shared_ptr<ColumnVector> highlight_column = ColumnVector::Make(output_data_block->column_vectors[expr_idx]->data_type());
   ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Complete`

```
        output_data_block->Finalize();
        project_operator_state->SetComplete();
    } else {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `ConstrainType`

```
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(expr->ToString(), idx, expr-...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `CreateState`

```
            // expression state
            expr_states.emplace_back(ExpressionState::CreateState(expr));
        }
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `clear`

```

        prev_op_state->data_block_array_.clear();
        if (prev_op_state->Complete()) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `col_def`

```
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(expr->ToString(), idx, expr-...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `column_vectors`

```
            //        std::vector<std::shared_ptr<ColumnVector>> blocks_column;
            //        blocks_column.emplace_back(output_data_block->co...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `columns`

```
    //
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    for(i64 idx = 0; auto& expr: expressions_) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `const`

```

        for (const auto &expr : expressions_) {
            // expression state
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## D

### `DataBlock`

```
    if (project_operator_state->empty_source_) {
        project_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
        D...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `DataTable`

```
    //
    //    outputs_[output_table_index_] = DataTable::Make(table_def, TableType::kIntermediate);
}
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> PhysicalProject::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<Dat...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `data_block`

```
import :expression_state;
import :data_block;
import :column_vector;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `data_block_`

```
    if (project_operator_state->empty_source_) {
        project_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
        D...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `data_block_array_`

```
    if (project_operator_state->empty_source_) {
        project_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
        D...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :operator_state;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalProject::Execute(QueryContext *, OperatorState *operator_state) {
    auto *project_operator_state = static_cast<ProjectionOperatorState...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `ExpressionEvaluator`

```

        ExpressionEvaluator evaluator;
        evaluator.Init(nullptr);
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `ExpressionState`

```
        // Prepare the expression states
        std::vector<std::shared_ptr<ExpressionState>> expr_states;
        expr_states.reserve(expression_cou...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `else`

```
        project_operator_state->SetComplete();
    } else {
        OperatorState *prev_op_state = operator_state->prev_op_state_;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `emplace_back`

```
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(expr->ToString(), idx, expr->Type(), Set<ConstrainType>());
    //        columns.e...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `empty_source_`

```
    auto *project_operator_state = static_cast<ProjectionOperatorState *>(operator_state);
    if (project_operator_state->empty_source_) {
        pr...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `end`

```
                auto it = highlight_columns_.find(expr_idx);
                if (it != highlight_columns_.end()) {
                    size_t num_rows...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `evaluator`

```
import :operator_state;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `executor`

```
void PhysicalProject::Init(QueryContext *query_context) {
    //    executor.Init(expressions_);
    //
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `expr_idx`

```

        for (size_t expr_idx = 0; expr_idx < expression_count; ++expr_idx) {
            //        std::vector<std::shared_ptr<ColumnVector>> blocks_...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `expr_states`

```
        // Prepare the expression states
        std::vector<std::shared_ptr<ExpressionState>> expr_states;
        expr_states.reserve(expression_cou...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `expression`

```
import :operator_state;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `expression_count`

```

        size_t expression_count = expressions_.size();

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `expression_evaluator`

```
import :operator_state;
import :expression_evaluator;
import :expression_state;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `expression_state`

```
import :expression_evaluator;
import :expression_state;
import :data_block;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `expressions_`

```
void PhysicalProject::Init(QueryContext *query_context) {
    //    executor.Init(expressions_);
    //
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## F

### `Finalize`

```
        }
        output_data_block->Finalize();
        project_operator_state->SetComplete();
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Finalized`

```

        //    if (prev_op_state->Complete() && !prev_op_state->data_block_->Finalized()) {
        //        project_operator_state->data_block_->Fin...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `false`

```
    //    }
    //    std::shared_ptr<TableDef> table_def = TableDef::Make("project", columns, false);
    //
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `find`

```

                auto it = highlight_columns_.find(expr_idx);
                if (it != highlight_columns_.end()) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## G

### `GetAnalyzer`

```
                    if (analyzer_name.find("standard") != std::string::npos) {
                        auto [analyzer, status] = AnalyzerPool::instanc...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `GetHighlightWithStemmer`

```
                            std::string output;
                            Highlighter::instance().GetHighlightWithStemmer(query_terms, raw_content, ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `GetHighlightWithoutStemmer`

```
                            std::string output;
                            Highlighter::instance().GetHighlightWithoutStemmer(query_terms, raw_conten...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> PhysicalProject::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `GetOutputTypes`

```
        DataBlock *output_data_block = project_operator_state->data_block_array_.back().get();
        output_data_block->Init(*GetOutputTypes());

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `GetValueByIndex`

```
                        for (size_t i = 0; i < num_rows; ++i) {
                            std::string raw_content = output_data_block->column_vector...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `GetVarchar`

```
                        for (size_t i = 0; i < num_rows; ++i) {
                            std::string raw_content = output_data_block->column_vector...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `get`

```
        project_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_data_block = project_operator_st...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## H

### `HighlightInfo`

```

                    std::shared_ptr<HighlightInfo> highlight_info = it->second;
                    std::vector<std::string> &query_terms = highlight...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Highlighter`

```
                            std::string output;
                            Highlighter::instance().GetHighlightWithStemmer(query_terms, raw_content, ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `highlight_column`

```

                auto it = highlight_columns_.find(expr_idx);
                if (it != highlight_columns_.end()) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `highlight_columns_`

```

                auto it = highlight_columns_.find(expr_idx);
                if (it != highlight_columns_.end()) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `highlight_info`

```

                    std::shared_ptr<HighlightInfo> highlight_info = it->second;
                    std::vector<std::string> &query_terms = highlight...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `highlighter`

```
import :physical_project;
import :highlighter;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Init`

```

void PhysicalProject::Init(QueryContext *query_context) {
    //    executor.Init(expressions_);
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Initialize`

```
                    std::shared_ptr<ColumnVector> highlight_column = ColumnVector::Make(output_data_block->column_vectors[expr_idx]->data_type());
   ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `i64`

```
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<Column...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `idx`

```
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<Column...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `import`

```

import :physical_project;
import :query_context;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_project.impl;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_project.impl;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `infinity_exception`

```
import :column_vector;
import :infinity_exception;
import :analyzer_pool;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `input_block_count`

```

        size_t input_block_count = prev_op_state->data_block_array_.size();
        for (size_t block_idx = 0; block_idx < input_block_count; ++block...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `input_data_block`

```
        for (size_t block_idx = 0; block_idx < input_block_count; ++block_idx) {
            DataBlock *input_data_block = prev_op_state->data_block_a...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `instance`

```
                    if (analyzer_name.find("standard") != std::string::npos) {
                        auto [analyzer, status] = AnalyzerPool::instanc...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## M

### `Make`

```
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(expr->ToString(), idx, expr-...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `MakeUniquePtr`

```
    if (project_operator_state->empty_source_) {
        project_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
        D...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `MakeVarchar`

```
                            Highlighter::instance().GetHighlightWithStemmer(query_terms, raw_content, output, analyzer.get());
                       ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> PhysicalProject::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_s...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_project.impl;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `move`

```
                    }
                    output_data_block->column_vectors[expr_idx] = std::move(highlight_column);
                }
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## N

### `Name`

```

std::shared_ptr<std::vector<std::string>> PhysicalProject::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `npos`

```
                    std::string &analyzer_name = highlight_info->analyzer_;
                    if (analyzer_name.find("standard") != std::string::npo...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `nullptr`

```
        ExpressionEvaluator evaluator;
        evaluator.Init(nullptr);

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `num_rows`

```
                if (it != highlight_columns_.end()) {
                    size_t num_rows = output_data_block->column_vectors[expr_idx]->Size();
     ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalProject::Execute(QueryContext *, OperatorState *operator_state) {
    auto *project_operator_state = static_cast<ProjectionOperatorState...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `operator_state`

```
import :data_table;
import :operator_state;
import :expression_evaluator;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `output`

```
    //
    //    outputs_[output_table_index_] = DataTable::Make(table_def, TableType::kIntermediate);
}
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `output_data_block`

```
        project_operator_state->data_block_array_.emplace_back(DataBlock::MakeUniquePtr());
        DataBlock *output_data_block = project_operator_st...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `output_table_index_`

```
    //
    //    outputs_[output_table_index_] = DataTable::Make(table_def, TableType::kIntermediate);
}
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `outputs_`

```
    //
    //    outputs_[output_table_index_] = DataTable::Make(table_def, TableType::kIntermediate);
}
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## P

### `PhysicalProject`

```

void PhysicalProject::Init(QueryContext *query_context) {
    //    executor.Init(expressions_);
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Prepare`

```

        // Prepare the expression states
        std::vector<std::shared_ptr<ExpressionState>> expr_states;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `ProjectionOperatorState`

```
bool PhysicalProject::Execute(QueryContext *, OperatorState *operator_state) {
    auto *project_operator_state = static_cast<ProjectionOperatorState ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `physical_project`

```

module infinity_core:physical_project.impl;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `prev_op_state`

```
    } else {
        OperatorState *prev_op_state = operator_state->prev_op_state_;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `prev_op_state_`

```
    } else {
        OperatorState *prev_op_state = operator_state->prev_op_state_;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `project`

```

module infinity_core:physical_project.impl;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `project_operator_state`

```
bool PhysicalProject::Execute(QueryContext *, OperatorState *operator_state) {
    auto *project_operator_state = static_cast<ProjectionOperatorState ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalProject::Init(QueryContext *query_context) {
    //    executor.Init(expressions_);
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `query_context`

```
import :physical_project;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `query_terms`

```
                    std::shared_ptr<HighlightInfo> highlight_info = it->second;
                    std::vector<std::string> &query_terms = highlight_...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `query_terms_`

```
                    std::shared_ptr<HighlightInfo> highlight_info = it->second;
                    std::vector<std::string> &query_terms = highlight_...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## R

### `RecoverableError`

```
                        if (!status.ok()) {
                            RecoverableError(status);
                        }
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `raw_content`

```
                        for (size_t i = 0; i < num_rows; ++i) {
                            std::string raw_content = output_data_block->column_vector...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<std::vector<std::string>> PhysicalProject::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_s...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `return`

```
        //        project_operator_state->SetComplete();
        //        return ;
        //    }
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Set`

```
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(expr->ToString(), idx, expr-...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `SetCharOffset`

```
                        }
                        analyzer->SetCharOffset(true);
                        for (size_t i = 0; i < num_rows; ++i) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `SetComplete`

```
        output_data_block->Finalize();
        project_operator_state->SetComplete();
    } else {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Size`

```
                if (it != highlight_columns_.end()) {
                    size_t num_rows = output_data_block->column_vectors[expr_idx]->Size();
     ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `second`

```

                    std::shared_ptr<HighlightInfo> highlight_info = it->second;
                    std::vector<std::string> &query_terms = highlight...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `shared_ptr`

```
    //
    //    std::vector<std::shared_ptr<ColumnDef>> columns;
    //    for(i64 idx = 0; auto& expr: expressions_) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `size`

```

        size_t expression_count = expressions_.size();

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `size_t`

```

        size_t expression_count = expressions_.size();

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `standard`

```
                    std::string &analyzer_name = highlight_info->analyzer_;
                    if (analyzer_name.find("standard") != std::string::npo...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `state`

```
import :data_table;
import :operator_state;
import :expression_evaluator;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `states`

```

        // Prepare the expression states
        std::vector<std::shared_ptr<ExpressionState>> expr_states;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalProject::Execute(QueryContext *, OperatorState *operator_state) {
    auto *project_operator_state = static_cast<ProjectionOperatorState ...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `status`

```
                    if (analyzer_name.find("standard") != std::string::npos) {
                        auto [analyzer, status] = AnalyzerPool::instanc...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `string`

```
                    std::shared_ptr<HighlightInfo> highlight_info = it->second;
                    std::vector<std::string> &query_terms = highlight_...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## T

### `TableDef`

```
    //    }
    //    std::shared_ptr<TableDef> table_def = TableDef::Make("project", columns, false);
    //
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `TableType`

```
    //
    //    outputs_[output_table_index_] = DataTable::Make(table_def, TableType::kIntermediate);
}
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `ToString`

```
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(expr->ToString(), idx, expr-...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Type`

```
    //    for(i64 idx = 0; auto& expr: expressions_) {
    //        std::shared_ptr<ColumnDef> col_def = ColumnDef::Make(expr->ToString(), idx, expr-...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `total_hits_count_`

```
        if (prev_op_state->Complete()) {
            if (prev_op_state->total_hits_count_flag_) {
                project_operator_state->total_hits_c...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `total_hits_count_flag_`

```
        if (prev_op_state->Complete()) {
            if (prev_op_state->total_hits_count_flag_) {
                project_operator_state->total_hits_c...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `true`

```
                        }
                        analyzer->SetCharOffset(true);
                        for (size_t i = 0; i < num_rows; ++i) {
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## V

### `Value`

```
                        for (size_t i = 0; i < num_rows; ++i) {
                            std::string raw_content = output_data_block->column_vector...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `value`

```
import :analyzer_pool;
import :value;
import :physical_project;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `vector`

```
import :data_block;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `void`

```

void PhysicalProject::Init(QueryContext *query_context) {
    //    executor.Init(expressions_);
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_project_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
