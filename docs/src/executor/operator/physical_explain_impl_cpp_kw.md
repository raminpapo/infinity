# Keywords Index: physical_explain_impl.cpp

**Source:** `src/executor/operator/physical_explain_impl.cpp`
**Total Keywords:** 222

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Abstract`

```
        case ExplainType::kAst: {
            output_names_->emplace_back("Abstract Syntax Tree");
            break;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `AlignParagraphs`

```

void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    siz...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Analyze`

```
    switch (explain_type_) {
        case ExplainType::kAnalyze: {
            output_names_->emplace_back("Pipeline");
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `AppendValue`

```
        for (size_t idx = 0; idx < this->texts_->size(); ++idx) {
            column_vector_ptr->AppendValue(Value::MakeVarchar(*(*this->texts_)[idx])...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `after`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `alignment`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `array1`

```

void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    siz...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `array2`

```

void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    siz...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `auto`

```
void PhysicalExplain::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `BaseProfiler`

```
                                operator_info.name_,
                                BaseProfiler::ElapsedToString(static_cast<std::chrono::nanosecond...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `blank`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `bool`

```

bool PhysicalExplain::Execute(QueryContext *query_context, OperatorState *operator_state) {
    std::string title;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `break`

```
            output_names_->emplace_back("Task cost");
            break;
        }
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Children`

```
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Children()) {
            ExplainAnalyze(result...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `ColumnVector`

```

    auto column_vector_ptr = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    auto task_vector_ptr = ColumnVector::Make(std...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `ColumnVectorType`

```

    column_vector_ptr->Initialize(ColumnVectorType::kFlat, capacity);
    task_vector_ptr->Initialize(ColumnVectorType::kFlat, capacity);
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `capacity`

```

    size_t capacity = DEFAULT_VECTOR_SIZE; // DEFAULT VECTOR SIZE is too large for it.

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `case`

```
    switch (explain_type_) {
        case ExplainType::kAnalyze: {
            output_names_->emplace_back("Pipeline");
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `child_fragment`

```
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Children()) {
            ExplainAnalyze(result...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `children`

```
    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Childr...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `chrono`

```
                                operator_info.name_,
                                BaseProfiler::ElapsedToString(static_cast<std::chrono::nanosecond...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `column_vector`

```
import :operator_state;
import :column_vector;
import :data_block;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `column_vector_ptr`

```

    auto column_vector_ptr = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    auto task_vector_ptr = ColumnVector::Make(std...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `column_vectors`

```

    std::vector<std::shared_ptr<ColumnVector>> column_vectors;
    column_vectors.reserve(2);
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `const`

```
    }
    for (const auto &task : tasks) {
        i64 task_id = task->TaskID();
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `cost`

```
            output_names_->emplace_back("Pipeline");
            output_names_->emplace_back("Task cost");
            break;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `current`

```
    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Childr...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## D

### `DEFAULT`

```

    size_t capacity = DEFAULT_VECTOR_SIZE; // DEFAULT VECTOR SIZE is too large for it.

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `DEFAULT_VECTOR_SIZE`

```

    size_t capacity = DEFAULT_VECTOR_SIZE; // DEFAULT VECTOR SIZE is too large for it.

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `DataBlock`

```

    auto output_data_block = DataBlock::MakeUniquePtr();

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `DataType`

```
void PhysicalExplain::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `data_block`

```
import :column_vector;
import :data_block;
import :default_values;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `data_block_array_`

```
    ExplainOperatorState *explain_operator_state = static_cast<ExplainOperatorState *>(operator_state);
    explain_operator_state->data_block_array_....
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `data_type`

```
import explain_statement;
import data_type;
import logical_type;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `default_values`

```
import :data_block;
import :default_values;
import :value;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## E

### `ElapsedTime`

```
                std::string operator_info_str =
                    fmt::format("  -> {} : ElapsedTime: {}, Output: {}",
                             ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `ElapsedToString`

```
                                operator_info.name_,
                                BaseProfiler::ElapsedToString(static_cast<std::chrono::nanosecond...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalExplain::Execute(QueryContext *query_context, OperatorState *operator_state) {
    std::string title;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `ExplainAnalyze`

```
        std::vector<std::shared_ptr<std::string>> task_texts;
        ExplainAnalyze(task_texts, plan_fragment_ptr_, query_context->query_profiler());...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `ExplainOperatorState`

```

    ExplainOperatorState *explain_operator_state = static_cast<ExplainOperatorState *>(operator_state);
    explain_operator_state->data_block_array_...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `ExplainPipeline`

```
        std::vector<std::shared_ptr<std::string>> task_texts;
        ExplainPipeline(task_texts, plan_fragment_ptr_, query_context->query_profiler())...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `ExplainType`

```
    switch (explain_type_) {
        case ExplainType::kAnalyze: {
            output_names_->emplace_back("Pipeline");
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `each`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `elapsed_`

```
                                operator_info.name_,
                                BaseProfiler::ElapsedToString(static_cast<std::chrono::nanosecond...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `elements`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `else`

```
        array1.resize(size2, std::make_shared<std::string>(""));
    } else if (size2 < size1) {
        array2.resize(size1, std::make_shared<std::st...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `emplace_back`

```
        case ExplainType::kAnalyze: {
            output_names_->emplace_back("Pipeline");
            output_names_->emplace_back("Task cost");
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `explain`

```

module infinity_core:physical_explain.impl;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `explain_operator_state`

```

    ExplainOperatorState *explain_operator_state = static_cast<ExplainOperatorState *>(operator_state);
    explain_operator_state->data_block_array_...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `explain_statement`

```

import explain_statement;
import data_type;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `explain_type_`

```

    switch (explain_type_) {
        case ExplainType::kAnalyze: {
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## F

### `Fragment`

```
        }
        case ExplainType::kFragment: {
            output_names_->emplace_back("Fragment");
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `FragmentID`

```
    std::vector<std::unique_ptr<FragmentTask>> &tasks = plan_fragment_ptr->GetContext()->Tasks();
    u64 fragment_id = plan_fragment_ptr->FragmentID(...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `FragmentTask`

```
                                     QueryProfiler *query_profiler) {
    std::vector<std::unique_ptr<FragmentTask>> &tasks = plan_fragment_ptr->GetCo...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `fmt`

```
    {
        std::string fragment_header = fmt::format("Fragment #{} * {} Tasks", fragment_id, tasks.size());
        result.emplace_back(std::make_s...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `format`

```
    {
        std::string fragment_header = fmt::format("Fragment #{} * {} Tasks", fragment_id, tasks.size());
        result.emplace_back(std::make_s...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `fragment`

```
import :logger;
import :plan_fragment;
import :fragment_task;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `fragment_header`

```
    {
        std::string fragment_header = fmt::format("Fragment #{} * {} Tasks", fragment_id, tasks.size());
        result.emplace_back(std::make_s...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `fragment_id`

```
    std::vector<std::unique_ptr<FragmentTask>> &tasks = plan_fragment_ptr->GetContext()->Tasks();
    u64 fragment_id = plan_fragment_ptr->FragmentID(...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `fragment_task`

```
import :plan_fragment;
import :fragment_task;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## G

### `GetContext`

```
                                     QueryProfiler *query_profiler) {
    std::vector<std::unique_ptr<FragmentTask>> &tasks = plan_fragment_ptr->GetCo...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `GetTaskProfile`

```

        std::vector<TaskProfiler> &task_profiles = query_profiler->GetTaskProfile(fragment_id, task_id);
        for (const auto &task_profile : task...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `get`

```
        for (const auto &child_fragment : plan_fragment_ptr->Children()) {
            ExplainAnalyze(result, child_fragment.get(), query_profiler);
 ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## H

### `HasChild`

```

    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `have`

```
    if (plan_fragment_ptr->HasChild()) {
        // current fragment have children
        for (const auto &child_fragment : plan_fragment_ptr->Childr...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Init`

```

void PhysicalExplain::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Initialize`

```

    column_vector_ptr->Initialize(ColumnVectorType::kFlat, capacity);
    task_vector_ptr->Initialize(ColumnVectorType::kFlat, capacity);
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Insert`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Invalid`

```
        }
        case ExplainType::kInvalid: {
            UnrecoverableError("Invalid explain type");
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `i64`

```
    for (const auto &task : tasks) {
        i64 task_id = task->TaskID();

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `idx`

```
        AlignParagraphs(*this->texts_, task_texts);
        for (size_t idx = 0; idx < this->texts_->size(); ++idx) {
            column_vector_ptr->A...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `import`

```

import :physical_explain;
import :query_context;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_explain.impl;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_explain.impl;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Logical`

```
void PhysicalExplain::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `LogicalType`

```
void PhysicalExplain::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `large`

```

    size_t capacity = DEFAULT_VECTOR_SIZE; // DEFAULT VECTOR SIZE is too large for it.

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :plan_fragment;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## M

### `Make`

```

    auto column_vector_ptr = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    auto task_vector_ptr = ColumnVector::Make(std...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `MakeUniquePtr`

```

    auto output_data_block = DataBlock::MakeUniquePtr();

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `MakeVarchar`

```
        for (size_t idx = 0; idx < this->texts_->size(); ++idx) {
            column_vector_ptr->AppendValue(Value::MakeVarchar(*(*this->texts_)[idx])...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `make_shared`

```
    if (size1 < size2) {
        array1.resize(size2, std::make_shared<std::string>(""));
    } else if (size2 < size1) {
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_explain.impl;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `move`

```
    ExplainOperatorState *explain_operator_state = static_cast<ExplainOperatorState *>(operator_state);
    explain_operator_state->data_block_array_....
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## N

### `NOTE`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result.emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `name_`

```
                    fmt::format("  -> {} : ElapsedTime: {}, Output: {}",
                                operator_info.name_,
                        ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `nanoseconds`

```
                                operator_info.name_,
                                BaseProfiler::ElapsedToString(static_cast<std::chrono::nanosecond...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalExplain::Execute(QueryContext *query_context, OperatorState *operator_state) {
    std::string title;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Optimized`

```
        case ExplainType::kOpt: {
            output_names_->emplace_back("Optimized Logical Plan");
            break;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Output`

```
                std::string operator_info_str =
                    fmt::format("  -> {} : ElapsedTime: {}, Output: {}",
                             ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `operator_info`

```
            result.emplace_back(std::make_shared<std::string>(fmt::format("-> Task {}, Seq: {}", task_id, times)));
            for (const auto &opera...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `operator_info_str`

```
            for (const auto &operator_info : task_profile.timings_) {
                std::string operator_info_str =
                    fmt::format(...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :column_vector;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `output_data_block`

```

    auto output_data_block = DataBlock::MakeUniquePtr();

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `output_names_`

```

    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `output_rows_`

```
                                BaseProfiler::ElapsedToString(static_cast<std::chrono::nanoseconds>(operator_info.elapsed_)),
                        ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `output_types_`

```
    output_names_ = std::make_shared<std::vector<std::string>>();
    output_types_ = std::make_shared<std::vector<std::shared_ptr<DataType>>>();

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## P

### `Physical`

```

void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    siz...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `PhysicalExplain`

```

void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    siz...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Pipeline`

```
        case ExplainType::kAnalyze: {
            output_names_->emplace_back("Pipeline");
            output_names_->emplace_back("Task cost");
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Plan`

```
        case ExplainType::kUnOpt: {
            output_names_->emplace_back("Unoptimized Logical Plan");
            break;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `PlanFragment`

```

void PhysicalExplain::SetPlanFragment(PlanFragment *plan_fragment_ptr) { plan_fragment_ptr_ = plan_fragment_ptr; }

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `physical_explain`

```

module infinity_core:physical_explain.impl;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `plan_fragment`

```
import :logger;
import :plan_fragment;
import :fragment_task;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `plan_fragment_ptr`

```
        std::vector<std::shared_ptr<std::string>> task_texts;
        ExplainPipeline(task_texts, plan_fragment_ptr_, query_context->query_profiler())...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `plan_fragment_ptr_`

```
        std::vector<std::shared_ptr<std::string>> task_texts;
        ExplainPipeline(task_texts, plan_fragment_ptr_, query_context->query_profiler())...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `push_back`

```

    column_vectors.push_back(column_vector_ptr);
    if (explain_type_ == ExplainType::kPipeline or explain_type_ == ExplainType::kAnalyze) {
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalExplain::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `QueryProfiler`

```
                                     PlanFragment *plan_fragment_ptr,
                                     QueryProfiler *query_profiler) {
    std::v...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `query_context`

```
import :physical_explain;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `query_profiler`

```
        std::vector<std::shared_ptr<std::string>> task_texts;
        ExplainPipeline(task_texts, plan_fragment_ptr_, query_context->query_profiler())...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `resize`

```
    if (size1 < size2) {
        array1.resize(size2, std::make_shared<std::string>(""));
    } else if (size2 < size1) {
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `result`

```

void PhysicalExplain::ExplainAnalyze(std::vector<std::shared_ptr<std::string>> &result,
                                     PlanFragment *plan_fragm...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `return`

```
    operator_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## S

### `SIZE`

```

    size_t capacity = DEFAULT_VECTOR_SIZE; // DEFAULT VECTOR SIZE is too large for it.

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Seq`

```
            i64 times = 0;
            result.emplace_back(std::make_shared<std::string>(fmt::format("-> Task {}, Seq: {}", task_id, times)));
       ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `SetComplete`

```
    explain_operator_state->data_block_array_.emplace_back(std::move(output_data_block));
    operator_state->SetComplete();
    return true;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `SetPlanFragment`

```

void PhysicalExplain::SetPlanFragment(PlanFragment *plan_fragment_ptr) { plan_fragment_ptr_ = plan_fragment_ptr; }

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Syntax`

```
        case ExplainType::kAst: {
            output_names_->emplace_back("Abstract Syntax Tree");
            break;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `shared_ptr`

```

void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    siz...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `size`

```
void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    size...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `size1`

```
void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    size...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `size2`

```
    size_t size1 = array1.size();
    size_t size2 = array2.size();

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `size_t`

```
void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    size...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `static_cast`

```

    ExplainOperatorState *explain_operator_state = static_cast<ExplainOperatorState *>(operator_state);
    explain_operator_state->data_block_array_...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `status`

```
import :value;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `string`

```

void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    siz...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `switch`

```

    switch (explain_type_) {
        case ExplainType::kAnalyze: {
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## T

### `Task`

```
            output_names_->emplace_back("Pipeline");
            output_names_->emplace_back("Task cost");
            break;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `TaskID`

```
    for (const auto &task : tasks) {
        i64 task_id = task->TaskID();

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `TaskProfiler`

```

        std::vector<TaskProfiler> &task_profiles = query_profiler->GetTaskProfile(fragment_id, task_id);
        for (const auto &task_profile : task...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Tasks`

```
                                     QueryProfiler *query_profiler) {
    std::vector<std::unique_ptr<FragmentTask>> &tasks = plan_fragment_ptr->GetCo...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Tree`

```
        case ExplainType::kAst: {
            output_names_->emplace_back("Abstract Syntax Tree");
            break;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `task`

```
import :plan_fragment;
import :fragment_task;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `task_id`

```
    for (const auto &task : tasks) {
        i64 task_id = task->TaskID();

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `task_profile`

```

        std::vector<TaskProfiler> &task_profiles = query_profiler->GetTaskProfile(fragment_id, task_id);
        for (const auto &task_profile : task...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `task_profiles`

```

        std::vector<TaskProfiler> &task_profiles = query_profiler->GetTaskProfile(fragment_id, task_id);
        for (const auto &task_profile : task...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `task_texts`

```
    if (explain_type_ == ExplainType::kPipeline) {
        std::vector<std::shared_ptr<std::string>> task_texts;
        ExplainPipeline(task_texts, p...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `task_vector_ptr`

```
    auto column_vector_ptr = ColumnVector::Make(std::make_shared<DataType>(LogicalType::kVarchar));
    auto task_vector_ptr = ColumnVector::Make(std:...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `tasks`

```
                                     QueryProfiler *query_profiler) {
    std::vector<std::unique_ptr<FragmentTask>> &tasks = plan_fragment_ptr->GetCo...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `texts_`

```

        AlignParagraphs(*this->texts_, task_texts);
        for (size_t idx = 0; idx < this->texts_->size(); ++idx) {
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `times`

```
        for (const auto &task_profile : task_profiles) {
            i64 times = 0;
            result.emplace_back(std::make_shared<std::string>(fmt:...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `timings_`

```
            result.emplace_back(std::make_shared<std::string>(fmt::format("-> Task {}, Seq: {}", task_id, times)));
            for (const auto &opera...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `title`

```
bool PhysicalExplain::Execute(QueryContext *query_context, OperatorState *operator_state) {
    std::string title;

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `too`

```

    size_t capacity = DEFAULT_VECTOR_SIZE; // DEFAULT VECTOR SIZE is too large for it.

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `true`

```
    operator_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Unoptimized`

```
        case ExplainType::kUnOpt: {
            output_names_->emplace_back("Unoptimized Logical Plan");
            break;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case ExplainType::kInvalid: {
            UnrecoverableError("Invalid explain type");
        }
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `u64`

```
    std::vector<std::unique_ptr<FragmentTask>> &tasks = plan_fragment_ptr->GetContext()->Tasks();
    u64 fragment_id = plan_fragment_ptr->FragmentID(...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `unique_ptr`

```
                                     QueryProfiler *query_profiler) {
    std::vector<std::unique_ptr<FragmentTask>> &tasks = plan_fragment_ptr->GetCo...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## V

### `VECTOR`

```

    size_t capacity = DEFAULT_VECTOR_SIZE; // DEFAULT VECTOR SIZE is too large for it.

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Value`

```
        for (size_t idx = 0; idx < this->texts_->size(); ++idx) {
            column_vector_ptr->AppendValue(Value::MakeVarchar(*(*this->texts_)[idx])...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `value`

```
import :data_block;
import :default_values;
import :value;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `varchar_type`

```
void PhysicalExplain::Init(QueryContext *query_context) {
    auto varchar_type = std::make_shared<DataType>(LogicalType::kVarchar);

```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `vector`

```
import :operator_state;
import :column_vector;
import :data_block;
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `void`

```

void PhysicalExplain::AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2) {
    siz...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
