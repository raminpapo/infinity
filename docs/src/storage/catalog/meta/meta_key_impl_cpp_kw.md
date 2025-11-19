# Keywords Index: meta_key_impl.cpp

**Source:** `src/storage/catalog/meta/meta_key_impl.cpp`
**Total Keywords:** 257

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `auto`

```

    auto fields_size = fields.size();

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `BlockID`

```
                             SegmentID segment_id,
                             BlockID block_id,
                             std::shared_ptr<ColumnD...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `BlockMetaKey`

```

std::string BlockMetaKey::ToString() const {
    return fmt::format("block: {}:{}", KeyEncode::CatalogTableSegmentBlockKey(db_id_str_, table_id_str_,...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `BlockTagMetaKey`

```

std::string BlockTagMetaKey::ToString() const {
    if (tag_name_ == "fast_rough_filter") {
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `base64`

```

#include "base64.hpp"

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `blk`

```

    // construct blk tag meta key
    if (fields[0] == "blk") {
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `block`

```
                             SegmentID segment_id,
                             BlockID block_id,
                             std::shared_ptr<ColumnD...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `block_id`

```
                             SegmentID segment_id,
                             BlockID block_id,
                             std::shared_ptr<ColumnD...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `block_id_`

```
    : MetaKey(MetaType::kBlockColumn), db_id_str_(std::move(db_id_str)), table_id_str_(std::move(table_id_str)), segment_id_(segment_id),
      block_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `block_id_str`

```
        const std::string &segment_id_str = fields[3];
        const std::string &block_id_str = fields[4];
        const std::string &tag_name_str = ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `block_meta_key`

```
        BlockID block_id = std::stoul(block_id_str);
        auto block_meta_key = std::make_shared<BlockMetaKey>(db_id_str, table_id_str, segment_id,...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `block_tag`

```
    if (tag_name_ == "fast_rough_filter") {
        return fmt::format("block_tag: {}", KeyEncode::CatalogTableSegmentBlockTagKey(db_id_str_, table_id...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `block_tag_meta_key`

```
        BlockID block_id = std::stoul(block_id_str);
        auto block_tag_meta_key = std::make_shared<BlockTagMetaKey>(db_id_str, table_id_str, segm...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogDbKey`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogDbTagKey`

```

std::string DBTagMetaKey::ToString() const { return fmt::format("db_tag: {}:{}", KeyEncode::CatalogDbTagKey(db_id_str_, tag_name_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogIdxChunkKey`

```
    return fmt::format("chunk_index: {}:{}",
                       KeyEncode::CatalogIdxChunkKey(db_id_str_, table_id_str_, index_id_str_, segment_id...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogIdxChunkTagKey`

```
    return fmt::format("chunk_index_tag: {}:{}",
                       KeyEncode::CatalogIdxChunkTagKey(db_id_str_, table_id_str_, index_id_str_, seg...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogIdxSegmentKey`

```
std::string SegmentIndexMetaKey::ToString() const {
    return fmt::format("segment_index: {}:{}", KeyEncode::CatalogIdxSegmentKey(db_id_str_, table_i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogIdxSegmentTagKey`

```
    return fmt::format("segment_index_tag: {}:{}",
                       KeyEncode::CatalogIdxSegmentTagKey(db_id_str_, table_id_str_, index_id_str_,...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogIndexKey`

```
std::string TableIndexMetaKey::ToString() const {
    return fmt::format("table_index: {}:{}", KeyEncode::CatalogIndexKey(db_id_str_, table_id_str_, i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogIndexTagKey`

```
std::string TableIndexTagMetaKey::ToString() const {
    return fmt::format("table_index_tag: {}:{}", KeyEncode::CatalogIndexTagKey(db_id_str_, table_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogTableKey`

```
std::string TableMetaKey::ToString() const {
    return fmt::format("table: {}:{}", KeyEncode::CatalogTableKey(db_id_str_, table_name_, commit_ts_), t...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogTableSegmentBlockKey`

```
std::string BlockMetaKey::ToString() const {
    return fmt::format("block: {}:{}", KeyEncode::CatalogTableSegmentBlockKey(db_id_str_, table_id_str_, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogTableSegmentBlockTagKey`

```
    if (tag_name_ == "fast_rough_filter") {
        return fmt::format("block_tag: {}", KeyEncode::CatalogTableSegmentBlockTagKey(db_id_str_, table_id...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogTableSegmentKey`

```
std::string SegmentMetaKey::ToString() const {
    return fmt::format("segment: {}:{}", KeyEncode::CatalogTableSegmentKey(db_id_str_, table_id_str_, s...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogTableSegmentTagKey`

```
    if (tag_name_ == "fast_rough_filter") {
        return fmt::format("segment_tag: {}", KeyEncode::CatalogTableSegmentTagKey(db_id_str_, table_id_st...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `CatalogTableTagKey`

```
std::string TableTagMetaKey::ToString() const {
    return fmt::format("table_tag: {}:{}", KeyEncode::CatalogTableTagKey(db_id_str_, table_id_str_, ta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `ChunkID`

```
        SegmentID segment_id = std::stoull(fields[4]);
        ChunkID chunk_id = std::stoull(fields[5]);
        if (fields_size == 7) {
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `ChunkIndexMetaKey`

```

std::string ChunkIndexMetaKey::ToString() const {
    return fmt::format("chunk_index: {}:{}",
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `ChunkIndexTagMetaKey`

```

std::string ChunkIndexTagMetaKey::ToString() const {
    return fmt::format("chunk_index_tag: {}:{}",
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `ColumnDef`

```
                             BlockID block_id,
                             std::shared_ptr<ColumnDef> column_def)
    : MetaKey(MetaType::kBlockColum...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `ColumnMetaKey`

```

ColumnMetaKey::ColumnMetaKey(std::string db_id_str,
                             std::string table_id_str,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `catalog`

```

    if (fields[0] == "catalog" && fields[1] == "db") {
        const std::string &db_name_str = fields[2];
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `chunk_id`

```
    return fmt::format("chunk_index: {}:{}",
                       KeyEncode::CatalogIdxChunkKey(db_id_str_, table_id_str_, index_id_str_, segment_id...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `chunk_id_`

```
    return fmt::format("chunk_index: {}:{}",
                       KeyEncode::CatalogIdxChunkKey(db_id_str_, table_id_str_, index_id_str_, segment_id...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `chunk_index`

```
std::string ChunkIndexMetaKey::ToString() const {
    return fmt::format("chunk_index: {}:{}",
                       KeyEncode::CatalogIdxChunkKey(db...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `chunk_index_meta_key`

```
        }
        auto chunk_index_meta_key = std::make_shared<ChunkIndexMetaKey>(db_id_str, table_id_str, index_id_str, segment_id, chunk_id);
      ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `chunk_index_tag`

```
std::string ChunkIndexTagMetaKey::ToString() const {
    return fmt::format("chunk_index_tag: {}:{}",
                       KeyEncode::CatalogIdxChun...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `chunk_index_tag_meta_key`

```
            const std::string &tag_name_str = fields[6];
            auto chunk_index_tag_meta_key =
                std::make_shared<ChunkIndexTagMet...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `col`

```

import column_def;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `column`

```

import column_def;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `column_def_`

```
    : MetaKey(MetaType::kBlockColumn), db_id_str_(std::move(db_id_str)), table_id_str_(std::move(table_id_str)), segment_id_(segment_id),
      block_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `column_definition`

```
    nlohmann::json json_res;
    json_res["column_definition"] = nlohmann::json::parse(value_);
    return json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `column_name_`

```
std::string TableColumnMetaKey::ToString() const {
    return fmt::format("table_column: {}:{}", KeyEncode::TableColumnKey(db_id_str_, table_id_str_, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `column_name_str`

```
            const std::string &table_id_str = fields[3];
            const std::string &column_name_str = fields[4];
            const std::string &co...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `commit_ts`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `commit_ts_`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `commit_ts_str`

```
        const std::string &db_name_str = fields[2];
        const std::string &commit_ts_str = fields[3];
        const std::string &db_id_str = value...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `const`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `construct`

```

    // construct segment tag meta key
    if (fields[0] == "seg") {
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## D

### `DBMetaKey`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `DBTagMetaKey`

```

std::string DBTagMetaKey::ToString() const { return fmt::format("db_tag: {}:{}", KeyEncode::CatalogDbTagKey(db_id_str_, tag_name_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `DropMetaKey`

```

std::string DropMetaKey::ToString() const { return fmt::format("drop_key: drop|{}|{}:{}", scope_, object_key_, value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_id`

```

ColumnMetaKey::ColumnMetaKey(std::string db_id_str,
                             std::string table_id_str,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_id_str`

```

ColumnMetaKey::ColumnMetaKey(std::string db_id_str,
                             std::string table_id_str,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_id_str_`

```
                             std::shared_ptr<ColumnDef> column_def)
    : MetaKey(MetaType::kBlockColumn), db_id_str_(std::move(db_id_str)), table_id_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_meta_key`

```
        const std::string &db_id_str = value;
        auto db_meta_key = std::make_shared<DBMetaKey>(db_id_str, db_name_str);
        db_meta_key->com...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_name`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_name_`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_name_str`

```
    if (fields[0] == "catalog" && fields[1] == "db") {
        const std::string &db_name_str = fields[2];
        const std::string &commit_ts_str = ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_tag`

```

std::string DBTagMetaKey::ToString() const { return fmt::format("db_tag: {}:{}", KeyEncode::CatalogDbTagKey(db_id_str_, tag_name_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `db_tag_meta_key`

```
        const std::string &tag_name_str = fields[2];
        auto db_tag_meta_key = std::make_shared<DBTagMetaKey>(db_id_str, tag_name_str);
        d...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `default`

```
import :meta_type;
import :default_values;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `default_values`

```
import :meta_type;
import :default_values;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `description`

```
    json_res["path"] = path_key_;
    json_res["description"] = nlohmann::json::parse(value_);
    return json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `deserialized`

```
    json_res["tag_name"] = tag_name_;
    // TODO: fast rough filter isn't deserialized here.
    //    json_res["tag_value"] = value_;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `drop`

```

std::string DropMetaKey::ToString() const { return fmt::format("drop_key: drop|{}|{}:{}", scope_, object_key_, value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `drop_key`

```

std::string DropMetaKey::ToString() const { return fmt::format("drop_key: drop|{}|{}:{}", scope_, object_key_, value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `drop_meta_key`

```
        const std::string &object_key = fields[2];
        auto drop_meta_key = std::make_shared<DropMetaKey>(scope, object_key);
        drop_meta_ke...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## F

### `fast`

```
std::string SegmentTagMetaKey::ToString() const {
    if (tag_name_ == "fast_rough_filter") {
        return fmt::format("segment_tag: {}", KeyEncode:...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `fast_rough_filter`

```
std::string SegmentTagMetaKey::ToString() const {
    if (tag_name_ == "fast_rough_filter") {
        return fmt::format("segment_tag: {}", KeyEncode:...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `fields`

```
std::shared_ptr<MetaKey> MetaParse(const std::string &key, const std::string &value) {
    std::vector<std::string> fields = infinity::Partition(key, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `fields_size`

```

    auto fields_size = fields.size();

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `filter`

```
std::string SegmentTagMetaKey::ToString() const {
    if (tag_name_ == "fast_rough_filter") {
        return fmt::format("segment_tag: {}", KeyEncode:...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `fmt`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `format`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## H

### `here`

```
    json_res["tag_name"] = tag_name_;
    // TODO: fast rough filter isn't deserialized here.
    //    json_res["tag_value"] = value_;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `hpp`

```

#include "base64.hpp"

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `idx`

```

    if (fields[0] == "catalog" && fields[1] == "idx") {
        const std::string &db_id_str = fields[2];
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `idx_chunk`

```

    if (fields[0] == "idx_chunk") {
        const std::string &db_id_str = fields[1];
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `idx_seg`

```

    if (fields[0] == "idx_seg") {
        const std::string &db_id_str = fields[1];
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `implemented`

```

std::string ColumnMetaKey::ToString() const { return fmt::format("block column: not implemented"); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `import`

```

import :meta_key;
import :utility;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `include`

```

#include "base64.hpp"

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `index_id`

```
std::string TableIndexMetaKey::ToString() const {
    return fmt::format("table_index: {}:{}", KeyEncode::CatalogIndexKey(db_id_str_, table_id_str_, i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `index_id_str`

```
std::string TableIndexMetaKey::ToString() const {
    return fmt::format("table_index: {}:{}", KeyEncode::CatalogIndexKey(db_id_str_, table_id_str_, i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `index_id_str_`

```
std::string TableIndexMetaKey::ToString() const {
    return fmt::format("table_index: {}:{}", KeyEncode::CatalogIndexKey(db_id_str_, table_id_str_, i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `index_name`

```
std::string TableIndexMetaKey::ToString() const {
    return fmt::format("table_index: {}:{}", KeyEncode::CatalogIndexKey(db_id_str_, table_id_str_, i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `index_name_`

```
std::string TableIndexMetaKey::ToString() const {
    return fmt::format("table_index: {}:{}", KeyEncode::CatalogIndexKey(db_id_str_, table_id_str_, i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `index_name_str`

```
        const std::string &table_id_str = fields[3];
        const std::string &index_name_str = fields[4];
        const std::string &commit_ts_str =...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:meta_key.impl;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:meta_key.impl;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `infinity_exception`

```
import :kv_code;
import :infinity_exception;
import :meta_type;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `isn`

```
    json_res["tag_name"] = tag_name_;
    // TODO: fast rough filter isn't deserialized here.
    //    json_res["tag_value"] = value_;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## J

### `json`

```

nlohmann::json DBMetaKey::ToJson() const {
    nlohmann::json json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `json_res`

```
nlohmann::json DBMetaKey::ToJson() const {
    nlohmann::json json_res;
    json_res["db_id"] = std::stoull(db_id_str_);
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `KeyEncode`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `key`

```

module infinity_core:meta_key.impl;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `kv_code`

```
import :utility;
import :kv_code;
import :infinity_exception;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## M

### `MetaKey`

```

ColumnMetaKey::ColumnMetaKey(std::string db_id_str,
                             std::string table_id_str,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `MetaParse`

```

std::shared_ptr<MetaKey> MetaParse(const std::string &key, const std::string &value) {
    std::vector<std::string> fields = infinity::Partition(key,...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `MetaType`

```
                             std::shared_ptr<ColumnDef> column_def)
    : MetaKey(MetaType::kBlockColumn), db_id_str_(std::move(db_id_str)), table_id_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `make_shared`

```
        const std::string &db_id_str = value;
        auto db_meta_key = std::make_shared<DBMetaKey>(db_id_str, db_name_str);
        db_meta_key->com...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `meta`

```

module infinity_core:meta_key.impl;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `meta_key`

```

module infinity_core:meta_key.impl;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `meta_type`

```
import :infinity_exception;
import :meta_type;
import :default_values;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `move`

```
                             std::shared_ptr<ColumnDef> column_def)
    : MetaKey(MetaType::kBlockColumn), db_id_str_(std::move(db_id_str)), table_id_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `nlohmann`

```

nlohmann::json DBMetaKey::ToJson() const {
    nlohmann::json json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## O

### `object`

```

std::string PmStatMetaKey::ToString() const { return fmt::format("pm_object: {}:{}", KeyEncode::PMObjectStatKey(object_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `object_key`

```

std::string PmStatMetaKey::ToString() const { return fmt::format("pm_object: {}:{}", KeyEncode::PMObjectStatKey(object_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `object_key_`

```

std::string PmStatMetaKey::ToString() const { return fmt::format("pm_object: {}:{}", KeyEncode::PMObjectStatKey(object_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `object_stat`

```
        }
        if (fields[1] == "object_stat") {
            const std::string &object_key = fields[2];
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## P

### `PMObjectKey`

```

std::string PmObjectMetaKey::ToString() const { return fmt::format("pm_path: {}:{}", KeyEncode::PMObjectKey(path_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `PMObjectStatKey`

```

std::string PmStatMetaKey::ToString() const { return fmt::format("pm_object: {}:{}", KeyEncode::PMObjectStatKey(object_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `Partition`

```
std::shared_ptr<MetaKey> MetaParse(const std::string &key, const std::string &value) {
    std::vector<std::string> fields = infinity::Partition(key, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `PmObjectMetaKey`

```

std::string PmObjectMetaKey::ToString() const { return fmt::format("pm_path: {}:{}", KeyEncode::PMObjectKey(path_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `PmStatMetaKey`

```

std::string PmStatMetaKey::ToString() const { return fmt::format("pm_object: {}:{}", KeyEncode::PMObjectStatKey(object_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `parse`

```
    nlohmann::json json_res;
    json_res["column_definition"] = nlohmann::json::parse(value_);
    return json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `path`

```

std::string PmObjectMetaKey::ToString() const { return fmt::format("pm_path: {}:{}", KeyEncode::PMObjectKey(path_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `path_key`

```

std::string PmObjectMetaKey::ToString() const { return fmt::format("pm_path: {}:{}", KeyEncode::PMObjectKey(path_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `path_key_`

```

std::string PmObjectMetaKey::ToString() const { return fmt::format("pm_path: {}:{}", KeyEncode::PMObjectKey(path_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `pm_object`

```

std::string PmStatMetaKey::ToString() const { return fmt::format("pm_object: {}:{}", KeyEncode::PMObjectStatKey(object_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `pm_object_meta_key`

```
            const std::string &object_key = fields[2];
            auto pm_object_meta_key = std::make_shared<PmStatMetaKey>(object_key);
            ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `pm_path`

```

std::string PmObjectMetaKey::ToString() const { return fmt::format("pm_path: {}:{}", KeyEncode::PMObjectKey(path_key_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `pm_path_meta_key`

```
            const std::string &path_key = fields[2];
            std::shared_ptr<PmObjectMetaKey> pm_path_meta_key = std::make_shared<PmObjectMetaKey>...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `return`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `rough`

```
std::string SegmentTagMetaKey::ToString() const {
    if (tag_name_ == "fast_rough_filter") {
        return fmt::format("segment_tag: {}", KeyEncode:...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `SegmentID`

```
                             std::string table_id_str,
                             SegmentID segment_id,
                             BlockID block_i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `SegmentIndexMetaKey`

```

std::string SegmentIndexMetaKey::ToString() const {
    return fmt::format("segment_index: {}:{}", KeyEncode::CatalogIdxSegmentKey(db_id_str_, table_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `SegmentIndexTagMetaKey`

```

std::string SegmentIndexTagMetaKey::ToString() const {
    return fmt::format("segment_index_tag: {}:{}",
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `SegmentMetaKey`

```

std::string SegmentMetaKey::ToString() const {
    return fmt::format("segment: {}:{}", KeyEncode::CatalogTableSegmentKey(db_id_str_, table_id_str_, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `SegmentTagMetaKey`

```

std::string SegmentTagMetaKey::ToString() const {
    if (tag_name_ == "fast_rough_filter") {
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `SystemTagMetaKey`

```

std::string SystemTagMetaKey::ToString() const { return fmt::format("system_tag: {}:{}", tag_name_, value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `scope`

```

std::string DropMetaKey::ToString() const { return fmt::format("drop_key: drop|{}|{}:{}", scope_, object_key_, value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `scope_`

```

std::string DropMetaKey::ToString() const { return fmt::format("drop_key: drop|{}|{}:{}", scope_, object_key_, value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `seg`

```
                             std::string table_id_str,
                             SegmentID segment_id,
                             BlockID block_i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment`

```
                             std::string table_id_str,
                             SegmentID segment_id,
                             BlockID block_i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_id`

```
                             std::string table_id_str,
                             SegmentID segment_id,
                             BlockID block_i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_id_`

```
                             std::shared_ptr<ColumnDef> column_def)
    : MetaKey(MetaType::kBlockColumn), db_id_str_(std::move(db_id_str)), table_id_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_id_str`

```
        const std::string &table_id_str = fields[3];
        const std::string &segment_id_str = fields[4];
        const std::string &commit_ts_str =...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_index`

```
std::string SegmentIndexMetaKey::ToString() const {
    return fmt::format("segment_index: {}:{}", KeyEncode::CatalogIdxSegmentKey(db_id_str_, table_i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_index_meta_key`

```
        }
        auto segment_index_meta_key = std::make_shared<SegmentIndexMetaKey>(db_id_str, table_id_str, index_id_str, segment_id);
        segm...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_index_tag`

```
std::string SegmentIndexTagMetaKey::ToString() const {
    return fmt::format("segment_index_tag: {}:{}",
                       KeyEncode::CatalogIdx...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_index_tag_meta_key`

```
            const std::string &tag_name_str = fields[5];
            auto segment_index_tag_meta_key =
                std::make_shared<SegmentIndexTa...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_meta_key`

```
        SegmentID segment_id = std::stoul(segment_id_str);
        auto segment_meta_key = std::make_shared<SegmentMetaKey>(db_id_str, table_id_str, s...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_tag`

```
    if (tag_name_ == "fast_rough_filter") {
        return fmt::format("segment_tag: {}", KeyEncode::CatalogTableSegmentTagKey(db_id_str_, table_id_st...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `segment_tag_meta_key`

```
        SegmentID segment_id = std::stoul(segment_id_str);
        auto segment_tag_meta_key = std::make_shared<SegmentTagMetaKey>(db_id_str, table_id...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `shared_ptr`

```
                             BlockID block_id,
                             std::shared_ptr<ColumnDef> column_def)
    : MetaKey(MetaType::kBlockColum...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `size`

```

    auto fields_size = fields.size();

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `stat`

```
    json_res["object"] = object_key_;
    json_res["stat"] = nlohmann::json::parse(value_);
    return json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `stoul`

```
    nlohmann::json json_res;
    json_res["db_id"] = std::stoull(db_id_str_);
    json_res["db_name"] = db_name_;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `stoull`

```
    nlohmann::json json_res;
    json_res["db_id"] = std::stoull(db_id_str_);
    json_res["db_name"] = db_name_;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `string`

```

ColumnMetaKey::ColumnMetaKey(std::string db_id_str,
                             std::string table_id_str,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `system_tag`

```

std::string SystemTagMetaKey::ToString() const { return fmt::format("system_tag: {}:{}", tag_name_, value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `system_tag_meta_key`

```
    const std::string &tag_name_str = fields[0];
    auto system_tag_meta_key = std::make_shared<SystemTagMetaKey>(tag_name_str);
    system_tag_meta_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## T

### `TODO`

```
    json_res["tag_name"] = tag_name_;
    // TODO: fast rough filter isn't deserialized here.
    //    json_res["tag_value"] = value_;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `TableColumnKey`

```
std::string TableColumnMetaKey::ToString() const {
    return fmt::format("table_column: {}:{}", KeyEncode::TableColumnKey(db_id_str_, table_id_str_, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `TableColumnMetaKey`

```

std::string TableColumnMetaKey::ToString() const {
    return fmt::format("table_column: {}:{}", KeyEncode::TableColumnKey(db_id_str_, table_id_str_,...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `TableIndexMetaKey`

```

std::string TableIndexMetaKey::ToString() const {
    return fmt::format("table_index: {}:{}", KeyEncode::CatalogIndexKey(db_id_str_, table_id_str_, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `TableIndexTagMetaKey`

```

std::string TableIndexTagMetaKey::ToString() const {
    return fmt::format("table_index_tag: {}:{}", KeyEncode::CatalogIndexTagKey(db_id_str_, table...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `TableMetaKey`

```

std::string TableMetaKey::ToString() const {
    return fmt::format("table: {}:{}", KeyEncode::CatalogTableKey(db_id_str_, table_name_, commit_ts_), ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `TableNameMetaKey`

```

std::string TableNameMetaKey::ToString() const {
    return fmt::format("table name: {}:{}", KeyEncode::CatalogTableKey(db_id_str_, table_name_, comm...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `TableTagMetaKey`

```
}
std::string TableTagMetaKey::ToString() const {
    return fmt::format("table_tag: {}:{}", KeyEncode::CatalogTableTagKey(db_id_str_, table_id_str_, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `ToJson`

```

nlohmann::json DBMetaKey::ToJson() const {
    nlohmann::json json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `ToString`

```

std::string DBMetaKey::ToString() const { return fmt::format("db: {}:{}", KeyEncode::CatalogDbKey(db_name_, commit_ts_), db_id_str_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table`

```
ColumnMetaKey::ColumnMetaKey(std::string db_id_str,
                             std::string table_id_str,
                             SegmentID segm...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_column`

```
std::string TableColumnMetaKey::ToString() const {
    return fmt::format("table_column: {}:{}", KeyEncode::TableColumnKey(db_id_str_, table_id_str_, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_column_meta_key`

```
            const std::string &commit_ts_str = fields[5];
            auto table_column_meta_key = std::make_shared<TableColumnMetaKey>(db_id_str, tab...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_id`

```
ColumnMetaKey::ColumnMetaKey(std::string db_id_str,
                             std::string table_id_str,
                             SegmentID segm...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_id_str`

```
ColumnMetaKey::ColumnMetaKey(std::string db_id_str,
                             std::string table_id_str,
                             SegmentID segm...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_id_str_`

```
                             std::shared_ptr<ColumnDef> column_def)
    : MetaKey(MetaType::kBlockColumn), db_id_str_(std::move(db_id_str)), table_id_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_index`

```
std::string TableIndexMetaKey::ToString() const {
    return fmt::format("table_index: {}:{}", KeyEncode::CatalogIndexKey(db_id_str_, table_id_str_, i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_index_meta_key`

```

        auto table_index_meta_key = std::make_shared<TableIndexMetaKey>(db_id_str, table_id_str, index_id_str, index_name_str);
        table_index_m...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_index_tag`

```
std::string TableIndexTagMetaKey::ToString() const {
    return fmt::format("table_index_tag: {}:{}", KeyEncode::CatalogIndexTagKey(db_id_str_, table_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_index_tag_meta_key`

```
        const std::string &tag_name_str = fields[4];
        auto table_index_tag_meta_key = std::make_shared<TableIndexTagMetaKey>(db_id_str, table_i...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_meta_key`

```

        auto table_meta_key = std::make_shared<TableMetaKey>(db_id_str, table_id_str, table_name_str);
        table_meta_key->commit_ts_ = std::stou...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_name`

```
std::string TableMetaKey::ToString() const {
    return fmt::format("table: {}:{}", KeyEncode::CatalogTableKey(db_id_str_, table_name_, commit_ts_), t...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_name_`

```
std::string TableMetaKey::ToString() const {
    return fmt::format("table: {}:{}", KeyEncode::CatalogTableKey(db_id_str_, table_name_, commit_ts_), t...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_name_str`

```
        const std::string &db_id_str = fields[2];
        const std::string &table_name_str = fields[3];
        const std::string &commit_ts_str = fi...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_tag`

```
std::string TableTagMetaKey::ToString() const {
    return fmt::format("table_tag: {}:{}", KeyEncode::CatalogTableTagKey(db_id_str_, table_id_str_, ta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `table_tag_meta_key`

```
        const std::string &tag_name_str = fields[3];
        auto table_tag_meta_key = std::make_shared<TableTagMetaKey>(db_id_str, table_id_str, tag_...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `tag`

```

std::string DBTagMetaKey::ToString() const { return fmt::format("db_tag: {}:{}", KeyEncode::CatalogDbTagKey(db_id_str_, tag_name_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `tag_name`

```

std::string DBTagMetaKey::ToString() const { return fmt::format("db_tag: {}:{}", KeyEncode::CatalogDbTagKey(db_id_str_, tag_name_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `tag_name_`

```

std::string DBTagMetaKey::ToString() const { return fmt::format("db_tag: {}:{}", KeyEncode::CatalogDbTagKey(db_id_str_, tag_name_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `tag_name_str`

```
        const std::string &segment_id_str = fields[3];
        const std::string &tag_name_str = fields[4];
        SegmentID segment_id = std::stoul(...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `tag_value`

```
    // TODO: fast rough filter isn't deserialized here.
    //    json_res["tag_value"] = value_;
    return json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `tbl`

```

    if (fields[0] == "catalog" && fields[1] == "tbl") {
        const std::string &db_id_str = fields[2];
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `to_base64`

```
    nlohmann::json json_res;
    json_res[tag_name_] = base64::to_base64(value_);
    return json_res;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## U

### `UNCOMMIT_TS`

```
    json_res["db_name"] = db_name_;
    if (commit_ts_ != UNCOMMIT_TS) {
        json_res["commit_ts"] = commit_ts_;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `Unexpected`

```
        }
        UnrecoverableError(fmt::format("Unexpected key: {}:{}", key, value));
    }
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `UnrecoverableError`

```
        }
        UnrecoverableError(fmt::format("Unexpected key: {}:{}", key, value));
    }
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `utility`

```
import :meta_key;
import :utility;
import :kv_code;
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `value`

```
import :meta_type;
import :default_values;

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `value_`

```

std::string DBTagMetaKey::ToString() const { return fmt::format("db_tag: {}:{}", KeyEncode::CatalogDbTagKey(db_id_str_, tag_name_), value_); }

```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `vector`

```
std::shared_ptr<MetaKey> MetaParse(const std::string &key, const std::string &value) {
    std::vector<std::string> fields = infinity::Partition(key, ...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_key_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
