# Keywords Index: test_pgm_ut.cpp

**Source:** `src/unit_test/storage/secondary_index/test_pgm_ut.cpp`
**Total Keywords:** 134

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `array`

```
    using PGM = PGMT<T>::type;
    std::array<T, TestNum> data;
    uint32_t cnt = TestNum;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `auto`

```
    for (uint32_t i = 0; i < this->cnt; ++i) {
        auto [pos, lo, hi] = this->pgm->search(this->data[i]);
        EXPECT_LE(lo, i);
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `BaseTest`

```
template <typename T>
class TestPGM : public BaseTest {
public:
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `begin`

```
            std::uniform_int_distribution<T> distrib(std::numeric_limits<T>::lowest(), std::numeric_limits<T>::max() - 1);
            std::generate(d...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `class`

```
template <typename T>
class TestPGM : public BaseTest {
public:
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `cnt`

```
    std::array<T, TestNum> data;
    uint32_t cnt = TestNum;
    std::unique_ptr<PGM> pgm;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `constexpr`

```

constexpr uint32_t TestNum = 200;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## D

### `data`

```
    using PGM = PGMT<T>::type;
    std::array<T, TestNum> data;
    uint32_t cnt = TestNum;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `distrib`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `double`

```
template <typename T>
    requires std::same_as<T, double>
struct PGMT<T> {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## E

### `EXPECT_GE`

```
        EXPECT_LE(lo, i);
        EXPECT_GE(hi, i);
    }
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `EXPECT_LE`

```
        auto [pos, lo, hi] = this->pgm->search(this->data[i]);
        EXPECT_LE(lo, i);
        EXPECT_GE(hi, i);
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `else`

```
            std::generate(data.begin(), data.end(), [&] { return distrib(gen); });
        } else if constexpr (std::floating_point<T>) {
            ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `end`

```
            std::uniform_int_distribution<T> distrib(std::numeric_limits<T>::lowest(), std::numeric_limits<T>::max() - 1);
            std::generate(d...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## F

### `false`

```
        } else {
            static_assert(false, "Unsupported type");
        }
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `float`

```
template <typename T>
    requires std::integral<T> || std::same_as<T, float>
struct PGMT<T> {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `floating_point`

```
            std::generate(data.begin(), data.end(), [&] { return distrib(gen); });
        } else if constexpr (std::floating_point<T>) {
            ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## G

### `gen`

```
        std::random_device rd;
        std::mt19937 gen(rd());
        if constexpr (std::integral<T>) {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `generate`

```
            std::uniform_int_distribution<T> distrib(std::numeric_limits<T>::lowest(), std::numeric_limits<T>::max() - 1);
            std::generate(d...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_pgm;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_pgm;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `int16_t`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `int32_t`

```

constexpr uint32_t TestNum = 200;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `int64_t`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `int8_t`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `integral`

```
template <typename T>
    requires std::integral<T> || std::same_as<T, float>
struct PGMT<T> {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `lowest`

```
        if constexpr (std::integral<T>) {
            std::uniform_int_distribution<T> distrib(std::numeric_limits<T>::lowest(), std::numeric_limits<T...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## M

### `make_unique`

```
        cnt = std::unique(data.begin(), data.end()) - data.begin();
        pgm = std::make_unique<PGM>(data.begin(), data.begin() + cnt);
    }
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `max`

```
        if constexpr (std::integral<T>) {
            std::uniform_int_distribution<T> distrib(std::numeric_limits<T>::lowest(), std::numeric_limits<T...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `mt19937`

```
        std::random_device rd;
        std::mt19937 gen(rd());
        if constexpr (std::integral<T>) {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `numeric_limits`

```
        if constexpr (std::integral<T>) {
            std::uniform_int_distribution<T> distrib(std::numeric_limits<T>::lowest(), std::numeric_limits<T...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `override`

```

    void SetUp() override {
        std::random_device rd;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## P

### `PGM`

```
template <typename T>
struct PGMT;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `PGMIndex`

```
struct PGMT<T> {
    using type = PGMIndex<T, 64, 4, float>;
};
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `PGMT`

```
template <typename T>
struct PGMT;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `pgm`

```

module infinity_core:ut.test_pgm;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `pos`

```
    for (uint32_t i = 0; i < this->cnt; ++i) {
        auto [pos, lo, hi] = this->pgm->search(this->data[i]);
        EXPECT_LE(lo, i);
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `public`

```
template <typename T>
class TestPGM : public BaseTest {
public:
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## R

### `random_device`

```
    void SetUp() override {
        std::random_device rd;
        std::mt19937 gen(rd());
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `requires`

```
template <typename T>
    requires std::integral<T> || std::same_as<T, float>
struct PGMT<T> {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `return`

```
            std::uniform_int_distribution<T> distrib(std::numeric_limits<T>::lowest(), std::numeric_limits<T>::max() - 1);
            std::generate(d...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `SetUp`

```

    void SetUp() override {
        std::random_device rd;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `same_as`

```
template <typename T>
    requires std::integral<T> || std::same_as<T, float>
struct PGMT<T> {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `search`

```
    for (uint32_t i = 0; i < this->cnt; ++i) {
        auto [pos, lo, hi] = this->pgm->search(this->data[i]);
        EXPECT_LE(lo, i);
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `sort`

```
        }
        std::sort(data.begin(), data.end());
        cnt = std::unique(data.begin(), data.end()) - data.begin();
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `static_assert`

```
        } else {
            static_assert(false, "Unsupported type");
        }
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `std`

```
template <typename T>
    requires std::integral<T> || std::same_as<T, float>
struct PGMT<T> {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `struct`

```
template <typename T>
struct PGMT;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## T

### `TYPED_TEST`

```

TYPED_TEST_SUITE(TestPGM, TestPGMTypes);

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `TYPED_TEST_SUITE`

```

TYPED_TEST_SUITE(TestPGM, TestPGMTypes);

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `TestNum`

```

constexpr uint32_t TestNum = 200;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `TestPGM`

```
template <typename T>
class TestPGM : public BaseTest {
public:
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `TestPGMTypeSupport`

```

TYPED_TEST(TestPGM, TestPGMTypeSupport) {
    for (uint32_t i = 0; i < this->cnt; ++i) {
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `TestPGMTypes`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `Types`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `template`

```

template <typename T>
struct PGMT;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `test_pgm`

```

module infinity_core:ut.test_pgm;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `testing`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `type`

```

template <typename T>
struct PGMT;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `typename`

```

template <typename T>
struct PGMT;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `Unsupported`

```
        } else {
            static_assert(false, "Unsupported type");
        }
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `uint16_t`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `uint32_t`

```

constexpr uint32_t TestNum = 200;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `uint64_t`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `uint8_t`

```

using TestPGMTypes = ::testing::Types<int8_t, int16_t, int32_t, int64_t, uint8_t, uint16_t, uint32_t, uint64_t, float, double>;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `uniform_int_distribution`

```
        if constexpr (std::integral<T>) {
            std::uniform_int_distribution<T> distrib(std::numeric_limits<T>::lowest(), std::numeric_limits<T...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `uniform_real_distribution`

```
        } else if constexpr (std::floating_point<T>) {
            std::uniform_real_distribution<T> distrib(std::numeric_limits<T>::lowest() / 2, std...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `unique`

```
    uint32_t cnt = TestNum;
    std::unique_ptr<PGM> pgm;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `unique_ptr`

```
    uint32_t cnt = TestNum;
    std::unique_ptr<PGM> pgm;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `void`

```

    void SetUp() override {
        std::random_device rd;
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_pgm_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
