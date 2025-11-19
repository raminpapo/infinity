# Keywords Index: block_index_impl.cpp

**Source:** `src/storage/common/block_index_impl.cpp`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `auto`

```
SegmentOffset NewSegmentSnapshot::segment_offset() const {
    auto [segment_offset_, status] = segment_meta_->GetRowCnt1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `BlockCount`

```

size_t BlockIndex::BlockCount() const {
    size_t count = 0;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `BlockID`

```
    }
    auto [block_ids_ptr, status] = segment_meta_->GetBlockIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `BlockIndex`

```

BlockIndex::BlockIndex() = default;

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `BlockMeta`

```

const std::vector<std::unique_ptr<BlockMeta>> &NewSegmentSnapshot::block_map() const {
    if (block_map_.size()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `BlockOffset`

```

BlockOffset BlockIndex::GetBlockOffset(SegmentID segment_id, BlockID block_id) const {
    SegmentOffset segment_offset = this->GetSegmentOffset(segm...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `block_id`

```
import :block_index;
import :global_block_id;
import :default_values;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `block_ids_ptr`

```
    }
    auto [block_ids_ptr, status] = segment_meta_->GetBlockIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `block_index`

```

module infinity_core:block_index.impl;

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `block_map`

```

const std::vector<std::unique_ptr<BlockMeta>> &NewSegmentSnapshot::block_map() const {
    if (block_map_.size()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `block_map_`

```
const std::vector<std::unique_ptr<BlockMeta>> &NewSegmentSnapshot::block_map() const {
    if (block_map_.size()) {
        return block_map_;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :kv_store;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `blocks_info`

```
    if (seg_it != new_segment_block_index_.end()) {
        const auto &blocks_info = seg_it->second;
        return blocks_info.segment_offset();
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `const`

```

SegmentOffset NewSegmentSnapshot::segment_offset() const {
    auto [segment_offset_, status] = segment_meta_->GetRowCnt1();
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `count`

```
size_t BlockIndex::BlockCount() const {
    size_t count = 0;
    for (const auto &[_, segment_info] : new_segment_block_index_) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## D

### `DEFAULT_BLOCK_CAPACITY`

```
    SegmentOffset segment_offset = this->GetSegmentOffset(segment_id);
    if ((SegmentOffset(block_id) + 1) * DEFAULT_BLOCK_CAPACITY <= segment_offse...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `db_meta`

```
import :new_txn;
import :db_meta;
import :table_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `default`

```
import :global_block_id;
import :default_values;
import :status;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `default_values`

```
import :global_block_id;
import :default_values;
import :status;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `emplace`

```
        auto block_meta = std::make_unique<BlockMeta>(block_id, *segment_meta_);
        block_map_.emplace_back(std::move(block_meta));
    }
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `emplace_back`

```
        auto block_meta = std::make_unique<BlockMeta>(block_id, *segment_meta_);
        block_map_.emplace_back(std::move(block_meta));
    }
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `end`

```
    auto seg_it = new_segment_block_index_.find(segment_id);
    if (seg_it != new_segment_block_index_.end()) {
        const auto &blocks_info = seg...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `find`

```
SegmentOffset BlockIndex::GetSegmentOffset(SegmentID segment_id) const {
    auto seg_it = new_segment_block_index_.find(segment_id);
    if (seg_it !...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `first`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        NewSegmentSnapshot &segment_snapshot = new_segment_block_index_.emplace(segment_id, NewSeg...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## G

### `GetBlockIDs1`

```
    }
    auto [block_ids_ptr, status] = segment_meta_->GetBlockIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `GetBlockMeta`

```

BlockMeta *BlockIndex::GetBlockMeta(u32 segment_id, u16 block_id) const {
    auto seg_it = new_segment_block_index_.find(segment_id);
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `GetBlockOffset`

```

BlockOffset BlockIndex::GetBlockOffset(SegmentID segment_id, BlockID block_id) const {
    SegmentOffset segment_offset = this->GetSegmentOffset(segm...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `GetRowCnt1`

```
SegmentOffset NewSegmentSnapshot::segment_offset() const {
    auto [segment_offset_, status] = segment_meta_->GetRowCnt1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `GetSegmentIDs1`

```
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta_->GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `GetSegmentIndexIDs1`

```

    auto [segment_ids_ptr, status] = table_index_meta->GetSegmentIndexIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `GetSegmentOffset`

```

SegmentOffset BlockIndex::GetSegmentOffset(SegmentID segment_id) const {
    auto seg_it = new_segment_block_index_.find(segment_id);
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `get`

```
    }
    return blocks_info.block_map()[block_id].get();
}
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `global_block_id`

```
import :block_index;
import :global_block_id;
import :default_values;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `IndexIndex`

```
}
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_i...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `Insert`

```
}
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_i...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `import`

```

import :block_index;
import :global_block_id;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `index_name`

```
}
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_i...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `index_snapshot`

```
}
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_i...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:block_index.impl;

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:block_index.impl;

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :new_txn;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `kv_store`

```
import :block_meta;
import :kv_store;
import :table_index_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<NewIndexSnapshot> IndexIndex::Insert(const std::string &index_name, std::shared_ptr<TableIndexMeta> table_index_meta) {
    auto index...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `make_unique`

```
    for (BlockID block_id : *block_ids_ptr) {
        auto block_meta = std::make_unique<BlockMeta>(block_id, *segment_meta_);
        block_map_.empl...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `module`

```

module infinity_core:block_index.impl;

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `move`

```
        auto block_meta = std::make_unique<BlockMeta>(block_id, *segment_meta_);
        block_map_.emplace_back(std::move(block_meta));
    }
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## N

### `NewIndexSnapshot`

```
}
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_i...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `NewInit`

```

void BlockIndex::NewInit(const std::shared_ptr<TableMeta> &table_meta) {
    table_meta_ = table_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `NewSegmentSnapshot`

```

SegmentOffset NewSegmentSnapshot::segment_offset() const {
    auto [segment_offset_, status] = segment_meta_->GetRowCnt1();
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `new_index_snapshot`

```
}
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_i...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `new_index_snapshots_`

```
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_ind...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `new_index_snapshots_vec_`

```
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_ind...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `new_segment_block_index_`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        NewSegmentSnapshot &segment_snapshot = new_segment_block_index_.emplace(segment_id, NewSeg...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `new_txn`

```
import :infinity_exception;
import :new_txn;
import :db_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `nullptr`

```
    Status status = Status::OK();
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta_->GetSegme...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `push_back`

```
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_ind...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## R

### `RecoverableError`

```
    if (!status.ok()) {
        RecoverableError(status);
    }
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `return`

```
    }
    return segment_offset_;
}
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `SegmentCount`

```

size_t BlockIndex::SegmentCount() const { return new_segment_block_index_.size(); }

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `SegmentID`

```
    Status status = Status::OK();
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta_->GetSegme...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        index_snapshot->segment_index_metas_.emplace(segment_id, std::make_unique<SegmentIndexMeta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `SegmentMeta`

```
        NewSegmentSnapshot &segment_snapshot = new_segment_block_index_.emplace(segment_id, NewSegmentSnapshot()).first->second;
        segment_snaps...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `SegmentOffset`

```

SegmentOffset NewSegmentSnapshot::segment_offset() const {
    auto [segment_offset_, status] = segment_meta_->GetRowCnt1();
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `Status`

```
    table_meta_ = table_meta;
    Status status = Status::OK();
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `second`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        NewSegmentSnapshot &segment_snapshot = new_segment_block_index_.emplace(segment_id, NewSeg...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `seg_it`

```
SegmentOffset BlockIndex::GetSegmentOffset(SegmentID segment_id) const {
    auto seg_it = new_segment_block_index_.find(segment_id);
    if (seg_it !...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_id`

```
    Status status = Status::OK();
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta_->GetSegme...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_ids_ptr`

```
    Status status = Status::OK();
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta_->GetSegme...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_index_metas_`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        index_snapshot->segment_index_metas_.emplace(segment_id, std::make_unique<SegmentIndexMeta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_info`

```
    size_t count = 0;
    for (const auto &[_, segment_info] : new_segment_block_index_) {
        count += segment_info.block_map().size();
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_meta`

```
import :table_meta;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_meta_`

```
SegmentOffset NewSegmentSnapshot::segment_offset() const {
    auto [segment_offset_, status] = segment_meta_->GetRowCnt1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_offset`

```

SegmentOffset NewSegmentSnapshot::segment_offset() const {
    auto [segment_offset_, status] = segment_meta_->GetRowCnt1();
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_offset_`

```
SegmentOffset NewSegmentSnapshot::segment_offset() const {
    auto [segment_offset_, status] = segment_meta_->GetRowCnt1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `segment_snapshot`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        NewSegmentSnapshot &segment_snapshot = new_segment_block_index_.emplace(segment_id, NewSeg...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `shared_ptr`

```

void BlockIndex::NewInit(const std::shared_ptr<TableMeta> &table_meta) {
    table_meta_ = table_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `size`

```
const std::vector<std::unique_ptr<BlockMeta>> &NewSegmentSnapshot::block_map() const {
    if (block_map_.size()) {
        return block_map_;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `size_t`

```

size_t BlockIndex::BlockCount() const {
    size_t count = 0;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `status`

```
import :default_values;
import :status;
import :infinity_exception;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `string`

```
}
void IndexIndex::Insert(std::string index_name, std::shared_ptr<NewIndexSnapshot> new_index_snapshot) {
    new_index_snapshots_vec_.push_back(new_i...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## T

### `TableIndexMeta`

```

std::shared_ptr<NewIndexSnapshot> IndexIndex::Insert(const std::string &index_name, std::shared_ptr<TableIndexMeta> table_index_meta) {
    auto inde...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `TableMeta`

```

void BlockIndex::NewInit(const std::shared_ptr<TableMeta> &table_meta) {
    table_meta_ = table_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `table_index_meta`

```
import :kv_store;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `table_index_meta_`

```
    auto index_snapshot = std::make_shared<NewIndexSnapshot>();
    index_snapshot->table_index_meta_ = table_index_meta;

```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `table_meta`

```
import :db_meta;
import :table_meta;
import :segment_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `table_meta_`

```
void BlockIndex::NewInit(const std::shared_ptr<TableMeta> &table_meta) {
    table_meta_ = table_meta;
    Status status = Status::OK();
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `tie`

```
    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    std::tie(segment_ids_ptr, status) = table_meta_->GetSegmentIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `u16`

```

BlockMeta *BlockIndex::GetBlockMeta(u32 segment_id, u16 block_id) const {
    auto seg_it = new_segment_block_index_.find(segment_id);
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `u32`

```

BlockMeta *BlockIndex::GetBlockMeta(u32 segment_id, u16 block_id) const {
    auto seg_it = new_segment_block_index_.find(segment_id);
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `unique_ptr`

```

const std::vector<std::unique_ptr<BlockMeta>> &NewSegmentSnapshot::block_map() const {
    if (block_map_.size()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `vector`

```

const std::vector<std::unique_ptr<BlockMeta>> &NewSegmentSnapshot::block_map() const {
    if (block_map_.size()) {
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `void`

```

void BlockIndex::NewInit(const std::shared_ptr<TableMeta> &table_meta) {
    table_meta_ = table_meta;
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_index_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_index_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
