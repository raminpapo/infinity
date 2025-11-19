# Keywords Index: external_sort_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/common/external_sort_ut.cpp`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `BaseTest`

```

class ExternalSortTest : public BaseTest {
public:
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `break`

```
                std::cout << "\nERROR: " << *(KeyType *)buf << ":" << i << std::endl;
                break;
            }
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `buf`

```
            fread(&len, sizeof(LenType), 1, f);
            char *buf = new char[len];
            fread(buf, len, 1, f);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `buffer`

```
        run_num = 10;
        char buffer[200];
        for (u32 i = 0; i < run_num; ++i) {
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `CheckMerger`

```
    template <class KeyType, class LenType>
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `CheckTermTuple`

```

    void CheckTermTuple(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `cassert`

```
#include "unit_test/gtest_expand.h"
#include <cassert>

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `char`

```
template <class T>
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `class`

```

template <class T>
std::vector<char> RandStr(T key) {
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `const`

```
    template <class KeyType, class LenType>
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `count`

```
        f = fopen("./tt", "r");
        u64 count = 0;
        fread(&count, sizeof(u64), 1, f);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `cout`

```
            if (*(KeyType *)buf != i) {
                std::cout << "\nERROR: " << *(KeyType *)buf << ":" << i << std::endl;
                break;
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## D

### `data`

```

    *(T *)str.data() = key;
    return str;
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `delete`

```
            }
            delete[] buf;
        }
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `doc_id`

```
                std::string str = std::to_string(i * SIZE / run_num + j);
                u32 doc_id = 34567; // i * SIZE / run_num + j;
             ...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `doc_id_`

```
            TermTuple tuple(buf, len);
            EXPECT_EQ(tuple.doc_id_, doc_id);
            EXPECT_EQ(tuple.doc_payload_, doc_payload);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `doc_payload`

```
                u32 term_pos = i;
                u16 doc_payload = 10086;
                memcpy(buffer, str.data(), str.size());
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `doc_payload_`

```
            EXPECT_EQ(tuple.doc_id_, doc_id);
            EXPECT_EQ(tuple.doc_payload_, doc_payload);
            delete[] buf;
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        fread(&count, sizeof(u64), 1, f);
        EXPECT_EQ(count, SIZE);
        for (u32 i = 0; i < count; ++i) {
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `ExternalSortTest`

```

class ExternalSortTest : public BaseTest {
public:
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `endl`

```
            if (*(KeyType *)buf != i) {
                std::cout << "\nERROR: " << *(KeyType *)buf << ":" << i << std::endl;
                break;
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `external_sort`

```

module infinity_core:ut.external_sort;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `external_sort_merger`

```
import third_party;
import :external_sort_merger;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## F

### `FILE`

```
        std::vector<char> str;
        FILE *f = fopen("./tt", "w+");
        fwrite(&SIZE, sizeof(u64), 1, f);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `fclose`

```
        }
        fclose(f);

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `filesystem`

```
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `fopen`

```
        std::vector<char> str;
        FILE *f = fopen("./tt", "w+");
        fwrite(&SIZE, sizeof(u64), 1, f);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `fread`

```
        u64 count = 0;
        fread(&count, sizeof(u64), 1, f);
        EXPECT_EQ(count, SIZE);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `fseek`

```
            u64 pos = ftell(f);
            fseek(f, 2 * sizeof(u32) + sizeof(u64), SEEK_CUR);
            u32 s = 0;
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `ftell`

```
        for (u32 i = 0; i < run_num; ++i) {
            u64 pos = ftell(f);
            fseek(f, 2 * sizeof(u32) + sizeof(u64), SEEK_CUR);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `fwrite`

```
        FILE *f = fopen("./tt", "w+");
        fwrite(&SIZE, sizeof(u64), 1, f);

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.external_sort;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.external_sort;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `KeyType`

```
protected:
    template <class KeyType, class LenType>
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `key`

```
template <class T>
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `LenType`

```
protected:
    template <class KeyType, class LenType>
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `len`

```
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
    while (len == sizeof(T))
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `memcpy`

```
                u16 doc_payload = 10086;
                memcpy(buffer, str.data(), str.size());
                buffer[str.size()] = '\0';
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `merger`

```
import third_party;
import :external_sort_merger;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `new`

```
            fread(&len, sizeof(LenType), 1, f);
            char *buf = new char[len];
            fread(buf, len, 1, f);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `next_run_pos`

```
            }
            u64 next_run_pos = ftell(f);
            fseek(f, pos, SEEK_SET);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `pos`

```
        for (u32 i = 0; i < run_num; ++i) {
            u64 pos = ftell(f);
            fseek(f, 2 * sizeof(u32) + sizeof(u64), SEEK_CUR);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `protected`

```

protected:
    template <class KeyType, class LenType>
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `public`

```

class ExternalSortTest : public BaseTest {
public:
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `push_back`

```
    for (u32 i = 0; i < len; ++i)
        str.push_back('a' + rand() % 26);

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## R

### `RandStr`

```
template <class T>
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `Run`

```
        SortMerger<KeyType, LenType> merger("./tt", run_num, bs, 2);
        merger.Run();

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `rand`

```
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
    while (len == sizeof(T))
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `remove`

```
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `return`

```
    *(T *)str.data() = key;
    return str;
}
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `run_num`

```

        u32 run_num = rand() % 300;
        while (run_num < 100 || SIZE % run_num != 0)
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## S

### `SEEK_CUR`

```
            u64 pos = ftell(f);
            fseek(f, 2 * sizeof(u32) + sizeof(u64), SEEK_CUR);
            u32 s = 0;
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `SEEK_END`

```
            fwrite(&next_run_pos, sizeof(u64), 1, f);
            fseek(f, 0, SEEK_END);
        }
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `SEEK_SET`

```
            u64 next_run_pos = ftell(f);
            fseek(f, pos, SEEK_SET);
            fwrite(&s, sizeof(u32), 1, f);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `SIZE`

```
    template <class KeyType, class LenType>
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `SortMerger`

```

        SortMerger<KeyType, LenType> merger("./tt", run_num, bs, 2);
        merger.Run();
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `size`

```
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
    while (len == sizeof(T))
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `sizeof`

```
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
    while (len == sizeof(T))
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `std`

```
template <class T>
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `string`

```
                // str = RandStr();
                std::string str = std::to_string(i * SIZE / run_num + j);
                u32 doc_id = 34567; // i...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `TEST_F`

```

TEST_F(ExternalSortTest, test1) {
    CheckMerger<u32, u8>(1000, 100000);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `TermTuple`

```

    void CheckTermTuple(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `template`

```

template <class T>
std::vector<char> RandStr(T key) {
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `term_pos`

```
                u32 doc_id = 34567; // i * SIZE / run_num + j;
                u32 term_pos = i;
                u16 doc_payload = 10086;
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `test1`

```

TEST_F(ExternalSortTest, test1) {
    CheckMerger<u32, u8>(1000, 100000);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `test2`

```

TEST_F(ExternalSortTest, test2) { CheckTermTuple(100, 1000000); }

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `third_party`

```

import third_party;
import :external_sort_merger;
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `to_string`

```
                // str = RandStr();
                std::string str = std::to_string(i * SIZE / run_num + j);
                u32 doc_id = 34567; // i...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `tuple`

```
            fread(buf, len, 1, f);
            TermTuple tuple(buf, len);
            EXPECT_EQ(tuple.doc_id_, doc_id);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `u16`

```
                u32 term_pos = i;
                u16 doc_payload = 10086;
                memcpy(buffer, str.data(), str.size());
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `u32`

```
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
    while (len == sizeof(T))
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `u64`

```
    template <class KeyType, class LenType>
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"
#include <cassert>
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `vector`

```
template <class T>
std::vector<char> RandStr(T key) {
    u32 len = rand() % 100 + sizeof(T);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `void`

```
    template <class KeyType, class LenType>
    void CheckMerger(const u64 SIZE, u32 bs = 100000000) {
        std::filesystem::remove("./tt");
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `while`

```
    u32 len = rand() % 100 + sizeof(T);
    while (len == sizeof(T))
        len = rand() % 100 + sizeof(T);
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](external_sort_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
