# Keywords Index: base_table_ref.cppm

**Source:** `src/planner/bound/base_table_ref.cppm`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `alias`

```
                 std::shared_ptr<BlockIndex> block_index,
                 const std::string &alias,
                 u64 table_index,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `BaseTableRef`

```

export class BaseTableRef : public TableRef {
public:
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `BlockIndex`

```

struct BlockIndex;
struct IndexIndex;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `base_table_ref`

```

export module infinity_core:base_table_ref;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `block_index`

```
                 std::vector<size_t> column_ids,
                 std::shared_ptr<BlockIndex> block_index,
                 const std::string &alias,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `block_index_`

```
    std::vector<size_t> column_ids_{};
    std::shared_ptr<BlockIndex> block_index_{};
    std::shared_ptr<IndexIndex> index_index_{};
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `class`

```

export class BaseTableRef : public TableRef {
public:
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `column_ids`

```
    BaseTableRef(std::shared_ptr<TableInfo> table_info,
                 std::vector<size_t> column_ids,
                 std::shared_ptr<BlockIndex> ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `column_ids_`

```
    void RetainColumnByIndices(const std::vector<size_t> &indices) {
        replace_field(column_ids_, indices);
        replace_field(*column_names_...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `column_names`

```
                 u64 table_index,
                 std::shared_ptr<std::vector<std::string>> column_names,
                 std::shared_ptr<std::vecto...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `column_names_`

```
        replace_field(column_ids_, indices);
        replace_field(*column_names_, indices);
        replace_field(*column_types_, indices);
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `column_types`

```
                 std::shared_ptr<std::vector<std::string>> column_names,
                 std::shared_ptr<std::vector<std::shared_ptr<DataType>>> colu...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `column_types_`

```
        replace_field(*column_names_, indices);
        replace_field(*column_types_, indices);
    }
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `const`

```
                 std::shared_ptr<BlockIndex> block_index,
                 const std::string &alias,
                 u64 table_index,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## D

### `DataType`

```
                 std::shared_ptr<std::vector<std::string>> column_names,
                 std::shared_ptr<std::vector<std::shared_ptr<DataType>>> colu...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `data_type`

```
import table_reference;
import data_type;
import internal_types;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `db_name`

```

    std::shared_ptr<std::string> db_name() const { return table_info_->db_name_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `db_name_`

```

    std::shared_ptr<std::string> db_name() const { return table_info_->db_name_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `emplace_back`

```
        for (size_t i = 0; i < indices.size(); ++i) {
            items.emplace_back(std::move(field[indices[i]]));
        }
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `export`

```

export module infinity_core:base_table_ref;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## F

### `field`

```

    // only use some fields
    BaseTableRef(std::shared_ptr<TableInfo> table_info, std::shared_ptr<BlockIndex> block_index);
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `fields`

```

    // only use some fields
    BaseTableRef(std::shared_ptr<TableInfo> table_info, std::shared_ptr<BlockIndex> block_index);
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `IndexIndex`

```
struct BlockIndex;
struct IndexIndex;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `import`

```

import :table_ref;
import :table_function_data;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `index_index`

```

    BaseTableRef(std::shared_ptr<TableInfo> table_info, std::shared_ptr<BlockIndex> block_index, std::shared_ptr<IndexIndex> index_index);

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `index_index_`

```
    std::shared_ptr<BlockIndex> block_index_{};
    std::shared_ptr<IndexIndex> index_index_{};

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `indices`

```

    void RetainColumnByIndices(const std::vector<size_t> &indices) {
        replace_field(column_ids_, indices);
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `infinity`

```

export module infinity_core:base_table_ref;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:base_table_ref;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `infinity_exception`

```
import :table_function_data;
import :infinity_exception;
import :meta_info;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `infinity_type`

```
import :status;
import :infinity_type;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `inline`

```
    template <typename T>
    inline static void replace_field(std::vector<T> &field, const std::vector<size_t> &indices) {
        std::vector<T> ite...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `items`

```
    inline static void replace_field(std::vector<T> &field, const std::vector<size_t> &indices) {
        std::vector<T> items;
        items.reserve(...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## M

### `max_commit_ts`

```

    TxnTimeStamp max_commit_ts() const { return table_info_->max_commit_ts_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `max_commit_ts_`

```

    TxnTimeStamp max_commit_ts() const { return table_info_->max_commit_ts_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `meta_info`

```
import :infinity_exception;
import :meta_info;
import :status;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `module`

```

export module infinity_core:base_table_ref;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `move`

```
        for (size_t i = 0; i < indices.size(); ++i) {
            items.emplace_back(std::move(field[indices[i]]));
        }
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `only`

```

    // only use some fields
    BaseTableRef(std::shared_ptr<TableInfo> table_info, std::shared_ptr<BlockIndex> block_index);
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `override`

```

    ~BaseTableRef() override;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `private`

```

private:
    template <typename T>
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `public`

```

export class BaseTableRef : public TableRef {
public:
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## R

### `RetainColumnByIndices`

```

    void RetainColumnByIndices(const std::vector<size_t> &indices) {
        replace_field(column_ids_, indices);
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `replace_field`

```
    void RetainColumnByIndices(const std::vector<size_t> &indices) {
        replace_field(column_ids_, indices);
        replace_field(*column_names_...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `return`

```

    std::shared_ptr<std::string> db_name() const { return table_info_->db_name_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `shared_ptr`

```
public:
    BaseTableRef(std::shared_ptr<TableInfo> table_info,
                 std::vector<size_t> column_ids,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `size`

```
    BaseTableRef(std::shared_ptr<TableInfo> table_info,
                 std::vector<size_t> column_ids,
                 std::shared_ptr<BlockIndex> ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `size_t`

```
    BaseTableRef(std::shared_ptr<TableInfo> table_info,
                 std::vector<size_t> column_ids,
                 std::shared_ptr<BlockIndex> ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `some`

```

    // only use some fields
    BaseTableRef(std::shared_ptr<TableInfo> table_info, std::shared_ptr<BlockIndex> block_index);
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `static`

```
    template <typename T>
    inline static void replace_field(std::vector<T> &field, const std::vector<size_t> &indices) {
        std::vector<T> ite...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `status`

```
import :meta_info;
import :status;
import :infinity_type;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `string`

```
                 std::shared_ptr<BlockIndex> block_index,
                 const std::string &alias,
                 u64 table_index,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `struct`

```

struct BlockIndex;
struct IndexIndex;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## T

### `TableInfo`

```
public:
    BaseTableRef(std::shared_ptr<TableInfo> table_info,
                 std::vector<size_t> column_ids,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `TableRef`

```

export class BaseTableRef : public TableRef {
public:
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `TxnTimeStamp`

```

    TxnTimeStamp max_commit_ts() const { return table_info_->max_commit_ts_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_function_data`

```
import :table_ref;
import :table_function_data;
import :infinity_exception;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_index`

```
                 const std::string &alias,
                 u64 table_index,
                 std::shared_ptr<std::vector<std::string>> column_names,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_index_`

```
    std::shared_ptr<std::vector<std::shared_ptr<DataType>>> column_types_{};
    u64 table_index_;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_info`

```
public:
    BaseTableRef(std::shared_ptr<TableInfo> table_info,
                 std::vector<size_t> column_ids,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_info_`

```

    std::shared_ptr<std::string> db_name() const { return table_info_->db_name_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_name`

```

    std::shared_ptr<std::string> table_name() const { return table_info_->table_name_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_name_`

```

    std::shared_ptr<std::string> table_name() const { return table_info_->table_name_; }

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_ref`

```

export module infinity_core:base_table_ref;

```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `table_reference`

```

import table_reference;
import data_type;
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `template`

```
private:
    template <typename T>
    inline static void replace_field(std::vector<T> &field, const std::vector<size_t> &indices) {
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `typename`

```
private:
    template <typename T>
    inline static void replace_field(std::vector<T> &field, const std::vector<size_t> &indices) {
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `u64`

```
                 const std::string &alias,
                 u64 table_index,
                 std::shared_ptr<std::vector<std::string>> column_names,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `vector`

```
    BaseTableRef(std::shared_ptr<TableInfo> table_info,
                 std::vector<size_t> column_ids,
                 std::shared_ptr<BlockIndex> ...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `void`

```

    void RetainColumnByIndices(const std::vector<size_t> &indices) {
        replace_field(column_ids_, indices);
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_table_ref_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_table_ref_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
