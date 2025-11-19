# Keywords Index: block_version_ut.cpp

**Source:** `src/unit_test/storage/meta/entry/block_version_ut.cpp`
**Total Keywords:** 156

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `ASSERT_EQ`

```
        auto block_version2 = BlockVersion::LoadFromFile(local_file_handle.get());
        ASSERT_EQ(block_version, *block_version2);
    }
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `AllocateBufferObject`

```
                                                               nullptr);
        auto *buffer_obj = buffer_mgr.AllocateBufferObject(std::move(file_wor...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Append`

```
    BlockVersion block_version(8192);
    block_version.Append(10, 3);
    block_version.Append(20, 6);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `auto`

```
    {
        auto [local_file_handle, status] = VirtualStore::Open(version_path, FileAccessMode::kWrite);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class BlockVersionTest : public BaseTestParamStr {};

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `BlockVersion`

```

class BlockVersionTest : public BaseTestParamStr {};

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `BlockVersionTest`

```

class BlockVersionTest : public BaseTestParamStr {};

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `BufferManager`

```
    {
        BufferManager buffer_mgr(1 << 20 /*memory limit*/, data_dir, temp_dir, nullptr);

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `block`

```

module infinity_core:ut.block_version;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `block_dir`

```
    auto persistence_dir = std::make_shared<std::string>(std::string(GetFullTmpDir()) + "/persistence/block_version_test");
    auto block_dir = std::...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `block_version`

```

module infinity_core:ut.block_version;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `block_version1`

```
        {
            BlockVersion block_version1(8192);
            block_version1.Append(10, 3);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `block_version2`

```
        EXPECT_TRUE(status.ok());
        auto block_version2 = BlockVersion::LoadFromFile(local_file_handle.get());
        ASSERT_EQ(block_version, ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `block_version_handle`

```
        {
            auto block_version_handle = buffer_obj->Load();
            auto *block_version = static_cast<BlockVersion *>(block_version_hand...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `block_version_test`

```
    block_version.Delete(5, 40);
    std::string version_path = std::string(GetFullDataDir()) + "/block_version_test";

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `buffer_manager`

```
import :virtual_store;
import :buffer_manager;
import :version_file_worker;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `buffer_mgr`

```
    {
        BufferManager buffer_mgr(1 << 20 /*memory limit*/, data_dir, temp_dir, nullptr);

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `buffer_obj`

```
                                                               nullptr);
        auto *buffer_obj = buffer_mgr.AllocateBufferObject(std::move(file_wor...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `CheckDelete`

```
    block_version.Delete(2, 30);
    EXPECT_TRUE(block_version.CheckDelete(2, 30));
    EXPECT_TRUE(block_version.CheckDelete(2, 40));
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `ColumnVector`

```
    block_version.Delete(5, 40);
    auto res = std::make_shared<ColumnVector>(std::make_shared<DataType>(LogicalType::kTinyInt));
    res->Initialize...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `check_delete_test`

```

TEST_P(BlockVersionTest, check_delete_test) {
    BlockVersion block_version(8192);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `class`

```

class BlockVersionTest : public BaseTestParamStr {};

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `column_vector`

```
import :version_file_worker;
import :column_vector;
import :persistence_manager;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `const`

```
            {
                const auto *block_version = static_cast<const BlockVersion *>(block_version_handle.GetData());
                ASSERT_EQ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## D

### `DataType`

```
    block_version.Delete(5, 40);
    auto res = std::make_shared<ColumnVector>(std::make_shared<DataType>(LogicalType::kTinyInt));
    res->Initialize...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Delete`

```
    block_version.Append(20, 6);
    block_version.Delete(2, 30);
    block_version.Delete(5, 40);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `data_dir`

```
TEST_P(BlockVersionTest, SaveAndLoad2) {
    auto data_dir = std::make_shared<std::string>(std::string(GetFullDataDir()) + "/block_version_test");
   ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `data_type`

```
import global_resource_usage;
import data_type;
import logical_type;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `default_values`

```
import :persistence_manager;
import :default_values;
import :local_file_handle;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `delete_test`

```

TEST_P(BlockVersionTest, delete_test) {
    BlockVersion block_version(8192);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    block_version.GetDeleteTS(2, 4, *res);
    EXPECT_EQ(res->ToString(0), "30");
    EXPECT_EQ(res->ToString(1), "0");
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
    Status status = block_version.Delete(2, 30);
    EXPECT_FALSE(status.ok());
}
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        auto [local_file_handle, status] = VirtualStore::Open(version_path, FileAccessMode::kWrite);
        EXPECT_TRUE(status.ok());
        block_v...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## F

### `FileAccessMode`

```
    {
        auto [local_file_handle, status] = VirtualStore::Open(version_path, FileAccessMode::kWrite);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `file_worker`

```
import :buffer_manager;
import :version_file_worker;
import :column_vector;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## G

### `GetBufferObject`

```
                                                               nullptr);
        auto *buffer_obj = buffer_mgr.GetBufferObject(std::move(file_worker))...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `GetData`

```
            auto block_version_handle = buffer_obj->Load();
            auto *block_version = static_cast<BlockVersion *>(block_version_handle.GetData...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `GetDataMut`

```
            auto block_version_handle = buffer_obj->Load();
            auto *block_version = static_cast<BlockVersion *>(block_version_handle.GetData...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `GetDeleteTS`

```
    res->Initialize();
    block_version.GetDeleteTS(2, 4, *res);
    EXPECT_EQ(res->ToString(0), "30");
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `GetFullDataDir`

```
    block_version.Delete(5, 40);
    std::string version_path = std::string(GetFullDataDir()) + "/block_version_test";

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `GetFullTmpDir`

```
    auto data_dir = std::make_shared<std::string>(std::string(GetFullDataDir()) + "/block_version_test");
    auto temp_dir = std::make_shared<std::st...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `get`

```
        EXPECT_TRUE(status.ok());
        block_version.SpillToFile(local_file_handle.get());
    }
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `get_delete_ts_test`

```

TEST_P(BlockVersionTest, get_delete_ts_test) {
    BlockVersion block_version(8192);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import data_type;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         BlockVersionTest,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Initialize`

```
    auto res = std::make_shared<ColumnVector>(std::make_shared<DataType>(LogicalType::kTinyInt));
    res->Initialize();
    block_version.GetDeleteTS...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.block_version;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `infinity_context`

```
import third_party;
import :infinity_context;
import :block_version;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.block_version;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `infinity_exception`

```
import :infinity;
import :infinity_exception;
import :status;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Load`

```

TEST_P(BlockVersionTest, SaveAndLoad) {
    BlockVersion block_version(8192);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `LoadFromFile`

```
        EXPECT_TRUE(status.ok());
        auto block_version2 = BlockVersion::LoadFromFile(local_file_handle.get());
        ASSERT_EQ(block_version, ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `LogicalType`

```
    block_version.Delete(5, 40);
    auto res = std::make_shared<ColumnVector>(std::make_shared<DataType>(LogicalType::kTinyInt));
    res->Initialize...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `limit`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `local_file_handle`

```
import :default_values;
import :local_file_handle;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## M

### `make_shared`

```
TEST_P(BlockVersionTest, SaveAndLoad2) {
    auto data_dir = std::make_shared<std::string>(std::string(GetFullDataDir()) + "/block_version_test");
   ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `make_unique`

```

        auto file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(std::string(GetFullDataDir())),
                        ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `memory`

```
    {
        BufferManager buffer_mgr(1 << 20 /*memory limit*/, data_dir, temp_dir, nullptr);

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `move`

```
                                                               nullptr);
        auto *buffer_obj = buffer_mgr.AllocateBufferObject(std::move(file_wor...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
                         BlockVersionTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `nullptr`

```
    {
        BufferManager buffer_mgr(1 << 20 /*memory limit*/, data_dir, temp_dir, nullptr);

```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## O

### `Open`

```
    {
        auto [local_file_handle, status] = VirtualStore::Open(version_path, FileAccessMode::kWrite);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `persistence`

```
import :column_vector;
import :persistence_manager;
import :default_values;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `persistence_dir`

```
    auto temp_dir = std::make_shared<std::string>(std::string(GetFullTmpDir()) + "/temp/block_version_test");
    auto persistence_dir = std::make_sha...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `persistence_manager`

```
import :column_vector;
import :persistence_manager;
import :default_values;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `public`

```

class BlockVersionTest : public BaseTestParamStr {};

```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## S

### `Save`

```

TEST_P(BlockVersionTest, SaveAndLoad) {
    BlockVersion block_version(8192);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `SaveAndLoad`

```

TEST_P(BlockVersionTest, SaveAndLoad) {
    BlockVersion block_version(8192);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `SaveAndLoad2`

```

TEST_P(BlockVersionTest, SaveAndLoad2) {
    auto data_dir = std::make_shared<std::string>(std::string(GetFullDataDir()) + "/block_version_test");
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `SpillToFile`

```
        EXPECT_TRUE(status.ok());
        block_version.SpillToFile(local_file_handle.get());
    }
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Status`

```
    block_version.Delete(2, 30);
    Status status = block_version.Delete(2, 30);
    EXPECT_FALSE(status.ok());
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `static_cast`

```
            auto block_version_handle = buffer_obj->Load();
            auto *block_version = static_cast<BlockVersion *>(block_version_handle.GetData...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `status`

```
import :infinity_exception;
import :status;
import third_party;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `std`

```
    block_version.Delete(5, 40);
    std::string version_path = std::string(GetFullDataDir()) + "/block_version_test";

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `string`

```
    block_version.Delete(5, 40);
    std::string version_path = std::string(GetFullDataDir()) + "/block_version_test";

```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(BlockVersionTest, SaveAndLoad) {
    BlockVersion block_version(8192);
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         BlockVersionTest,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `ToString`

```
    block_version.GetDeleteTS(2, 4, *res);
    EXPECT_EQ(res->ToString(0), "30");
    EXPECT_EQ(res->ToString(1), "0");
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `temp`

```
    auto data_dir = std::make_shared<std::string>(std::string(GetFullDataDir()) + "/block_version_test");
    auto temp_dir = std::make_shared<std::st...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `temp_dir`

```
    auto data_dir = std::make_shared<std::string>(std::string(GetFullDataDir()) + "/block_version_test");
    auto temp_dir = std::make_shared<std::st...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `testing`

```
                         BlockVersionTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `third_party`

```
import :status;
import third_party;
import :infinity_context;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```
                         BlockVersionTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Values`

```
                         BlockVersionTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `VersionFileWorker`

```

        auto file_worker = std::make_unique<VersionFileWorker>(std::make_shared<std::string>(std::string(GetFullDataDir())),
                        ...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `VersionFileWorkerSaveCtx`

```
        {
            buffer_obj->Save(VersionFileWorkerSaveCtx(15));
        }
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `VirtualStore`

```
    {
        auto [local_file_handle, status] = VirtualStore::Open(version_path, FileAccessMode::kWrite);
        EXPECT_TRUE(status.ok());
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `version_file_name`

```
    auto block_dir = std::make_shared<std::string>("block_version_test/block");
    auto version_file_name = std::make_shared<std::string>("block_vers...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `version_file_worker`

```
import :buffer_manager;
import :version_file_worker;
import :column_vector;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `version_path`

```
    block_version.Delete(5, 40);
    std::string version_path = std::string(GetFullDataDir()) + "/block_version_test";

```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `virtual_store`

```
import :block_version;
import :virtual_store;
import :buffer_manager;
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](block_version_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](block_version_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
