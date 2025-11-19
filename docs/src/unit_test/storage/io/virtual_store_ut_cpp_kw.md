# Keywords Index: virtual_store_ut.cpp

**Source:** `src/unit_test/storage/io/virtual_store_ut.cpp`
**Total Keywords:** 203

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Append`

```

TEST_F(VirtualStoreTest, TestAppend) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `abc`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `append_status`

```

    auto [appended_handle, append_status] = VirtualStore::Open(dst_path, FileAccessMode::kRead);
    if (!append_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `appended_handle`

```

    auto [appended_handle, append_status] = VirtualStore::Open(dst_path, FileAccessMode::kRead);
    if (!append_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `auto`

```

    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `BaseTest`

```

class VirtualStoreTest : public BaseTest {};

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `BucketExists`

```

    if(VirtualStore::BucketExists()){
        std::string path = std::string(GetFullTmpDir()) + "/test_minio_upload.abc";
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `bucket`

```
    } else {
        LOG_INFO("bucket existence check failed, skip the test");
    }
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `CleanupDirectory`

```

    VirtualStore::CleanupDirectory(dir);

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `char`

```
    size_t len = 10;
    std::unique_ptr<char[]> data_array = std::make_unique<char[]>(len);
    for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `check`

```
    } else {
        LOG_INFO("bucket existence check failed, skip the test");
    }
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `class`

```

class VirtualStoreTest : public BaseTest {};

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `cleanup_test_dir`

```
    using namespace infinity;
    std::string dir = std::string(GetFullTmpDir()) + "/cleanup_test_dir";
    std::string file_path1 = dir + "/file1.txt...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `combined_data`

```

    std::unique_ptr<char[]> combined_data = std::make_unique<char[]>(src_len + dst_len);
    auto [read_len, read_status] = appended_handle->Read(com...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `compilation_config`

```
import global_resource_usage;
import compilation_config;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `config`

```
import global_resource_usage;
import compilation_config;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `config_path`

```
    using namespace infinity;
    auto config_path = std::make_shared<std::string>(std::string(test_data_path())+"/config/test_minio_s3_storage.toml")...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## D

### `DeleteFile`

```
    file_handle->Sync();
    VirtualStore::DeleteFile(path);
    EXPECT_FALSE(VirtualStore::Exists(path));
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `DownloadObject`

```

        status1 = VirtualStore::DownloadObject(path, path);
        EXPECT_TRUE(status1.ok());
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `data_array`

```
    size_t len = 10;
    std::unique_ptr<char[]> data_array = std::make_unique<char[]>(len);
    for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `data_array1`

```
    size_t len1 = 10;
    std::unique_ptr<char[]> data_array1 = std::make_unique<char[]>(len1);
    for (size_t i = 0; i < len1; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `data_array2`

```
    size_t len2 = 20;
    std::unique_ptr<char[]> data_array2 = std::make_unique<char[]>(len2);
    for (size_t i = 0; i < len2; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `dir`

```
    using namespace infinity;
    std::string dir = std::string(GetFullTmpDir()) + "/unit_test";
    std::string path = dir + "/test_file.test";
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `dst_data`

```
    size_t dst_len = 5;
    std::unique_ptr<char[]> dst_data = std::make_unique<char[]>(dst_len);
    for (size_t i = 0; i < dst_len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `dst_handler`

```

    auto [dst_handler, dst_status] = VirtualStore::Open(dst_path, FileAccessMode::kWrite);
    if (!dst_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `dst_len`

```

    size_t dst_len = 5;
    std::unique_ptr<char[]> dst_data = std::make_unique<char[]>(dst_len);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `dst_path`

```
    using namespace infinity;
    std::string dst_path = std::string(GetFullTmpDir()) + "/test_file_append_dst.abc";
    std::string src_path = std::s...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `dst_status`

```

    auto [dst_handler, dst_status] = VirtualStore::Open(dst_path, FileAccessMode::kWrite);
    if (!dst_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```

    EXPECT_EQ(read_len, len);
    for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
    VirtualStore::DeleteFile(path);
    EXPECT_FALSE(VirtualStore::Exists(path));
}
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `EXPECT_TRUE`

```

    EXPECT_TRUE(VirtualStore::Exists(path));
    EXPECT_TRUE(VirtualStore::Exists(dir));
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Exists`

```
    VirtualStore::DeleteFile(path);
    EXPECT_FALSE(VirtualStore::Exists(path));
}
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `else`

```
        EXPECT_FALSE(VirtualStore::Exists(path));
    } else {
        LOG_INFO("bucket existence check failed, skip the test");
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `existence`

```
    } else {
        LOG_INFO("bucket existence check failed, skip the test");
    }
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## F

### `FileAccessMode`

```

    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `failed`

```
    } else {
        LOG_INFO("bucket existence check failed, skip the test");
    }
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `false`

```
    infinity::InfinityContext::instance().InitPhase2();
    VirtualStore::InitRemoteStore(StorageType::kMinio, "192.168.200.165:9000", false, "minioad...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file1`

```
    std::string dir = std::string(GetFullTmpDir()) + "/cleanup_test_dir";
    std::string file_path1 = dir + "/file1.txt";
    std::string file_path2 ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file2`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file_handler1`

```

    auto [file_handler1, status1] = VirtualStore::Open(file_path1, FileAccessMode::kWrite);
    if (!status1.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file_handler2`

```

    auto [file_handler2, status2] = VirtualStore::Open(file_path2, FileAccessMode::kWrite);
    if (!status2.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file_path1`

```
    std::string dir = std::string(GetFullTmpDir()) + "/cleanup_test_dir";
    std::string file_path1 = dir + "/file1.txt";
    std::string file_path2 ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file_path2`

```
    std::string file_path1 = dir + "/file1.txt";
    std::string file_path2 = dir + "/file2.txt";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :infinity_context;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `file_writer`

```
import :logger;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## G

### `GetFullTmpDir`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `get`

```
    }
    file_handle->Append(data_array.get(), len);
    file_handle->Sync();
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import compilation_config;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `InfinityContext`

```
    auto config_path = std::make_shared<std::string>(std::string(test_data_path())+"/config/test_minio_s3_storage.toml");
    infinity::InfinityContex...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `InitPhase1`

```
    auto config_path = std::make_shared<std::string>(std::string(test_data_path())+"/config/test_minio_s3_storage.toml");
    infinity::InfinityContex...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `InitPhase2`

```
    infinity::InfinityContext::instance().InitPhase1(config_path);
    infinity::InfinityContext::instance().InitPhase2();
    VirtualStore::InitRemot...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `InitRemoteStore`

```
    infinity::InfinityContext::instance().InitPhase2();
    VirtualStore::InitRemoteStore(StorageType::kMinio, "192.168.200.165:9000", false, "minioad...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `i64`

```

    EXPECT_EQ(read_len, (i64)(src_len + dst_len));
    for (size_t i = 0; i < dst_len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.virtual_store;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `infinity_context`

```
import :file_reader;
import :infinity_context;
import :virtual_store;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.virtual_store;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `initial_len`

```

    size_t initial_len = 20;
    std::unique_ptr<char[]> data_array = std::make_unique<char[]>(initial_len);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `instance`

```
    auto config_path = std::make_shared<std::string>(std::string(test_data_path())+"/config/test_minio_s3_storage.toml");
    infinity::InfinityContex...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `LOG_INFO`

```
    } else {
        LOG_INFO("bucket existence check failed, skip the test");
    }
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `len`

```

    size_t len = 10;
    std::unique_ptr<char[]> data_array = std::make_unique<char[]>(len);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `len1`

```
    }
    size_t len1 = 10;
    std::unique_ptr<char[]> data_array1 = std::make_unique<char[]>(len1);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `len2`

```
    }
    size_t len2 = 20;
    std::unique_ptr<char[]> data_array2 = std::make_unique<char[]>(len2);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `local_file_handle`

```
import :virtual_store;
import :local_file_handle;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :file_writer;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## M

### `MakeDirectory`

```

    VirtualStore::MakeDirectory(dir);

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Merge`

```

TEST_F(VirtualStoreTest, TestMerge) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `make_shared`

```
    using namespace infinity;
    auto config_path = std::make_shared<std::string>(std::string(test_data_path())+"/config/test_minio_s3_storage.toml")...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `make_unique`

```
    size_t len = 10;
    std::unique_ptr<char[]> data_array = std::make_unique<char[]>(len);
    for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `message`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `minio_download`

```

TEST_F(VirtualStoreTest, minio_download) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `minio_upload`

```
/*
TEST_F(VirtualStoreTest, minio_upload) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `minioadmin`

```
    infinity::InfinityContext::instance().InitPhase2();
    VirtualStore::InitRemoteStore(StorageType::kMinio, "192.168.200.165:9000", false, "minioad...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `new_path`

```
    std::string old_path = std::string(GetFullTmpDir()) + "/test_file_old.abc";
    std::string new_path = std::string(GetFullTmpDir()) + "/test_file_...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## O

### `Open`

```

    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `old_path`

```
    using namespace infinity;
    std::string old_path = std::string(GetFullTmpDir()) + "/test_file_old.abc";
    std::string new_path = std::string(G...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `open_read_status`

```

    auto [read_handle, open_read_status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!open_read_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `open_write_status`

```

    auto [file_handle, open_write_status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!open_write_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## P

### `path`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `public`

```

class VirtualStoreTest : public BaseTest {};

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## R

### `Read`

```

TEST_F(VirtualStoreTest, TestRead) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `RemoveDirectory`

```

    VirtualStore::RemoveDirectory(dir);
    EXPECT_FALSE(VirtualStore::Exists(path));
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `RemoveObject`

```

        status1 = VirtualStore::RemoveObject(path);
        EXPECT_TRUE(status1.ok());
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Rename`

```

TEST_F(VirtualStoreTest, TestRename) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `read_data`

```

    std::unique_ptr<char[]> read_data = std::make_unique<char[]>(len);
    auto [read_len, read_status] = read_handle->Read(read_data.get(), len);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `read_handle`

```

    auto [read_handle, open_read_status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!open_read_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `read_len`

```
    std::unique_ptr<char[]> read_data = std::make_unique<char[]>(len);
    auto [read_len, read_status] = read_handle->Read(read_data.get(), len);
   ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `read_status`

```

    auto [read_handle, open_read_status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!open_read_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `StorageType`

```
    infinity::InfinityContext::instance().InitPhase2();
    VirtualStore::InitRemoteStore(StorageType::kMinio, "192.168.200.165:9000", false, "minioad...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Sync`

```
    file_handle->Append(data_array.get(), len);
    file_handle->Sync();
    VirtualStore::DeleteFile(path);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `size_t`

```

    size_t len = 10;
    std::unique_ptr<char[]> data_array = std::make_unique<char[]>(len);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `skip`

```
    } else {
        LOG_INFO("bucket existence check failed, skip the test");
    }
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `src_data`

```
    size_t src_len = 10;
    std::unique_ptr<char[]> src_data = std::make_unique<char[]>(src_len);
    for (size_t i = 0; i < src_len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `src_handler`

```

    auto [src_handler, src_status] = VirtualStore::Open(src_path, FileAccessMode::kWrite);
    if (!src_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `src_len`

```

    size_t src_len = 10;
    std::unique_ptr<char[]> src_data = std::make_unique<char[]>(src_len);
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `src_path`

```
    std::string dst_path = std::string(GetFullTmpDir()) + "/test_file_append_dst.abc";
    std::string src_path = std::string(GetFullTmpDir()) + "/tes...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `src_status`

```

    auto [src_handler, src_status] = VirtualStore::Open(src_path, FileAccessMode::kWrite);
    if (!src_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `status`

```

    auto [file_handle, status] = VirtualStore::Open(path, FileAccessMode::kWrite);
    if (!status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `status1`

```

    auto [file_handler1, status1] = VirtualStore::Open(file_path1, FileAccessMode::kWrite);
    if (!status1.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `status2`

```

    auto [file_handler2, status2] = VirtualStore::Open(file_path2, FileAccessMode::kWrite);
    if (!status2.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `std`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `string`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(VirtualStoreTest, TestAppend) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `TestAppend`

```

TEST_F(VirtualStoreTest, TestAppend) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `TestCleanDir`

```

TEST_F(VirtualStoreTest, TestCleanDir) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `TestDir`

```

TEST_F(VirtualStoreTest, TestDir) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `TestMerge`

```

TEST_F(VirtualStoreTest, TestMerge) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `TestRead`

```

TEST_F(VirtualStoreTest, TestRead) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `TestRename`

```

TEST_F(VirtualStoreTest, TestRename) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `TestTruncate`

```

TEST_F(VirtualStoreTest, TestTruncate) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Truncate`

```

TEST_F(VirtualStoreTest, TestTruncate) {
    using namespace infinity;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_data_path`

```
    using namespace infinity;
    auto config_path = std::make_shared<std::string>(std::string(test_data_path())+"/config/test_minio_s3_storage.toml")...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_file`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_file2`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_file_append_dst`

```
    using namespace infinity;
    std::string dst_path = std::string(GetFullTmpDir()) + "/test_file_append_dst.abc";
    std::string src_path = std::s...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_file_append_src`

```
    std::string dst_path = std::string(GetFullTmpDir()) + "/test_file_append_dst.abc";
    std::string src_path = std::string(GetFullTmpDir()) + "/tes...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_file_new`

```
    std::string old_path = std::string(GetFullTmpDir()) + "/test_file_old.abc";
    std::string new_path = std::string(GetFullTmpDir()) + "/test_file_...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_file_old`

```
    using namespace infinity;
    std::string old_path = std::string(GetFullTmpDir()) + "/test_file_old.abc";
    std::string new_path = std::string(G...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_file_read`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file_read.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_file_truncate`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file_truncate.abc";

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_minio_download`

```
    if(VirtualStore::BucketExists()){
        std::string path = std::string(GetFullTmpDir()) + "/test_minio_download.abc";
        auto [file_handle,...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_minio_s3_storage`

```
    using namespace infinity;
    auto config_path = std::make_shared<std::string>(std::string(test_data_path())+"/config/test_minio_s3_storage.toml")...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `test_minio_upload`

```
    if(VirtualStore::BucketExists()){
        std::string path = std::string(GetFullTmpDir()) + "/test_minio_upload.abc";
        auto [file_handle, s...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `toml`

```
    using namespace infinity;
    auto config_path = std::make_shared<std::string>(std::string(test_data_path())+"/config/test_minio_s3_storage.toml")...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `truncate_status`

```

    auto [truncated_handle, truncate_status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!truncate_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `truncated_data`

```

    std::unique_ptr<char[]> truncated_data = std::make_unique<char[]>(10);
    auto [read_len, read_status] = truncated_handle->Read(truncated_data.g...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `truncated_handle`

```

    auto [truncated_handle, truncate_status] = VirtualStore::Open(path, FileAccessMode::kRead);
    if (!truncate_status.ok()) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `txt`

```
    std::string dir = std::string(GetFullTmpDir()) + "/cleanup_test_dir";
    std::string file_path1 = dir + "/file1.txt";
    std::string file_path2 ...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## U

### `UnInit`

```

    VirtualStore::UnInitRemoteStore();
    infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `UnInitRemoteStore`

```

    VirtualStore::UnInitRemoteStore();
    infinity::InfinityContext::instance().UnInit();
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `UnrecoverableError`

```
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `UploadObject`

```

        auto status1 = VirtualStore::UploadObject(path, path);
        EXPECT_TRUE(status1.ok());
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `unique_ptr`

```
    size_t len = 10;
    std::unique_ptr<char[]> data_array = std::make_unique<char[]>(len);
    for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `VirtualStore`

```

class VirtualStoreTest : public BaseTest {};

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `VirtualStoreTest`

```

class VirtualStoreTest : public BaseTest {};

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `virtual_store`

```

module infinity_core:ut.virtual_store;

```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `write_data`

```
    size_t len = 10;
    std::unique_ptr<char[]> write_data = std::make_unique<char[]>(len);
    for (size_t i = 0; i < len; ++i) {
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](virtual_store_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
