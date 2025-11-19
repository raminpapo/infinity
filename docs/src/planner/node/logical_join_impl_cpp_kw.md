# Keywords Index: logical_join_impl.cpp

**Source:** `src/planner/node/logical_join_impl.cpp`
**Total Keywords:** 124

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `alias`

```
                         JoinType join_type,
                         std::string alias,
                         std::vector<std::shared_ptr<BaseExpr...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `alias_`

```
                         const std::shared_ptr<LogicalNode> &right)
    : LogicalNode(node_id, LogicalNodeType::kJoin), alias_(std::move(alias)), join...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `auto`

```
    result->reserve(left_output_names->size() + right_output_names->size());
    for (auto &name_str : *left_output_names) {
        result->emplace_b...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `BaseExpression`

```
                         std::string alias,
                         std::vector<std::shared_ptr<BaseExpression>> conditions,
                        ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `base_expression`

```
import :logical_node_type;
import :base_expression;

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `begin`

```
    std::vector<ColumnBinding> right_binding = this->right_node_->GetColumnBindings();
    result_binding.insert(result_binding.end(), left_binding.be...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalJoin::GetColumnBindings() const {
    std::vector<ColumnBinding> result_binding;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `column_binding`

```
import :logical_join;
import :column_binding;
import :logical_node_type;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `condition`

```
                         std::string alias,
                         std::vector<std::shared_ptr<BaseExpression>> conditions,
                        ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `conditions`

```
                         std::string alias,
                         std::vector<std::shared_ptr<BaseExpression>> conditions,
                        ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `conditions_`

```
                         const std::shared_ptr<LogicalNode> &right)
    : LogicalNode(node_id, LogicalNodeType::kJoin), alias_(std::move(alias)), join...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `const`

```
                         std::vector<std::shared_ptr<BaseExpression>> conditions,
                         const std::shared_ptr<LogicalNode> &left,
 ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalJoin::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<DataTyp...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `data_type`

```
import join_reference;
import data_type;

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `emplace_back`

```
    if (join_type_ == JoinType::kMark) {
        result_binding.emplace_back(mark_index_, 0);
    }
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `end`

```
    std::vector<ColumnBinding> right_binding = this->right_node_->GetColumnBindings();
    result_binding.insert(result_binding.end(), left_binding.be...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalJoin::GetColumnBindings() const {
    std::vector<ColumnBinding> result_binding;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalJoin::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_shar...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalJoin::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<DataTyp...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `i64`

```

std::string LogicalJoin::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `import`

```

import :logical_join;
import :column_binding;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_join.impl;

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_join.impl;

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `insert`

```
    std::vector<ColumnBinding> right_binding = this->right_node_->GetColumnBindings();
    result_binding.insert(result_binding.end(), left_binding.be...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import join_reference;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## J

### `JoinReference`

```
    }
    ss << std::string(space, ' ') << arrow_str << JoinReference::ToString(join_type_) << " on ";
    for (auto &condition : conditions_) {
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `JoinType`

```
LogicalJoin::LogicalJoin(u64 node_id,
                         JoinType join_type,
                         std::string alias,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `join_reference`

```
import internal_types;
import join_reference;
import data_type;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `join_type`

```
LogicalJoin::LogicalJoin(u64 node_id,
                         JoinType join_type,
                         std::string alias,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `join_type_`

```
                         const std::shared_ptr<LogicalNode> &right)
    : LogicalNode(node_id, LogicalNodeType::kJoin), alias_(std::move(alias)), join...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `LogicalJoin`

```

LogicalJoin::LogicalJoin(u64 node_id,
                         JoinType join_type,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `LogicalNode`

```
                         std::vector<std::shared_ptr<BaseExpression>> conditions,
                         const std::shared_ptr<LogicalNode> &left,
 ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `LogicalNodeType`

```
                         const std::shared_ptr<LogicalNode> &right)
    : LogicalNode(node_id, LogicalNodeType::kJoin), alias_(std::move(alias)), join...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `left`

```
                         std::vector<std::shared_ptr<BaseExpression>> conditions,
                         const std::shared_ptr<LogicalNode> &left,
 ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `left_binding`

```
    }
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumnBindings();
    std::vector<ColumnBinding> right_binding = this->right_...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `left_node_`

```
    }
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumnBindings();
    std::vector<ColumnBinding> right_binding = this->right_...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `left_output_names`

```
    std::shared_ptr<std::vector<std::string>> result = std::make_shared<std::vector<std::string>>();
    std::shared_ptr<std::vector<std::string>> lef...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `logical_join`

```

module infinity_core:logical_join.impl;

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `logical_node_type`

```
import :column_binding;
import :logical_node_type;
import :base_expression;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> LogicalJoin::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_share...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `mark_index_`

```
    if (join_type_ == JoinType::kMark) {
        result_binding.emplace_back(mark_index_, 0);
    }
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_join.impl;

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `move`

```
                         const std::shared_ptr<LogicalNode> &right)
    : LogicalNode(node_id, LogicalNodeType::kJoin), alias_(std::move(alias)), join...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## N

### `Name`

```

std::shared_ptr<std::vector<std::string>> LogicalJoin::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_shar...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `name_str`

```
    result->reserve(left_output_names->size() + right_output_names->size());
    for (auto &name_str : *left_output_names) {
        result->emplace_b...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `node_id`

```

LogicalJoin::LogicalJoin(u64 node_id,
                         JoinType join_type,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `result`

```
std::vector<ColumnBinding> LogicalJoin::GetColumnBindings() const {
    std::vector<ColumnBinding> result_binding;
    if (join_type_ == JoinType::kMa...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `result_binding`

```
std::vector<ColumnBinding> LogicalJoin::GetColumnBindings() const {
    std::vector<ColumnBinding> result_binding;
    if (join_type_ == JoinType::kMa...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `return`

```
    result_binding.insert(result_binding.end(), right_binding.begin(), right_binding.end());
    return result_binding;
}
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `right_binding`

```
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumnBindings();
    std::vector<ColumnBinding> right_binding = this->right_node_-...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `right_node_`

```
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumnBindings();
    std::vector<ColumnBinding> right_binding = this->right_node_-...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `right_output_names`

```
    std::shared_ptr<std::vector<std::string>> left_output_names = left_node_->GetOutputNames();
    std::shared_ptr<std::vector<std::string>> right_ou...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `set_left_node`

```
    : LogicalNode(node_id, LogicalNodeType::kJoin), alias_(std::move(alias)), join_type_(join_type), conditions_(std::move(conditions)) {
    this->se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `set_right_node`

```
    this->set_left_node(left);
    this->set_right_node(right);
}
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `shared_ptr`

```
                         std::string alias,
                         std::vector<std::shared_ptr<BaseExpression>> conditions,
                        ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `size`

```
    std::shared_ptr<std::vector<std::string>> right_output_names = right_node_->GetOutputNames();
    result->reserve(left_output_names->size() + righ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `string`

```
                         JoinType join_type,
                         std::string alias,
                         std::vector<std::shared_ptr<BaseExpr...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalJoin::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## T

### `ToString`

```

std::string LogicalJoin::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `u64`

```

LogicalJoin::LogicalJoin(u64 node_id,
                         JoinType join_type,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `vector`

```
                         std::string alias,
                         std::vector<std::shared_ptr<BaseExpression>> conditions,
                        ...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_join_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
