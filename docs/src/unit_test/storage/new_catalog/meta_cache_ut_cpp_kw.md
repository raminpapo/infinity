# Keywords Index: meta_cache_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/meta_cache_ut.cpp`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `BaseTest`

```

class MetaCacheTest : public BaseTest {};

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :kv_utility;
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `cache`

```

module infinity_core:ut.meta_cache;

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `catalog`

```
        std::string db_name = "db1";
        std::string db_key = "catalog|db|db1|4";
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `class`

```

class MetaCacheTest : public BaseTest {};

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `commit_ts`

```
        db_cache = cache.GetDb("db1", 5);
        EXPECT_EQ(db_cache->commit_ts(), 4);
        EXPECT_EQ(db_cache->is_dropped(), false);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## D

### `db1`

```
    {
        std::string db_name = "db1";
        std::string db_key = "catalog|db|db1|4";
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `db2`

```

        db_cache = std::make_shared<MetaDbCache>("db2", 1, 10, "catalog|db|db2|10", false, 0);
        cache.PutOrErase({db_cache}, nullptr);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `db_cache`

```
        std::string db_key = "catalog|db|db1|4";
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared<MetaDbCache>(db_name, 0, 4, db_key, ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `db_key`

```
        std::string db_name = "db1";
        std::string db_key = "catalog|db|db1|4";
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `db_name`

```
    {
        std::string db_name = "db1";
        std::string db_key = "catalog|db|db1|4";
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `drop_cache`

```
    {
        std::shared_ptr<MetaEraseDbCache> drop_cache = std::make_shared<MetaEraseDbCache>("db1");
        cache.EraseAndCommitKV({drop_cache}, n...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        db_cache = cache.GetDb("db1", 3);
        EXPECT_EQ(db_cache.get(), nullptr);
        db_cache = cache.GetDb("db1", 5);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `EXPECT_NE`

```
        index_cache = cache.GetIndex(0, 0, "idx1", 5);
        EXPECT_NE(index_cache.get(), nullptr);
        size_t size = cache.Size();
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `EraseAndCommitKV`

```
        std::shared_ptr<MetaEraseDbCache> drop_cache = std::make_shared<MetaEraseDbCache>("db1");
        cache.EraseAndCommitKV({drop_cache}, nullptr...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## F

### `false`

```
        std::string db_key = "catalog|db|db1|4";
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared<MetaDbCache>(db_name, 0, 4, db_key, ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## G

### `GetDb`

```
        cache.PutOrErase({db_cache}, nullptr);
        db_cache = cache.GetDb("db1", 3);
        EXPECT_EQ(db_cache.get(), nullptr);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `GetIndex`

```
        cache.PutOrErase({index_cache}, nullptr);
        index_cache = cache.GetIndex(0, 0, "idx1", 3);
        EXPECT_EQ(index_cache.get(), nullptr)...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `GetTable`

```
        cache.PutOrErase({table_cache}, nullptr);
        table_cache = cache.GetTable(0, "tbl1", 3);
        EXPECT_EQ(table_cache.get(), nullptr);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `get`

```
        db_cache = cache.GetDb("db1", 3);
        EXPECT_EQ(db_cache.get(), nullptr);
        db_cache = cache.GetDb("db1", 5);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `idx`

```
    {
        std::shared_ptr<MetaIndexCache> index_cache = std::make_shared<MetaIndexCache>(0, 0, "idx1", 0, 4, "catalog|idx|0|0|idx1|4", false, 0);
...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `idx1`

```
    {
        std::shared_ptr<MetaIndexCache> index_cache = std::make_shared<MetaIndexCache>(0, 0, "idx1", 0, 4, "catalog|idx|0|0|idx1|4", false, 0);
...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `idx2`

```

        index_cache = std::make_shared<MetaIndexCache>(0, 0, "idx2", 1, 10, "catalog|idx|0|0|idx2|10", false, 0);
        cache.PutOrErase({index_cac...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :kv_utility;
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `index_cache`

```
    {
        std::shared_ptr<MetaIndexCache> index_cache = std::make_shared<MetaIndexCache>(0, 0, "idx1", 0, 4, "catalog|idx|0|0|idx1|4", false, 0);
...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.meta_cache;

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.meta_cache;

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `is_dropped`

```
        EXPECT_EQ(db_cache->commit_ts(), 4);
        EXPECT_EQ(db_cache->is_dropped(), false);
        size_t size = cache.Size();
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `kv_code`

```
import :kv_utility;
import :kv_code;
import std;
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `kv_utility`

```
import :ut.base_test;
import :kv_utility;
import :kv_code;
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## M

### `MetaCache`

```

class MetaCacheTest : public BaseTest {};

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `MetaCacheTest`

```

class MetaCacheTest : public BaseTest {};

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `MetaDbCache`

```
        std::string db_key = "catalog|db|db1|4";
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared<MetaDbCache>(db_name, 0, 4, db_key, ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `MetaEraseDbCache`

```
    {
        std::shared_ptr<MetaEraseDbCache> drop_cache = std::make_shared<MetaEraseDbCache>("db1");
        cache.EraseAndCommitKV({drop_cache}, n...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `MetaEraseIndexCache`

```
    {
        std::shared_ptr<MetaEraseIndexCache> drop_cache = std::make_shared<MetaEraseIndexCache>(0, 0, "idx1");
        cache.EraseAndCommitKV({d...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `MetaEraseTableCache`

```
    {
        std::shared_ptr<MetaEraseTableCache> drop_cache = std::make_shared<MetaEraseTableCache>(0, "tbl1");
        cache.EraseAndCommitKV({drop...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `MetaIndexCache`

```
    {
        std::shared_ptr<MetaIndexCache> index_cache = std::make_shared<MetaIndexCache>(0, 0, "idx1", 0, 4, "catalog|idx|0|0|idx1|4", false, 0);
...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `MetaTableCache`

```
    {
        std::shared_ptr<MetaTableCache> table_cache = std::make_shared<MetaTableCache>(0, "tbl1", 0, 4, "catalog|tbl|0|tbl1|4", false, 0);
     ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `make_shared`

```
        std::string db_key = "catalog|db|db1|4";
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared<MetaDbCache>(db_name, 0, 4, db_key, ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `meta_cache`

```

module infinity_core:ut.meta_cache;

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `nullptr`

```
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared<MetaDbCache>(db_name, 0, 4, db_key, false, 0);
        cache.PutOrErase({db_cache}, n...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## P

### `PrintLRU`

```

        // cache.PrintLRU();

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `PutOrErase`

```
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared<MetaDbCache>(db_name, 0, 4, db_key, false, 0);
        cache.PutOrErase({db_cache}, n...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `public`

```

class MetaCacheTest : public BaseTest {};

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `Size`

```
        EXPECT_EQ(db_cache->is_dropped(), false);
        size_t size = cache.Size();
        EXPECT_EQ(size, 1);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `shared_ptr`

```
        std::string db_key = "catalog|db|db1|4";
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared<MetaDbCache>(db_name, 0, 4, db_key, ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `size`

```
        EXPECT_EQ(db_cache->is_dropped(), false);
        size_t size = cache.Size();
        EXPECT_EQ(size, 1);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `size_t`

```
        EXPECT_EQ(db_cache->is_dropped(), false);
        size_t size = cache.Size();
        EXPECT_EQ(size, 1);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `std`

```
import :kv_code;
import std;
import :meta_cache;
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `string`

```
    {
        std::string db_name = "db1";
        std::string db_key = "catalog|db|db1|4";
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(MetaCacheTest, test_db) {
    MetaCache cache(2);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `table_cache`

```
    {
        std::shared_ptr<MetaTableCache> table_cache = std::make_shared<MetaTableCache>(0, "tbl1", 0, 4, "catalog|tbl|0|tbl1|4", false, 0);
     ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `tbl`

```
    {
        std::shared_ptr<MetaTableCache> table_cache = std::make_shared<MetaTableCache>(0, "tbl1", 0, 4, "catalog|tbl|0|tbl1|4", false, 0);
     ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `tbl1`

```
    {
        std::shared_ptr<MetaTableCache> table_cache = std::make_shared<MetaTableCache>(0, "tbl1", 0, 4, "catalog|tbl|0|tbl1|4", false, 0);
     ...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `tbl2`

```

        table_cache = std::make_shared<MetaTableCache>(0, "tbl2", 1, 10, "catalog|tbl|0|tbl2|8", false, 0);
        cache.PutOrErase({table_cache}, n...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `test_db`

```

TEST_F(MetaCacheTest, test_db) {
    MetaCache cache(2);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `test_erase`

```

TEST_F(MetaCacheTest, test_erase) {
    MetaCache cache(3);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `test_index`

```

TEST_F(MetaCacheTest, test_index) {
    MetaCache cache(2);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `test_mix`

```

TEST_F(MetaCacheTest, test_mix) {
    MetaCache cache(2);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `test_table`

```

TEST_F(MetaCacheTest, test_table) {
    MetaCache cache(2);
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `true`

```
    {
        std::shared_ptr<MetaDbCache> db_cache = std::make_shared<MetaDbCache>("db1", 0, 6, "catalog|db|db1|6", true, 0);
        cache.PutOrEras...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](meta_cache_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
