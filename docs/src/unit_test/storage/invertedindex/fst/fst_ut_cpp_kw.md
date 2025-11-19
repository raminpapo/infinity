# Keywords Index: fst_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/fst/fst_ut.cpp`
**Total Keywords:** 161

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `April`

```
                                                       {"March", 3},
                                                       {"April", 4},
            ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `August`

```
                                                       {"July", 7},
                                                       {"August", 8},
            ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `auto`

```
    FstBuilder builder(wtr);
    for (auto &month : months) {
        builder.Insert((u8 *)month.first.c_str(), month.first.length(), month.second);
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `BaseTest`

```

class FstTest : public BaseTest {
public:
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Bound`

```
    size_t b1_num = 3, b2_num = 7;
    Bound b1(Bound::kIncluded, (u8 *)months[b1_num].first.data(), months[b1_num].first.length());
    Bound b2(Boun...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `BuildFile`

```

TEST_F(FstTest, BuildFileEmpty) {
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `BuildFileEmpty`

```

TEST_F(FstTest, BuildFileEmpty) {
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `BuildMem`

```

TEST_F(FstTest, BuildMemEmpty) {
    std::vector<u8> buffer;
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `BuildMemEmpty`

```

TEST_F(FstTest, BuildMemEmpty) {
    std::vector<u8> buffer;
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `BytesWritten`

```
    builder.Finish();
    u64 written = builder.BytesWritten();
    EXPECT_EQ(written, 32); // written doesn't include the checksum
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `b1_num`

```

    size_t b1_num = 3, b2_num = 7;
    Bound b1(Bound::kIncluded, (u8 *)months[b1_num].first.data(), months[b1_num].first.length());
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `b2_num`

```

    size_t b1_num = 3, b2_num = 7;
    Bound b1(Bound::kIncluded, (u8 *)months[b1_num].first.data(), months[b1_num].first.length());
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `begin`

```
    void SetUp() {
        std::sort(months.begin(), months.end(), [](const std::pair<std::string, u64> &a, const std::pair<std::string, u64> &b) {
  ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `binary`

```
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::binary | std::ios::trunc);
    Ostre...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `bool`

```
    for (auto &month : months) {
        bool found = f.Get((u8 *)month.first.c_str(), month.first.length(), val);
        EXPECT_TRUE(found);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `buffer`

```
TEST_F(FstTest, BuildMemEmpty) {
    std::vector<u8> buffer;
    FstBufferWriter wtr(buffer);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `build`

```
import :fst.fst;
import :fst.build;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `builder`

```
    FstBufferWriter wtr(buffer);
    FstBuilder builder(wtr);
    builder.Finish();
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `c_str`

```
    for (auto &month : months) {
        builder.Insert((u8 *)month.first.c_str(), month.first.length(), month.second);
    }
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `char`

```
    while (s.Next(key, val)) {
        std::string name((char *)key.data(), key.size());
        EXPECT_EQ(name, months[i].first);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `checksum`

```
    u64 written = builder.BytesWritten();
    EXPECT_EQ(written, 32); // written doesn't include the checksum
    EXPECT_EQ(buffer.size(), 36);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `class`

```

class FstTest : public BaseTest {
public:
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `close`

```
    u64 written = builder.BytesWritten();
    ofs.close();
    EXPECT_EQ(written, 32); // written doesn't include the checksum
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `const`

```
    void SetUp() {
        std::sort(months.begin(), months.end(), [](const std::pair<std::string, u64> &a, const std::pair<std::string, u64> &b) {
  ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## D

### `December`

```
                                                       {"November", 11},
                                                       {"December", 12}};

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `data`

```

    Fst f(buffer.data(), buffer.size());
    f.Verify();
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `doesn`

```
    u64 written = builder.BytesWritten();
    EXPECT_EQ(written, 32); // written doesn't include the checksum
    EXPECT_EQ(buffer.size(), 36);
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    u64 written = builder.BytesWritten();
    EXPECT_EQ(written, 32); // written doesn't include the checksum
    EXPECT_EQ(buffer.size(), 36);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `EXPECT_GT`

```
    EXPECT_EQ(f.Len(), months.size());
    EXPECT_GT(f.Size(), 36);
    u64 val;
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `EXPECT_TRUE`

```
        bool found = f.Get((u8 *)month.first.c_str(), month.first.length(), val);
        EXPECT_TRUE(found);
        EXPECT_EQ(val, month.second);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `empty`

```
TEST_F(FstTest, BuildFileEmpty) {
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::bi...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `end`

```
    void SetUp() {
        std::sort(months.begin(), months.end(), [](const std::pair<std::string, u64> &a, const std::pair<std::string, u64> &b) {
  ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## F

### `February`

```
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
       ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Finish`

```
    FstBuilder builder(wtr);
    builder.Finish();
    u64 written = builder.BytesWritten();
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Fst`

```

class FstTest : public BaseTest {
public:
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `FstBufferWriter`

```
    std::vector<u8> buffer;
    FstBufferWriter wtr(buffer);
    FstBuilder builder(wtr);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `FstBuilder`

```
    FstBufferWriter wtr(buffer);
    FstBuilder builder(wtr);
    builder.Finish();
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `FstStream`

```
    EXPECT_GT(f.Size(), 36);
    FstStream s(f);
    std::vector<u8> key;
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `FstTest`

```

class FstTest : public BaseTest {
public:
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `false`

```
    f.Verify();
    EXPECT_EQ(f.IsEmpty(), false);
    EXPECT_EQ(f.Len(), months.size());
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `file_size`

```
    EXPECT_EQ(written, 32); // written doesn't include the checksum
    EXPECT_EQ(std::filesystem::file_size(fst_path), 36);
}
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `filesystem`

```
    EXPECT_EQ(written, 32); // written doesn't include the checksum
    EXPECT_EQ(std::filesystem::file_size(fst_path), 36);
}
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `first`

```
        std::sort(months.begin(), months.end(), [](const std::pair<std::string, u64> &a, const std::pair<std::string, u64> &b) {
            return a....
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `found`

```
    for (auto &month : months) {
        bool found = f.Get((u8 *)month.first.c_str(), month.first.length(), val);
        EXPECT_TRUE(found);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `fst`

```

module infinity_core:ut.fst;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `fst_path`

```
TEST_F(FstTest, BuildFileEmpty) {
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::bi...
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## G

### `Get`

```
TEST_F(FstTest, BuildFileEmpty) {
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::bi...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `GetFullTmpDir`

```
TEST_F(FstTest, BuildFileEmpty) {
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::bi...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fst_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Insert`

```
    for (auto &month : months) {
        builder.Insert((u8 *)month.first.c_str(), month.first.length(), month.second);
    }
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `IsEmpty`

```
    f.Verify();
    EXPECT_EQ(f.IsEmpty(), true);
    EXPECT_EQ(f.Len(), 0);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Iterate`

```

TEST_F(FstTest, Iterate) {
    std::vector<u8> buffer;
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.fst;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.fst;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `ios`

```
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::binary | std::ios::trunc);
    Ostre...
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## J

### `January`

```
public:
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `July`

```
                                                       {"June", 6},
                                                       {"July", 7},
              ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `June`

```
                                                       {"May", 5},
                                                       {"June", 6},
               ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `key`

```
    FstStream s(f);
    std::vector<u8> key;
    u64 val;
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Len`

```
    EXPECT_EQ(f.IsEmpty(), true);
    EXPECT_EQ(f.Len(), 0);
    EXPECT_EQ(f.Size(), 36);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `length`

```
    for (auto &month : months) {
        builder.Insert((u8 *)month.first.c_str(), month.first.length(), month.second);
    }
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fst_ut_cpp_docs.md)


## M

### `March`

```
                                                       {"February", 2},
                                                       {"March", 3},
         ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `May`

```
                                                       {"April", 4},
                                                       {"May", 5},
              ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `month`

```
public:
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `months`

```
public:
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## N

### `Next`

```
    size_t i = 0;
    while (s.Next(key, val)) {
        std::string name((char *)key.data(), key.size());
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `November`

```
                                                       {"October", 10},
                                                       {"November", 11},
     ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `name`

```

using namespace infinity;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## O

### `October`

```
                                                       {"September", 9},
                                                       {"October", 10},
     ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `OstreamWriter`

```
    std::ofstream ofs(fst_path, std::ios::binary | std::ios::trunc);
    OstreamWriter wtr(ofs);
    FstBuilder builder(wtr);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `ofs`

```
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::binary | std::ios::trunc);
    Ostre...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `ofstream`

```
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::binary | std::ios::trunc);
    Ostre...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## P

### `pair`

```
public:
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `protected`

```

protected:
    void SetUp() {
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `public`

```

class FstTest : public BaseTest {
public:
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## R

### `Reset`

```
    Bound b2(Bound::kExcluded, (u8 *)months[b2_num].first.data(), months[b2_num].first.length());
    s.Reset(b1, b2);
    i = b1_num;
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `RootAddr`

```
    EXPECT_EQ(f.Size(), 36);
    EXPECT_EQ(f.RootAddr(), 0UL);
}
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `return`

```
        std::sort(months.begin(), months.end(), [](const std::pair<std::string, u64> &a, const std::pair<std::string, u64> &b) {
            return a....
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `September`

```
                                                       {"August", 8},
                                                       {"September", 9},
       ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `SetUp`

```
protected:
    void SetUp() {
        std::sort(months.begin(), months.end(), [](const std::pair<std::string, u64> &a, const std::pair<std::string, u6...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Size`

```
    EXPECT_EQ(f.Len(), 0);
    EXPECT_EQ(f.Size(), 36);
    EXPECT_EQ(f.RootAddr(), 0UL);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `second`

```
    for (auto &month : months) {
        builder.Insert((u8 *)month.first.c_str(), month.first.length(), month.second);
    }
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `size`

```
    EXPECT_EQ(written, 32); // written doesn't include the checksum
    EXPECT_EQ(buffer.size(), 36);

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `size_t`

```
    u64 val;
    size_t i = 0;
    while (s.Next(key, val)) {
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `sort`

```
    void SetUp() {
        std::sort(months.begin(), months.end(), [](const std::pair<std::string, u64> &a, const std::pair<std::string, u64> &b) {
  ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `std`

```
public:
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `string`

```
public:
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(FstTest, BuildMemEmpty) {
    std::vector<u8> buffer;
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `true`

```
    f.Verify();
    EXPECT_EQ(f.IsEmpty(), true);
    EXPECT_EQ(f.Len(), 0);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `trunc`

```
    std::string fst_path = std::string(GetFullTmpDir()) + "/empty.fst";
    std::ofstream ofs(fst_path, std::ios::binary | std::ios::trunc);
    Ostre...
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `u64`

```
public:
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](fst_ut_cpp_docs.md)


## V

### `Verify`

```
    Fst f(buffer.data(), buffer.size());
    f.Verify();
    EXPECT_EQ(f.IsEmpty(), true);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `val`

```
    EXPECT_GT(f.Size(), 36);
    u64 val;
    for (auto &month : months) {
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `vector`

```
public:
    std::vector<std::pair<std::string, u64>> months = {{"January", 1},
                                                       {"February", 2},
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `void`

```
protected:
    void SetUp() {
        std::sort(months.begin(), months.end(), [](const std::pair<std::string, u64> &a, const std::pair<std::string, u6...
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `while`

```
    size_t i = 0;
    while (s.Next(key, val)) {
        std::string name((char *)key.data(), key.size());
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `writer`

```

import :fst.writer;
import :fst.fst;
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `written`

```
    builder.Finish();
    u64 written = builder.BytesWritten();
    EXPECT_EQ(written, 32); // written doesn't include the checksum
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `wtr`

```
    std::vector<u8> buffer;
    FstBufferWriter wtr(buffer);
    FstBuilder builder(wtr);
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fst_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fst_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
