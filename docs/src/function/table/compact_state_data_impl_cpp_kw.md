# Keywords Index: compact_state_data_impl.cpp

**Source:** `src/function/table/compact_state_data_impl.cpp`
**Total Keywords:** 179

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `AddMap`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `AddNewIndex`

```

// void CompactStateData::AddNewIndex(TableIndexEntry *table_index_entry, Txn *txn) {
//     std::lock_guard lock(mutex2_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `AddNewIndexSegment`

```

// void CompactStateData::AddNewIndexSegment(TableIndexEntry *table_index_entry, SegmentIndexEntry *index_segment_entry) {
//     std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `AddNewSegment`

```

// void CompactStateData::AddNewSegment(std::shared_ptr<SegmentEntry> new_segment, std::vector<SegmentEntry *> compacted_segments, Txn *txn) {
//    ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `AddToDelete`

```

void CompactStateData::AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets) {
    std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `all`

```
std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits t...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `already`

```
    if (auto insert_ok = block_vec.emplace(block_offset, new_row_id).second; !insert_ok) {
        UnrecoverableError(fmt::format("RowID already exist...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `auto`

```
    std::lock_guard lock(mutex_);
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `BaseTableRef`

```
CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), s...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `BlockID`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `BlockIndex`

```
CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), s...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `BlockOffset`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `begin`

```
    auto iter = block_vec.upper_bound(block_offset);
    if (iter == block_vec.begin()) {
        auto error_msg = fmt::format("RowID not found, segme...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `block_capacity_`

```
    //                      new_row_id.segment_id_,
    //                      new_row_id.segment_offset_ / block_capacity_,
    //                  ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `block_id`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `block_index`

```
import :compact_state_data;
import :block_index;
import :logger;
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `block_index_`

```
//     std::lock_guard lock(mutex2_);
//     auto *block_index = new_table_ref_->block_index_.get();
//     block_index->Insert(new_segment.get(), txn...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `block_offset`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `block_vec`

```
    std::lock_guard lock(mutex_);
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `CompactSegmentData`

```

//     CompactSegmentData data{new_segment, std::move(compacted_segments)};
//     segment_data_list_.push_back(std::move(data));
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `CompactStateData`

```

CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `commit_ts`

```

void CompactStateData::AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets) {
    std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `commits`

```
std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits t...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `compact_state_data`

```

module infinity_core:compact_state_data.impl;

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `compacted_segments`

```

// void CompactStateData::AddNewSegment(std::shared_ptr<SegmentEntry> new_segment, std::vector<SegmentEntry *> compacted_segments, Txn *txn) {
//    ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `const`

```

RowID RowIDRemap::GetNewRowID(SegmentID segment_id, BlockID block_id, BlockOffset block_offset) const {
    auto &block_vec = row_id_map_.at(GlobalBl...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `cpp`

```
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), std::make_shared<BlockIndex>())) {
    // src/executor/operator/physical_cr...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `current`

```
std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits t...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## D

### `data`

```

module infinity_core:compact_state_data.impl;

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `delete_offsets`

```

void CompactStateData::AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets) {
    std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `emplace`

```
    //                      new_row_id.segment_offset_ % block_capacity_));
    if (auto insert_ok = block_vec.emplace(block_offset, new_row_id).secon...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `emplace_back`

```
    std::lock_guard lock(mutex_);
    to_delete_.emplace_back(commit_ts, segment_id, std::move(delete_offsets));
}
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `end`

```
    // return all to_delete entry that commits ts is larger than the current scan ts
    auto iter = std::upper_bound(to_delete_.begin(), to_delete_.e...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `entry`

```
std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits t...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `error_msg`

```
    if (iter == block_vec.begin()) {
        auto error_msg = fmt::format("RowID not found, segment_id: {}, block_id: {}, block_offset: {}", segment_i...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `executor`

```
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), std::make_shared<BlockIndex>())) {
    // src/executor/operator/physical_cr...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `exists`

```
    if (auto insert_ok = block_vec.emplace(block_offset, new_row_id).second; !insert_ok) {
        UnrecoverableError(fmt::format("RowID already exist...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `find`

```
//     const IndexIndex &index_index = *new_table_ref_->index_index_;
//     if (auto iter = index_index.index_snapshots_.find(index_name); iter != in...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `first`

```
    --iter;
    RowID rtn = iter->second; // iter->first is the first that <= block_offset
    rtn.segment_offset_ += block_offset - iter->first;
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `fmt`

```
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment_id: {}, block_id: {}, block_offse...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `format`

```
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment_id: {}, block_id: {}, block_offse...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `found`

```
    if (iter == block_vec.begin()) {
        auto error_msg = fmt::format("RowID not found, segment_id: {}, block_id: {}, block_offset: {}", segment_i...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## G

### `GetNewRowID`

```

RowID RowIDRemap::GetNewRowID(SegmentID segment_id, BlockID block_id, BlockOffset block_offset) const {
    auto &block_vec = row_id_map_.at(GlobalBl...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `GetSegmentIndexEntries`

```

// std::map<SegmentID, SegmentIndexEntry *> CompactStateData::GetSegmentIndexEntries(const std::string &index_name) {
//     std::lock_guard lock(mut...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `GetToDelete`

```

std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `GlobalBlockID`

```
    std::lock_guard lock(mutex_);
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `get`

```
    // return all to_delete entry that commits ts is larger than the current scan ts
    auto iter = std::upper_bound(to_delete_.begin(), to_delete_.e...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `IndexIndex`

```
    // src/executor/operator/physical_create_index_prepare.cpp: Note1
    new_table_ref_->index_index_ = std::make_shared<IndexIndex>();
};
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `Insert`

```
//     auto *block_index = new_table_ref_->block_index_.get();
//     block_index->Insert(new_segment.get(), txn);

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `import`

```

import :compact_state_data;
import :block_index;
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `index_index`

```
    // src/executor/operator/physical_create_index_prepare.cpp: Note1
    new_table_ref_->index_index_ = std::make_shared<IndexIndex>();
};
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `index_index_`

```
    // src/executor/operator/physical_create_index_prepare.cpp: Note1
    new_table_ref_->index_index_ = std::make_shared<IndexIndex>();
};
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `index_name`

```

// std::map<SegmentID, SegmentIndexEntry *> CompactStateData::GetSegmentIndexEntries(const std::string &index_name) {
//     std::lock_guard lock(mut...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `index_segment_entry`

```

// void CompactStateData::AddNewIndexSegment(TableIndexEntry *table_index_entry, SegmentIndexEntry *index_segment_entry) {
//     std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `index_snapshots_`

```
//     const IndexIndex &index_index = *new_table_ref_->index_index_;
//     if (auto iter = index_index.index_snapshots_.find(index_name); iter != in...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:compact_state_data.impl;

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:compact_state_data.impl;

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `insert_ok`

```
    //                      new_row_id.segment_offset_ % block_capacity_));
    if (auto insert_ok = block_vec.emplace(block_offset, new_row_id).secon...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `iter`

```
    auto &block_vec = row_id_map_.at(GlobalBlockID(segment_id, block_id));
    auto iter = block_vec.upper_bound(block_offset);
    if (iter == block_...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `LOG_ERROR`

```
        auto error_msg = fmt::format("RowID not found, segment_id: {}, block_id: {}, block_offset: {}", segment_id, block_id, block_offset);
        L...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `LOG_INFO`

```
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment_id: {}, block_id: {}, block_offse...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `larger`

```
std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits t...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `lock`

```
import :compact_state_data;
import :block_index;
import :logger;
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `lock_guard`

```
void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
    au...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `logger`

```
import :block_index;
import :logger;
import std;
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## M

### `make_shared`

```
CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), s...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `map`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `move`

```
CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), s...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `mutex2_`

```
// void CompactStateData::AddNewSegment(std::shared_ptr<SegmentEntry> new_segment, std::vector<SegmentEntry *> compacted_segments, Txn *txn) {
//     ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `mutex_`

```
void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
    au...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## N

### `Note1`

```
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), std::make_shared<BlockIndex>())) {
    // src/executor/operator/physical_cr...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `new_block_id`

```
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment_id: {}, block_id: {}, block_offse...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `new_block_offset`

```
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment_id: {}, block_id: {}, block_offse...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `new_row_id`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `new_segment`

```
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment_id: {}, block_id: {}, block_offse...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `new_segment_id`

```
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment_id: {}, block_id: {}, block_offse...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `new_table_ref_`

```
CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), s...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `nullptr`

```
//     std::lock_guard lock(mutex2_);
//     if (new_table_ref_->index_index_.get() == nullptr) {
//         new_table_ref_->index_index_ = std::make_...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `old_row_id`

```

void RowIDRemap::AddMap(RowID old_row_id, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `operator`

```
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), std::make_shared<BlockIndex>())) {
    // src/executor/operator/physical_cr...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## P

### `pair`

```

std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `physical_create_index_prepare`

```
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), std::make_shared<BlockIndex>())) {
    // src/executor/operator/physical_cr...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `push_back`

```
//     CompactSegmentData data{new_segment, std::move(compacted_segments)};
//     segment_data_list_.push_back(std::move(data));
// }
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## R

### `RowID`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `RowIDRemap`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `return`

```
    rtn.segment_offset_ += block_offset - iter->first;
    return rtn;
}
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `row_id_map_`

```
    std::lock_guard lock(mutex_);
    auto &block_vec = row_id_map_[GlobalBlockID(segment_id, block_id)];
    // LOG_INFO(fmt::format("AddMap, segment...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `rtn`

```
    --iter;
    RowID rtn = iter->second; // iter->first is the first that <= block_offset
    rtn.segment_offset_ += block_offset - iter->first;
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `SegmentEntry`

```

// void CompactStateData::AddNewSegment(std::shared_ptr<SegmentEntry> new_segment, std::vector<SegmentEntry *> compacted_segments, Txn *txn) {
//    ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `SegmentID`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `SegmentIndexEntry`

```

// void CompactStateData::AddNewIndexSegment(TableIndexEntry *table_index_entry, SegmentIndexEntry *index_segment_entry) {
//     std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `SegmentOffset`

```

void CompactStateData::AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets) {
    std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `scan`

```
std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits t...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `scan_ts_`

```
    // return all to_delete entry that commits ts is larger than the current scan ts
    auto iter = std::upper_bound(to_delete_.begin(), to_delete_.e...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `second`

```
    //                      new_row_id.segment_offset_ % block_capacity_));
    if (auto insert_ok = block_vec.emplace(block_offset, new_row_id).secon...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `segment_data_list_`

```
//     CompactSegmentData data{new_segment, std::move(compacted_segments)};
//     segment_data_list_.push_back(std::move(data));
// }
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `segment_id`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `segment_id_`

```
    //                      block_offset,
    //                      new_row_id.segment_id_,
    //                      new_row_id.segment_offset_ /...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `segment_index_entries_`

```
//     if (auto iter = index_index.index_snapshots_.find(index_name); iter != index_index.index_snapshots_.end()) {
//         res = iter->second->seg...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `segment_offset_`

```
    //                      new_row_id.segment_id_,
    //                      new_row_id.segment_offset_ / block_capacity_,
    //                  ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `shared_ptr`

```

CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `src`

```
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), std::make_shared<BlockIndex>())) {
    // src/executor/operator/physical_cr...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `std`

```
import :logger;
import std;

```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `string`

```

// std::map<SegmentID, SegmentIndexEntry *> CompactStateData::GetSegmentIndexEntries(const std::string &index_name) {
//     std::lock_guard lock(mut...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## T

### `TableIndexEntry`

```

// void CompactStateData::AddNewIndex(TableIndexEntry *table_index_entry, Txn *txn) {
//     std::lock_guard lock(mutex2_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `TableInfo`

```

CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `Txn`

```

void CompactStateData::AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets) {
    std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `TxnTimeStamp`

```

void CompactStateData::AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets) {
    std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `table_index_entry`

```

// void CompactStateData::AddNewIndex(TableIndexEntry *table_index_entry, Txn *txn) {
//     std::lock_guard lock(mutex2_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `table_info`

```

CompactStateData::CompactStateData(std::shared_ptr<TableInfo> table_info)
    : new_table_ref_(std::make_shared<BaseTableRef>(std::move(table_info), ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `than`

```
std::vector<std::pair<SegmentID, std::vector<SegmentOffset>>> CompactStateData::GetToDelete() const {
    // return all to_delete entry that commits t...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `that`

```
    --iter;
    RowID rtn = iter->second; // iter->first is the first that <= block_offset
    rtn.segment_offset_ += block_offset - iter->first;
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `to_delete`

```
    std::lock_guard lock(mutex_);
    to_delete_.emplace_back(commit_ts, segment_id, std::move(delete_offsets));
}
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `to_delete_`

```
    std::lock_guard lock(mutex_);
    to_delete_.emplace_back(commit_ts, segment_id, std::move(delete_offsets));
}
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `txn`

```

// void CompactStateData::AddNewSegment(std::shared_ptr<SegmentEntry> new_segment, std::vector<SegmentEntry *> compacted_segments, Txn *txn) {
//    ...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (auto insert_ok = block_vec.emplace(block_offset, new_row_id).second; !insert_ok) {
        UnrecoverableError(fmt::format("RowID already exist...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `upper_bound`

```
    auto &block_vec = row_id_map_.at(GlobalBlockID(segment_id, block_id));
    auto iter = block_vec.upper_bound(block_offset);
    if (iter == block_...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `vector`

```

void CompactStateData::AddToDelete(TxnTimeStamp commit_ts, SegmentID segment_id, std::vector<SegmentOffset> delete_offsets) {
    std::lock_guard loc...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `void`

```

void RowIDRemap::AddMap(SegmentID segment_id, BlockID block_id, BlockOffset block_offset, RowID new_row_id) {
    std::lock_guard lock(mutex_);
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](compact_state_data_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
