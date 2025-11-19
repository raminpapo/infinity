# Keywords Index: logical_cross_product_impl.cpp

**Source:** `src/planner/node/logical_cross_product_impl.cpp`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `alias`

```
LogicalCrossProduct::LogicalCrossProduct(u64 node_id,
                                         std::string alias,
                                    ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `alias_`

```
                                         const std::shared_ptr<LogicalNode> &right)
    : LogicalNode(node_id, LogicalNodeType::kCrossProduct), alias_...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `auto`

```
    for (size_t idx = 0; idx < left_name_count; ++idx) {
        const auto &name_str = left_output_names->at(idx);
        result->emplace_back(name_...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `begin`

```
    std::vector<ColumnBinding> right_binding = this->right_node_->GetColumnBindings();
    left_binding.insert(left_binding.end(), right_binding.begin...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalCrossProduct::GetColumnBindings() const {
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumn...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `Cross`

```

LogicalCrossProduct::LogicalCrossProduct(u64 node_id,
                                         std::string alias,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `column_binding`

```
import :logical_cross_product;
import :column_binding;
import :logical_node_type;
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `const`

```
                                         std::string alias,
                                         const std::shared_ptr<LogicalNode> &left,
       ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalCrossProduct::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `emplace_back`

```
        const auto &name_str = left_output_names->at(idx);
        result->emplace_back(name_str);
    }
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `end`

```
    std::vector<ColumnBinding> right_binding = this->right_node_->GetColumnBindings();
    left_binding.insert(left_binding.end(), right_binding.begin...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalCrossProduct::GetColumnBindings() const {
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumn...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalCrossProduct::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::m...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalCrossProduct::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `i64`

```

std::string LogicalCrossProduct::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `idx`

```
    result->reserve(left_name_count + right_name_count);
    for (size_t idx = 0; idx < left_name_count; ++idx) {
        const auto &name_str = left_...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `import`

```

import :logical_cross_product;
import :column_binding;
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_cross_product.impl;

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_cross_product.impl;

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `insert`

```
    std::vector<ColumnBinding> right_binding = this->right_node_->GetColumnBindings();
    left_binding.insert(left_binding.end(), right_binding.begin...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `LogicalCrossProduct`

```

LogicalCrossProduct::LogicalCrossProduct(u64 node_id,
                                         std::string alias,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `LogicalNode`

```
                                         std::string alias,
                                         const std::shared_ptr<LogicalNode> &left,
       ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `LogicalNodeType`

```
                                         const std::shared_ptr<LogicalNode> &right)
    : LogicalNode(node_id, LogicalNodeType::kCrossProduct), alias_...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `left`

```
                                         std::string alias,
                                         const std::shared_ptr<LogicalNode> &left,
       ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `left_binding`

```
std::vector<ColumnBinding> LogicalCrossProduct::GetColumnBindings() const {
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumnB...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `left_name_count`

```

    size_t left_name_count = left_output_names->size();
    size_t right_name_count = right_output_names->size();
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `left_node_`

```
std::vector<ColumnBinding> LogicalCrossProduct::GetColumnBindings() const {
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumnB...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `left_output_names`

```
    std::shared_ptr<std::vector<std::string>> result = std::make_shared<std::vector<std::string>>();
    std::shared_ptr<std::vector<std::string>> lef...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `left_output_types`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    std::shared_ptr<s...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `left_type_count`

```

    size_t left_type_count = left_output_types->size();
    size_t right_type_count = right_output_types->size();
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `logical_cross_product`

```

module infinity_core:logical_cross_product.impl;

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `logical_node`

```
import :column_binding;
import :logical_node_type;
import :logical_node;
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `logical_node_type`

```
import :column_binding;
import :logical_node_type;
import :logical_node;
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> LogicalCrossProduct::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::ma...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_cross_product.impl;

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `move`

```
                                         const std::shared_ptr<LogicalNode> &right)
    : LogicalNode(node_id, LogicalNodeType::kCrossProduct), alias_...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## N

### `name_str`

```
    for (size_t idx = 0; idx < left_name_count; ++idx) {
        const auto &name_str = left_output_names->at(idx);
        result->emplace_back(name_...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `node_id`

```

LogicalCrossProduct::LogicalCrossProduct(u64 node_id,
                                         std::string alias,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## P

### `Product`

```

LogicalCrossProduct::LogicalCrossProduct(u64 node_id,
                                         std::string alias,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<std::vector<std::string>> LogicalCrossProduct::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::ma...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `return`

```
    left_binding.insert(left_binding.end(), right_binding.begin(), right_binding.end());
    return left_binding;
}
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `right_binding`

```
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumnBindings();
    std::vector<ColumnBinding> right_binding = this->right_node_-...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `right_name_count`

```
    size_t left_name_count = left_output_names->size();
    size_t right_name_count = right_output_names->size();

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `right_node_`

```
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumnBindings();
    std::vector<ColumnBinding> right_binding = this->right_node_-...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `right_output_names`

```
    std::shared_ptr<std::vector<std::string>> left_output_names = left_node_->GetOutputNames();
    std::shared_ptr<std::vector<std::string>> right_ou...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `right_output_types`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> left_output_types = left_node_->GetOutputTypes();
    std::shared_ptr<std::vector<std::sha...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `right_type_count`

```
    size_t left_type_count = left_output_types->size();
    size_t right_type_count = right_output_types->size();
    result->reserve(left_type_count ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `set_left_node`

```
    : LogicalNode(node_id, LogicalNodeType::kCrossProduct), alias_(std::move(alias)) {
    this->set_left_node(left);
    this->set_right_node(right);
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `set_right_node`

```
    this->set_left_node(left);
    this->set_right_node(right);
}
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `shared_ptr`

```
                                         std::string alias,
                                         const std::shared_ptr<LogicalNode> &left,
       ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `size`

```

    size_t left_name_count = left_output_names->size();
    size_t right_name_count = right_output_names->size();
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `size_t`

```

    size_t left_name_count = left_output_names->size();
    size_t right_name_count = right_output_names->size();
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `string`

```
LogicalCrossProduct::LogicalCrossProduct(u64 node_id,
                                         std::string alias,
                                    ...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalCrossProduct::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## T

### `ToString`

```

std::string LogicalCrossProduct::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `u64`

```

LogicalCrossProduct::LogicalCrossProduct(u64 node_id,
                                         std::string alias,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `vector`

```

std::vector<ColumnBinding> LogicalCrossProduct::GetColumnBindings() const {
    std::vector<ColumnBinding> left_binding = this->left_node_->GetColumn...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_cross_product_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
