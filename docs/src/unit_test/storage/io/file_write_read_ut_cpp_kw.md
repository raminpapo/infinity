# Keywords Index: file_write_read_ut.cpp

**Source:** `src/unit_test/storage/io/file_write_read_ut.cpp`
**Total Keywords:** 142

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `abc`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file1.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `abca`

```
    file_reader.Read(read_str.data(), 4);
    EXPECT_STREQ(read_str.c_str(), "abca");
    EXPECT_FALSE(file_reader.Finished());
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `abcabcabc`

```
    file_reader.Read(read_str.data(), 9);
    EXPECT_STREQ(read_str.c_str(), "abcabcabc");
    for (u32 i = 0; i < 128; ++i) {
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `BaseTest`

```

class FileWriteReadTest : public BaseTest {};

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `buffer`

```
    for (size_t i = 0; i < 128; ++i) {
        std::string buffer = "abc";
        file_writer.Write(buffer.c_str(), buffer.size());
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `c_str`

```
        std::string buffer = "abc";
        file_writer.Write(buffer.c_str(), buffer.size());
    }
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `class`

```

class FileWriteReadTest : public BaseTest {};

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## D

### `DeleteFile`

```
    EXPECT_FALSE(file_reader.Finished());
    VirtualStore::DeleteFile(path);
}
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `data`

```
    read_str.resize(4);
    file_reader.Read(read_str.data(), 4);
    EXPECT_STREQ(read_str.c_str(), "abca");
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    file_writer.Flush();
    EXPECT_EQ(file_writer.GetFileSize(), 128 * 3);
    EXPECT_EQ(file_writer.total_written_, (size_t)128 * 3);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `EXPECT_FALSE`

```
    EXPECT_STREQ(read_str.c_str(), "abca");
    EXPECT_FALSE(file_reader.Finished());
    VirtualStore::DeleteFile(path);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `EXPECT_STREQ`

```
    file_reader.Read(read_str.data(), 4);
    EXPECT_STREQ(read_str.c_str(), "abca");
    EXPECT_FALSE(file_reader.Finished());
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
    }
    EXPECT_TRUE(file_reader.Finished());

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `exp`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## F

### `FileReader`

```

    FileReader file_reader(path, 128);
    std::string read_str;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `FileWriteReadTest`

```

class FileWriteReadTest : public BaseTest {};

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `FileWriter`

```
    std::string path = std::string(GetFullTmpDir()) + "/test_file1.abc";
    FileWriter file_writer(path, 128);

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `Finished`

```
    EXPECT_STREQ(read_str.c_str(), "abca");
    EXPECT_FALSE(file_reader.Finished());
    VirtualStore::DeleteFile(path);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `Flush`

```
    }
    file_writer.Flush();
    EXPECT_EQ(file_writer.GetFileSize(), 128 * 3);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `file_reader`

```
import :file_writer;
import :file_reader;
import :infinity_context;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `file_write_read`

```

module infinity_core:ut.file_write_read;

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `file_writer`

```
import :logger;
import :file_writer;
import :file_reader;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## G

### `GetFilePointer`

```
        if (i == 254) {
            a = file_reader.GetFilePointer();
        }
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `GetFileSize`

```
    file_writer.Flush();
    EXPECT_EQ(file_writer.GetFileSize(), 128 * 3);
    EXPECT_EQ(file_writer.total_written_, (size_t)128 * 3);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `GetFullTmpDir`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file1.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `i32`

```

    for (i32 i = 0; i < 1024; ++i) {
        file_writer.WriteInt(i);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.file_write_read;

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `infinity_context`

```
import :file_reader;
import :infinity_context;
import :virtual_store;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.file_write_read;

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `linelineline`

```

    std::string s = "linelineline";
    file_writer.Write(s.data(), s.size());
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :file_writer;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## P

### `path`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file1.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `public`

```

class FileWriteReadTest : public BaseTest {};

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## R

### `Read`

```

class FileWriteReadTest : public BaseTest {};

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `ReadByte`

```
    FileReader file_reader(path, 128);
    EXPECT_EQ(file_reader.ReadByte(), 'a');
    EXPECT_EQ(file_reader.ReadInt(), 4);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `ReadInt`

```
    for (i32 i = 0; i < 1024; ++i) {
        i32 a = file_reader.ReadInt();
        EXPECT_EQ(a, i);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `ReadLong`

```
    EXPECT_EQ(file_reader.ReadVInt(), 23);
    EXPECT_EQ(file_reader.ReadLong(), 4566);
    EXPECT_EQ(file_reader.ReadVLong(), 45639);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `ReadShort`

```
    EXPECT_EQ(file_reader.ReadVLong(), 45639);
    EXPECT_EQ(file_reader.ReadShort(), 328);
}
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `ReadVInt`

```
    for (u32 i = 0; i < 128; ++i) {
        u32 a = file_reader.ReadVInt();
        EXPECT_EQ(a, i);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `ReadVLong`

```
    EXPECT_EQ(file_reader.ReadLong(), 4566);
    EXPECT_EQ(file_reader.ReadVLong(), 45639);
    EXPECT_EQ(file_reader.ReadShort(), 328);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `read_s`

```
    FileReader file_reader(path, 128);
    std::string read_str;
    read_str.resize(4);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `read_str`

```
    FileReader file_reader(path, 128);
    std::string read_str;
    read_str.resize(4);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `resize`

```
    std::string read_str;
    read_str.resize(4);
    file_reader.Read(read_str.data(), 4);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `Seek`

```

TEST_F(FileWriteReadTest, TestFilePointerSeek) {
    using namespace infinity;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `Sync`

```
    file_writer.Write(buffer.c_str(), buffer.size());
    file_writer.Sync();

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `size`

```

    for (size_t i = 0; i < 128; ++i) {
        std::string buffer = "abc";
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `size_t`

```

    for (size_t i = 0; i < 128; ++i) {
        std::string buffer = "abc";
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `std`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file1.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `string`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file1.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(FileWriteReadTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `TestExceedWriterTotalSize`

```

TEST_F(FileWriteReadTest, TestExceedWriterTotalSize) {
    using namespace infinity;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `TestFileIODataTypes`

```

TEST_F(FileWriteReadTest, TestFileIODataTypes) {

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `TestFilePointerSeek`

```

TEST_F(FileWriteReadTest, TestFilePointerSeek) {
    using namespace infinity;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `TestFileReadOverflowBuffer`

```

TEST_F(FileWriteReadTest, TestFileReadOverflowBuffer) {
    using namespace infinity;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `TotalWrittenBytes`

```
    EXPECT_EQ(file_writer.GetFileSize(), 4 * 1024 + buffer.size());
    EXPECT_EQ(file_writer.TotalWrittenBytes(), 4 * 1024 + buffer.size());
}
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `test1`

```

TEST_F(FileWriteReadTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `test2`

```

TEST_F(FileWriteReadTest, test2) {
    using namespace infinity;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `test3`

```

TEST_F(FileWriteReadTest, test3) {
    using namespace infinity;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `test_file1`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file1.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `test_file2`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file2.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `test_file3`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file3.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `test_file_write_bytes`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_file_write_bytes.abc";
    FileWriter file_writer(path, 128...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `test_io_alltypes`

```
    using namespace infinity;
    std::string path = std::string(GetFullTmpDir()) + "/test_io_alltypes.abc";
    FileWriter file_writer(path, 128);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `total_written_`

```
    EXPECT_EQ(file_writer.GetFileSize(), 128 * 3);
    EXPECT_EQ(file_writer.total_written_, (size_t)128 * 3);

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `u32`

```

    for (u32 i = 0; i < 128; ++i) {
        file_writer.WriteVInt(i);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `u64`

```
    FileReader file_reader(path, 128);
    u64 a;
    for (i32 i = 0; i < 1024; ++i) {
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `VirtualStore`

```
    EXPECT_FALSE(file_reader.Finished());
    VirtualStore::DeleteFile(path);
}
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `virtual_store`

```
import :infinity_context;
import :virtual_store;

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `Write`

```

class FileWriteReadTest : public BaseTest {};

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `WriteByte`

```

    file_writer.WriteByte('a');
    file_writer.WriteInt(4);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `WriteInt`

```
    for (i32 i = 0; i < 1024; ++i) {
        file_writer.WriteInt(i);
    }
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `WriteLong`

```
    file_writer.WriteVInt(23);
    file_writer.WriteLong(4566);
    file_writer.WriteVLong(45639);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `WriteShort`

```
    file_writer.WriteVLong(45639);
    file_writer.WriteShort(328);

```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `WriteVInt`

```
    for (u32 i = 0; i < 128; ++i) {
        file_writer.WriteVInt(i);
    }
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `WriteVLong`

```
    file_writer.WriteLong(4566);
    file_writer.WriteVLong(45639);
    file_writer.WriteShort(328);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `while`

```
    i32 exp = 254;
    while (!file_reader.Finished()) {
        EXPECT_EQ(file_reader.ReadInt(), exp);
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](file_write_read_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
