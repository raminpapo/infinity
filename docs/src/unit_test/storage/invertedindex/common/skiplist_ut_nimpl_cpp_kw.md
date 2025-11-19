# Keywords Index: skiplist_ut_nimpl.cpp

**Source:** `src/unit_test/storage/invertedindex/common/skiplist_ut_nimpl.cpp`
**Total Keywords:** 153

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `ASSERT_EQ`

```
    list.Search(a, v);
    ASSERT_EQ(b, v);

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `add`

```

    // You can add additional assertions here to validate the correctness of the SkipList
}
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `additional`

```

    // You can add additional assertions here to validate the correctness of the SkipList
}
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `assertions`

```

    // You can add additional assertions here to validate the correctness of the SkipList
}
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `auto`

```
            String v;
            auto ret = list.Search(key, v);
            ASSERT_EQ(ret, true);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `available_chars`

```

static String available_chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `BaseTest`

```

class SkiplistTest : public BaseTest {};
typedef u32 KeyType;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `Begin`

```
    for (std::map<KeyType, ValueType>::iterator it = keys.begin(); it != keys.end(); ++it) {
        SkipList<KeyType, ValueType, NumComparator>::Iter...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `begin`

```

    for (std::map<KeyType, ValueType>::iterator it = keys.begin(); it != keys.end(); ++it) {
        ValueType v;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `bool`

```
            String result;
            bool ret = s.Search(key, result);
            ASSERT_EQ(ret, true);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `can`

```

    // You can add additional assertions here to validate the correctness of the SkipList
}
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `class`

```

class SkiplistTest : public BaseTest {};
typedef u32 KeyType;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `cmp`

```

    NumComparator cmp;
    SkipList<KeyType, ValueType, NumComparator> list(cmp);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `const`

```
public:
    i32 operator()(const int &lhs, const int &rhs) const {
        if (lhs < rhs)
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `constexpr`

```

    constexpr int N = 50000;
    constexpr int R = 50000;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `correctness`

```

    // You can add additional assertions here to validate the correctness of the SkipList
}
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## D

### `dis`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## E

### `End`

```
        SkipList<KeyType, ValueType, NumComparator>::Iterator iter = list.Begin(it->first);
        if (iter != list.End()) {
            ASSERT_EQ(it...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `else`

```
            return -1;
        else if (lhs == rhs)
            return 0;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `emplace`

```
        ValueType value = random() % R;
        if (keys.emplace(key, value).second) {
            list.Insert(key, value);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `end`

```

    for (std::map<KeyType, ValueType>::iterator it = keys.begin(); it != keys.end(); ++it) {
        ValueType v;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `first`

```
        ValueType v;
        if (list.Search(it->first, v)) {
            ASSERT_EQ(it->second, v);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## G

### `gen`

```
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_int_distribution<int> dis(max_value / 2, max_value);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## H

### `here`

```

    // You can add additional assertions here to validate the correctness of the SkipList
}
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `InitRamdomList`

```
std::vector<int> num_list;
void InitRamdomList(int num_elements, int max_value) {
    std::random_device rd;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `Insert`

```
    ValueType b = 111;
    list.Insert(a, b);
    ValueType v;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `Iterator`

```
    for (std::map<KeyType, ValueType>::iterator it = keys.begin(); it != keys.end(); ++it) {
        SkipList<KeyType, ValueType, NumComparator>::Iter...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `i32`

```
public:
    i32 operator()(const int &lhs, const int &rhs) const {
        if (lhs < rhs)
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.skiplist;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.skiplist;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `int`

```
public:
    i32 operator()(const int &lhs, const int &rhs) const {
        if (lhs < rhs)
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `iter`

```

    for (std::map<KeyType, ValueType>::iterator it = keys.begin(); it != keys.end(); ++it) {
        ValueType v;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `iterator`

```

    for (std::map<KeyType, ValueType>::iterator it = keys.begin(); it != keys.end(); ++it) {
        ValueType v;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## J

### `join`

```
    for (int i = 0; i < NUM_THREADS; ++i) {
        threads[i].join();
    }
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `KeyComparator`

```
TEST_F(SkiplistTest, test2) {
    KeyComparator cmp;
    SkipList<String, String, KeyComparator> list(cmp);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `KeyType`

```
class SkiplistTest : public BaseTest {};
typedef u32 KeyType;
typedef u32 ValueType;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `key`

```
    constexpr int R = 50000;
    std::map<KeyType, ValueType> keys;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `keys`

```
    constexpr int R = 50000;
    std::map<KeyType, ValueType> keys;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `len`

```
static String RandStr() {
    u32 len = random() % 100 + 50;
    String ret(len, '\0');
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `lhs`

```
public:
    i32 operator()(const int &lhs, const int &rhs) const {
        if (lhs < rhs)
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `list`

```

module infinity_core:ut.skiplist;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `logger`

```

import :logger;
import :skiplist;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## M

### `map`

```
    constexpr int R = 50000;
    std::map<KeyType, ValueType> keys;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `max_value`

```
std::vector<int> num_list;
void InitRamdomList(int num_elements, int max_value) {
    std::random_device rd;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `mt19937`

```
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_int_distribution<int> dis(max_value / 2, max_value);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## N

### `NUM_OPERATIONS`

```
constexpr int NUM_THREADS = 4;
constexpr int NUM_OPERATIONS = 1000;
KeyComparator cmp;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `NUM_THREADS`

```

constexpr int NUM_THREADS = 4;
constexpr int NUM_OPERATIONS = 1000;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `NumComparator`

```

class NumComparator {
public:
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `num_elements`

```
std::vector<int> num_list;
void InitRamdomList(int num_elements, int max_value) {
    std::random_device rd;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `num_list`

```

std::vector<int> num_list;
void InitRamdomList(int num_elements, int max_value) {
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `operator`

```
public:
    i32 operator()(const int &lhs, const int &rhs) const {
        if (lhs < rhs)
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## P

### `PerformOperations`

```
SkipList<String, String, KeyComparator> s(cmp);
void PerformOperations(int thread_id) {
    for (int i = 0; i < NUM_OPERATIONS; ++i) {
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `public`

```

class SkiplistTest : public BaseTest {};
typedef u32 KeyType;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `push_back`

```
    for (int i = 0; i < num_elements; i++) {
        num_list.push_back(dis(gen));
    }
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## R

### `RandStr`

```

static String RandStr() {
    u32 len = random() % 100 + 50;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `rand_i`

```
    for (size_t i = 0; i < len; i++) {
        size_t rand_i = random() % available_chars.size();
        ret[i] = available_chars[rand_i];
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `random`

```
static String RandStr() {
    u32 len = random() % 100 + 50;
    String ret(len, '\0');
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `random_device`

```
void InitRamdomList(int num_elements, int max_value) {
    std::random_device rd;
    std::mt19937 gen(rd());
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `result`

```

            String result;
            bool ret = s.Search(key, result);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `ret`

```
    u32 len = random() % 100 + 50;
    String ret(len, '\0');
    for (size_t i = 0; i < len; i++) {
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `return`

```
    }
    return ret;
}
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `rhs`

```
public:
    i32 operator()(const int &lhs, const int &rhs) const {
        if (lhs < rhs)
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## S

### `Search`

```
    ValueType v;
    list.Search(a, v);
    ASSERT_EQ(b, v);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `SkipList`

```
    NumComparator cmp;
    SkipList<KeyType, ValueType, NumComparator> list(cmp);

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `SkiplistTest`

```

class SkiplistTest : public BaseTest {};
typedef u32 KeyType;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `String`

```

static String available_chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `second`

```
        ValueType value = random() % R;
        if (keys.emplace(key, value).second) {
            list.Insert(key, value);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `size`

```
    String ret(len, '\0');
    for (size_t i = 0; i < len; i++) {
        size_t rand_i = random() % available_chars.size();
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `size_t`

```
    String ret(len, '\0');
    for (size_t i = 0; i < len; i++) {
        size_t rand_i = random() % available_chars.size();
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `skiplist`

```

module infinity_core:ut.skiplist;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `static`

```

static String available_chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `std`

```
    constexpr int R = 50000;
    std::map<KeyType, ValueType> keys;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SkiplistTest, test1) {

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `test1`

```

TEST_F(SkiplistTest, test1) {

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `test2`

```

TEST_F(SkiplistTest, test2) {
    KeyComparator cmp;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `test3`

```

TEST_F(SkiplistTest, test3) {
    std::thread threads[NUM_THREADS];
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `thread`

```
SkipList<String, String, KeyComparator> s(cmp);
void PerformOperations(int thread_id) {
    for (int i = 0; i < NUM_OPERATIONS; ++i) {
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `thread_id`

```
SkipList<String, String, KeyComparator> s(cmp);
void PerformOperations(int thread_id) {
    for (int i = 0; i < NUM_OPERATIONS; ++i) {
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `threads`

```
TEST_F(SkiplistTest, test3) {
    std::thread threads[NUM_THREADS];

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `to_string`

```
    for (int i = 0; i < N; i++) {
        String key = RandStr() + std::to_string(i);
        if (keys.emplace(key, key).second) {
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `true`

```
            auto ret = list.Search(key, v);
            ASSERT_EQ(ret, true);
            ASSERT_EQ(v, key);
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `typedef`

```
class SkiplistTest : public BaseTest {};
typedef u32 KeyType;
typedef u32 ValueType;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `u32`

```
class SkiplistTest : public BaseTest {};
typedef u32 KeyType;
typedef u32 ValueType;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `uniform_int_distribution`

```
    std::mt19937 gen(rd());
    std::uniform_int_distribution<int> dis(max_value / 2, max_value);

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## V

### `Value`

```
typedef u32 KeyType;
typedef u32 ValueType;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `ValueType`

```
typedef u32 KeyType;
typedef u32 ValueType;

```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `validate`

```

    // You can add additional assertions here to validate the correctness of the SkipList
}
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `value`

```
        KeyType key = random() % R;
        ValueType value = random() % R;
        if (keys.emplace(key, value).second) {
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `vector`

```

std::vector<int> num_list;
void InitRamdomList(int num_elements, int max_value) {
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `void`

```
std::vector<int> num_list;
void InitRamdomList(int num_elements, int max_value) {
    std::random_device rd;
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_ut_nimpl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
