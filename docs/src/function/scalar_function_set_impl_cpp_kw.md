# Keywords Index: scalar_function_set_impl.cpp

**Source:** `src/function/scalar_function_set_impl.cpp`
**Total Keywords:** 196

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `AddFunction`

```

void ScalarFunctionSet::AddFunction(const ScalarFunction &func) { functions_.emplace_back(func); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Argument`

```
    if (func.parameter_types_.size() != arguments.size()) {
        // Argument count is mismatched.
        return -1; // Invalid function index
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `add`

```
                }
                // For FDE, dimension mismatch is allowed - add small cost for dimension difference
                i32 arg_dim = ar...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `allow`

```

            // Special handling for FDE function - allow any dimension but require matching data type
            if (func.name() == "FDE") {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `allowed`

```
                }
                // For FDE, dimension mismatch is allowed - add small cost for dimension difference
                i32 arg_dim = ar...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `any`

```

            // Special handling for FDE function - allow any dimension but require matching data type
            if (func.name() == "FDE") {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `arg_dim`

```
                // For FDE, dimension mismatch is allowed - add small cost for dimension difference
                i32 arg_dim = arg_info->Dimension(...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `arg_info`

```
            // Same logical type, check type info
            const auto *arg_info = static_cast<const EmbeddingInfo *>(arg_type.type_info().get());
 ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `arg_type`

```
    for (size_t i = 0; i < argument_count; ++i) {
        const auto &arg_type = arguments[i]->Type();
        const auto &param_type = func.parameter...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `argument`

```

ScalarFunction ScalarFunctionSet::GetMostMatchFunction(const std::vector<std::shared_ptr<BaseExpression>> &input_arguments) {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `argument_count`

```

    auto argument_count = arguments.size();
    i64 total_cost = 0;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `arguments`

```

ScalarFunction ScalarFunctionSet::GetMostMatchFunction(const std::vector<std::shared_ptr<BaseExpression>> &input_arguments) {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `auto`

```
        ss << " Candidate functions: ";
        for (auto &function : functions_) {
            ss << function.ToString() << std::endl;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `BaseExpression`

```

ScalarFunction ScalarFunctionSet::GetMostMatchFunction(const std::vector<std::shared_ptr<BaseExpression>> &input_arguments) {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Both`

```

            // Both are tensor/embedding types, check if they match exactly
            if (arg_type.type() != param_type.type()) {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `base_expression`

```
import :scalar_function_set;
import :base_expression;
import :scalar_function;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Can`

```
        std::string function_str = FunctionSet::ToString(name_, input_arguments);
        ss << "Can't find matched function for " << function_str;
  ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Candidate`

```
        ss << "Can't find matched function for " << function_str;
        ss << " Candidate functions: ";
        for (auto &function : functions_) {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `CastTable`

```
            // For other types, use the standard cast cost
            i64 type_cast_cost = CastTable::instance().GetCastCost(arg_type.type(), param_t...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `candicates`

```
        }
        std::string candicates = ss.str();
        RecoverableError(Status::MultipleFunctionMatched(function, candicates));
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `candidate`

```
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `candidates_index`

```
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `cast`

```
import :infinity_exception;
import :cast_table;
import :status;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `cast_table`

```
import :infinity_exception;
import :cast_table;
import :status;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `check`

```

            // Both are tensor/embedding types, check if they match exactly
            if (arg_type.type() != param_type.type()) {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `clear`

```

ScalarFunctionSet::~ScalarFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `const`

```

void ScalarFunctionSet::AddFunction(const ScalarFunction &func) { functions_.emplace_back(func); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `continue`

```
                candidates_index.emplace_back(i);
                continue;
            }
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `cost`

```

    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `count`

```
    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## D

### `Different`

```
            if (arg_type.type() != param_type.type()) {
                // Different logical types (tensor vs embedding)
                return -1;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Dimension`

```
                // For FDE, dimension mismatch is allowed - add small cost for dimension difference
                i32 arg_dim = arg_info->Dimension(...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `data`

```

            // Special handling for FDE function - allow any dimension but require matching data type
            if (func.name() == "FDE") {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `difference`

```
                }
                // For FDE, dimension mismatch is allowed - add small cost for dimension difference
                i32 arg_dim = ar...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `dim_diff`

```
                i32 param_dim = param_info->Dimension();
                i32 dim_diff = (arg_dim > param_dim) ? (arg_dim - param_dim) : (param_dim - a...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `dimension`

```

            // Special handling for FDE function - allow any dimension but require matching data type
            if (func.name() == "FDE") {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## E

### `EmbeddingInfo`

```
            // Same logical type, check type info
            const auto *arg_info = static_cast<const EmbeddingInfo *>(arg_type.type_info().get());
 ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Exact`

```
                }
                // Exact match for tensor/embedding types
                total_cost += 0;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `else`

```
                total_cost += dim_diff;
            } else {
                // For other functions, require exact match
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `embedding`

```
import logical_type;
import embedding_info;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `emplace_back`

```

void ScalarFunctionSet::AddFunction(const ScalarFunction &func) { functions_.emplace_back(func); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `empty`

```

    if (candidates_index.empty()) {
        // No matched function
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `endl`

```
        for (auto &function : functions_) {
            ss << function.ToString() << std::endl;
        }
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `exact`

```

        // For tensor and embedding types, we need exact type info match, not just logical type match
        if ((arg_type.type() == LogicalType::kT...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `exactly`

```

            // Both are tensor/embedding types, check if they match exactly
            if (arg_type.type() != param_type.type()) {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## F

### `FDE`

```

            // Special handling for FDE function - allow any dimension but require matching data type
            if (func.name() == "FDE") {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `For`

```

        // For tensor and embedding types, we need exact type info match, not just logical type match
        if ((arg_type.type() == LogicalType::kT...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `FunctionNotFound`

```
        LOG_ERROR(ss.str());
        Status status = Status::FunctionNotFound(function_str);
        RecoverableError(status);
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `FunctionSet`

```

ScalarFunctionSet::~ScalarFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `find`

```
        std::string function_str = FunctionSet::ToString(name_, input_arguments);
        ss << "Can't find matched function for " << function_str;
  ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `func`

```

module infinity_core:scalar_function_set.impl;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `function`

```

module infinity_core:scalar_function_set.impl;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `function_count`

```
    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `function_str`

```
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, input_arguments);
        ss << "Can't find matched func...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `functions`

```

ScalarFunctionSet::~ScalarFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `functions_`

```

ScalarFunctionSet::~ScalarFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## G

### `GetCastCost`

```
            // For other types, use the standard cast cost
            i64 type_cast_cost = CastTable::instance().GetCastCost(arg_type.type(), param_t...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `GetMostMatchFunction`

```

ScalarFunction ScalarFunctionSet::GetMostMatchFunction(const std::vector<std::shared_ptr<BaseExpression>> &input_arguments) {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `get`

```
            // Same logical type, check type info
            const auto *arg_info = static_cast<const EmbeddingInfo *>(arg_type.type_info().get());
 ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## H

### `Have`

```
        if (cost >= 0 && cost <= lowest_cost) {
            // Have matched function and may be one of the candidate
            if (cost == lowest_co...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `handled`

```
i64 ScalarFunctionSet::MatchFunctionCost(const ScalarFunction &func, const std::vector<std::shared_ptr<BaseExpression>> &arguments) {
    // TODO: var...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `handling`

```

            // Special handling for FDE function - allow any dimension but require matching data type
            if (func.name() == "FDE") {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `here`

```
i64 ScalarFunctionSet::MatchFunctionCost(const ScalarFunction &func, const std::vector<std::shared_ptr<BaseExpression>> &arguments) {
    // TODO: var...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Invalid`

```
        // Argument count is mismatched.
        return -1; // Invalid function index
    }
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `i32`

```
                // For FDE, dimension mismatch is allowed - add small cost for dimension difference
                i32 arg_dim = arg_info->Dimension(...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `i64`

```

    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `import`

```

import :scalar_function_set;
import :base_expression;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `index`

```
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:scalar_function_set.impl;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:scalar_function_set.impl;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `infinity_exception`

```
import :scalar_function;
import :infinity_exception;
import :cast_table;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `info`

```
import logical_type;
import embedding_info;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `input_arguments`

```

ScalarFunction ScalarFunctionSet::GetMostMatchFunction(const std::vector<std::shared_ptr<BaseExpression>> &input_arguments) {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `instance`

```
            // For other types, use the standard cast cost
            i64 type_cast_cost = CastTable::instance().GetCastCost(arg_type.type(), param_t...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## J

### `just`

```

        // For tensor and embedding types, we need exact type info match, not just logical type match
        if ((arg_type.type() == LogicalType::kT...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `LOG_ERROR`

```
        }
        LOG_ERROR(ss.str());
        Status status = Status::FunctionNotFound(function_str);
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `LogicalType`

```
        // For tensor and embedding types, we need exact type info match, not just logical type match
        if ((arg_type.type() == LogicalType::kTe...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `list`

```
i64 ScalarFunctionSet::MatchFunctionCost(const ScalarFunction &func, const std::vector<std::shared_ptr<BaseExpression>> &arguments) {
    // TODO: var...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `logical`

```

import logical_type;
import embedding_info;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import embedding_info;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `lowest_cost`

```

    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## M

### `MatchFunctionCost`

```
        ScalarFunction &function = functions_[i];
        i64 cost = MatchFunctionCost(function, input_arguments);
        if (cost >= 0 && cost <= lo...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `MultipleFunctionMatched`

```
        std::string candicates = ss.str();
        RecoverableError(Status::MultipleFunctionMatched(function, candicates));
    }
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `match`

```
        if (cost >= 0 && cost <= lowest_cost) {
            // Have matched function and may be one of the candidate
            if (cost == lowest_co...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `matched`

```
        if (cost >= 0 && cost <= lowest_cost) {
            // Have matched function and may be one of the candidate
            if (cost == lowest_co...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `matching`

```

            // Special handling for FDE function - allow any dimension but require matching data type
            if (func.name() == "FDE") {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `max`

```

    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `mismatch`

```
    if (func.parameter_types_.size() != arguments.size()) {
        // Argument count is mismatched.
        return -1; // Invalid function index
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `mismatched`

```
    if (func.parameter_types_.size() != arguments.size()) {
        // Argument count is mismatched.
        return -1; // Invalid function index
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `module`

```

module infinity_core:scalar_function_set.impl;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `multiple`

```
    if (candidates_index.size() > 1) {
        // multiple functions matched
        std::string function = FunctionSet::ToString(name_, input_argumen...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `name_`

```
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, input_arguments);
        ss << "Can't find matched func...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `need`

```
i64 ScalarFunctionSet::MatchFunctionCost(const ScalarFunction &func, const std::vector<std::shared_ptr<BaseExpression>> &arguments) {
    // TODO: var...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `numeric_limits`

```

    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `one`

```
        if (cost >= 0 && cost <= lowest_cost) {
            // Have matched function and may be one of the candidate
            if (cost == lowest_co...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `other`

```
            } else {
                // For other functions, require exact match
                if (arg_info->Type() != param_info->Type() || arg_inf...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## P

### `param_dim`

```
                i32 arg_dim = arg_info->Dimension();
                i32 param_dim = param_info->Dimension();
                i32 dim_diff = (arg_dim ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `param_info`

```
            const auto *arg_info = static_cast<const EmbeddingInfo *>(arg_type.type_info().get());
            const auto *param_info = static_cast<co...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `param_type`

```
        const auto &arg_type = arguments[i]->Type();
        const auto &param_type = func.parameter_types_[i];

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `parameter_types_`

```

    if (func.parameter_types_.size() != arguments.size()) {
        // Argument count is mismatched.
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::FunctionNotFound(function_str);
        RecoverableError(status);
    }
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `require`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `return`

```

    return functions_[candidates_index[0]];
}
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## S

### `Same`

```

            // Same logical type, check type info
            const auto *arg_info = static_cast<const EmbeddingInfo *>(arg_type.type_info().get());
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `ScalarFunction`

```

ScalarFunctionSet::~ScalarFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `ScalarFunctionSet`

```

ScalarFunctionSet::~ScalarFunctionSet() { functions_.clear(); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Special`

```

            // Special handling for FDE function - allow any dimension but require matching data type
            if (func.name() == "FDE") {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Status`

```
        LOG_ERROR(ss.str());
        Status status = Status::FunctionNotFound(function_str);
        RecoverableError(status);
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `scalar_function`

```

module infinity_core:scalar_function_set.impl;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `scalar_function_set`

```

module infinity_core:scalar_function_set.impl;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `shared_ptr`

```

ScalarFunction ScalarFunctionSet::GetMostMatchFunction(const std::vector<std::shared_ptr<BaseExpression>> &input_arguments) {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `size`

```
    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `size_t`

```
    i64 lowest_cost = std::numeric_limits<i64>::max();
    size_t function_count = functions_.size();
    std::vector<i64> candidates_index;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `small`

```
                }
                // For FDE, dimension mismatch is allowed - add small cost for dimension difference
                i32 arg_dim = ar...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `standard`

```
        } else {
            // For other types, use the standard cast cost
            i64 type_cast_cost = CastTable::instance().GetCastCost(arg_typ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `static_cast`

```
            // Same logical type, check type info
            const auto *arg_info = static_cast<const EmbeddingInfo *>(arg_type.type_info().get());
 ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `status`

```
import :cast_table;
import :status;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `string`

```
        // No matched function
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, input_arguments);
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `stringstream`

```
        // No matched function
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, input_arguments);
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## T

### `TODO`

```
i64 ScalarFunctionSet::MatchFunctionCost(const ScalarFunction &func, const std::vector<std::shared_ptr<BaseExpression>> &arguments) {
    // TODO: var...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `ToString`

```
        std::stringstream ss;
        std::string function_str = FunctionSet::ToString(name_, input_arguments);
        ss << "Can't find matched func...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `Type`

```
    for (size_t i = 0; i < argument_count; ++i) {
        const auto &arg_type = arguments[i]->Type();
        const auto &param_type = func.parameter...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `tensor`

```

        // For tensor and embedding types, we need exact type info match, not just logical type match
        if ((arg_type.type() == LogicalType::kT...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `they`

```

            // Both are tensor/embedding types, check if they match exactly
            if (arg_type.type() != param_type.type()) {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `total_cost`

```
    auto argument_count = arguments.size();
    i64 total_cost = 0;
    for (size_t i = 0; i < argument_count; ++i) {
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `type`

```

import logical_type;
import embedding_info;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `type_cast_cost`

```
            // For other types, use the standard cast cost
            i64 type_cast_cost = CastTable::instance().GetCastCost(arg_type.type(), param_t...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `type_info`

```
            // Same logical type, check type info
            const auto *arg_info = static_cast<const EmbeddingInfo *>(arg_type.type_info().get());
 ...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `types`

```

    if (func.parameter_types_.size() != arguments.size()) {
        // Argument count is mismatched.
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `value`

```
            if (type_cast_cost < 0) {
                // Can't cast the value type;
                return -1;
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `variable`

```
i64 ScalarFunctionSet::MatchFunctionCost(const ScalarFunction &func, const std::vector<std::shared_ptr<BaseExpression>> &arguments) {
    // TODO: var...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `vector`

```

ScalarFunction ScalarFunctionSet::GetMostMatchFunction(const std::vector<std::shared_ptr<BaseExpression>> &input_arguments) {

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `void`

```

void ScalarFunctionSet::AddFunction(const ScalarFunction &func) { functions_.emplace_back(func); }

```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](scalar_function_set_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
