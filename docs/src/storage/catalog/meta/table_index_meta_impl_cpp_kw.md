# Keywords Index: table_index_meta_impl.cpp

**Source:** `src/storage/catalog/meta/table_index_meta_impl.cpp`
**Total Keywords:** 269

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `AddCacheInfo`

```
    if (index_cache.get() != nullptr && table_meta_.txn() != nullptr) {
        table_meta_.txn()->AddCacheInfo(
            std::make_shared<IndexCac...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `AddMetaKeyForCommit`

```
            commit_ts_str = "-1"; // Wait for commit
            new_txn->AddMetaKeyForCommit(segment_id_key);
            break;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `AddSegmentIndexID1`

```

Status TableIndexMeta::AddSegmentIndexID1(SegmentID segment_id, NewTxn *new_txn) {

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `AddSegmentUpdateTS`

```
        auto segment_update_ts = std::make_shared<SegmentUpdateTS>();
        Status status = new_catalog->AddSegmentUpdateTS(segment_update_ts_key, s...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `all`

```

    // Remove all segment index ids
    std::string segment_id_prefix = KeyEncode::CatalogIdxSegmentKeyPrefix(table_meta_.db_id_str(), table_meta_.ta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `auto`

```
std::tuple<std::shared_ptr<ColumnDef>, Status> TableIndexMeta::GetColumnDef() {
    auto [index_base, status] = GetIndexBase();
    if (!status.ok()) ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `BuildOtherParamsString`

```
    table_index_info.index_type_ = std::make_shared<std::string>(IndexInfo::IndexTypeToString(index_def_->index_type_));
    table_index_info.index_ot...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `begin`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `begin_ts`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `bool`

```

bool TableIndexMeta::HasSegmentIndexID(SegmentID segment_id) {
    auto [segment_ids_ptr, status] = GetSegmentIndexIDs1();
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `break`

```
            new_txn->AddMetaKeyForCommit(segment_id_key);
            break;
        }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `CatalogIdxSegmentKey`

```

    std::string segment_id_key = KeyEncode::CatalogIdxSegmentKey(table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, segment_id);
   ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `CatalogIdxSegmentKeyPrefix`

```
    // Remove all segment index ids
    std::string segment_id_prefix = KeyEncode::CatalogIdxSegmentKeyPrefix(table_meta_.db_id_str(), table_meta_.tab...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `CatalogIndexTagKey`

```
std::string TableIndexMeta::GetTableIndexTag(const std::string &tag) const {
    return KeyEncode::CatalogIndexTagKey(table_meta_.db_id_str(), table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `ColumnDef`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableIndexMeta::GetColumnDef() {
    auto [index_base, status] = GetIndexBase();
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `CommitTS`

```
        case TxnState::kCommitted: {
            commit_ts_str = fmt::format("{}", new_txn->CommitTS());
            break;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `c_str`

```
    return std::make_shared<std::string>(
        fmt::format("db_{}/tbl_{}/idx_{}", table_meta_.db_id_str(), table_meta_.GetTableDir()->c_str(), inde...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `cardinality`

```

Status TableIndexMeta::SetSecondaryIndexCardinality(SecondaryIndexCardinality cardinality) {
    std::string cardinality_key = GetTableIndexTag("card...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `cardinality_key`

```
Status TableIndexMeta::SetSecondaryIndexCardinality(SecondaryIndexCardinality cardinality) {
    std::string cardinality_key = GetTableIndexTag("cardi...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `cardinality_value`

```
    std::string cardinality_key = GetTableIndexTag("cardinality");
    u8 cardinality_value = static_cast<u8>(cardinality);
    Status status = kv_ins...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `cardinality_value_str`

```
    std::string cardinality_key = GetTableIndexTag("cardinality");
    std::string cardinality_value_str;
    Status status = kv_instance_.Get(cardina...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `case`

```
    switch (new_txn->GetTxnState()) {
        case TxnState::kStarted: {
            commit_ts_str = "-1"; // Wait for commit
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `char`

```
    u8 cardinality_value = static_cast<u8>(cardinality);
    Status status = kv_instance_.Put(cardinality_key, std::string(reinterpret_cast<const char...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `code`

```
import :table_meta;
import :kv_code;
import :index_base;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import create_index_info;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `column_name`

```

    return table_meta_.GetColumnDefByColumnName(index_base->column_name());
}
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `column_names_`

```
    std::shared_ptr<ColumnDef> column_def = nullptr;
    std::tie(column_def, status) = table_meta_.GetColumnDefByColumnName(index_def_->column_names_...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `commit`

```
                                                       table_meta_.begin_ts(),
                                                       table_meta_.comm...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `commit_ts`

```
                                                       table_meta_.begin_ts(),
                                                       table_meta_.comm...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `commit_ts_str`

```
    std::string segment_id_key = KeyEncode::CatalogIdxSegmentKey(table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, segment_id);
    ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `const`

```

TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta....
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `create_index_info`

```
import column_def;
import create_index_info;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## D

### `Default`

```
    if (!status.ok()) {
        // Default to HighCardinality if not set
        return {SecondaryIndexCardinality::kHighCardinality, Status::OK()};
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Delete`

```
        std::string segment_id_key = KeyEncode::CatalogIdxSegmentKey(table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, segment_id);
...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `DropSegmentUpdateTSByKey`

```
            std::string segment_update_ts_key = GetTableIndexTag("segment_update_ts");
            new_catalog->DropSegmentUpdateTSByKey(segment_updat...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `data`

```
    if (cardinality_value_str.size() != sizeof(u8)) {
        return {SecondaryIndexCardinality::kInvalid, Status::InvalidIndexParam("Invalid cardinal...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `db_`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `db_id`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `db_id_str`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `default`

```

TableIndexMeta::~TableIndexMeta() = default;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `definition`

```

    // Remove index definition
    std::string index_def_key = GetTableIndexTag("index_base");
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `dump`

```
    std::string index_def_key = GetTableIndexTag("index_base");
    Status status = kv_instance_.Put(index_def_key, index_base->Serialize().dump());
 ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## E

### `ErrorCode`

```
            status = table_meta_.RemoveFtIndexCache();
            if (!status.ok() && status.code() != ErrorCode::kCatalogError) {
                re...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `emplace_back`

```
        }
        table_index_snapshot_info->segment_index_snapshots_.emplace_back(segment_index_snapshot);
    }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `empty`

```
    : kv_instance_(*table_meta.kv_instance()), table_meta_(table_meta), index_id_str_(index_id_str), index_name_str_(index_name) {
    if (index_name_...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `end`

```
    }
    auto iter = std::find(segment_ids_ptr->begin(), segment_ids_ptr->end(), segment_id);
    if (iter == segment_ids_ptr->end()) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## F

### `false`

```
    if (!status.ok()) {
        return false;
    }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `find`

```
    }
    auto iter = std::find(segment_ids_ptr->begin(), segment_ids_ptr->end(), segment_id);
    if (iter == segment_ids_ptr->end()) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `fmt`

```
    return std::make_shared<std::string>(
        fmt::format("db_{}/tbl_{}/idx_{}", table_meta_.db_id_str(), table_meta_.GetTableDir()->c_str(), inde...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `format`

```
    return std::make_shared<std::string>(
        fmt::format("db_{}/tbl_{}/idx_{}", table_meta_.db_id_str(), table_meta_.GetTableDir()->c_str(), inde...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## G

### `Get`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetColumnDef`

```

std::tuple<std::shared_ptr<ColumnDef>, Status> TableIndexMeta::GetColumnDef() {
    auto [index_base, status] = GetIndexBase();
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetColumnDefByColumnName`

```

    return table_meta_.GetColumnDefByColumnName(index_base->column_name());
}
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetIndex`

```

std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetIndexBase`

```

std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetIterator`

```
    std::string segment_id_prefix = KeyEncode::CatalogIdxSegmentKeyPrefix(table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_);
    aut...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetSecondaryIndexCardinality`

```

std::tuple<SecondaryIndexCardinality, Status> TableIndexMeta::GetSecondaryIndexCardinality() {
    std::string cardinality_key = GetTableIndexTag("ca...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetSegmentIndexIDs1`

```

std::tuple<std::vector<SegmentID> *, Status> TableIndexMeta::GetSegmentIndexIDs1() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetSegmentUpdateTS`

```

Status TableIndexMeta::GetSegmentUpdateTS(std::shared_ptr<SegmentUpdateTS> &segment_update_ts) {
    if (segment_update_ts_) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetTableDir`

```
    return std::make_shared<std::string>(
        fmt::format("db_{}/tbl_{}/idx_{}", table_meta_.db_id_str(), table_meta_.GetTableDir()->c_str(), inde...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetTableIndexDef`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetTableIndexDir`

```

std::shared_ptr<std::string> TableIndexMeta::GetTableIndexDir() {
    return std::make_shared<std::string>(
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetTableIndexInfo`

```

Status TableIndexMeta::GetTableIndexInfo(TableIndexInfo &table_index_info) {
    Status status;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetTableIndexSegments`

```
    if (!segment_ids_) {
        segment_ids_ = infinity::GetTableIndexSegments(&kv_instance_,
                                                       ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetTableIndexTag`

```
Status TableIndexMeta::SetIndexBase(const std::shared_ptr<IndexBase> &index_base) {
    std::string index_def_key = GetTableIndexTag("index_base");
  ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `GetTxnState`

```
    std::string commit_ts_str;
    switch (new_txn->GetTxnState()) {
        case TxnState::kStarted: {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `get`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (index_def_.get() != nullptr) {
        return {index_def_, Status::OK()};
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `get_index_def`

```
    if (index_cache.get() != nullptr) {
        index_def_ = index_cache->get_index_def();
        if (index_def_.get() != nullptr) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## H

### `HasSegmentIndexID`

```

bool TableIndexMeta::HasSegmentIndexID(SegmentID segment_id) {
    auto [segment_ids_ptr, status] = GetSegmentIndexIDs1();
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `HighCardinality`

```
    if (!status.ok()) {
        // Default to HighCardinality if not set
        return {SecondaryIndexCardinality::kHighCardinality, Status::OK()};
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `IndexBase`

```

std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `IndexCacheIndexDefInfo`

```
        table_meta_.txn()->AddCacheInfo(
            std::make_shared<IndexCacheIndexDefInfo>(db_id, table_id, index_name_str_, table_meta_.begin_ts()...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `IndexInfo`

```

Status TableIndexMeta::GetTableIndexInfo(TableIndexInfo &table_index_info) {
    Status status;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `IndexType`

```
    }
    if (index_base->index_type_ == IndexType::kFullText) {
        std::string segment_update_ts_key = GetTableIndexTag("segment_update_ts");
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `IndexTypeToString`

```
    table_index_info.index_comment_ = std::make_shared<std::string>(*index_def_->index_comment_);
    table_index_info.index_type_ = std::make_shared<...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `InfinityContext`

```
    std::string segment_update_ts_key = GetTableIndexTag("segment_update_ts");
    NewCatalog *new_catalog = InfinityContext::instance().storage()->ne...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `InitSet1`

```

Status TableIndexMeta::InitSet1(const std::shared_ptr<IndexBase> &index_base, NewCatalog *new_catalog) {
    {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Invalid`

```
        default: {
            UnrecoverableError(fmt::format("Invalid transaction state: {}", TxnState2Str(new_txn->GetTxnState())));
        }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `InvalidIndexParam`

```
    if (cardinality_value_str.size() != sizeof(u8)) {
        return {SecondaryIndexCardinality::kInvalid, Status::InvalidIndexParam("Invalid cardinal...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `id_`

```

TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta....
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `ids`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!segment_ids_) {
        segment_ids_ = infinity::GetTableIndexSegments(&kv_instance_,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `idx_`

```
    return std::make_shared<std::string>(
        fmt::format("db_{}/tbl_{}/idx_{}", table_meta_.db_id_str(), table_meta_.GetTableDir()->c_str(), inde...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `import`

```

import :table_index_meta;
import :kv_store;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index`

```

module infinity_core:table_index_meta.impl;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_base`

```
import :kv_code;
import :index_base;
import :meta_info;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_base_`

```
    }
    table_index_snapshot_info->index_base_ = index_base;
    if (!segment_ids_) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_cache`

```
    u64 table_id = table_meta_.table_id();
    std::shared_ptr<MetaIndexCache> index_cache = meta_cache->GetIndex(db_id, table_id, index_name_str_, ta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_column_ids_`

```
    table_index_info.index_column_names_ = std::make_shared<std::string>(column_def->name_);
    table_index_info.index_column_ids_ = std::make_shared...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_column_names_`

```
    table_index_info.index_other_params_ = std::make_shared<std::string>(index_def_->BuildOtherParamsString());
    table_index_info.index_column_name...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_comment_`

```
    table_index_info.segment_index_count_ = segment_ids_.value().size();
    table_index_info.index_comment_ = std::make_shared<std::string>(*index_de...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_def_`

```
    if (index_name_str_.empty()) {
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.tab...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_def_key`

```
Status TableIndexMeta::SetIndexBase(const std::shared_ptr<IndexBase> &index_base) {
    std::string index_def_key = GetTableIndexTag("index_base");
  ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_dir_`

```
    std::shared_ptr<TableIndexSnapshotInfo> table_index_snapshot_info = std::make_shared<TableIndexSnapshotInfo>();
    table_index_snapshot_info->ind...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_entry_dir_`

```
    table_index_info.index_name_ = std::make_shared<std::string>(index_name_str_);
    table_index_info.index_entry_dir_ = GetTableIndexDir();
    tab...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_id_str`

```

TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta....
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_id_str_`

```
TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta.k...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_name`

```

TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta....
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_name_`

```
TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta.k...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_name_str_`

```
TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta.k...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_other_params_`

```
    table_index_info.index_type_ = std::make_shared<std::string>(IndexInfo::IndexTypeToString(index_def_->index_type_));
    table_index_info.index_ot...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `index_type_`

```
    }
    if (index_base->index_type_ == IndexType::kFullText) {
        std::string segment_update_ts_key = GetTableIndexTag("segment_update_ts");
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:table_index_meta.impl;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `infinity_context`

```
import :new_catalog;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:table_index_meta.impl;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :utility;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `instance`

```
TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta.k...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `iter`

```
    }
    auto iter = std::find(segment_ids_ptr->begin(), segment_ids_ptr->end(), segment_id);
    if (iter == segment_ids_ptr->end()) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Key`

```

    std::string segment_id_key = KeyEncode::CatalogIdxSegmentKey(table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, segment_id);
   ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `KeyEncode`

```

    std::string segment_id_key = KeyEncode::CatalogIdxSegmentKey(table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, segment_id);
   ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `kv_code`

```
import :table_meta;
import :kv_code;
import :index_base;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `kv_instance`

```
TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta.k...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `kv_instance_`

```
TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta.k...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `kv_store`

```
import :table_index_meta;
import :kv_store;
import :table_meta;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `kv_utility`

```
import :utility;
import :kv_utility;
import :snapshot_info;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `lock`

```
std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (index_def_.get() !...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `lock_guard`

```
std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (index_def_.get() !...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## M

### `MapMetaToSnapShotInfo`

```

std::tuple<std::shared_ptr<TableIndexSnapshotInfo>, Status> TableIndexMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<TableIndexSnapshotInfo> tab...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `MetaCache`

```

    MetaCache *meta_cache = table_meta_.meta_cache();
    u64 db_id = table_meta_.db_id();
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `MetaIndexCache`

```
    u64 table_id = table_meta_.table_id();
    std::shared_ptr<MetaIndexCache> index_cache = meta_cache->GetIndex(db_id, table_id, index_name_str_, ta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `make_shared`

```
        table_meta_.txn()->AddCacheInfo(
            std::make_shared<IndexCacheIndexDefInfo>(db_id, table_id, index_name_str_, table_meta_.begin_ts()...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `meta_cache`

```
import :segment_index_meta;
import :meta_cache;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `meta_info`

```
import :index_base;
import :meta_info;
import :new_catalog;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `mtx_`

```
std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (index_def_.get() !...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `mutex`

```
std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
    if (index_def_.get() !...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## N

### `NewCatalog`

```
    std::string segment_update_ts_key = GetTableIndexTag("segment_update_ts");
    NewCatalog *new_catalog = InfinityContext::instance().storage()->ne...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `NewTxn`

```

Status TableIndexMeta::AddSegmentIndexID1(SegmentID segment_id, NewTxn *new_txn) {

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Next`

```
        kv_instance_.Delete(iter->Key().ToString());
        iter->Next();
    }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `name_`

```
TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta.k...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `new_catalog`

```
import :meta_info;
import :new_catalog;
import :infinity_context;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `new_txn`

```
import :infinity_context;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `nullptr`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (index_def_.get() != nullptr) {
        return {index_def_, Status::OK()};
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## P

### `Put`

```
    std::string index_def_key = GetTableIndexTag("index_base");
    Status status = kv_instance_.Put(index_def_key, index_base->Serialize().dump());
 ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `push_back`

```
    }
    segment_ids_->push_back(segment_id);
    return kv_instance_.Put(segment_id_key, commit_ts_str);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## R

### `Remove`

```

Status TableIndexMeta::RemoveSegmentIndexIDs(const std::vector<SegmentID> &segment_ids) {

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `RemoveFtIndexCache`

```
        if (index_base->index_type_ == IndexType::kFullText) {
            status = table_meta_.RemoveFtIndexCache();
            if (!status.ok() && ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `RemoveSegmentIndexIDs`

```

Status TableIndexMeta::RemoveSegmentIndexIDs(const std::vector<SegmentID> &segment_ids) {

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `reinterpret_cast`

```
    u8 cardinality_value = static_cast<u8>(cardinality);
    Status status = kv_instance_.Put(cardinality_key, std::string(reinterpret_cast<const char...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `return`

```
    if (index_def_.get() != nullptr) {
        return {index_def_, Status::OK()};
    }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## S

### `SecondaryIndexCardinality`

```

Status TableIndexMeta::SetSecondaryIndexCardinality(SecondaryIndexCardinality cardinality) {
    std::string cardinality_key = GetTableIndexTag("card...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Seek`

```
    auto iter = kv_instance_.GetIterator();
    iter->Seek(segment_id_prefix);
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix))...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `SegmentID`

```

std::tuple<std::vector<SegmentID> *, Status> TableIndexMeta::GetSegmentIndexIDs1() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
    for (const auto &segment_id : *segment_ids_) {
        SegmentIndexMeta segment_index_meta(segment_id, *this);
        auto [segment_index_snapsho...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `SegmentUpdateTS`

```

Status TableIndexMeta::GetSegmentUpdateTS(std::shared_ptr<SegmentUpdateTS> &segment_update_ts) {
    if (segment_update_ts_) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Serialize`

```
    std::string index_def_key = GetTableIndexTag("index_base");
    Status status = kv_instance_.Put(index_def_key, index_base->Serialize().dump());
 ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `SetIndexBase`

```

Status TableIndexMeta::SetIndexBase(const std::shared_ptr<IndexBase> &index_base) {
    std::string index_def_key = GetTableIndexTag("index_base");
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `SetSecondaryIndexCardinality`

```

Status TableIndexMeta::SetSecondaryIndexCardinality(SecondaryIndexCardinality cardinality) {
    std::string cardinality_key = GetTableIndexTag("card...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Status`

```

std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment`

```
import :snapshot_info;
import :segment_index_meta;
import :meta_cache;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_id`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!segment_ids_) {
        segment_ids_ = infinity::GetTableIndexSegments(&kv_instance_,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_id_key`

```

    std::string segment_id_key = KeyEncode::CatalogIdxSegmentKey(table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, segment_id);
   ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_id_prefix`

```
    // Remove all segment index ids
    std::string segment_id_prefix = KeyEncode::CatalogIdxSegmentKeyPrefix(table_meta_.db_id_str(), table_meta_.tab...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_ids`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!segment_ids_) {
        segment_ids_ = infinity::GetTableIndexSegments(&kv_instance_,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_ids_`

```
    std::lock_guard<std::mutex> lock(mtx_);
    if (!segment_ids_) {
        segment_ids_ = infinity::GetTableIndexSegments(&kv_instance_,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_ids_ptr`

```
bool TableIndexMeta::HasSegmentIndexID(SegmentID segment_id) {
    auto [segment_ids_ptr, status] = GetSegmentIndexIDs1();
    if (!status.ok()) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_index_count_`

```
    table_index_info.index_entry_dir_ = GetTableIndexDir();
    table_index_info.segment_index_count_ = segment_ids_.value().size();
    table_index_i...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_index_meta`

```
import :snapshot_info;
import :segment_index_meta;
import :meta_cache;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_index_snapshot`

```
        SegmentIndexMeta segment_index_meta(segment_id, *this);
        auto [segment_index_snapshot, segment_index_status] = segment_index_meta.MapMe...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_index_snapshots_`

```
        }
        table_index_snapshot_info->segment_index_snapshots_.emplace_back(segment_index_snapshot);
    }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_index_status`

```
        SegmentIndexMeta segment_index_meta(segment_id, *this);
        auto [segment_index_snapshot, segment_index_status] = segment_index_meta.MapMe...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_update_ts`

```

Status TableIndexMeta::GetSegmentUpdateTS(std::shared_ptr<SegmentUpdateTS> &segment_update_ts) {
    if (segment_update_ts_) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_update_ts_`

```
Status TableIndexMeta::GetSegmentUpdateTS(std::shared_ptr<SegmentUpdateTS> &segment_update_ts) {
    if (segment_update_ts_) {
        segment_update_...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `segment_update_ts_key`

```
    }
    std::string segment_update_ts_key = GetTableIndexTag("segment_update_ts");
    NewCatalog *new_catalog = InfinityContext::instance().storage...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `set`

```
    if (!status.ok()) {
        // Default to HighCardinality if not set
        return {SecondaryIndexCardinality::kHighCardinality, Status::OK()};
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `shared_ptr`

```

std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `size`

```
    table_index_info.index_entry_dir_ = GetTableIndexDir();
    table_index_info.segment_index_count_ = segment_ids_.value().size();
    table_index_i...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `sizeof`

```
    u8 cardinality_value = static_cast<u8>(cardinality);
    Status status = kv_instance_.Put(cardinality_key, std::string(reinterpret_cast<const char...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `snapshot_info`

```
import :kv_utility;
import :snapshot_info;
import :segment_index_meta;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `starts_with`

```
    iter->Seek(segment_id_prefix);
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        kv_instance_.Delete(iter->Key().T...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `state`

```
import :new_txn;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `static_cast`

```
    std::string cardinality_key = GetTableIndexTag("cardinality");
    u8 cardinality_value = static_cast<u8>(cardinality);
    Status status = kv_ins...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `status`

```
    std::string index_def_key = GetTableIndexTag("index_base");
    Status status = kv_instance_.Put(index_def_key, index_base->Serialize().dump());
 ...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `storage`

```
    std::string segment_update_ts_key = GetTableIndexTag("segment_update_ts");
    NewCatalog *new_catalog = InfinityContext::instance().storage()->ne...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `string`

```

TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta....
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `switch`

```
    std::string commit_ts_str;
    switch (new_txn->GetTxnState()) {
        case TxnState::kStarted: {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## T

### `TableIndexInfo`

```

Status TableIndexMeta::GetTableIndexInfo(TableIndexInfo &table_index_info) {
    Status status;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `TableIndexMeta`

```

TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta....
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `TableIndexSnapshotInfo`

```

std::tuple<std::shared_ptr<TableIndexSnapshotInfo>, Status> TableIndexMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<TableIndexSnapshotInfo> tab...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `TableMeta`

```

TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta....
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `ToString`

```
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        kv_instance_.Delete(iter->Key().ToString());
        iter->Next();
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `TxnState`

```
    std::string commit_ts_str;
    switch (new_txn->GetTxnState()) {
        case TxnState::kStarted: {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `TxnState2Str`

```
        default: {
            UnrecoverableError(fmt::format("Invalid transaction state: {}", TxnState2Str(new_txn->GetTxnState())));
        }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `table_id`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `table_id_str`

```
        index_def_ =
            infinity::GetTableIndexDef(&kv_instance_, table_meta_.db_id_str(), table_meta_.table_id_str(), index_id_str_, table_m...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `table_index_info`

```

Status TableIndexMeta::GetTableIndexInfo(TableIndexInfo &table_index_info) {
    Status status;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `table_index_meta`

```

module infinity_core:table_index_meta.impl;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `table_index_snapshot_info`

```
std::tuple<std::shared_ptr<TableIndexSnapshotInfo>, Status> TableIndexMeta::MapMetaToSnapShotInfo() {
    std::shared_ptr<TableIndexSnapshotInfo> tabl...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `table_meta`

```
import :kv_store;
import :table_meta;
import :kv_code;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `table_meta_`

```
TableIndexMeta::TableIndexMeta(const std::string &index_id_str, const std::string &index_name, TableMeta &table_meta)
    : kv_instance_(*table_meta.k...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `tag`

```

std::string TableIndexMeta::GetTableIndexTag(const std::string &tag) const {
    return KeyEncode::CatalogIndexTagKey(table_meta_.db_id_str(), table_...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `tbl_`

```
    return std::make_shared<std::string>(
        fmt::format("db_{}/tbl_{}/idx_{}", table_meta_.db_id_str(), table_meta_.GetTableDir()->c_str(), inde...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `tie`

```
    std::shared_ptr<IndexBase> index_base;
    std::tie(index_base, status) = GetIndexBase();
    if (!status.ok()) {
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `to_string`

```
    table_index_info.index_column_names_ = std::make_shared<std::string>(column_def->name_);
    table_index_info.index_column_ids_ = std::make_shared...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `transaction`

```
        default: {
            UnrecoverableError(fmt::format("Invalid transaction state: {}", TxnState2Str(new_txn->GetTxnState())));
        }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `tuple`

```

std::tuple<std::shared_ptr<IndexBase>, Status> TableIndexMeta::GetIndexBase() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `txn`

```
import :infinity_context;
import :new_txn;
import :txn_state;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `txn_state`

```
import :new_txn;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## U

### `UninitSet1`

```

Status TableIndexMeta::UninitSet1(UsageFlag usage_flag) {
    Status status;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError(fmt::format("Invalid transaction state: {}", TxnState2Str(new_txn->GetTxnState())));
        }
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `UsageFlag`

```

Status TableIndexMeta::UninitSet1(UsageFlag usage_flag) {
    Status status;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `u64`

```
    MetaCache *meta_cache = table_meta_.meta_cache();
    u64 db_id = table_meta_.db_id();
    u64 table_id = table_meta_.table_id();
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `u8`

```
    std::string cardinality_key = GetTableIndexTag("cardinality");
    u8 cardinality_value = static_cast<u8>(cardinality);
    Status status = kv_ins...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `usage_flag`

```

Status TableIndexMeta::UninitSet1(UsageFlag usage_flag) {
    Status status;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `utility`

```
import :infinity_exception;
import :utility;
import :kv_utility;
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## V

### `Valid`

```
    iter->Seek(segment_id_prefix);
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        kv_instance_.Delete(iter->Key().T...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `value`

```
    table_index_info.index_entry_dir_ = GetTableIndexDir();
    table_index_info.segment_index_count_ = segment_ids_.value().size();
    table_index_i...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `vector`

```

std::tuple<std::vector<SegmentID> *, Status> TableIndexMeta::GetSegmentIndexIDs1() {
    std::lock_guard<std::mutex> lock(mtx_);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `Wait`

```
        case TxnState::kStarted: {
            commit_ts_str = "-1"; // Wait for commit
            new_txn->AddMetaKeyForCommit(segment_id_key);
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `while`

```
    iter->Seek(segment_id_prefix);
    while (iter->Valid() && iter->Key().starts_with(segment_id_prefix)) {
        kv_instance_.Delete(iter->Key().T...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_index_meta_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
