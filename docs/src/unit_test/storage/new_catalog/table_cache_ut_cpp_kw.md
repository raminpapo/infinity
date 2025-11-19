# Keywords Index: table_cache_ut.cpp

**Source:** `src/unit_test/storage/new_catalog/table_cache_ut.cpp`
**Total Keywords:** 116

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `AppendPrepareInfo`

```

        std::shared_ptr<AppendPrepareInfo> append_prepare_info = table_cache_ptr->PrepareAppendNolock(8190, 2);
        EXPECT_NE(table_cache_ptr->un...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `append_prepare_info`

```

        std::shared_ptr<AppendPrepareInfo> append_prepare_info = table_cache_ptr->PrepareAppendNolock(8190, 2);
        EXPECT_NE(table_cache_ptr->un...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class TestTableCache : public BaseTestParamStr {};

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `CommitAppendNolock`

```
        append_prepare_info = table_cache_ptr->uncommitted_append_infos_.front();
        table_cache_ptr->CommitAppendNolock(append_prepare_info, app...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `catalog_cache`

```

import :catalog_cache;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `class`

```

class TestTableCache : public BaseTestParamStr {};

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `commit_segment_id_`

```
        EXPECT_EQ(table_cache_ptr->prepare_segment_offset_, 0);
        EXPECT_EQ(table_cache_ptr->commit_segment_id_, 0);
        EXPECT_EQ(table_cac...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `commit_segment_offset_`

```
        EXPECT_EQ(table_cache_ptr->commit_segment_id_, 0);
        EXPECT_EQ(table_cache_ptr->commit_segment_offset_, 0);

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        std::unique_ptr<TableCache> table_cache_ptr = std::make_unique<TableCache>(1, "tbl1");
        EXPECT_EQ(table_cache_ptr->table_id(), 1);
    ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `EXPECT_NE`

```
        std::shared_ptr<AppendPrepareInfo> append_prepare_info = table_cache_ptr->PrepareAppendNolock(8190, 2);
        EXPECT_NE(table_cache_ptr->uns...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `empty`

```

        while (!table_cache_ptr->uncommitted_append_infos_.empty()) {
            append_prepare_info = table_cache_ptr->uncommitted_append_infos_.fr...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `first`

```
        EXPECT_EQ(append_prepare_info->ranges_.size(), 1);
        EXPECT_EQ(append_prepare_info->ranges_[0].first, RowID(0, 0));
        EXPECT_EQ(ap...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `front`

```

        append_prepare_info = table_cache_ptr->uncommitted_append_infos_.front();
        table_cache_ptr->CommitAppendNolock(append_prepare_info, ap...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTableCache,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.table_cache;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.table_cache;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## M

### `make_unique`

```
    {
        std::unique_ptr<TableCache> table_cache_ptr = std::make_unique<TableCache>(1, "tbl1");
        EXPECT_EQ(table_cache_ptr->table_id(), 1)...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## N

### `NEW_CONFIG_PATH`

```
                         TestTableCache,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `NEW_VFS_OFF_CONFIG_PATH`

```
                         TestTableCache,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `next_segment_id`

```
        EXPECT_EQ(table_cache_ptr->unsealed_segment_cache_->row_count_, 8190);
        EXPECT_EQ(table_cache_ptr->next_segment_id(), 1);
        EXPEC...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `nullptr`

```
        EXPECT_EQ(table_cache_ptr->uncommitted_append_infos_.size(), 0);
        EXPECT_EQ(table_cache_ptr->unsealed_segment_cache_, nullptr);
       ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## P

### `PrepareAppendNolock`

```

        std::shared_ptr<AppendPrepareInfo> append_prepare_info = table_cache_ptr->PrepareAppendNolock(8190, 2);
        EXPECT_NE(table_cache_ptr->un...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `prepare_segment_id_`

```
        EXPECT_EQ(table_cache_ptr->unsealed_segment_cache_, nullptr);
        EXPECT_EQ(table_cache_ptr->prepare_segment_id_, 0);
        EXPECT_EQ(ta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `prepare_segment_offset_`

```
        EXPECT_EQ(table_cache_ptr->prepare_segment_id_, 0);
        EXPECT_EQ(table_cache_ptr->prepare_segment_offset_, 0);
        EXPECT_EQ(table_ca...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `public`

```

class TestTableCache : public BaseTestParamStr {};

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## R

### `RowID`

```
        EXPECT_EQ(append_prepare_info->ranges_.size(), 1);
        EXPECT_EQ(append_prepare_info->ranges_[0].first, RowID(0, 0));
        EXPECT_EQ(ap...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `ranges_`

```
        EXPECT_EQ(table_cache_ptr->next_segment_id(), 1);
        EXPECT_EQ(append_prepare_info->ranges_.size(), 1);
        EXPECT_EQ(append_prepare_...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `row_count_`

```
        EXPECT_EQ(table_cache_ptr->unsealed_segment_cache_->segment_id_, 0);
        EXPECT_EQ(table_cache_ptr->unsealed_segment_cache_->row_count_, 8...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `second`

```
        EXPECT_EQ(append_prepare_info->ranges_[0].first, RowID(0, 0));
        EXPECT_EQ(append_prepare_info->ranges_[0].second, 8190);
        EXPECT...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `segment_id_`

```
        EXPECT_EQ(table_cache_ptr->unsealed_segment_cache_, nullptr);
        EXPECT_EQ(table_cache_ptr->prepare_segment_id_, 0);
        EXPECT_EQ(ta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `shared_ptr`

```

        std::shared_ptr<AppendPrepareInfo> append_prepare_info = table_cache_ptr->PrepareAppendNolock(8190, 2);
        EXPECT_NE(table_cache_ptr->un...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `size`

```
        EXPECT_EQ(table_cache_ptr->table_id(), 1);
        EXPECT_EQ(table_cache_ptr->uncommitted_append_infos_.size(), 0);
        EXPECT_EQ(table_ca...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `size_t`

```

        for (size_t i = 0; i < 1022; ++i) {
            TransactionID txn_id = 2 * i + 10;
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `std`

```
    {
        std::unique_ptr<TableCache> table_cache_ptr = std::make_unique<TableCache>(1, "tbl1");
        EXPECT_EQ(table_cache_ptr->table_id(), 1)...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(TestTableCache, test_table_cache) {
    using namespace infinity;
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `TableCache`

```

class TestTableCache : public BaseTestParamStr {};

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `TestTableCache`

```

class TestTableCache : public BaseTestParamStr {};

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         TestTableCache,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `TransactionID`

```
        for (size_t i = 0; i < 1022; ++i) {
            TransactionID txn_id = 2 * i + 10;
            table_cache_ptr->PrepareAppendNolock(8192, txn_...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `table_cache`

```

module infinity_core:ut.table_cache;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `table_cache_ptr`

```
    {
        std::unique_ptr<TableCache> table_cache_ptr = std::make_unique<TableCache>(1, "tbl1");
        EXPECT_EQ(table_cache_ptr->table_id(), 1)...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `table_id`

```
        std::unique_ptr<TableCache> table_cache_ptr = std::make_unique<TableCache>(1, "tbl1");
        EXPECT_EQ(table_cache_ptr->table_id(), 1);
    ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `tbl1`

```
    {
        std::unique_ptr<TableCache> table_cache_ptr = std::make_unique<TableCache>(1, "tbl1");
        EXPECT_EQ(table_cache_ptr->table_id(), 1)...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `test_table_cache`

```

TEST_P(TestTableCache, test_table_cache) {
    using namespace infinity;
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `testing`

```
                         TestTableCache,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `transaction_id_`

```
        append_prepare_info = table_cache_ptr->uncommitted_append_infos_.front();
        table_cache_ptr->CommitAppendNolock(append_prepare_info, app...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `txn_id`

```
        for (size_t i = 0; i < 1022; ++i) {
            TransactionID txn_id = 2 * i + 10;
            table_cache_ptr->PrepareAppendNolock(8192, txn_...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `uncommitted_append_infos_`

```
        EXPECT_EQ(table_cache_ptr->table_id(), 1);
        EXPECT_EQ(table_cache_ptr->uncommitted_append_infos_.size(), 0);
        EXPECT_EQ(table_ca...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `unique_ptr`

```
    {
        std::unique_ptr<TableCache> table_cache_ptr = std::make_unique<TableCache>(1, "tbl1");
        EXPECT_EQ(table_cache_ptr->table_id(), 1)...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `unsealed_segment_cache_`

```
        EXPECT_EQ(table_cache_ptr->uncommitted_append_infos_.size(), 0);
        EXPECT_EQ(table_cache_ptr->unsealed_segment_cache_, nullptr);
       ...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## V

### `Values`

```
                         TestTableCache,
                         ::testing::Values(BaseTestParamStr::NEW_CONFIG_PATH, BaseTestParamStr::NEW_VFS_OFF_C...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `while`

```

        while (!table_cache_ptr->uncommitted_append_infos_.empty()) {
            append_prepare_info = table_cache_ptr->uncommitted_append_infos_.fr...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_cache_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
