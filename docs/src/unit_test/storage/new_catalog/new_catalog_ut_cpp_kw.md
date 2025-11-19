# Keywords Index: new_catalog_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/new_catalog_ut.cpp`
**Total Keywords:** 154

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `AddBlockLock`

```

    Status status = new_catalog->AddBlockLock(block_key1);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTxnNewCatalog : public BaseTestParamStr {};

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `BlockID`

```
    SegmentID segment_id = 0;
    BlockID block_id = 0;
    std::string block_key1 = KeyEncode::CatalogTableSegmentBlockTagKey(db_id_str, table_id_str...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `BlockLock`

```

    Status status = new_catalog->AddBlockLock(block_key1);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `block_id`

```
    SegmentID segment_id = 0;
    BlockID block_id = 0;
    std::string block_key1 = KeyEncode::CatalogTableSegmentBlockTagKey(db_id_str, table_id_str...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `block_key1`

```
    BlockID block_id = 0;
    std::string block_key1 = KeyEncode::CatalogTableSegmentBlockTagKey(db_id_str, table_id_str, segment_id, block_id, "lock"...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `block_key2`

```
    std::string block_key1 = KeyEncode::CatalogTableSegmentBlockTagKey(db_id_str, table_id_str, segment_id, block_id, "lock");
    std::string block_k...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `block_lock`

```

TEST_P(TestTxnNewCatalog, test_block_lock) {
    using namespace infinity;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `block_meta`

```
import :segment_meta;
import :block_meta;
import :column_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :secondary_index_in_mem;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `buffer_obj`

```
import :new_txn;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `CatalogTableSegmentBlockTagKey`

```
    BlockID block_id = 0;
    std::string block_key1 = KeyEncode::CatalogTableSegmentBlockTagKey(db_id_str, table_id_str, segment_id, block_id, "lock"...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `catalog_meta`

```
import :db_meta;
import :catalog_meta;
import :mem_index;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :db_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `class`

```

class TestTxnNewCatalog : public BaseTestParamStr {};

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `column_def`

```
import extra_ddl_info;
import column_def;
import data_type;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `column_meta`

```
import :block_meta;
import :column_meta;
import :table_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `column_vector`

```
import :data_block;
import :column_vector;
import :value;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `constant_expr`

```
import statement_common;
import constant_expr;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## D

### `DropBlockLockByBlockKey`

```
    }
    status = new_catalog->DropBlockLockByBlockKey(block_key1);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `data_block`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `db_id_str`

```
    NewCatalog *new_catalog = infinity::InfinityContext::instance().storage()->new_catalog();
    std::string db_id_str = "0";
    std::string table_i...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `db_meta`

```
import :chunk_index_meta;
import :db_meta;
import :catalog_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `defer_op`

```
import :index_bmp;
import :defer_op;
import :meta_info;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## E

### `EXPECT_FALSE`

```
    status = new_catalog->AddBlockLock(block_key1);
    EXPECT_FALSE(status.ok());
    {
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    Status status = new_catalog->AddBlockLock(block_key1);
    EXPECT_TRUE(status.ok());
    status = new_catalog->AddBlockLock(block_key1);
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;
import sparse_info;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `extra_ddl_info`

```

import extra_ddl_info;
import column_def;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## G

### `GetBlockLock`

```
        std::shared_ptr<BlockLock> block_lock;
        status = new_catalog->GetBlockLock(block_key1, block_lock);
        std::unique_lock<std::share...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnNewCatalog,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `InfinityContext`

```

    NewCatalog *new_catalog = infinity::InfinityContext::instance().storage()->new_catalog();
    std::string db_id_str = "0";
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `index_base`

```
import :table_def;
import :index_base;
import :index_secondary;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `index_bmp`

```
import :index_hnsw;
import :index_bmp;
import :defer_op;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `index_emvb`

```
import :index_filter_evaluators;
import :index_emvb;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `index_filter_evaluators`

```
import :roaring_bitmap;
import :index_filter_evaluators;
import :index_emvb;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `index_full_text`

```
import :index_ivf;
import :index_full_text;
import :index_hnsw;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `index_hnsw`

```
import :index_full_text;
import :index_hnsw;
import :index_bmp;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `index_ivf`

```
import :index_secondary;
import :index_ivf;
import :index_full_text;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `index_secondary`

```
import :index_base;
import :index_secondary;
import :index_ivf;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.new_catalog;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `infinity_context`

```
import :new_txn_manager;
import :infinity_context;
import :txn_state;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.new_catalog;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `infinity_exception`

```
import :txn_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `instance`

```

    NewCatalog *new_catalog = infinity::InfinityContext::instance().storage()->new_catalog();
    std::string db_id_str = "0";
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `internal_types`

```
import sparse_info;
import internal_types;
import statement_common;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `KeyEncode`

```
    BlockID block_id = 0;
    std::string block_key1 = KeyEncode::CatalogTableSegmentBlockTagKey(db_id_str, table_id_str, segment_id, block_id, "lock"...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `kv_code`

```
import :value;
import :kv_code;
import :kv_store;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `kv_store`

```
import :kv_code;
import :kv_store;
import :new_txn;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `lock`

```
import :meta_info;
import :data_block;
import :column_vector;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `mem_index`

```
import :catalog_meta;
import :mem_index;
import :roaring_bitmap;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `meta_info`

```
import :defer_op;
import :meta_info;
import :data_block;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `mtx_`

```
        status = new_catalog->GetBlockLock(block_key1, block_lock);
        std::unique_lock<std::shared_mutex> lock(block_lock->mtx_);
        EXPECT...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTxnNewCatalog,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OF...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTxnNewCatalog,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OF...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `NewCatalog`

```

class TestTxnNewCatalog : public BaseTestParamStr {};

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `new_catalog`

```

module infinity_core:ut.new_catalog;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `new_txn`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `new_txn_manager`

```
import :new_catalog;
import :new_txn_manager;
import :infinity_context;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `public`

```

class TestTxnNewCatalog : public BaseTestParamStr {};

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :mem_index;
import :roaring_bitmap;
import :index_filter_evaluators;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `SegmentID`

```
    std::string table_id_str = "0";
    SegmentID segment_id = 0;
    BlockID block_id = 0;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `Status`

```

    Status status = new_catalog->AddBlockLock(block_key1);
    EXPECT_TRUE(status.ok());
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `secondary_index_data`

```
import :secondary_index_in_mem;
import :secondary_index_data;
import :segment_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `secondary_index_in_mem`

```
import :buffer_handle;
import :secondary_index_in_mem;
import :secondary_index_data;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `segment_id`

```
    std::string table_id_str = "0";
    SegmentID segment_id = 0;
    BlockID block_id = 0;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `segment_meta`

```
import :secondary_index_data;
import :segment_meta;
import :block_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `shared_mutex`

```
        status = new_catalog->GetBlockLock(block_key1, block_lock);
        std::unique_lock<std::shared_mutex> lock(block_lock->mtx_);
        EXPECT...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `shared_ptr`

```
    {
        std::shared_ptr<BlockLock> block_lock;
        status = new_catalog->GetBlockLock(block_key1, block_lock);
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `sparse_info`

```
import embedding_info;
import sparse_info;
import internal_types;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import constant_expr;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `status`

```
import third_party;
import :status;
import :new_catalog;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `std`

```
    NewCatalog *new_catalog = infinity::InfinityContext::instance().storage()->new_catalog();
    std::string db_id_str = "0";
    std::string table_i...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `storage`

```

    NewCatalog *new_catalog = infinity::InfinityContext::instance().storage()->new_catalog();
    std::string db_id_str = "0";
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `string`

```
    NewCatalog *new_catalog = infinity::InfinityContext::instance().storage()->new_catalog();
    std::string db_id_str = "0";
    std::string table_i...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTxnNewCatalog, test_block_lock) {
    using namespace infinity;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `TestTxnNewCatalog`

```

class TestTxnNewCatalog : public BaseTestParamStr {};

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTxnNewCatalog,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `table_def`

```
import :infinity_exception;
import :table_def;
import :index_base;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `table_id_str`

```
    std::string db_id_str = "0";
    std::string table_id_str = "0";
    SegmentID segment_id = 0;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `table_meta`

```
import :column_meta;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `test_block_lock`

```

TEST_P(TestTxnNewCatalog, test_block_lock) {
    using namespace infinity;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `testing`

```
                         TestTxnNewCatalog,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OF...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :status;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `txn_state`

```
import :infinity_context;
import :txn_state;
import :infinity_exception;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `unique_lock`

```
        status = new_catalog->GetBlockLock(block_key1, block_lock);
        std::unique_lock<std::shared_mutex> lock(block_lock->mtx_);
        EXPECT...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## V

### `Values`

```
                         TestTxnNewCatalog,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OF...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `value`

```
import :column_vector;
import :value;
import :kv_code;
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](new_catalog_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
