# Keywords Index: meta_tree.cppm

**Source:** `src/storage/catalog/meta/meta_tree.cppm`
**Total Keywords:** 194

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `apply`

```
        size_t operator()(const T &tuple) const noexcept {
            return std::apply([](auto &&...elems) { return MyHash::GetHash(std::forward<dec...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `args`

```
        template <typename T, typename... Ts>
        static size_t GetHash(T &&t, Ts &&...args) {
            return std::hash<std::decay_t<T>>{}(t) ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `auto`

```
        size_t operator()(const T &tuple) const noexcept {
            return std::apply([](auto &&...elems) { return MyHash::GetHash(std::forward<dec...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `BlockExistInMetas`

```

    bool BlockExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id, BlockID block_id) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `BlockID`

```

    BlockID GetCurrentBlockID() const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `block_dic_`

```
    std::unordered_set<std::tuple<std::string, std::string, SegmentID>, MyHash> segment_dic_;
    std::unordered_set<std::tuple<std::string, std::stri...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `block_id`

```

    bool BlockExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id, BlockID block_id) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `block_map_`

```

    std::map<BlockID, std::shared_ptr<MetaObject>> block_map_;
    std::map<std::string, std::shared_ptr<MetaKey>> tag_map_;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `bool`

```

    bool SegmentExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `CheckData`

```
    static bool PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str);
    bool CheckData(const std::string &p...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `CheckMetaDataMapping`

```
    static std::unordered_set<std::string> GetDataVfsOffPathSet();
    std::vector<std::string> CheckMetaDataMapping(CheckStmtType tag, std::optional<...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `CheckStmtType`

```
    void Prepare();
    static bool PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str);
    bool CheckData(...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `ChunkID`

```

    std::map<ChunkID, std::shared_ptr<MetaKey>> chunk_map_{};
};
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `ChunkIndexExistInMetas`

```

    bool ChunkIndexExistInMetas(const std::string &db_id_str,
                                const std::string &table_id_str,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `ColumnExistInMetas`

```

    bool ColumnExistInMetas(const std::string &db_id_str, const std::string &table_id_str, ColumnID column_id) const;
    bool IndexExistInMetas(cons...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `ColumnID`

```

    std::map<ColumnID, std::shared_ptr<MetaKey>> column_map_;
    std::map<std::string, std::shared_ptr<MetaKey>> tag_map_;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `check_statement`

```
import internal_types;
import check_statement;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `chunk_id`

```
                                SegmentID segment_id,
                                ChunkID chunk_id) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `chunk_index_dic_`

```
    std::unordered_set<std::tuple<std::string, std::string, std::string, SegmentID>, MyHash> segment_index_dic_;
    std::unordered_set<std::tuple<std...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `chunk_map_`

```

    std::map<ChunkID, std::shared_ptr<MetaKey>> chunk_map_{};
};
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `class`

```

class Storage;
class SystemCache;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `column_dic_`

```
    std::unordered_set<std::tuple<std::string, std::string, SegmentID, BlockID>, MyHash> block_dic_;
    std::unordered_set<std::tuple<std::string, st...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `column_id`

```

    bool ColumnExistInMetas(const std::string &db_id_str, const std::string &table_id_str, ColumnID column_id) const;
    bool IndexExistInMetas(cons...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `column_map_`

```

    std::map<std::string, std::shared_ptr<MetaKey>> column_map_;
    std::map<SegmentID, std::shared_ptr<MetaObject>> segment_map_;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `const`

```
export struct MetaObject {
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
    virtual ~...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## D

### `DbCache`

```
class SystemCache;
class DbCache;
class TableCache;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `db_id_str`

```

    bool SegmentExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `db_map_`

```
    std::map<std::string, std::string> system_tag_map_{};
    std::map<std::string, std::shared_ptr<MetaDBObject>> db_map_{};
    std::map<std::string...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `db_table_str`

```
    void Prepare();
    static bool PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str);
    bool CheckData(...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `decay_t`

```
        static size_t GetHash(T &&t, Ts &&...args) {
            return std::hash<std::decay_t<T>>{}(t) ^ (... ^ (std::hash<std::decay_t<Ts>>{}(args) ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `decltype`

```
        size_t operator()(const T &tuple) const noexcept {
            return std::apply([](auto &&...elems) { return MyHash::GetHash(std::forward<dec...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `default`

```
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
    virtual ~MetaObject() = default;
   ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `elems`

```
        size_t operator()(const T &tuple) const noexcept {
            return std::apply([](auto &&...elems) { return MyHash::GetHash(std::forward<dec...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `export`

```

export module infinity_core:meta_tree;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `final`

```

export struct MetaDBObject final : public MetaObject {
    MetaDBObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaType::kDB, meta_ke...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `forward`

```
        size_t operator()(const T &tuple) const noexcept {
            return std::apply([](auto &&...elems) { return MyHash::GetHash(std::forward<dec...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## G

### `GetCurrentBlockID`

```

    BlockID GetCurrentBlockID() const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `GetCurrentSegmentRowCount`

```
    SegmentID GetUnsealedSegmentID() const;
    size_t GetCurrentSegmentRowCount(Storage *storage_ptr) const;
    std::shared_ptr<TableCache> RestoreT...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `GetDataVfsOffPathSet`

```
    static std::unordered_set<std::string> GetDataVfsPathSet();
    static std::unordered_set<std::string> GetDataVfsOffPathSet();
    std::vector<std...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `GetDataVfsPathSet`

```
    bool CheckData(const std::string &path);
    static std::unordered_set<std::string> GetDataVfsPathSet();
    static std::unordered_set<std::string...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `GetHash`

```
        template <typename T, typename... Ts>
        static size_t GetHash(T &&t, Ts &&...args) {
            return std::hash<std::decay_t<T>>{}(t) ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `GetNextSegmentID`

```
    // const std::string &GetTableName() const;
    SegmentID GetNextSegmentID() const;
    SegmentID GetUnsealedSegmentID() const;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `GetTableName`

```

    // const std::string &GetTableName() const;
    SegmentID GetNextSegmentID() const;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `GetUnsealedSegmentID`

```
    SegmentID GetNextSegmentID() const;
    SegmentID GetUnsealedSegmentID() const;
    size_t GetCurrentSegmentRowCount(Storage *storage_ptr) const;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## H

### `hash`

```
        static size_t GetHash(T &&t, Ts &&...args) {
            return std::hash<std::decay_t<T>>{}(t) ^ (... ^ (std::hash<std::decay_t<Ts>>{}(args) ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `IndexExistInMetas`

```
    bool ColumnExistInMetas(const std::string &db_id_str, const std::string &table_id_str, ColumnID column_id) const;
    bool IndexExistInMetas(const...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `import`

```

import :meta_type;
import :meta_key;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `index_dic_`

```
    std::unordered_set<std::tuple<std::string, std::string, ColumnID>, MyHash> column_dic_;
    std::unordered_set<std::tuple<std::string, std::string...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `index_id_str`

```
    bool ColumnExistInMetas(const std::string &db_id_str, const std::string &table_id_str, ColumnID column_id) const;
    bool IndexExistInMetas(const...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `index_map_`

```
    std::map<std::string, std::shared_ptr<MetaKey>> tag_map_;
    std::map<std::string, std::shared_ptr<MetaObject>> index_map_;
};
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `infinity`

```

export module infinity_core:meta_tree;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:meta_tree;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `infinity_type`

```
import :meta_key;
import :infinity_type;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `internal_types`

```

import internal_types;
import check_statement;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `is_tuple_like`

```

        template <typename T> // is_tuple_like
        size_t operator()(const T &tuple) const noexcept {
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## J

### `json`

```
    virtual ~MetaObject() = default;
    virtual nlohmann::json ToJson() const = 0;

```

[↑ Back to docs](meta_tree_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `ListTables`

```

    // std::vector<MetaTableObject *> ListTables() const;
    std::unique_ptr<SystemCache> RestoreSystemCache(Storage *storage_ptr) const;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](meta_tree_cppm_docs.md)


## M

### `MakeMetaTree`

```
export struct MetaTree {
    static std::shared_ptr<MetaTree> MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys);

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaBlockColumnObject`

```

export struct MetaBlockColumnObject final : public MetaObject {
    MetaBlockColumnObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(Meta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaBlockObject`

```

export struct MetaBlockObject final : public MetaObject {
    MetaBlockObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaType::kBlock...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaChunkIndexObject`

```

export struct MetaChunkIndexObject final : public MetaObject {
    MetaChunkIndexObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaTy...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaDBObject`

```

export struct MetaDBObject final : public MetaObject {
    MetaDBObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaType::kDB, meta_ke...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaKey`

```
export struct MetaObject {
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
    virtual ~...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaObject`

```

export struct MetaObject {
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaPmObject`

```

export struct MetaPmObject final : public MetaObject {
    MetaPmObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaType::kPmStat, met...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaSegmentIndexObject`

```

export struct MetaSegmentIndexObject final : public MetaObject {
    MetaSegmentIndexObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(Me...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaSegmentObject`

```

export struct MetaSegmentObject final : public MetaObject {
    MetaSegmentObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaType::kS...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaTableIndexObject`

```

export struct MetaTableIndexObject final : public MetaObject {
    MetaTableIndexObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaTy...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaTableObject`

```

export struct MetaTableObject final : public MetaObject {
    MetaTableObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaType::kTable...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaTree`

```

export struct MetaTree {
    static std::shared_ptr<MetaTree> MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys);
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MetaType`

```
export struct MetaObject {
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
    virtual ~...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `MyHash`

```

    struct MyHash {
        template <typename T, typename... Ts>
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `map`

```

    std::map<std::string, std::shared_ptr<MetaObject>> table_map_;
    std::map<std::string, std::shared_ptr<MetaKey>> tag_map_;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `meta_key`

```
import :meta_type;
import :meta_key;
import :infinity_type;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `meta_key_`

```
export struct MetaObject {
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
    virtual ~...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `meta_keys`

```
export struct MetaTree {
    static std::shared_ptr<MetaTree> MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys);

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `meta_tree`

```

export module infinity_core:meta_tree;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `meta_type`

```

import :meta_type;
import :meta_key;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `metas_`

```
    std::map<std::string, std::shared_ptr<MetaPmObject>> pm_object_map_{};
    std::vector<std::shared_ptr<MetaKey>> metas_;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](meta_tree_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `nlohmann`

```
    virtual ~MetaObject() = default;
    virtual nlohmann::json ToJson() const = 0;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `noexcept`

```
        template <typename T> // is_tuple_like
        size_t operator()(const T &tuple) const noexcept {
            return std::apply([](auto &&...e...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `nullptr`

```
    MetaType type_{MetaType::kInvalid};
    std::shared_ptr<MetaKey> meta_key_{nullptr};
};
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## O

### `object_`

```

    std::shared_ptr<MetaKey> object_{};
    std::map<std::string, std::shared_ptr<MetaKey>> path_map_{};
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `operator`

```
        template <typename T> // is_tuple_like
        size_t operator()(const T &tuple) const noexcept {
            return std::apply([](auto &&...e...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `optional`

```
    void Prepare();
    static bool PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str);
    bool CheckData(...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## P

### `PathFilter`

```
    void Prepare();
    static bool PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str);
    bool CheckData(...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `Prepare`

```
public:
    void Prepare();
    static bool PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str);
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `path`

```
    std::shared_ptr<MetaKey> object_{};
    std::map<std::string, std::shared_ptr<MetaKey>> path_map_{};
};
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `path_map_`

```
    std::shared_ptr<MetaKey> object_{};
    std::map<std::string, std::shared_ptr<MetaKey>> path_map_{};
};
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `pm_object_map_`

```
    std::map<std::string, std::shared_ptr<MetaDBObject>> db_map_{};
    std::map<std::string, std::shared_ptr<MetaPmObject>> pm_object_map_{};
    std...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `public`

```

export struct MetaDBObject final : public MetaObject {
    MetaDBObject(const std::shared_ptr<MetaKey> &meta_key) : MetaObject(MetaType::kDB, meta_ke...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## R

### `RestoreDbCache`

```

    std::shared_ptr<DbCache> RestoreDbCache(Storage *storage_ptr) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `RestoreSystemCache`

```
    // std::vector<MetaTableObject *> ListTables() const;
    std::unique_ptr<SystemCache> RestoreSystemCache(Storage *storage_ptr) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `RestoreTableCache`

```
    size_t GetCurrentSegmentRowCount(Storage *storage_ptr) const;
    std::shared_ptr<TableCache> RestoreTableCache(Storage *storage_ptr) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `RestoreTableIndexCache`

```
    nlohmann::json ToJson() const final;
    std::shared_ptr<TableIndexCache> RestoreTableIndexCache(Storage *storage_ptr) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `return`

```
        static size_t GetHash(T &&t, Ts &&...args) {
            return std::hash<std::decay_t<T>>{}(t) ^ (... ^ (std::hash<std::decay_t<Ts>>{}(args) ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `SegmentCache`

```
class TableCache;
class SegmentCache;
class TableIndexCache;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `SegmentExistInMetas`

```

    bool SegmentExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `SegmentID`

```
    // const std::string &GetTableName() const;
    SegmentID GetNextSegmentID() const;
    SegmentID GetUnsealedSegmentID() const;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `SegmentIndexExistInMetas`

```

    bool SegmentIndexExistInMetas(const std::string &db_id_str,
                                  const std::string &table_id_str,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `Storage`

```

class Storage;
class SystemCache;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `SystemCache`

```
class Storage;
class SystemCache;
class DbCache;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `segment_dic_`

```
    // std::unordered_map<MetaType, std::tuple<std::string, std::string, SegmentID>> table_dic_;
    std::unordered_set<std::tuple<std::string, std::s...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `segment_id`

```

    bool SegmentExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `segment_index_dic_`

```
    std::unordered_set<std::tuple<std::string, std::string, std::string>, MyHash> index_dic_;
    std::unordered_set<std::tuple<std::string, std::stri...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `segment_map_`

```
    std::map<std::string, std::shared_ptr<MetaKey>> column_map_;
    std::map<SegmentID, std::shared_ptr<MetaObject>> segment_map_;
    std::map<std::...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `shared_ptr`

```
export struct MetaObject {
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
    virtual ~...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `size_t`

```
    SegmentID GetUnsealedSegmentID() const;
    size_t GetCurrentSegmentRowCount(Storage *storage_ptr) const;
    std::shared_ptr<TableCache> RestoreT...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `static`

```
export struct MetaTree {
    static std::shared_ptr<MetaTree> MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys);

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `storage_ptr`

```

    std::shared_ptr<DbCache> RestoreDbCache(Storage *storage_ptr) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `string`

```

    std::map<std::string, std::shared_ptr<MetaObject>> table_map_;
    std::map<std::string, std::shared_ptr<MetaKey>> tag_map_;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `string_view`

```
    void Prepare();
    static bool PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str);
    bool CheckData(...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `struct`

```

export struct MetaObject {
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `system_tag_map_`

```

    std::map<std::string, std::string> system_tag_map_{};
    std::map<std::string, std::shared_ptr<MetaDBObject>> db_map_{};
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `TableCache`

```
class DbCache;
class TableCache;
class SegmentCache;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `TableIndexCache`

```
class SegmentCache;
class TableIndexCache;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `ToJson`

```
    virtual ~MetaObject() = default;
    virtual nlohmann::json ToJson() const = 0;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `table_dic_`

```

    // std::unordered_map<MetaType, std::tuple<std::string, std::string, SegmentID>> table_dic_;
    std::unordered_set<std::tuple<std::string, std::...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `table_id_str`

```

    bool SegmentExistInMetas(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `table_map_`

```

    std::map<std::string, std::shared_ptr<MetaObject>> table_map_;
    std::map<std::string, std::shared_ptr<MetaKey>> tag_map_;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `tag`

```
    std::map<std::string, std::shared_ptr<MetaObject>> table_map_;
    std::map<std::string, std::shared_ptr<MetaKey>> tag_map_;
};
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `tag_map_`

```
    std::map<std::string, std::shared_ptr<MetaObject>> table_map_;
    std::map<std::string, std::shared_ptr<MetaKey>> tag_map_;
};
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `template`

```
    struct MyHash {
        template <typename T, typename... Ts>
        static size_t GetHash(T &&t, Ts &&...args) {
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `tuple`

```

        template <typename T> // is_tuple_like
        size_t operator()(const T &tuple) const noexcept {
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `type`

```

import :meta_type;
import :meta_key;
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `type_`

```
export struct MetaObject {
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
    virtual ~...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `typename`

```
    struct MyHash {
        template <typename T, typename... Ts>
        static size_t GetHash(T &&t, Ts &&...args) {
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `unique_ptr`

```
    // std::vector<MetaTableObject *> ListTables() const;
    std::unique_ptr<SystemCache> RestoreSystemCache(Storage *storage_ptr) const;

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `unordered_map`

```

    // std::unordered_map<MetaType, std::tuple<std::string, std::string, SegmentID>> table_dic_;
    std::unordered_set<std::tuple<std::string, std::...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `unordered_set`

```
    bool CheckData(const std::string &path);
    static std::unordered_set<std::string> GetDataVfsPathSet();
    static std::unordered_set<std::string...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `vector`

```
export struct MetaTree {
    static std::shared_ptr<MetaTree> MakeMetaTree(const std::vector<std::shared_ptr<MetaKey>> &meta_keys);

```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `virtual`

```
    MetaObject(MetaType type, const std::shared_ptr<MetaKey> &meta_key) : type_(type), meta_key_(meta_key) {}
    virtual ~MetaObject() = default;
   ...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `void`

```
public:
    void Prepare();
    static bool PathFilter(std::string_view path, CheckStmtType tag, std::optional<std::string> db_table_str);
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_tree_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_tree_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
