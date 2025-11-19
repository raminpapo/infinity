# Keywords Index: buffer_handle_ut.cpp

**Source:** `src/unit_test/storage/buffer/buffer_handle_ut.cpp`
**Total Keywords:** 151

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `AllocateBufferObject`

```
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1, test_fname1, test_size1, persistence_manager);
    auto buf1 =...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `auto`

```
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
    auto base_dir = std::make_shared<s...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `BaseTestParamStr`

```

class BufferHandleTest : public BaseTestParamStr {};

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `BufferHandleTest`

```

class BufferHandleTest : public BaseTestParamStr {};

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `BufferManager`

```
    auto *persistence_manager = storage->persistence_manager();
    BufferManager buffer_manager(memory_limit, base_dir, temp_dir, persistence_manager...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `BufferStatus`

```
        EXPECT_EQ(buf3->rc(), 0u);
        EXPECT_EQ(buf3->status(), BufferStatus::kNew);
        EXPECT_EQ(buf3->type(), BufferType::kEphemeral);
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `BufferType`

```
        EXPECT_EQ(buf3->status(), BufferStatus::kNew);
        EXPECT_EQ(buf3->type(), BufferType::kEphemeral);
    }
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `base_dir`

```
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
    auto base_dir = std::make_shared<std::string>(GetFullDataDir());

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :buffer_manager;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buf1`

```
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1, test_fname1, test_size1, persistence_manager);
    auto buf1 =...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buf2`

```
    auto file_worker2 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir2, test_fname2, test_size2, persistence_manager);
    auto buf2 =...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buf3`

```
    auto file_worker3 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir3, test_fname3, test_size3, persistence_manager);
    auto buf3 =...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buf_handle1`

```
    {
        auto buf_handle1 = buf1->Load();
        EXPECT_EQ(buf1->rc(), 1u);
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buf_handle1_1`

```
        auto buf_handle1 = buf1->Load();
        auto buf_handle1_1 = buf1->Load();
        EXPECT_EQ(buf1->rc(), 2u);
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buf_handle2`

```

        auto buf_handle2 = buf2->Load();

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buf_handle3`

```
        // out of memory exception
        EXPECT_THROW_WITHOUT_STACKTRACE({ auto buf_handle3 = buf3->Load(); }, UnrecoverableException);
        EXPE...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buffer_handle`

```

module infinity_core:ut.buffer_handle;

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buffer_manager`

```
import :ut.base_test;
import :buffer_manager;
import :data_file_worker;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `buffer_obj`

```
import :data_file_worker;
import :buffer_obj;
import :infinity_exception;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `class`

```

class BufferHandleTest : public BaseTestParamStr {};

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `const`

```
        auto buf_handle1 = buf1->Load();
        auto data = static_cast<const int *>(buf_handle1.GetData());
        for (size_t i = 0; i < write_siz...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## D

### `DataFileWorker`

```
    auto test_fname1 = std::make_shared<std::string>("test1");
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1,...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `data`

```
import :buffer_manager;
import :data_file_worker;
import :buffer_obj;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `data_dir`

```
    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `data_file_worker`

```
import :buffer_manager;
import :data_file_worker;
import :buffer_obj;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `default_values`

```
import :persistence_manager;
import :default_values;
import :storage;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `dir1`

```
    size_t test_size1 = 512;
    auto file_dir1 = std::make_shared<std::string>("dir1");
    auto test_fname1 = std::make_shared<std::string>("test1")...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `dir2`

```
    size_t test_size2 = 512;
    auto file_dir2 = std::make_shared<std::string>("dir2");
    auto test_fname2 = std::make_shared<std::string>("test2")...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `dir3`

```
    size_t test_size3 = 512;
    auto file_dir3 = std::make_shared<std::string>("dir3");
    auto test_fname3 = std::make_shared<std::string>("test3")...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `directory`

```
        auto buf_handle3 = buf3->Load();
        // Flush buf1 to spill directory
    }
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        auto buf_handle1 = buf1->Load();
        EXPECT_EQ(buf1->rc(), 1u);

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
        // out of memory exception
        EXPECT_THROW_WITHOUT_STACKTRACE({ auto buf_handle3 = buf3->Load(); }, UnrecoverableException);
        EXPE...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `exception`

```
import :buffer_obj;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## F

### `Flush`

```
        auto buf_handle3 = buf3->Load();
        // Flush buf1 to spill directory
    }
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `file_dir1`

```
    size_t test_size1 = 512;
    auto file_dir1 = std::make_shared<std::string>("dir1");
    auto test_fname1 = std::make_shared<std::string>("test1")...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `file_dir2`

```
    size_t test_size2 = 512;
    auto file_dir2 = std::make_shared<std::string>("dir2");
    auto test_fname2 = std::make_shared<std::string>("test2")...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `file_dir3`

```
    size_t test_size3 = 512;
    auto file_dir3 = std::make_shared<std::string>("dir3");
    auto test_fname3 = std::make_shared<std::string>("test3")...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `file_worker1`

```
    auto test_fname1 = std::make_shared<std::string>("test1");
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1,...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `file_worker2`

```
    auto test_fname2 = std::make_shared<std::string>("test2");
    auto file_worker2 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir2,...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `file_worker3`

```
    auto test_fname3 = std::make_shared<std::string>("test3");
    auto file_worker3 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir3,...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## G

### `GetData`

```

        auto data = static_cast<int *>(buf_handle1.GetDataMut());
        for (size_t i = 0; i < write_size; ++i) {
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `GetDataMut`

```

        auto data = static_cast<int *>(buf_handle1.GetDataMut());
        for (size_t i = 0; i < write_size; ++i) {
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `GetFullDataDir`

```
    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `GetFullTmpDir`

```
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
    auto base_dir = std::make_shared<s...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## I

### `INSTANTIATE_TEST_SUITE_P`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         BufferHandleTest,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `InfinityContext`

```

    auto *storage = InfinityContext::instance().storage();
    auto *persistence_manager = storage->persistence_manager();
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :buffer_manager;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.buffer_handle;

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `infinity_context`

```
import :infinity_exception;
import :infinity_context;
import :persistence_manager;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.buffer_handle;

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `infinity_exception`

```
import :buffer_obj;
import :infinity_exception;
import :infinity_context;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `instance`

```

    auto *storage = InfinityContext::instance().storage();
    auto *persistence_manager = storage->persistence_manager();
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `int`

```

        auto data = static_cast<int *>(buf_handle1.GetDataMut());
        for (size_t i = 0; i < write_size; ++i) {
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `Load`

```
    {
        auto buf_handle1 = buf1->Load();
        EXPECT_EQ(buf1->rc(), 1u);
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## M

### `make_shared`

```
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
    auto base_dir = std::make_shared<s...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `make_unique`

```
    auto test_fname1 = std::make_shared<std::string>("test1");
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1,...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `memory`

```

    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `memory_limit`

```

    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `move`

```
    auto file_worker1 = std::make_unique<DataFileWorker>(base_dir, temp_dir, file_dir1, test_fname1, test_size1, persistence_manager);
    auto buf1 =...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## N

### `NULL_CONFIG_PATH`

```
                         BufferHandleTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `out`

```

        // out of memory exception
        EXPECT_THROW_WITHOUT_STACKTRACE({ auto buf_handle3 = buf3->Load(); }, UnrecoverableException);
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `persistence_manager`

```
import :infinity_context;
import :persistence_manager;
import :default_values;
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `public`

```

class BufferHandleTest : public BaseTestParamStr {};

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## S

### `Save`

```

        buf1->Save();
    }
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `size_t`

```

    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `spill`

```
        auto buf_handle3 = buf3->Load();
        // Flush buf1 to spill directory
    }
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `static_cast`

```

        auto data = static_cast<int *>(buf_handle1.GetDataMut());
        for (size_t i = 0; i < write_size; ++i) {
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `status`

```
        EXPECT_EQ(buf3->rc(), 0u);
        EXPECT_EQ(buf3->status(), BufferStatus::kNew);
        EXPECT_EQ(buf3->type(), BufferType::kEphemeral);
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `std`

```
    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `storage`

```
import :default_values;
import :storage;

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `string`

```
    size_t memory_limit = 1024;
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## T

### `TEST_P`

```

TEST_P(BufferHandleTest, test1) {

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `TestWithDifferentParams`

```

INSTANTIATE_TEST_SUITE_P(TestWithDifferentParams,
                         BufferHandleTest,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `temp_dir`

```
    std::string data_dir(GetFullDataDir());
    auto temp_dir = std::make_shared<std::string>(GetFullTmpDir());
    auto base_dir = std::make_shared<s...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test1`

```

TEST_P(BufferHandleTest, test1) {

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test2`

```
    auto file_dir2 = std::make_shared<std::string>("dir2");
    auto test_fname2 = std::make_shared<std::string>("test2");
    auto file_worker2 = std...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test3`

```
    auto file_dir3 = std::make_shared<std::string>("dir3");
    auto test_fname3 = std::make_shared<std::string>("test3");
    auto file_worker3 = std...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test_fname1`

```
    auto file_dir1 = std::make_shared<std::string>("dir1");
    auto test_fname1 = std::make_shared<std::string>("test1");
    auto file_worker1 = std...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test_fname2`

```
    auto file_dir2 = std::make_shared<std::string>("dir2");
    auto test_fname2 = std::make_shared<std::string>("test2");
    auto file_worker2 = std...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test_fname3`

```
    auto file_dir3 = std::make_shared<std::string>("dir3");
    auto test_fname3 = std::make_shared<std::string>("test3");
    auto file_worker3 = std...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test_size1`

```

    size_t test_size1 = 512;
    auto file_dir1 = std::make_shared<std::string>("dir1");
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test_size2`

```

    size_t test_size2 = 512;
    auto file_dir2 = std::make_shared<std::string>("dir2");
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `test_size3`

```

    size_t test_size3 = 512;
    auto file_dir3 = std::make_shared<std::string>("dir3");
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `testing`

```
                         BufferHandleTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `type`

```
        EXPECT_EQ(buf3->status(), BufferStatus::kNew);
        EXPECT_EQ(buf3->type(), BufferType::kEphemeral);
    }
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `UnrecoverableException`

```
        // out of memory exception
        EXPECT_THROW_WITHOUT_STACKTRACE({ auto buf_handle3 = buf3->Load(); }, UnrecoverableException);
        EXPE...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## V

### `VFS_OFF_CONFIG_PATH`

```
                         BufferHandleTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `Values`

```
                         BufferHandleTest,
                         ::testing::Values(BaseTestParamStr::NULL_CONFIG_PATH, BaseTestParamStr::VFS_OFF_CO...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `write_size`

```

    size_t write_size = 128;
    // 4 * 128 == 512
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](buffer_handle_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
