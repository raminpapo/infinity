# Keywords Index: kv_code_ut.cpp

**Source:** `src/unit_test/storage/common/kv_code_ut.cpp`
**Total Keywords:** 140

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `BaseTest`

```

class KVCodeTest : public BaseTest {};

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `BlockID`

```
    SegmentID segment_id = 2;
    //    BlockID block_id = 3;
    //    ColumnID column_id = 4;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :kv_code;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `blk`

```
        std::string key = KeyEncode::TableSegmentBlockKey(db_name, table_name, segment_id, block_id, ts);
        EXPECT_STREQ(key.c_str(), "blk|db1|t...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `block_id`

```
    SegmentID segment_id = 2;
    //    BlockID block_id = 3;
    //    ColumnID column_id = 4;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `CatalogDbKey`

```
    {
        std::string key = KeyEncode::CatalogDbKey(db_name, ts);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `CatalogDbPrefix`

```
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        key = KeyEncode::CatalogDbPrefix(db_name);
        EXPECT_STREQ(key.c_str(), "catalog...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `CatalogDbTagPrefix`

```

        key = KeyEncode::CatalogDbTagPrefix(db_id, "comment");
        EXPECT_STREQ(key.c_str(), "db|3|comment|");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `CatalogTableKey`

```
    {
        std::string key = KeyEncode::CatalogTableKey(db_id, table_name, ts);
        EXPECT_STREQ(key.c_str(), "catalog|tbl|3|tbl1|123");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `CatalogTableSegmentKey`

```
    {
        std::string key = KeyEncode::CatalogTableSegmentKey(db_id, table_id, segment_id);
        EXPECT_STREQ(key.c_str(), "catalog|seg|3|10|2"...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `ChunkID`

```
    //    std::string index_name = "idx1";
    //    ChunkID chunk_id = 5;
    {
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `ColumnID`

```
    //    BlockID block_id = 3;
    //    ColumnID column_id = 4;
    //    std::string index_name = "idx1";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `c_str`

```
        std::string key = KeyEncode::CatalogDbKey(db_name, ts);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        key = KeyEncode::Cata...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `catalog`

```
        std::string key = KeyEncode::CatalogDbKey(db_name, ts);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        key = KeyEncode::Cata...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `chunk_id`

```
    //    std::string index_name = "idx1";
    //    ChunkID chunk_id = 5;
    {
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `class`

```

class KVCodeTest : public BaseTest {};

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `code`

```

module infinity_core:ut.kv_code;

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `col`

```
    std::string table_id = "10";
    std::string column_name = "col1";
    TxnTimeStamp ts = 123;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `col1`

```
    std::string table_id = "10";
    std::string column_name = "col1";
    TxnTimeStamp ts = 123;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `column_id`

```
    //    BlockID block_id = 3;
    //    ColumnID column_id = 4;
    //    std::string index_name = "idx1";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `column_id_str`

```
    ColumnID column_id = 4;
    std::string column_id_str = "4";
    std::string index_name = "idx1";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `column_name`

```
    std::string table_id = "10";
    std::string column_name = "col1";
    TxnTimeStamp ts = 123;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `comment`

```

        key = KeyEncode::CatalogDbTagPrefix(db_id, "comment");
        EXPECT_STREQ(key.c_str(), "db|3|comment|");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## D

### `DatabaseKey`

```
    {
        std::string key = KeyEncode::DatabaseKey(db_name, ts);
        EXPECT_STREQ(key.c_str(), "db|db1|123");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `DatabasePrefix`

```
        EXPECT_STREQ(key.c_str(), "db|db1|123");
        std::string key_prefix = KeyEncode::DatabasePrefix(db_name);
        EXPECT_STREQ(key_prefix....
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `db1`

```
    // Test code here
    std::string db_name = "db1";
    std::string db_id = "3";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `db_id`

```
    std::string db_name = "db1";
    std::string db_id = "3";
    std::string table_name = "tbl1";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `db_id_str`

```
    std::string db_name = "db1";
    std::string db_id_str = "3";
    std::string table_id_str = "10";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `db_name`

```
    // Test code here
    std::string db_name = "db1";
    std::string db_id = "3";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## E

### `EXPECT_STREQ`

```
        std::string key = KeyEncode::CatalogDbKey(db_name, ts);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
        key = KeyEncode::Cata...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## H

### `here`

```
TEST_F(KVCodeTest, kv_code1) {
    // Test code here
    std::string db_name = "db1";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `idx`

```
    //    ColumnID column_id = 4;
    //    std::string index_name = "idx1";
    //    ChunkID chunk_id = 5;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `idx1`

```
    //    ColumnID column_id = 4;
    //    std::string index_name = "idx1";
    //    ChunkID chunk_id = 5;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `idx_chunk`

```
        std::string key = KeyEncode::TableIndexChunkKey(db_name, table_name, index_name, segment_id, chunk_id, ts);
        EXPECT_STREQ(key.c_str(), ...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `idx_seg`

```
        std::string key = KeyEncode::TableIndexSegmentKey(db_name, table_name, index_name, segment_id, ts);
        EXPECT_STREQ(key.c_str(), "idx_seg...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :kv_code;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `index_name`

```
    //    ColumnID column_id = 4;
    //    std::string index_name = "idx1";
    //    ChunkID chunk_id = 5;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.kv_code;

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.kv_code;

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `KVCodeTest`

```

class KVCodeTest : public BaseTest {};

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `KeyEncode`

```
    {
        std::string key = KeyEncode::CatalogDbKey(db_name, ts);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `key`

```
    {
        std::string key = KeyEncode::CatalogDbKey(db_name, ts);
        EXPECT_STREQ(key.c_str(), "catalog|db|db1|123");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `key_prefix`

```
        EXPECT_STREQ(key.c_str(), "db|db1|123");
        std::string key_prefix = KeyEncode::DatabasePrefix(db_name);
        EXPECT_STREQ(key_prefix....
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `kv_code`

```

module infinity_core:ut.kv_code;

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `kv_code1`

```

TEST_F(KVCodeTest, kv_code1) {
    // Test code here
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `kv_code2`

```

TEST_F(KVCodeTest, kv_code2) {
    // Test code here
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `public`

```

class KVCodeTest : public BaseTest {};

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `SegmentID`

```
    TxnTimeStamp ts = 123;
    SegmentID segment_id = 2;
    //    BlockID block_id = 3;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `seg`

```
    TxnTimeStamp ts = 123;
    SegmentID segment_id = 2;
    //    BlockID block_id = 3;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `segment_id`

```
    TxnTimeStamp ts = 123;
    SegmentID segment_id = 2;
    //    BlockID block_id = 3;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `std`

```
    // Test code here
    std::string db_name = "db1";
    std::string db_id = "3";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `string`

```
    // Test code here
    std::string db_name = "db1";
    std::string db_id = "3";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(KVCodeTest, kv_code1) {
    // Test code here
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableColumnKey`

```
    {
        std::string key = KeyEncode::TableColumnKey(db_id, table_id, column_name, ts);
        EXPECT_STREQ(key.c_str(), "tbl|col|3|10|col1|123"...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableColumnPrefix`

```

        std::string key_prefix = KeyEncode::TableColumnPrefix(db_id_str, table_id_str);
        EXPECT_STREQ(key_prefix.c_str(), "tbl|col|3|10|");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableColumnTagKey`

```

        std::string tag_prefix = KeyEncode::TableColumnTagKey(db_id_str, table_id_str, column_id_str, "tag1");
        EXPECT_STREQ(tag_prefix.c_str(...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableIndexChunkKey`

```
    {
        std::string key = KeyEncode::TableIndexChunkKey(db_name, table_name, index_name, segment_id, chunk_id, ts);
        EXPECT_STREQ(key.c_s...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableIndexChunkKeyPrefix`

```
        EXPECT_STREQ(key.c_str(), "idx_chunk|db1|tbl1|idx1|2|5|123");
        std::string key_prefix = KeyEncode::TableIndexChunkKeyPrefix(db_name, ta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableIndexKey`

```
    {
        std::string key = KeyEncode::TableIndexKey(db_name, table_name, index_name, ts);
        EXPECT_STREQ(key.c_str(), "idx|db1|tbl1|idx1|12...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableIndexKeyPrefix`

```
        EXPECT_STREQ(key.c_str(), "idx|db1|tbl1|idx1|123");
        std::string key_prefix = KeyEncode::TableIndexKeyPrefix(db_name, table_name, index...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableIndexSegmentKey`

```
    {
        std::string key = KeyEncode::TableIndexSegmentKey(db_name, table_name, index_name, segment_id, ts);
        EXPECT_STREQ(key.c_str(), "i...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableIndexSegmentKeyPrefix`

```
        EXPECT_STREQ(key.c_str(), "idx_seg|db1|tbl1|idx1|2|123");
        std::string key_prefix = KeyEncode::TableIndexSegmentKeyPrefix(db_name, tabl...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableKey`

```
    {
        std::string key = KeyEncode::CatalogTableKey(db_id, table_name, ts);
        EXPECT_STREQ(key.c_str(), "catalog|tbl|3|tbl1|123");
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableKeyPrefix`

```
        EXPECT_STREQ(key.c_str(), "tbl|db1|tbl1|123");
        std::string key_prefix = KeyEncode::TableKeyPrefix(db_name, table_name);
        EXPECT...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableSegmentBlockColumnKey`

```
    {
        std::string key = KeyEncode::TableSegmentBlockColumnKey(db_name, table_name, segment_id, block_id, column_id, ts);
        EXPECT_STREQ(...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableSegmentBlockColumnKeyPrefix`

```
        EXPECT_STREQ(key.c_str(), "col|db1|tbl1|2|3|4|123");
        std::string key_prefix = KeyEncode::TableSegmentBlockColumnKeyPrefix(db_name, tab...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableSegmentBlockKey`

```
    {
        std::string key = KeyEncode::TableSegmentBlockKey(db_name, table_name, segment_id, block_id, ts);
        EXPECT_STREQ(key.c_str(), "blk...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableSegmentBlockKeyPrefix`

```
        EXPECT_STREQ(key.c_str(), "blk|db1|tbl1|2|3|123");
        std::string key_prefix = KeyEncode::TableSegmentBlockKeyPrefix(db_name, table_name,...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableSegmentKey`

```
    {
        std::string key = KeyEncode::CatalogTableSegmentKey(db_id, table_id, segment_id);
        EXPECT_STREQ(key.c_str(), "catalog|seg|3|10|2"...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TableSegmentKeyPrefix`

```
        EXPECT_STREQ(key.c_str(), "seg|db1|tbl1|2|123");
        std::string key_prefix = KeyEncode::TableSegmentKeyPrefix(db_name, table_name, segmen...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `Test`

```

class KVCodeTest : public BaseTest {};

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `TxnTimeStamp`

```
    std::string column_name = "col1";
    TxnTimeStamp ts = 123;
    SegmentID segment_id = 2;
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `table_id`

```
    std::string table_name = "tbl1";
    std::string table_id = "10";
    std::string column_name = "col1";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `table_id_str`

```
    std::string db_id_str = "3";
    std::string table_id_str = "10";
    std::string table_name = "tbl1";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `table_name`

```
    std::string db_id = "3";
    std::string table_name = "tbl1";
    std::string table_id = "10";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `tag1`

```

        std::string tag_prefix = KeyEncode::TableColumnTagKey(db_id_str, table_id_str, column_id_str, "tag1");
        EXPECT_STREQ(tag_prefix.c_str(...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `tag_prefix`

```

        std::string tag_prefix = KeyEncode::TableColumnTagKey(db_id_str, table_id_str, column_id_str, "tag1");
        EXPECT_STREQ(tag_prefix.c_str(...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `tbl`

```
    std::string db_id = "3";
    std::string table_name = "tbl1";
    std::string table_id = "10";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `tbl1`

```
    std::string db_id = "3";
    std::string table_name = "tbl1";
    std::string table_id = "10";
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](kv_code_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
