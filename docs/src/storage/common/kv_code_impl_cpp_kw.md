# Keywords Index: kv_code_impl.cpp

**Source:** `src/storage/common/kv_code_impl.cpp`
**Total Keywords:** 184

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `BlockID`

```
}
std::string KeyEncode::CatalogTableSegmentBlockKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, BlockID block_id) {
...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `blk`

```
std::string KeyEncode::CatalogTableSegmentBlockKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, BlockID block_id) {
  ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `blk_col`

```
                                                            const std::string &tag_name) {
    return fmt::format("blk_col|{}|{}|{}|{}|{}|{}", db_id, ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `block_id`

```
}
std::string KeyEncode::CatalogTableSegmentBlockKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, BlockID block_id) {
...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogDbKey`

```

std::string KeyEncode::CatalogDbKey(const std::string &db_name, TxnTimeStamp ts) { return fmt::format("catalog|db|{}|{}", db_name, ts); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogDbPrefix`

```

std::string KeyEncode::CatalogDbPrefix(const std::string &db_name) { return fmt::format("catalog|db|{}|", db_name); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogDbTablePrefix`

```
}
std::string KeyEncode::CatalogDbTablePrefix(const std::string &db_id) { return fmt::format("catalog|tbl|{}|", db_id); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogDbTagKey`

```

std::string KeyEncode::CatalogDbTagKey(const std::string &db_id, const std::string &tag_name) { return fmt::format("db|{}|{}", db_id, tag_name); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogDbTagPrefix`

```

std::string KeyEncode::CatalogDbTagPrefix(const std::string &db_id, const std::string &tag_name) { return fmt::format("db|{}|{}|", db_id, tag_name); ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIdxChunkKey`

```

std::string KeyEncode::CatalogIdxChunkKey(const std::string &db_id,
                                          const std::string &table_id,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIdxChunkPrefix`

```
std::string
KeyEncode::CatalogIdxChunkPrefix(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id)...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIdxChunkTagKey`

```

std::string KeyEncode::CatalogIdxChunkTagKey(const std::string &db_id,
                                             const std::string &table_id,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIdxSegmentKey`

```
std::string
KeyEncode::CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id) ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIdxSegmentKeyPrefix`

```

std::string KeyEncode::CatalogIdxSegmentKeyPrefix(const std::string &db_id, const std::string &table_id, const std::string &index_id) {
    return fm...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIdxSegmentTagKey`

```

std::string KeyEncode::CatalogIdxSegmentTagKey(const std::string &db_id,
                                               const std::string &table_id,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIndexKey`

```

std::string KeyEncode::CatalogIndexKey(const std::string &db_id, const std::string &table_id, const std::string &index_name, TxnTimeStamp ts) {
    r...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIndexPrefix`

```
}
std::string KeyEncode::CatalogIndexPrefix(const std::string &db_id, const std::string &table_id, const std::string &index_name) {
    return fmt::fo...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogIndexTagKey`

```
std::string
KeyEncode::CatalogIndexTagKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, const std::string &tag_n...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableIndexPrefix`

```
}
std::string KeyEncode::CatalogTableIndexPrefix(const std::string &db_id, const std::string &table_id) {
    return fmt::format("catalog|idx|{}|{}|",...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableKey`

```

std::string KeyEncode::CatalogTableKey(const std::string &db_id, const std::string &table_name, TxnTimeStamp ts) {
    return fmt::format("catalog|tb...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTablePrefix`

```

std::string KeyEncode::CatalogTablePrefix(const std::string &db_id, const std::string &table_name) {
    return fmt::format("catalog|tbl|{}|{}|", db_...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableSegmentBlockColumnTagKey`

```
}
std::string KeyEncode::CatalogTableSegmentBlockColumnTagKey(const std::string &db_id,
                                                            co...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableSegmentBlockKey`

```
}
std::string KeyEncode::CatalogTableSegmentBlockKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, BlockID block_id) {
...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableSegmentBlockKeyPrefix`

```
}
std::string KeyEncode::CatalogTableSegmentBlockKeyPrefix(const std::string &db_id, const std::string &table_id, SegmentID segment_id) {
    return f...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableSegmentBlockTagKey`

```
}
std::string KeyEncode::CatalogTableSegmentBlockTagKey(const std::string &db_id,
                                                      const std::str...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableSegmentKey`

```

std::string KeyEncode::CatalogTableSegmentKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id) {
    return fmt::format("...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableSegmentKeyPrefix`

```
}
std::string KeyEncode::CatalogTableSegmentKeyPrefix(const std::string &db_id, const std::string &table_id) {
    return fmt::format("catalog|seg|{}|...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableSegmentTagKey`

```
std::string
KeyEncode::CatalogTableSegmentTagKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, const std::string &tag_n...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `CatalogTableTagKey`

```

std::string KeyEncode::CatalogTableTagKey(const std::string &db_id, const std::string &table_id, const std::string &tag_name) {
    return fmt::forma...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `ChunkID`

```
                                          SegmentID segment_id,
                                          ChunkID chunk_id) {
    return fmt::format("...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `ColumnDef`

```
                                          BlockID block_id,
                                          const std::shared_ptr<ColumnDef> &column_def) {
...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `ColumnID`

```
                                                            BlockID block_id,
                                                            ColumnID col...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `catalog`

```

std::string KeyEncode::CatalogDbKey(const std::string &db_name, TxnTimeStamp ts) { return fmt::format("catalog|db|{}|{}", db_name, ts); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `chunk_id`

```
                                          SegmentID segment_id,
                                          ChunkID chunk_id) {
    return fmt::format("...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `col`

```

import column_def;

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `column_def`

```

import column_def;

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `column_id`

```
std::string
KeyEncode::TableColumnTagKey(const std::string &db_id, const std::string &table_id, const std::string &column_id, const std::string &tag_n...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `column_name`

```

std::string KeyEncode::TableColumnKey(const std::string &db_id, const std::string &table_id, const std::string &column_name, TxnTimeStamp ts) {
    r...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `commit_ts`

```

std::string KeyEncode::DropDBKey(const std::string &db_name, const TxnTimeStamp &commit_ts, const std::string &db_id_str) {
    return fmt::format("d...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `const`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `create_ts`

```
std::string
KeyEncode::DropTableKey(const std::string &db_id_str, const std::string &table_name, const std::string &table_id_str, TxnTimeStamp create_...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## D

### `DatabaseKey`

```

std::string KeyEncode::DatabaseKey(const std::string &db_name, TxnTimeStamp ts) { return fmt::format("db|{}|{}", db_name, ts); }
std::string KeyEncod...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DatabasePrefix`

```
std::string KeyEncode::DatabaseKey(const std::string &db_name, TxnTimeStamp ts) { return fmt::format("db|{}|{}", db_name, ts); }
std::string KeyEncode...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DropBlockColumnKey`

```

std::string KeyEncode::DropBlockColumnKey(const std::string &db_id_str,
                                          const std::string &table_id_str,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DropChunkIndexKey`

```

std::string KeyEncode::DropChunkIndexKey(const std::string &db_id_str,
                                         const std::string &table_id_str,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DropDBKey`

```

std::string KeyEncode::DropDBKey(const std::string &db_name, const TxnTimeStamp &commit_ts, const std::string &db_id_str) {
    return fmt::format("d...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DropSegmentIndexKey`

```
std::string
KeyEncode::DropSegmentIndexKey(const std::string &db_id_str, const std::string &table_id_str, const std::string &index_id_str, SegmentID s...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DropSegmentKey`

```

std::string KeyEncode::DropSegmentKey(const std::string &db_id_str, const std::string &table_id_str, SegmentID segment_id) {
    return fmt::format("...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DropTableColumnKey`

```
std::string
KeyEncode::DropTableColumnKey(const std::string &db_id_str, const std::string &table_id_str, const std::string &column_name, TxnTimeStamp ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DropTableIndexKey`

```

std::string KeyEncode::DropTableIndexKey(const std::string &db_id_str,
                                         const std::string &table_id_str,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `DropTableKey`

```
std::string
KeyEncode::DropTableKey(const std::string &db_id_str, const std::string &table_name, const std::string &table_id_str, TxnTimeStamp create_...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `db_id`

```

std::string KeyDbTag::ToString() const { return fmt::format("db|{}|{}", db_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `db_id_`

```

std::string KeyDbTag::ToString() const { return fmt::format("db|{}|{}", db_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `db_id_str`

```

std::string KeyEncode::DropDBKey(const std::string &db_name, const TxnTimeStamp &commit_ts, const std::string &db_id_str) {
    return fmt::format("d...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `db_name`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `db_name_`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `drop`

```
std::string KeyEncode::DropDBKey(const std::string &db_name, const TxnTimeStamp &commit_ts, const std::string &db_id_str) {
    return fmt::format("dr...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `dump`

```
                                          const std::shared_ptr<ColumnDef> &column_def) {
    return fmt::format("drop|blk_col|{}/{}/{}/{}/{}", db_id_...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `fmt`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `format`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `idx`

```

std::string KeyIndexTag::ToString() const { return fmt::format("idx|{}|{}|{}|{}", db_id_, table_id_, index_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `idx_chunk`

```
                                          ChunkID chunk_id) {
    return fmt::format("idx_chunk|{}|{}|{}|{}|{}", db_id, table_id, index_id, segment_id...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `idx_seg`

```
KeyEncode::CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id) {
    return...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `import`

```

import :kv_code;
import :infinity_exception;
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `index_id`

```

std::string KeyIndexTag::ToString() const { return fmt::format("idx|{}|{}|{}|{}", db_id_, table_id_, index_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `index_id_`

```

std::string KeyIndexTag::ToString() const { return fmt::format("idx|{}|{}|{}|{}", db_id_, table_id_, index_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `index_id_str`

```
                                         const TxnTimeStamp &commit_ts,
                                         const std::string &index_id_str) {
  ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `index_name`

```

std::string KeyIndex::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_id_, index_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `index_name_`

```

std::string KeyIndex::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_id_, index_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:kv_code.impl;

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:kv_code.impl;

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `infinity_exception`

```
import :kv_code;
import :infinity_exception;

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `KeyDb`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `KeyDbTag`

```

std::string KeyDbTag::ToString() const { return fmt::format("db|{}|{}", db_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `KeyEncode`

```

std::string KeyEncode::CatalogDbKey(const std::string &db_name, TxnTimeStamp ts) { return fmt::format("catalog|db|{}|{}", db_name, ts); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `KeyIndex`

```

std::string KeyIndex::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_id_, index_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `KeyIndexTag`

```

std::string KeyIndexTag::ToString() const { return fmt::format("idx|{}|{}|{}|{}", db_id_, table_id_, index_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `KeyTable`

```

std::string KeyTable::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `key`

```

std::string KeyEncode::PMObjectKey(const std::string &key) { return fmt::format("pm|object|{}", key); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `kv_code`

```

module infinity_core:kv_code.impl;

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `module`

```

module infinity_core:kv_code.impl;

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## O

### `object`

```

std::string KeyEncode::PMObjectPrefix() { return "pm|object|"; }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `object_stat`

```

std::string KeyEncode::PMObjectStatPrefix() { return "pm|object_stat|"; }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## P

### `PMObjectKey`

```

std::string KeyEncode::PMObjectKey(const std::string &key) { return fmt::format("pm|object|{}", key); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `PMObjectPrefix`

```

std::string KeyEncode::PMObjectPrefix() { return "pm|object|"; }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `PMObjectStatKey`

```

std::string KeyEncode::PMObjectStatKey(const std::string &key) { return fmt::format("pm|object_stat|{}", key); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `PMObjectStatPrefix`

```

std::string KeyEncode::PMObjectStatPrefix() { return "pm|object_stat|"; }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## R

### `RenameTableKey`

```
std::string
KeyEncode::RenameTableKey(const std::string &db_id_str, const std::string &table_name, const std::string &table_id_str, TxnTimeStamp creat...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `return`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `SegmentID`

```
std::string
KeyEncode::CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id) ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `seg`

```
std::string
KeyEncode::CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id) ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `segment_id`

```
std::string
KeyEncode::CatalogIdxSegmentKey(const std::string &db_id, const std::string &table_id, const std::string &index_id, SegmentID segment_id) ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `shared_ptr`

```
                                          BlockID block_id,
                                          const std::shared_ptr<ColumnDef> &column_def) {
...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `string`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## T

### `TableColumnKey`

```

std::string KeyEncode::TableColumnKey(const std::string &db_id, const std::string &table_id, const std::string &column_name, TxnTimeStamp ts) {
    r...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableColumnPrefix`

```

std::string KeyEncode::TableColumnPrefix(const std::string &db_id, const std::string &table_id) {
    return fmt::format("tbl|col|{}|{}|", db_id, tab...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableColumnTagKey`

```
std::string
KeyEncode::TableColumnTagKey(const std::string &db_id, const std::string &table_id, const std::string &column_id, const std::string &tag_n...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableIndexChunkKey`

```

std::string KeyEncode::TableIndexChunkKey(const std::string &db_name,
                                          const std::string &tbl_name,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableIndexChunkKeyPrefix`

```
}
std::string KeyEncode::TableIndexChunkKeyPrefix(const std::string &db_name, const std::string &tbl_name, const std::string &index_name) {
    return...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableIndexKey`

```

std::string KeyEncode::TableIndexKey(const std::string &db_name, const std::string &tbl_name, const std::string &index_name, TxnTimeStamp ts) {
    r...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableIndexKeyPrefix`

```
}
std::string KeyEncode::TableIndexKeyPrefix(const std::string &db_name, const std::string &tbl_name, const std::string &index_name) {
    return fmt:...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableIndexSegmentKey`

```

std::string KeyEncode::TableIndexSegmentKey(const std::string &db_name,
                                            const std::string &tbl_name,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableIndexSegmentKeyPrefix`

```

std::string KeyEncode::TableIndexSegmentKeyPrefix(const std::string &db_name, const std::string &tbl_name, const std::string &index_name) {
    retur...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableKey`

```

std::string KeyEncode::CatalogTableKey(const std::string &db_id, const std::string &table_name, TxnTimeStamp ts) {
    return fmt::format("catalog|tb...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableKeyPrefix`

```
}
std::string KeyEncode::TableKeyPrefix(const std::string &db_name, const std::string &tbl_name) {
    return fmt::format("tbl|{}|{}|", db_name, tbl_n...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableSegmentBlockColumnKey`

```

std::string KeyEncode::TableSegmentBlockColumnKey(const std::string &db_name,
                                                  const std::string &tb...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableSegmentBlockColumnKeyPrefix`

```
}
std::string KeyEncode::TableSegmentBlockColumnKeyPrefix(const std::string &db_name,
                                                        const st...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableSegmentBlockKey`

```
}
std::string KeyEncode::CatalogTableSegmentBlockKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id, BlockID block_id) {
...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableSegmentBlockKeyPrefix`

```
}
std::string KeyEncode::CatalogTableSegmentBlockKeyPrefix(const std::string &db_id, const std::string &table_id, SegmentID segment_id) {
    return f...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableSegmentKey`

```

std::string KeyEncode::CatalogTableSegmentKey(const std::string &db_id, const std::string &table_id, SegmentID segment_id) {
    return fmt::format("...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TableSegmentKeyPrefix`

```
}
std::string KeyEncode::CatalogTableSegmentKeyPrefix(const std::string &db_id, const std::string &table_id) {
    return fmt::format("catalog|seg|{}|...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `ToJson`

```
                                          const std::shared_ptr<ColumnDef> &column_def) {
    return fmt::format("drop|blk_col|{}/{}/{}/{}/{}", db_id_...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `ToString`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `TxnTimeStamp`

```

std::string KeyEncode::CatalogDbKey(const std::string &db_name, TxnTimeStamp ts) { return fmt::format("catalog|db|{}|{}", db_name, ts); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `table_id`

```

std::string KeyIndex::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_id_, index_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `table_id_`

```

std::string KeyIndex::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_id_, index_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `table_id_str`

```
std::string
KeyEncode::DropTableKey(const std::string &db_id_str, const std::string &table_name, const std::string &table_id_str, TxnTimeStamp create_...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `table_name`

```

std::string KeyTable::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `table_name_`

```

std::string KeyTable::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `tag_name`

```

std::string KeyDbTag::ToString() const { return fmt::format("db|{}|{}", db_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `tag_name_`

```

std::string KeyDbTag::ToString() const { return fmt::format("db|{}|{}", db_id_, tag_name_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `tbl`

```

std::string KeyTable::ToString() const { return fmt::format("tbl|{}|{}|{}", db_id_, table_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `tbl_col`

```
KeyEncode::DropTableColumnKey(const std::string &db_id_str, const std::string &table_id_str, const std::string &column_name, TxnTimeStamp create_ts) {...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `tbl_name`

```

std::string KeyEncode::TableKey(const std::string &db_name, const std::string &tbl_name, TxnTimeStamp ts) {
    return fmt::format("tbl|{}|{}|{}", db...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `ts_`

```

std::string KeyDb::ToString() const { return fmt::format("db|{}|{}", db_name_, ts_); }

```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
