# Keywords Index: binding_impl.cpp

**Source:** `src/planner/binding_impl.cpp`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `auto`

```
                                              std::shared_ptr<BlockIndex> block_index) {
    auto binding = MakeBinding(binding_type, binding_alias, t...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `Binding`

```

Binding::~Binding() = default;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `BindingType`

```

std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &name,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `BlockIndex`

```
                                              std::shared_ptr<std::vector<std::string>> column_names,
                                              st...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `binding`

```

module infinity_core:binding.impl;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `binding_alias`

```
std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &binding_alias...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `binding_type`

```

std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &name,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `binding_type_`

```
    std::shared_ptr<Binding> binding = std::make_shared<Binding>();
    binding->binding_type_ = binding_type;
    binding->table_name_ = name;
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `block_index`

```
import :binding;
import :block_index;
import :infinity_exception;
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `block_index_`

```
    binding->table_info_ = table_info;
    binding->block_index_ = std::move(block_index);
    //    binding->logical_node_ptr_ = std::move(logical_no...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `column`

```
                                              u64 table_index,
                                              std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `column_count`

```

    size_t column_count = column_names->size();
    if (column_count != column_types->size()) {
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `column_names`

```
                                              std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types,
                                  ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `column_names_`

```
    binding->column_types_ = std::move(column_types);
    binding->column_names_ = std::move(column_names);

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `column_types`

```
                                              u64 table_index,
                                              std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `column_types_`

```
    }
    binding->column_types_ = std::move(column_types);
    binding->column_names_ = std::move(column_names);
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `const`

```
std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &name,
       ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## D

### `DataType`

```
                                              u64 table_index,
                                              std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `default`

```

Binding::~Binding() = default;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `error`

```
    if (column_count != column_types->size()) {
        UnrecoverableError("Make binding error: column size isn't valid.");
    }
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `i64`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        binding->name2index_[binding->column_names_->at(idx)] = static_cast<i64>(idx);
    }
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `idx`

```

    for (size_t idx = 0; idx < column_count; ++idx) {
        binding->name2index_[binding->column_names_->at(idx)] = static_cast<i64>(idx);
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `import`

```

import :binding;
import :block_index;
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:binding.impl;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:binding.impl;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `infinity_exception`

```
import :block_index;
import :infinity_exception;
import :meta_info;
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `isn`

```
    if (column_count != column_types->size()) {
        UnrecoverableError("Make binding error: column size isn't valid.");
    }
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `logical_node_id`

```
    //    binding->logical_node_ptr_ = std::move(logical_node_ptr);
    //    binding->logical_node_id_ = logical_node_id;
    return binding;
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `logical_node_id_`

```
    //    binding->logical_node_ptr_ = std::move(logical_node_ptr);
    //    binding->logical_node_id_ = logical_node_id;
    return binding;
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `logical_node_ptr`

```
    binding->block_index_ = std::move(block_index);
    //    binding->logical_node_ptr_ = std::move(logical_node_ptr);
    //    binding->logical_nod...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `logical_node_ptr_`

```
    binding->block_index_ = std::move(block_index);
    //    binding->logical_node_ptr_ = std::move(logical_node_ptr);
    //    binding->logical_nod...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## M

### `Make`

```

std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &name,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `MakeBinding`

```

std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &name,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `make_shared`

```
                                              std::shared_ptr<std::vector<std::string>> column_names) {
    std::shared_ptr<Binding> binding = std::ma...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `meta_info`

```
import :infinity_exception;
import :meta_info;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `module`

```

module infinity_core:binding.impl;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `move`

```
    }
    binding->column_types_ = std::move(column_types);
    binding->column_names_ = std::move(column_names);
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `name2index_`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        binding->name2index_[binding->column_names_->at(idx)] = static_cast<i64>(idx);
    }
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `return`

```
    }
    return binding;
}
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &name,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `size`

```

    size_t column_count = column_names->size();
    if (column_count != column_types->size()) {
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `size_t`

```

    size_t column_count = column_names->size();
    if (column_count != column_types->size()) {
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `static_cast`

```
    for (size_t idx = 0; idx < column_count; ++idx) {
        binding->name2index_[binding->column_names_->at(idx)] = static_cast<i64>(idx);
    }
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &name,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `string`

```
std::shared_ptr<Binding> Binding::MakeBinding(BindingType binding_type,
                                              const std::string &name,
       ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## T

### `TableInfo`

```
                                              u64 table_index,
                                              std::shared_ptr<TableInfo> table_info,
  ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `table_index`

```
                                              const std::string &name,
                                              u64 table_index,
                ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `table_index_`

```
    binding->table_name_ = name;
    binding->table_index_ = table_index;

```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `table_info`

```
                                              u64 table_index,
                                              std::shared_ptr<TableInfo> table_info,
  ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `table_info_`

```
    auto binding = MakeBinding(binding_type, binding_alias, table_index, std::move(column_types), std::move(column_names));
    binding->table_info_ =...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `table_name_`

```
    binding->binding_type_ = binding_type;
    binding->table_name_ = name;
    binding->table_index_ = table_index;
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (column_count != column_types->size()) {
        UnrecoverableError("Make binding error: column size isn't valid.");
    }
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `u64`

```
                                              const std::string &name,
                                              u64 table_index,
                ...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `valid`

```
    if (column_count != column_types->size()) {
        UnrecoverableError("Make binding error: column size isn't valid.");
    }
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `vector`

```
                                              u64 table_index,
                                              std::shared_ptr<std::vector<std::shared_p...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binding_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
