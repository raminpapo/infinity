# Keywords Index: kv_code.cppm

**Source:** `src/storage/common/kv_code.cppm`
**Total Keywords:** 177

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `BlockID`

```
    CatalogTableSegmentTagKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, const std::string &tag_name);
    static st...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `block_id`

```
    CatalogTableSegmentTagKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, const std::string &tag_name);
    static st...
```

[↑ Back to docs](kv_code_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogDbKey`

```
public:
    static std::string CatalogDbKey(const std::string &db_name, TxnTimeStamp ts);
    static std::string CatalogDbPrefix(const std::string &db...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogDbPrefix`

```
    static std::string CatalogDbKey(const std::string &db_name, TxnTimeStamp ts);
    static std::string CatalogDbPrefix(const std::string &db_name);
...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogDbTablePrefix`

```
    static std::string CatalogTablePrefix(const std::string &db_id, const std::string &table_name);
    static std::string CatalogDbTablePrefix(const ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogDbTagKey`

```

    static std::string CatalogDbTagKey(const std::string &db_id, const std::string &tag_name);
    static std::string CatalogDbTagPrefix(const std::s...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogDbTagPrefix`

```
    static std::string CatalogDbTagKey(const std::string &db_id, const std::string &tag_name);
    static std::string CatalogDbTagPrefix(const std::st...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIdxChunkKey`

```
    static std::string
    CatalogIdxChunkKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIdxChunkPrefix`

```
    static std::string
    CatalogIdxChunkPrefix(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIdxChunkTagKey`

```
    CatalogIdxChunkPrefix(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id);
    static std::s...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIdxSegmentKey`

```

    static std::string CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id)...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIdxSegmentKeyPrefix`

```
    static std::string CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id);...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIdxSegmentTagKey`

```
    static std::string CatalogIdxSegmentKeyPrefix(const std::string &db_id, const std::string &table_id, const std::string &index_id);
    static std:...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIndexKey`

```

    static std::string CatalogIndexKey(const std::string &db_id, const std::string &table_id, const std::string &index_name, TxnTimeStamp ts);
    st...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIndexPrefix`

```
    static std::string CatalogIndexKey(const std::string &db_id, const std::string &table_id, const std::string &index_name, TxnTimeStamp ts);
    sta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogIndexTagKey`

```
    static std::string
    CatalogIndexTagKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, const std::string &t...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableIndexPrefix`

```
    static std::string CatalogIndexPrefix(const std::string &db_id, const std::string &table_id, const std::string &index_name);
    static std::strin...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableKey`

```

    static std::string CatalogTableKey(const std::string &db_id, const std::string &table_name, TxnTimeStamp ts);
    static std::string CatalogTable...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTablePrefix`

```
    static std::string CatalogTableKey(const std::string &db_id, const std::string &table_name, TxnTimeStamp ts);
    static std::string CatalogTableP...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableSegmentBlockColumnTagKey`

```
                                                      const std::string &tag_name);
    static std::string CatalogTableSegmentBlockColumnTagKey(const ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableSegmentBlockKey`

```
    CatalogTableSegmentTagKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, const std::string &tag_name);
    static st...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableSegmentBlockKeyPrefix`

```
    static std::string CatalogTableSegmentBlockKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, BlockID block_id);
   ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableSegmentBlockTagKey`

```
    static std::string CatalogTableSegmentBlockKeyPrefix(const std::string &db_id, const std::string &table_id, SegmentID segment_id);
    static std:...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableSegmentKey`

```

    static std::string CatalogTableSegmentKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id);
    static std::string Ca...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableSegmentKeyPrefix`

```
    static std::string CatalogTableSegmentKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id);
    static std::string Cat...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableSegmentTagKey`

```
    static std::string
    CatalogTableSegmentTagKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, const std::string &t...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `CatalogTableTagKey`

```

    static std::string CatalogTableTagKey(const std::string &db_id, const std::string &table_id, const std::string &tag_name);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `ChunkID`

```
    static std::string
    CatalogIdxChunkKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `ColumnDef`

```
                                          BlockID block_id,
                                          const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `ColumnID`

```
                                                            BlockID block_id,
                                                            ColumnID col...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `catalog`

```
    static std::string CatalogDbPrefix(const std::string &db_name);
    static constexpr std::string kCatalogDbHeader = "catalog|db|";

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `chunk_id`

```
    static std::string
    CatalogIdxChunkKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `class`

```

enum class KeyType {
    kDb,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `column_id`

```
    static std::string
    TableColumnTagKey(const std::string &db_id, const std::string &table_id, const std::string &column_id, const std::string &t...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `column_name`

```

    static std::string TableColumnKey(const std::string &db_id, const std::string &table_id, const std::string &column_name, TxnTimeStamp ts);
    st...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `commit_ts`

```

    static std::string DropDBKey(const std::string &db_name, const TxnTimeStamp &commit_ts, const std::string &db_id_str);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `const`

```

    std::string ToString() const;
};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `constexpr`

```
    static std::string CatalogDbPrefix(const std::string &db_name);
    static constexpr std::string kCatalogDbHeader = "catalog|db|";

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `create_ts`

```
    static std::string
    DropTableKey(const std::string &db_id_str, const std::string &table_name, const std::string &table_id_str, TxnTimeStamp cre...
```

[↑ Back to docs](kv_code_cppm_docs.md)


## D

### `DatabaseKey`

```

    static std::string DatabaseKey(const std::string &db_name, TxnTimeStamp ts);
    static std::string DatabasePrefix(const std::string &db_name);
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DatabasePrefix`

```
    static std::string DatabaseKey(const std::string &db_name, TxnTimeStamp ts);
    static std::string DatabasePrefix(const std::string &db_name);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DropBlockColumnKey`

```

    static std::string DropBlockColumnKey(const std::string &db_id_str,
                                          const std::string &table_id_str,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DropChunkIndexKey`

```

    static std::string DropChunkIndexKey(const std::string &db_id_str,
                                         const std::string &table_id_str,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DropDBKey`

```

    static std::string DropDBKey(const std::string &db_name, const TxnTimeStamp &commit_ts, const std::string &db_id_str);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DropSegmentIndexKey`

```
    static std::string
    DropSegmentIndexKey(const std::string &db_id_str, const std::string &table_id_str, const std::string &index_id_str, Segment...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DropSegmentKey`

```

    static std::string DropSegmentKey(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DropTableColumnKey`

```
    static std::string
    DropTableColumnKey(const std::string &db_id_str, const std::string &table_id_str, const std::string &column_name, TxnTimeSt...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DropTableIndexKey`

```

    static std::string DropTableIndexKey(const std::string &db_id_str,
                                         const std::string &table_id_str,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `DropTableKey`

```
    static std::string
    DropTableKey(const std::string &db_id_str, const std::string &table_name, const std::string &table_id_str, TxnTimeStamp cre...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `db_id`

```
    KeyDbTag() : KeyBase(KeyType::kDbTag) {}
    std::string db_id_{};
    std::string tag_name_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `db_id_`

```
    KeyDbTag() : KeyBase(KeyType::kDbTag) {}
    std::string db_id_{};
    std::string tag_name_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `db_id_str`

```

    static std::string DropDBKey(const std::string &db_name, const TxnTimeStamp &commit_ts, const std::string &db_id_str);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `db_name`

```
    KeyDb() : KeyBase(KeyType::kDb) {}
    std::string db_name_{};
    TxnTimeStamp ts_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `db_name_`

```
    KeyDb() : KeyBase(KeyType::kDb) {}
    std::string db_name_{};
    TxnTimeStamp ts_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_code_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `enum`

```

enum class KeyType {
    kDb,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `export`

```

export module infinity_core:kv_code;

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `index_id`

```
    std::string table_id_{};
    std::string index_id_{};
    std::string tag_name_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `index_id_`

```
    std::string table_id_{};
    std::string index_id_{};
    std::string tag_name_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `index_id_str`

```
                                         const TxnTimeStamp &commit_ts,
                                         const std::string &index_id_str);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `index_name`

```
    std::string table_id_{};
    std::string index_name_{};
    TxnTimeStamp ts_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `index_name_`

```
    std::string table_id_{};
    std::string index_name_{};
    TxnTimeStamp ts_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `infinity`

```

export module infinity_core:kv_code;

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:kv_code;

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](kv_code_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyBase`

```

export struct KeyBase {
    KeyBase(KeyType key_type) : key_type_(key_type) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyDb`

```

export struct KeyDb : public KeyBase {
    KeyDb() : KeyBase(KeyType::kDb) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyDbTag`

```

export struct KeyDbTag : public KeyBase {
    KeyDbTag() : KeyBase(KeyType::kDbTag) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyEncode`

```

export class KeyEncode {
public:
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyIndex`

```

export struct KeyIndex : public KeyBase {
    KeyIndex() : KeyBase(KeyType::kIndex) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyIndexTag`

```

export struct KeyIndexTag : public KeyBase {
    KeyIndexTag() : KeyBase(KeyType::kIndexTag) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyTable`

```

export struct KeyTable : public KeyBase {
    KeyTable() : KeyBase(KeyType::kTable) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyTableTag`

```

export struct KeyTableTag : public KeyBase {
    KeyTableTag() : KeyBase(KeyType::kTableTag) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `KeyType`

```

enum class KeyType {
    kDb,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `key`

```
export struct KeyBase {
    KeyBase(KeyType key_type) : key_type_(key_type) {}
    KeyType key_type_{KeyType::kInvalid};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `key_type`

```
export struct KeyBase {
    KeyBase(KeyType key_type) : key_type_(key_type) {}
    KeyType key_type_{KeyType::kInvalid};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `key_type_`

```
export struct KeyBase {
    KeyBase(KeyType key_type) : key_type_(key_type) {}
    KeyType key_type_{KeyType::kInvalid};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `kv_code`

```

export module infinity_core:kv_code;

```

[↑ Back to docs](kv_code_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_code_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](kv_code_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_cppm_docs.md)


## P

### `PMObjectKey`

```

    static std::string PMObjectKey(const std::string &key);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `PMObjectPrefix`

```

    static std::string PMObjectPrefix();

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `PMObjectStatKey`

```

    static std::string PMObjectStatKey(const std::string &key);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `PMObjectStatPrefix`

```

    static std::string PMObjectStatPrefix();

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `public`

```

export struct KeyDb : public KeyBase {
    KeyDb() : KeyBase(KeyType::kDb) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)


## R

### `RenameTableKey`

```
    static std::string
    RenameTableKey(const std::string &db_id_str, const std::string &table_name, const std::string &table_id_str, TxnTimeStamp c...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `SegmentID`

```

    static std::string CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id)...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `segment_id`

```

    static std::string CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id)...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `shared_ptr`

```
                                          BlockID block_id,
                                          const std::shared_ptr<ColumnDef> &column_def);

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `static`

```
public:
    static std::string CatalogDbKey(const std::string &db_name, TxnTimeStamp ts);
    static std::string CatalogDbPrefix(const std::string &db...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `string`

```
    KeyDb() : KeyBase(KeyType::kDb) {}
    std::string db_name_{};
    TxnTimeStamp ts_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `struct`

```

export struct KeyBase {
    KeyBase(KeyType key_type) : key_type_(key_type) {}
```

[↑ Back to docs](kv_code_cppm_docs.md)


## T

### `TableColumnKey`

```

    static std::string TableColumnKey(const std::string &db_id, const std::string &table_id, const std::string &column_name, TxnTimeStamp ts);
    st...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableColumnPrefix`

```
    static std::string TableColumnKey(const std::string &db_id, const std::string &table_id, const std::string &column_name, TxnTimeStamp ts);
    sta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableColumnTagKey`

```
    static std::string
    TableColumnTagKey(const std::string &db_id, const std::string &table_id, const std::string &column_id, const std::string &t...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableIndexChunkKey`

```

    static std::string TableIndexChunkKey(const std::string &db_name,
                                          const std::string &tbl_name,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableIndexChunkKeyPrefix`

```
                                          TxnTimeStamp ts);
    static std::string TableIndexChunkKeyPrefix(const std::string &db_name, const std::str...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableIndexKey`

```

    static std::string TableIndexKey(const std::string &db_name, const std::string &tbl_name, const std::string &index_name, TxnTimeStamp ts);
    st...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableIndexKeyPrefix`

```
    static std::string TableIndexKey(const std::string &db_name, const std::string &tbl_name, const std::string &index_name, TxnTimeStamp ts);
    sta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableIndexSegmentKey`

```

    static std::string TableIndexSegmentKey(const std::string &db_name,
                                            const std::string &tbl_name,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableIndexSegmentKeyPrefix`

```
                                            TxnTimeStamp ts);
    static std::string TableIndexSegmentKeyPrefix(const std::string &db_name, const std:...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableKey`

```

    static std::string CatalogTableKey(const std::string &db_id, const std::string &table_name, TxnTimeStamp ts);
    static std::string CatalogTable...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableKeyPrefix`

```
    static std::string TableKey(const std::string &db_name, const std::string &tbl_name, TxnTimeStamp ts);
    static std::string TableKeyPrefix(const...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableSegmentBlockColumnKey`

```

    static std::string TableSegmentBlockColumnKey(const std::string &db_name,
                                                  const std::string &tb...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableSegmentBlockColumnKeyPrefix`

```
                                                  TxnTimeStamp ts);
    static std::string TableSegmentBlockColumnKeyPrefix(const std::string &db_name...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableSegmentBlockKey`

```
    CatalogTableSegmentTagKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, const std::string &tag_name);
    static st...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableSegmentBlockKeyPrefix`

```
    static std::string CatalogTableSegmentBlockKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, BlockID block_id);
   ...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableSegmentKey`

```

    static std::string CatalogTableSegmentKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id);
    static std::string Ca...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TableSegmentKeyPrefix`

```
    static std::string CatalogTableSegmentKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id);
    static std::string Cat...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `ToString`

```

    std::string ToString() const;
};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `TxnTimeStamp`

```
    std::string db_name_{};
    TxnTimeStamp ts_{};

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `table_id`

```
    std::string db_id_{};
    std::string table_id_{};
    std::string tag_name_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `table_id_`

```
    std::string db_id_{};
    std::string table_id_{};
    std::string tag_name_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `table_id_str`

```
    static std::string
    DropTableKey(const std::string &db_id_str, const std::string &table_name, const std::string &table_id_str, TxnTimeStamp cre...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `table_name`

```
    std::string db_id_{};
    std::string table_name_{};
    TxnTimeStamp ts_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `table_name_`

```
    std::string db_id_{};
    std::string table_name_{};
    TxnTimeStamp ts_{};
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `tag_name`

```
    std::string db_id_{};
    std::string tag_name_{};

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `tag_name_`

```
    std::string db_id_{};
    std::string tag_name_{};

```

[↑ Back to docs](kv_code_cppm_docs.md)

### `tbl_name`

```

    static std::string TableKey(const std::string &db_name, const std::string &tbl_name, TxnTimeStamp ts);
    static std::string TableKeyPrefix(cons...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `ts_`

```
    std::string db_name_{};
    TxnTimeStamp ts_{};

```

[↑ Back to docs](kv_code_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
