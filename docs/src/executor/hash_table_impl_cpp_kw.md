# Keywords Index: hash_table_impl.cpp

**Source:** `src/executor/hash_table_impl.cpp`
**Total Keywords:** 161

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Append`

```

void HashTable::Append(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t block_id, size_t row_count) {
    std::string hash_key;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Attempt`

```
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", data_type.ToStrin...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `append`

```
            std::span<const char> text = columns[column_id]->GetVarchar(row_id);
            hash_key.append(text.begin(), text.end());
        } else...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `auto`

```
        GetHashKey(columns, row_id, hash_key);
        if (auto iter = hash_table_.find(hash_key); iter != hash_table_.end()) {
            Unrecovera...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `begin`

```
            std::span<const char> text = columns[column_id]->GetVarchar(row_id);
            hash_key.append(text.begin(), text.end());
        } else...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `binary`

```
            size_t type_size = types_[column_id]->Size();
            std::span<const char> binary(reinterpret_cast<const char *>(columns[column_id]->...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `block_id`

```

void HashTable::Append(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t block_id, size_t row_count) {
    std::string hash_key;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `block_row_id`

```

bool MergeHashTable::GetOrInsert(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::pair<size_t, size_t> &block_row_id) {...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `bool`

```
    hash_key.clear();
    bool has_null = false;
    for (size_t column_id = 0; column_id < column_count; ++column_id) {
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `break`

```
                key_size += type_size;
                break; // All these type can be hashed.
            }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `ColumnVector`

```

void HashTableBase::GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const {
    size_t co...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `can`

```
                key_size += type_size;
                break; // All these type can be hashed.
            }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `case`

```
        switch (data_type.type()) {
            case LogicalType::kBoolean:
            case LogicalType::kTinyInt:
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `char`

```
            }
            case LogicalType::kVarchar: {
                key_size = 0;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `clear`

```
    size_t column_count = columns.size();
    hash_key.clear();
    bool has_null = false;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `col1`

```
    if (key_size) {
        // Key layout: col1\0col2\0col3\0.
        key_size += type_count;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `column_count`

```
void HashTableBase::GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const {
    size_t col...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `column_id`

```
    bool has_null = false;
    for (size_t column_id = 0; column_id < column_count; ++column_id) {
        if (!columns[column_id]->nulls_ptr_->IsTrue...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `column_vector`

```
import :hash_table;
import :column_vector;
import :status;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `columns`

```

void HashTableBase::GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const {
    size_t co...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `const`

```
    for (size_t idx = 0; idx < type_count; ++idx) {
        const DataType &data_type = *types_[idx];
        switch (data_type.type()) {
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `construct`

```
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", data_type.ToStrin...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `continue`

```
            has_null = true;
            continue;
        }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## D

### `DataType`

```

void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Duplicate`

```
        if (auto iter = hash_table_.find(hash_key); iter != hash_table_.end()) {
            UnrecoverableError("Duplicate key in merge hash table");
...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `data`

```
import internal_types;
import data_type;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `default`

```
            }
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", dat...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `else`

```
            hash_key.append(text.begin(), text.end());
        } else {
            size_t type_size = types_[column_id]->Size();
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `emplace_back`

```
        GetHashKey(columns, row_id, hash_key);
        hash_table_[std::move(hash_key)][block_id].emplace_back(row_id);
    }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `emplace_hint`

```
        } else {
            hash_table_.emplace_hint(iter, std::move(hash_key), std::pair<size_t, size_t>(block_id, row_id));
        }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `end`

```
            std::span<const char> text = columns[column_id]->GetVarchar(row_id);
            hash_key.append(text.begin(), text.end());
        } else...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## F

### `false`

```
    hash_key.clear();
    bool has_null = false;
    for (size_t column_id = 0; column_id < column_count; ++column_id) {
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `find`

```
        GetHashKey(columns, row_id, hash_key);
        if (auto iter = hash_table_.find(hash_key); iter != hash_table_.end()) {
            Unrecovera...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `fmt`

```
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", data_type.ToStrin...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `format`

```
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", data_type.ToStrin...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## G

### `GetHashKey`

```

void HashTableBase::GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const {
    size_t co...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `GetOrInsert`

```

bool MergeHashTable::GetOrInsert(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::pair<size_t, size_t> &block_row_id) {...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `GetVarchar`

```
        if (data_type.type() == LogicalType::kVarchar) {
            std::span<const char> text = columns[column_id]->GetVarchar(row_id);
            ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## H

### `Hash`

```

void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `HashTable`

```

void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `HashTableBase`

```

void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `has_null`

```
    hash_key.clear();
    bool has_null = false;
    for (size_t column_id = 0; column_id < column_count; ++column_id) {
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `hash`

```

module infinity_core:hash_table.impl;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `hash_key`

```

void HashTableBase::GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const {
    size_t co...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `hash_table`

```

module infinity_core:hash_table.impl;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `hash_table_`

```
        GetHashKey(columns, row_id, hash_key);
        hash_table_[std::move(hash_key)][block_id].emplace_back(row_id);
    }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `hashed`

```
                key_size += type_size;
                break; // All these type can be hashed.
            }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Init`

```

void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `IsTrue`

```
    for (size_t column_id = 0; column_id < column_count; ++column_id) {
        if (!columns[column_id]->nulls_ptr_->IsTrue(row_id)) {
            has...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `idx`

```
    size_t type_count = types_.size();
    for (size_t idx = 0; idx < type_count; ++idx) {
        const DataType &data_type = *types_[idx];
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `import`

```

import :hash_table;
import :column_vector;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:hash_table.impl;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:hash_table.impl;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `internal_types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `iter`

```
        GetHashKey(columns, row_id, hash_key);
        if (auto iter = hash_table_.find(hash_key); iter != hash_table_.end()) {
            Unrecovera...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Key`

```
    if (key_size) {
        // Key layout: col1\0col2\0col3\0.
        key_size += type_count;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `key`

```
    types_ = std::move(types);
    size_t key_size = 0;
    size_t type_count = types_.size();
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `key_size`

```
    types_ = std::move(types);
    size_t key_size = 0;
    size_t type_count = types_.size();
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `key_size_`

```
    }
    key_size_ = key_size;
}
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `LogicalType`

```
        switch (data_type.type()) {
            case LogicalType::kBoolean:
            case LogicalType::kTinyInt:
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `layout`

```
    if (key_size) {
        // Key layout: col1\0col2\0col3\0.
        key_size += type_count;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `logical_type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## M

### `MergeHashTable`

```

void MergeHashTable::Append(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t block_id, size_t row_count) {
    std::string hash_key;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `merge`

```
        if (auto iter = hash_table_.find(hash_key); iter != hash_table_.end()) {
            UnrecoverableError("Duplicate key in merge hash table");
...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `mismatch`

```
    if (!has_null && key_size_ && hash_key.size() != key_size_) {
        UnrecoverableError(fmt::format("Hash key size mismatch: {} vs {}", hash_key....
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `module`

```

module infinity_core:hash_table.impl;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `move`

```
void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
    size_t key_size = 0;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## N

### `NotSupport`

```
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", data_type.ToStrin...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `nulls_ptr_`

```
    for (size_t column_id = 0; column_id < column_count; ++column_id) {
        if (!columns[column_id]->nulls_ptr_->IsTrue(row_id)) {
            has...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## P

### `pair`

```
        } else {
            hash_table_.emplace_hint(iter, std::move(hash_key), std::pair<size_t, size_t>(block_id, row_id));
        }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", data_type.ToStrin...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `reinterpret_cast`

```
            size_t type_size = types_[column_id]->Size();
            std::span<const char> binary(reinterpret_cast<const char *>(columns[column_id]->...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `return`

```
        hash_table_.emplace_hint(iter, std::move(hash_key), block_row_id);
        return false;
    }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `row_count`

```

void HashTable::Append(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t block_id, size_t row_count) {
    std::string hash_key;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `row_id`

```

void HashTableBase::GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const {
    size_t co...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Size`

```
            case LogicalType::kTimestamp: {
                size_t type_size = data_type.Size();
                key_size += type_size;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Status`

```
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", data_type.ToStrin...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `second`

```
    }
    block_row_id = iter->second;
    return true;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `shared_ptr`

```

void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `size`

```
    types_ = std::move(types);
    size_t key_size = 0;
    size_t type_count = types_.size();
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `size_t`

```
    types_ = std::move(types);
    size_t key_size = 0;
    size_t type_count = types_.size();
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `span`

```
        if (data_type.type() == LogicalType::kVarchar) {
            std::span<const char> text = columns[column_id]->GetVarchar(row_id);
            ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `status`

```
import :column_vector;
import :status;
import :infinity_exception;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `string`

```

void HashTableBase::GetHashKey(const std::vector<std::shared_ptr<ColumnVector>> &columns, size_t row_id, std::string &hash_key) const {
    size_t co...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `switch`

```
        const DataType &data_type = *types_[idx];
        switch (data_type.type()) {
            case LogicalType::kBoolean:
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## T

### `ToString`

```
            default: {
                RecoverableError(Status::NotSupport(fmt::format("Attempt to construct hash key for type: {}", data_type.ToStrin...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `table`

```

module infinity_core:hash_table.impl;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `text`

```
        if (data_type.type() == LogicalType::kVarchar) {
            std::span<const char> text = columns[column_id]->GetVarchar(row_id);
            ...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `these`

```
                key_size += type_size;
                break; // All these type can be hashed.
            }
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `true`

```
            hash_key += "\0\0";
            has_null = true;
            continue;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `type`

```

import logical_type;
import internal_types;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `type_count`

```
    size_t key_size = 0;
    size_t type_count = types_.size();
    for (size_t idx = 0; idx < type_count; ++idx) {
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `type_size`

```
            case LogicalType::kTimestamp: {
                size_t type_size = data_type.Size();
                key_size += type_size;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `types`

```
import logical_type;
import internal_types;
import data_type;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `types_`

```
void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
    size_t key_size = 0;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (!has_null && key_size_ && hash_key.size() != key_size_) {
        UnrecoverableError(fmt::format("Hash key size mismatch: {} vs {}", hash_key....
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## V

### `Varchar`

```
            }
            case LogicalType::kVarchar: {
                key_size = 0;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `vector`

```
import :hash_table;
import :column_vector;
import :status;
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `void`

```

void HashTableBase::Init(std::vector<std::shared_ptr<DataType>> types) {
    types_ = std::move(types);
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](hash_table_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
