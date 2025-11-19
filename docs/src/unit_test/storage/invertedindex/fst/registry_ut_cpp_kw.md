# Keywords Index: registry_ut.cpp

**Source:** `src/unit_test/storage/invertedindex/fst/registry_ut.cpp`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `been`

```

    // Verify the existing value has been overwritten.
    key.k_ = 8;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `bool`

```
    Key(int k) : k_(k) {}
    bool operator==(const Key &rhs) const { return k_ == rhs.k_; }
    size_t Hash() const { return size_t(k_); }
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `class`

```

class RegistryTest : public ::testing::Test {
protected:
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `conflicting`

```

    // Inserting a hash-conflicting key should overwrite the existing value.
    key.k_ = 16;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `const`

```
    Key(int k) : k_(k) {}
    bool operator==(const Key &rhs) const { return k_ == rhs.k_; }
    size_t Hash() const { return size_t(k_); }
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## D

### `default`

```
    int k_{0};
    Key() = default;
    Key(int k) : k_(k) {}
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## E

### `EXPECT_TRUE`

```
    ent = registry.Find(key);
    EXPECT_TRUE(!ent.found_ && ent.slot_ == 1UL);
    registry.Insert(ent.slot_, key, 100UL);
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `ent`

```
    Key key;
    RegistryEntry<size_t> ent;

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `existing`

```

    // Inserting a hash-conflicting key should overwrite the existing value.
    key.k_ = 16;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## F

### `Find`

```

TEST_F(RegistryTest, InsertAndFind) {
    Key key;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `found_`

```
    ent = registry.Find(key);
    EXPECT_TRUE(!ent.found_ && ent.slot_ == 1UL);
    registry.Insert(ent.slot_, key, 100UL);
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `fst`

```

import :fst.registry;

```

[↑ Back to docs](registry_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](registry_ut_cpp_docs.md)


## H

### `Hash`

```
    bool operator==(const Key &rhs) const { return k_ == rhs.k_; }
    size_t Hash() const { return size_t(k_); }
};
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `has`

```

    // Inserting a hash-conflicting key should overwrite the existing value.
    key.k_ = 16;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `hash`

```

    // Inserting a hash-conflicting key should overwrite the existing value.
    key.k_ = 16;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `Insert`

```

TEST_F(RegistryTest, InsertAndFind) {
    Key key;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `InsertAndFind`

```

TEST_F(RegistryTest, InsertAndFind) {
    Key key;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `Inserting`

```

    // Inserting a hash-conflicting key should overwrite the existing value.
    key.k_ = 16;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.registry;

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.registry;

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `int`

```
struct Key {
    int k_{0};
    Key() = default;
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `Key`

```

struct Key {
    int k_{0};
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `key`

```
TEST_F(RegistryTest, InsertAndFind) {
    Key key;
    RegistryEntry<size_t> ent;
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](registry_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](registry_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `operator`

```
    Key(int k) : k_(k) {}
    bool operator==(const Key &rhs) const { return k_ == rhs.k_; }
    size_t Hash() const { return size_t(k_); }
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `overwrite`

```

    // Inserting a hash-conflicting key should overwrite the existing value.
    key.k_ = 16;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `overwritten`

```

    // Verify the existing value has been overwritten.
    key.k_ = 8;
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `protected`

```
class RegistryTest : public ::testing::Test {
protected:
    Registry<Key, size_t> registry{3};
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `public`

```

class RegistryTest : public ::testing::Test {
protected:
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## R

### `Registry`

```

class RegistryTest : public ::testing::Test {
protected:
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `RegistryEntry`

```
    Key key;
    RegistryEntry<size_t> ent;

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `RegistryTest`

```

class RegistryTest : public ::testing::Test {
protected:
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `registry`

```

module infinity_core:ut.registry;

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `return`

```
    Key(int k) : k_(k) {}
    bool operator==(const Key &rhs) const { return k_ == rhs.k_; }
    size_t Hash() const { return size_t(k_); }
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `rhs`

```
    Key(int k) : k_(k) {}
    bool operator==(const Key &rhs) const { return k_ == rhs.k_; }
    size_t Hash() const { return size_t(k_); }
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `should`

```

    // Inserting a hash-conflicting key should overwrite the existing value.
    key.k_ = 16;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `size_t`

```
    bool operator==(const Key &rhs) const { return k_ == rhs.k_; }
    size_t Hash() const { return size_t(k_); }
};
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `slot_`

```
    ent = registry.Find(key);
    EXPECT_TRUE(!ent.found_ && ent.slot_ == 1UL);
    registry.Insert(ent.slot_, key, 100UL);
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `struct`

```

struct Key {
    int k_{0};
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(RegistryTest, InsertAndFind) {
    Key key;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `Test`

```

class RegistryTest : public ::testing::Test {
protected:
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `testing`

```

class RegistryTest : public ::testing::Test {
protected:
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](registry_ut_cpp_docs.md)


## V

### `Verify`

```

    // Verify the existing value has been overwritten.
    key.k_ = 8;
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `value`

```
    ent = registry.Find(key);
    EXPECT_TRUE(ent.found_ && ent.value_ == 100UL);

```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `value_`

```
    ent = registry.Find(key);
    EXPECT_TRUE(ent.found_ && ent.value_ == 100UL);

```

[↑ Back to docs](registry_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](registry_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](registry_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
