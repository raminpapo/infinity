# Keywords Index: logical_unnest_aggregate_impl.cpp

**Source:** `src/planner/node/logical_unnest_aggregate_impl.cpp`
**Total Keywords:** 101

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `Aggregate`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `aggregates_`

```

    if (!aggregates_.empty()) {
        ss << "Aggregate on: ";
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `back`

```
        }
        ss << aggregates_.back()->Name();
    }
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `column_binding`

```
import :logical_unnest_aggregate;
import :column_binding;
import :logical_node;
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `const`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalUnnestAggregate::GetOutputTypes() const {
    return LogicalCommonFunctionUsingLoadMet...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `else`

```
            ss << "Group by: ";
        } else {
            ss << ", Group by: ";
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `empty`

```

    if (!aggregates_.empty()) {
        ss << "Aggregate on: ";
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `expr_count`

```

    size_t expr_count = unnest_expression_list_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `expression_count`

```
        ss << "Aggregate on: ";
        size_t expression_count = aggregates_.size();
        for (size_t i = 0; i < expression_count - 1; ++i) {
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalUnnestAggregate::GetOutputNames() const {
    return LogicalCommonFunctionUsingLoadMeta::GetOutputNa...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalUnnestAggregate::GetOutputTypes() const {
    return LogicalCommonFunctionUsingLoadMet...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `Group`

```
        if (aggregates_.empty()) {
            ss << "Group by: ";
        } else {
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `groups_`

```

    if (!groups_.empty()) {
        if (aggregates_.empty()) {
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `i64`

```

std::string LogicalUnnestAggregate::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `idx`

```
    size_t expr_count = unnest_expression_list_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
        ss << unnest_expression_list_[idx]...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `import`

```

import :logical_unnest_aggregate;
import :column_binding;
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_unnest_aggregate.impl;

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_unnest_aggregate.impl;

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `Logical`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `LogicalCommonFunctionUsingLoadMeta`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `LogicalUnnestAggregate`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `logical_node`

```
import :column_binding;
import :logical_node;

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `logical_unnest_aggregate`

```

module infinity_core:logical_unnest_aggregate.impl;

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_unnest_aggregate.impl;

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## N

### `Name`

```

std::shared_ptr<std::vector<std::string>> LogicalUnnestAggregate::GetOutputNames() const {
    return LogicalCommonFunctionUsingLoadMeta::GetOutputNa...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `return`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::vector<std::string>> LogicalUnnestAggregate::GetOutputNames() const {
    return LogicalCommonFunctionUsingLoadMeta::GetOutputNa...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `size`

```

    size_t expr_count = unnest_expression_list_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `size_t`

```

    size_t expr_count = unnest_expression_list_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> LogicalUnnestAggregate::GetOutputNames() const {
    return LogicalCommonFunctionUsingLoadMeta::GetOutputNa...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalUnnestAggregate::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## T

### `ToString`

```

std::string LogicalUnnestAggregate::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `Unnest`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `unnest_expression_list_`

```

    size_t expr_count = unnest_expression_list_.size();
    for (size_t idx = 0; idx < expr_count; ++idx) {
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `vector`

```

std::vector<ColumnBinding> LogicalUnnestAggregate::GetColumnBindings() const { return LogicalCommonFunctionUsingLoadMeta::GetColumnBindings(*this); }...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_unnest_aggregate_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
