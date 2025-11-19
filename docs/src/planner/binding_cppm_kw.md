# Keywords Index: binding.cppm

**Source:** `src/planner/binding.cppm`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_cppm_docs.md)

### `alias`

```

    // Binding table alias or name
    std::string table_name_{};
```

[↑ Back to docs](binding_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](binding_cppm_docs.md)

### `Binding`

```

export enum class BindingType { kInvalid, kTable, kSubquery, kCTE, kView };

```

[↑ Back to docs](binding_cppm_docs.md)

### `BindingType`

```

export enum class BindingType { kInvalid, kTable, kSubquery, kCTE, kView };

```

[↑ Back to docs](binding_cppm_docs.md)

### `BlockIndex`

```

struct BlockIndex;

```

[↑ Back to docs](binding_cppm_docs.md)

### `binding`

```

export module infinity_core:binding;

```

[↑ Back to docs](binding_cppm_docs.md)

### `binding_type`

```

    static std::shared_ptr<Binding> MakeBinding(BindingType binding_type,
                                                const std::string &name,
```

[↑ Back to docs](binding_cppm_docs.md)

### `binding_type_`

```
    // Binding type
    BindingType binding_type_{BindingType::kInvalid};

```

[↑ Back to docs](binding_cppm_docs.md)

### `block_index`

```
                                                std::shared_ptr<std::vector<std::string>> column_names,
                                              ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `block_index_`

```

    std::shared_ptr<BlockIndex> block_index_{};

```

[↑ Back to docs](binding_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_cppm_docs.md)

### `Column`

```

    // Column types of the binding
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types_{};
```

[↑ Back to docs](binding_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `class`

```

export enum class BindingType { kInvalid, kTable, kSubquery, kCTE, kView };

```

[↑ Back to docs](binding_cppm_docs.md)

### `column`

```
                                                u64 table_index,
                                                std::shared_ptr<std::vector<std::shar...
```

[↑ Back to docs](binding_cppm_docs.md)

### `column_names`

```
                                                std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types,
                                ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `column_names_`

```
    // Column names of the binding
    std::shared_ptr<std::vector<std::string>> column_names_{};

```

[↑ Back to docs](binding_cppm_docs.md)

### `column_types`

```
                                                u64 table_index,
                                                std::shared_ptr<std::vector<std::shar...
```

[↑ Back to docs](binding_cppm_docs.md)

### `column_types_`

```
    // Column types of the binding
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types_{};

```

[↑ Back to docs](binding_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)

### `const`

```
    static std::shared_ptr<Binding> MakeBinding(BindingType binding_type,
                                                const std::string &name,
   ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `corresponding`

```

    // Node id of the corresponding logical node
    //    i64 logical_node_id_{-1};
```

[↑ Back to docs](binding_cppm_docs.md)


## D

### `DataType`

```
                                                u64 table_index,
                                                std::shared_ptr<std::vector<std::shar...
```

[↑ Back to docs](binding_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](binding_cppm_docs.md)

### `default`

```
public:
    Binding() = default;

```

[↑ Back to docs](binding_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](binding_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_cppm_docs.md)

### `enum`

```

export enum class BindingType { kInvalid, kTable, kSubquery, kCTE, kView };

```

[↑ Back to docs](binding_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)

### `export`

```

export module infinity_core:binding;

```

[↑ Back to docs](binding_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_cppm_docs.md)


## G

### `GenericBinding`

```

// class TableBinding: public GenericBinding {
// public:
```

[↑ Back to docs](binding_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `i64`

```
    // Node id of the corresponding logical node
    //    i64 logical_node_id_{-1};

```

[↑ Back to docs](binding_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_cppm_docs.md)

### `import`

```

import :meta_info;

```

[↑ Back to docs](binding_cppm_docs.md)

### `index`

```
                                                const std::string &name,
                                                u64 table_index,
            ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `infinity`

```

export module infinity_core:binding;

```

[↑ Back to docs](binding_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:binding;

```

[↑ Back to docs](binding_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](binding_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_cppm_docs.md)

### `LogicalNode`

```
    // ptr to the corresponding logical node.
    //    std::shared_ptr<LogicalNode> logical_node_ptr_{nullptr};

```

[↑ Back to docs](binding_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](binding_cppm_docs.md)

### `logical`

```

    // Node id of the corresponding logical node
    //    i64 logical_node_id_{-1};
```

[↑ Back to docs](binding_cppm_docs.md)

### `logical_node_id_`

```
    // Node id of the corresponding logical node
    //    i64 logical_node_id_{-1};

```

[↑ Back to docs](binding_cppm_docs.md)

### `logical_node_ptr_`

```
    // ptr to the corresponding logical node.
    //    std::shared_ptr<LogicalNode> logical_node_ptr_{nullptr};

```

[↑ Back to docs](binding_cppm_docs.md)


## M

### `MakeBinding`

```

    static std::shared_ptr<Binding> MakeBinding(BindingType binding_type,
                                                const std::string &name,
```

[↑ Back to docs](binding_cppm_docs.md)

### `mapping`

```

    // Column name -> column index mapping
    std::unordered_map<std::string, i64> name2index_{};
```

[↑ Back to docs](binding_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)

### `meta_info`

```

import :meta_info;

```

[↑ Back to docs](binding_cppm_docs.md)

### `module`

```

export module infinity_core:binding;

```

[↑ Back to docs](binding_cppm_docs.md)


## N

### `Node`

```

    // Node id of the corresponding logical node
    //    i64 logical_node_id_{-1};
```

[↑ Back to docs](binding_cppm_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](binding_cppm_docs.md)

### `name2index_`

```
    // Column name -> column index mapping
    std::unordered_map<std::string, i64> name2index_{};
};
```

[↑ Back to docs](binding_cppm_docs.md)

### `names`

```

namespace infinity {

```

[↑ Back to docs](binding_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](binding_cppm_docs.md)

### `node`

```

    // Node id of the corresponding logical node
    //    i64 logical_node_id_{-1};
```

[↑ Back to docs](binding_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)

### `nullptr`

```
    // ptr to the corresponding logical node.
    //    std::shared_ptr<LogicalNode> logical_node_ptr_{nullptr};

```

[↑ Back to docs](binding_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `ptr`

```

    static std::shared_ptr<Binding> MakeBinding(BindingType binding_type,
                                                const std::string &name,
```

[↑ Back to docs](binding_cppm_docs.md)

### `public`

```
export class Binding {
public:
    Binding() = default;
```

[↑ Back to docs](binding_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binding_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `shared_ptr`

```

    static std::shared_ptr<Binding> MakeBinding(BindingType binding_type,
                                                const std::string &name,
```

[↑ Back to docs](binding_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `static`

```

    static std::shared_ptr<Binding> MakeBinding(BindingType binding_type,
                                                const std::string &name,
```

[↑ Back to docs](binding_cppm_docs.md)

### `std`

```

    static std::shared_ptr<Binding> MakeBinding(BindingType binding_type,
                                                const std::string &name,
```

[↑ Back to docs](binding_cppm_docs.md)

### `string`

```
    static std::shared_ptr<Binding> MakeBinding(BindingType binding_type,
                                                const std::string &name,
   ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `struct`

```

struct BlockIndex;

```

[↑ Back to docs](binding_cppm_docs.md)


## T

### `TableBinding`

```

// class TableBinding: public GenericBinding {
// public:
```

[↑ Back to docs](binding_cppm_docs.md)

### `TableInfo`

```
                                                u64 table_index,
                                                std::shared_ptr<TableInfo> table_info...
```

[↑ Back to docs](binding_cppm_docs.md)

### `table`

```
                                                const std::string &name,
                                                u64 table_index,
            ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `table_index`

```
                                                const std::string &name,
                                                u64 table_index,
            ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `table_index_`

```

    u64 table_index_{};

```

[↑ Back to docs](binding_cppm_docs.md)

### `table_info`

```
                                                u64 table_index,
                                                std::shared_ptr<TableInfo> table_info...
```

[↑ Back to docs](binding_cppm_docs.md)

### `table_info_`

```
    // if the binding is table, this is the table_ptr
    std::shared_ptr<TableInfo> table_info_{nullptr};

```

[↑ Back to docs](binding_cppm_docs.md)

### `table_name_`

```
    // Binding table alias or name
    std::string table_name_{};

```

[↑ Back to docs](binding_cppm_docs.md)

### `table_ptr`

```

    // if the binding is table, this is the table_ptr
    std::shared_ptr<TableInfo> table_info_{nullptr};
```

[↑ Back to docs](binding_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)

### `type`

```

import internal_types;
import data_type;
```

[↑ Back to docs](binding_cppm_docs.md)

### `types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](binding_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_cppm_docs.md)

### `u64`

```
                                                const std::string &name,
                                                u64 table_index,
            ...
```

[↑ Back to docs](binding_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_cppm_docs.md)

### `unordered_map`

```
    // Column name -> column index mapping
    std::unordered_map<std::string, i64> name2index_{};
};
```

[↑ Back to docs](binding_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binding_cppm_docs.md)

### `vector`

```
                                                u64 table_index,
                                                std::shared_ptr<std::vector<std::shar...
```

[↑ Back to docs](binding_cppm_docs.md)

### `virtual`

```

    virtual ~Binding();

```

[↑ Back to docs](binding_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binding_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binding_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binding_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binding_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binding_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
