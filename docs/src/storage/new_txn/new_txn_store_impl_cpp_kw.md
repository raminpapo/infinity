# Keywords Index: new_txn_store_impl.cpp

**Source:** `src/storage/new_txn/new_txn_store_impl.cpp`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `auto`

```
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>> &row_hash_table = delete_state_->rows_;
    for (auto row_id ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `BlockID`

```
    }
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>> &row_hash_table = delete_state_->rows_;
    for (auto r...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `BlockOffset`

```
    }
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>> &row_hash_table = delete_state_->rows_;
    for (auto r...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `block`

```
import :infinity_exception;
import :data_block;
import :data_access_state;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `block_id`

```
    for (auto row_id : row_ids) {
        BlockID block_id = row_id.segment_offset_ / DEFAULT_BLOCK_CAPACITY;
        BlockOffset block_offset = row_i...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `block_offset`

```
        BlockID block_id = row_id.segment_offset_ / DEFAULT_BLOCK_CAPACITY;
        BlockOffset block_offset = row_id.segment_offset_ % DEFAULT_BLOCK_...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `block_vec`

```
        auto &seg_map = row_hash_table[row_id.segment_id_];
        auto &block_vec = seg_map[block_id];
        block_vec.emplace_back(block_offset);
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `capacity`

```
        if (block_vec.size() > DEFAULT_BLOCK_CAPACITY) {
            UnrecoverableError("Delete row exceed block capacity");
        }
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `compact_statement`

```
import data_type;
import compact_statement;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `const`

```

Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    for (auto row_id : row_ids) {
        BlockID block_id = row_id.segment_offset_ / DEFAULT_BLOCK_CAPACITY;
        BlockOffset block_offset = row_i...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `Delete`

```

Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `DeleteState`

```
    if (!delete_state_) {
        delete_state_ = std::make_unique<DeleteState>();
    }
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `data_access_state`

```
import :data_block;
import :data_access_state;
import :new_txn;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `data_block`

```
import :infinity_exception;
import :data_block;
import :data_access_state;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import compact_statement;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `db_id_str`

```

NewTxnTableStore1 *NewTxnStore::GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str) {
    auto iter = txn_tables_stor...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `default`

```
import :new_txn;
import :default_values;
import :persistence_manager;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `default_values`

```
import :new_txn;
import :default_values;
import :persistence_manager;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `delete_state_`

```
Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
        delete_state_ = std::make_unique<DeleteState>(...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `emplace`

```
        auto &block_vec = seg_map[block_id];
        block_vec.emplace_back(block_offset);
        if (block_vec.size() > DEFAULT_BLOCK_CAPACITY) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `emplace_back`

```
        auto &block_vec = seg_map[block_id];
        block_vec.emplace_back(block_offset);
        if (block_vec.size() > DEFAULT_BLOCK_CAPACITY) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `end`

```
    auto iter = txn_tables_store1_.find(table_id_str);
    if (iter == txn_tables_store1_.end()) {
        iter = txn_tables_store1_.emplace(table_id_...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `exceed`

```
        if (block_vec.size() > DEFAULT_BLOCK_CAPACITY) {
            UnrecoverableError("Delete row exceed block capacity");
        }
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `find`

```
NewTxnTableStore1 *NewTxnStore::GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str) {
    auto iter = txn_tables_store...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `first`

```
    if (iter == txn_tables_store1_.end()) {
        iter = txn_tables_store1_.emplace(table_id_str, std::make_unique<NewTxnTableStore1>()).first;
    ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## G

### `GetNewTxnTableStore1`

```

NewTxnTableStore1 *NewTxnStore::GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str) {
    auto iter = txn_tables_stor...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `get`

```
    }
    return iter->second.get();
}
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `import`

```

import :new_txn_store;
import :status;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:new_txn_store.impl;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `infinity_context`

```
import :persistence_manager;
import :infinity_context;
import :kv_store;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:new_txn_store.impl;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :data_block;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `iter`

```
NewTxnTableStore1 *NewTxnStore::GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str) {
    auto iter = txn_tables_store...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `kv_store`

```
import :infinity_context;
import :kv_store;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## M

### `make_unique`

```
    if (!delete_state_) {
        delete_state_ = std::make_unique<DeleteState>();
    }
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `module`

```

module infinity_core:new_txn_store.impl;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## N

### `NewTxnStore`

```

NewTxnStore::NewTxnStore() = default;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `NewTxnTableStore1`

```

NewTxnTableStore1::NewTxnTableStore1() = default;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `new_txn`

```

module infinity_core:new_txn_store.impl;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `new_txn_store`

```

module infinity_core:new_txn_store.impl;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `persistence_manager`

```
import :default_values;
import :persistence_manager;
import :infinity_context;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## R

### `RowID`

```

Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `return`

```

    return Status::OK();
}
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `row`

```

Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `row_hash_table`

```
    }
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>> &row_hash_table = delete_state_->rows_;
    for (auto r...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `row_id`

```

Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `row_ids`

```

Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `rows_`

```
    }
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>> &row_hash_table = delete_state_->rows_;
    for (auto r...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `SegmentID`

```
    }
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>> &row_hash_table = delete_state_->rows_;
    for (auto r...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `Status`

```

Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `second`

```
    }
    return iter->second.get();
}
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `seg_map`

```
        BlockOffset block_offset = row_id.segment_offset_ % DEFAULT_BLOCK_CAPACITY;
        auto &seg_map = row_hash_table[row_id.segment_id_];
      ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `segment_id_`

```
        BlockOffset block_offset = row_id.segment_offset_ % DEFAULT_BLOCK_CAPACITY;
        auto &seg_map = row_hash_table[row_id.segment_id_];
      ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `segment_offset_`

```
    for (auto row_id : row_ids) {
        BlockID block_id = row_id.segment_offset_ / DEFAULT_BLOCK_CAPACITY;
        BlockOffset block_offset = row_i...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `size`

```
        block_vec.emplace_back(block_offset);
        if (block_vec.size() > DEFAULT_BLOCK_CAPACITY) {
            UnrecoverableError("Delete row exce...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `status`

```
import :new_txn_store;
import :status;
import :infinity_exception;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `string`

```

NewTxnTableStore1 *NewTxnStore::GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str) {
    auto iter = txn_tables_stor...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## T

### `table_id_str`

```

NewTxnTableStore1 *NewTxnStore::GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str) {
    auto iter = txn_tables_stor...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `txn_tables_store1_`

```
NewTxnTableStore1 *NewTxnStore::GetNewTxnTableStore1(const std::string &db_id_str, const std::string &table_id_str) {
    auto iter = txn_tables_store...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (block_vec.size() > DEFAULT_BLOCK_CAPACITY) {
            UnrecoverableError("Delete row exceed block capacity");
        }
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `undo_delete_state`

```

DeleteState &NewTxnTableStore1::undo_delete_state() {
    if (!undo_delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `undo_delete_state_`

```
DeleteState &NewTxnTableStore1::undo_delete_state() {
    if (!undo_delete_state_) {

```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `unordered_map`

```
    }
    std::unordered_map<SegmentID, std::unordered_map<BlockID, std::vector<BlockOffset>>> &row_hash_table = delete_state_->rows_;
    for (auto r...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `vector`

```

Status NewTxnTableStore1::Delete(const std::vector<RowID> &row_ids) {
    if (!delete_state_) {
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_txn_store_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
