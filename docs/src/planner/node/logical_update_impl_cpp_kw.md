# Keywords Index: logical_update_impl.cpp

**Source:** `src/planner/node/logical_update_impl.cpp`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `base_table_ref`

```
import :column_binding;
import :base_table_ref;
import :column_binding;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalUpdate::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `column_binding`

```
import :logical_node_type;
import :column_binding;
import :base_table_ref;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `const`

```

std::vector<ColumnBinding> LogicalUpdate::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalUpdate::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<DataT...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `db_name_`

```
    ss << std::string(space, ' ') << arrow_str << "UPDATE ";
    ss << *table_info_->db_name_ << "." << *table_info_->table_name_;
    ss << " SET";
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `emplace_back`

```
    std::shared_ptr<std::vector<std::string>> result = std::make_shared<std::vector<std::string>>();
    result->emplace_back("OK");
    return result...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `first`

```
        ss << " ";
        ss << table_info_->GetColumnDefByID(update_columns_[i].first)->name_;
        ss << " = " << update_columns_[i].second->Nam...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalUpdate::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `GetColumnDefByID`

```
        ss << " ";
        ss << table_info_->GetColumnDefByID(update_columns_[i].first)->name_;
        ss << " = " << update_columns_[i].second->Nam...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalUpdate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_sh...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalUpdate::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<DataT...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `i64`

```

std::string LogicalUpdate::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `import`

```

import :logical_update;
import :logical_node;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_update.impl;

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_update.impl;

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `LogicalType`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> result_type = std::make_shared<std::vector<std::shared_ptr<DataType>>>();
    result_type-...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `LogicalUpdate`

```

std::vector<ColumnBinding> LogicalUpdate::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `logical_node`

```
import :logical_update;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :column_binding;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `logical_update`

```

module infinity_core:logical_update.impl;

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> LogicalUpdate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_sha...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_update.impl;

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## N

### `Name`

```

std::shared_ptr<std::vector<std::string>> LogicalUpdate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_sh...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `name_`

```
    ss << std::string(space, ' ') << arrow_str << "UPDATE ";
    ss << *table_info_->db_name_ << "." << *table_info_->table_name_;
    ss << " SET";
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<std::vector<std::string>> LogicalUpdate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_sha...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `result_type`

```
std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalUpdate::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<DataTy...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `return`

```

std::vector<ColumnBinding> LogicalUpdate::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## S

### `SET`

```
    ss << *table_info_->db_name_ << "." << *table_info_->table_name_;
    ss << " SET";
    for (size_t i = 0; i < update_columns_.size(); i++) {
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `second`

```
        ss << table_info_->GetColumnDefByID(update_columns_[i].first)->name_;
        ss << " = " << update_columns_[i].second->Name();
    }
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::vector<std::string>> LogicalUpdate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_sh...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `size`

```
    ss << " SET";
    for (size_t i = 0; i < update_columns_.size(); i++) {
        if (i > 0)
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `size_t`

```
    ss << " SET";
    for (size_t i = 0; i < update_columns_.size(); i++) {
        if (i > 0)
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> LogicalUpdate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_sh...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalUpdate::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## T

### `ToString`

```

std::string LogicalUpdate::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `table_info_`

```
    ss << std::string(space, ' ') << arrow_str << "UPDATE ";
    ss << *table_info_->db_name_ << "." << *table_info_->table_name_;
    ss << " SET";
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `table_name_`

```
    ss << std::string(space, ' ') << arrow_str << "UPDATE ";
    ss << *table_info_->db_name_ << "." << *table_info_->table_name_;
    ss << " SET";
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## U

### `UPDATE`

```
    }
    ss << std::string(space, ' ') << arrow_str << "UPDATE ";
    ss << *table_info_->db_name_ << "." << *table_info_->table_name_;
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `update_columns_`

```
    ss << " SET";
    for (size_t i = 0; i < update_columns_.size(); i++) {
        if (i > 0)
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `vector`

```

std::vector<ColumnBinding> LogicalUpdate::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_update_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
