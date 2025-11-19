# Keywords Index: var_buffer_ut.cpp

**Source:** `src/unit_test/storage/column_vector/var_buffer_ut.cpp`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `Append`

```

    size_t offset1 = var_buffer.Append(data.get(), 26);
    EXPECT_EQ(offset1, 0);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `auto`

```
    VarBuffer var_buffer;
    auto data = std::make_unique<char[]>(26);
    for (int i = 0; i < 26; ++i) {
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `BaseTest`

```

class VarBufferTest : public BaseTest {};

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `buffer`

```

module infinity_core:ut.var_buffer;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `catch`

```
            FAIL();
        } catch (UnrecoverableException &e) {
        }
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `char`

```
    VarBuffer var_buffer;
    auto data = std::make_unique<char[]>(26);
    for (int i = 0; i < 26; ++i) {
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `class`

```

class VarBufferTest : public BaseTest {};

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `const`

```

    auto test = [&](const VarBuffer &var_buffer) {
        const auto *res1 = var_buffer.Get(0, 26);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## D

### `data`

```
    VarBuffer var_buffer;
    auto data = std::make_unique<char[]>(26);
    for (int i = 0; i < 26; ++i) {
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    size_t offset1 = var_buffer.Append(data.get(), 26);
    EXPECT_EQ(offset1, 0);

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `empty_data`

```
    }
    char *empty_data = nullptr;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## F

### `FAIL`

```
            [[maybe_unused]] const auto *res3 = var_buffer.Get(52, 26);
            FAIL();
        } catch (UnrecoverableException &e) {
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## G

### `Get`

```
    auto test = [&](const VarBuffer &var_buffer) {
        const auto *res1 = var_buffer.Get(0, 26);
        EXPECT_EQ(std::string_view(res1, 26), std...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `get`

```

    size_t offset1 = var_buffer.Append(data.get(), 26);
    EXPECT_EQ(offset1, 0);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.var_buffer;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.var_buffer;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `infinity_exception`

```
import :var_buffer;
import :infinity_exception;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `int`

```
    auto data = std::make_unique<char[]>(26);
    for (int i = 0; i < 26; ++i) {
        data[i] = 'a' + i;
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## M

### `make_unique`

```
    VarBuffer var_buffer;
    auto data = std::make_unique<char[]>(26);
    for (int i = 0; i < 26; ++i) {
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `maybe_unused`

```
        try {
            [[maybe_unused]] const auto *res3 = var_buffer.Get(52, 26);
            FAIL();
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `nullptr`

```
    }
    char *empty_data = nullptr;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `offset1`

```

    size_t offset1 = var_buffer.Append(data.get(), 26);
    EXPECT_EQ(offset1, 0);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `offset1_1`

```

    size_t offset1_1 = var_buffer.Append(empty_data, 0);
    EXPECT_EQ(offset1_1, 26);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `offset2`

```

    size_t offset2 = var_buffer.Append(data.get(), 26);
    EXPECT_EQ(offset2, 26);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `public`

```

class VarBufferTest : public BaseTest {};

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `res1`

```
    auto test = [&](const VarBuffer &var_buffer) {
        const auto *res1 = var_buffer.Get(0, 26);
        EXPECT_EQ(std::string_view(res1, 26), std...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `res1_1`

```

        const auto *res1_1 = var_buffer.Get(26, 0);
        EXPECT_EQ(nullptr, res1_1);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `res2`

```

        const auto *res2 = var_buffer.Get(26, 26);
        EXPECT_EQ(std::string_view(res2, 26), std::string_view(data.get(), 26));
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `res3`

```
        try {
            [[maybe_unused]] const auto *res3 = var_buffer.Get(52, 26);
            FAIL();
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `size`

```

    size_t offset1 = var_buffer.Append(data.get(), 26);
    EXPECT_EQ(offset1, 0);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `size_t`

```

    size_t offset1 = var_buffer.Append(data.get(), 26);
    EXPECT_EQ(offset1, 0);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `std`

```
    VarBuffer var_buffer;
    auto data = std::make_unique<char[]>(26);
    for (int i = 0; i < 26; ++i) {
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `string_view`

```
        const auto *res1 = var_buffer.Get(0, 26);
        EXPECT_EQ(std::string_view(res1, 26), std::string_view(data.get(), 26));

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(VarBufferTest, test1) {
    VarBuffer var_buffer;
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `TotalSize`

```
    test(var_buffer);
    auto size = var_buffer.TotalSize();
    auto buffer = std::make_unique<char[]>(size);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `test1`

```

TEST_F(VarBufferTest, test1) {
    VarBuffer var_buffer;
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `try`

```

        try {
            [[maybe_unused]] const auto *res3 = var_buffer.Get(52, 26);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `UnrecoverableException`

```
            FAIL();
        } catch (UnrecoverableException &e) {
        }
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## V

### `VarBuffer`

```

class VarBufferTest : public BaseTest {};

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `VarBufferTest`

```

class VarBufferTest : public BaseTest {};

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `var_buffer`

```

module infinity_core:ut.var_buffer;

```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `var_buffer2`

```

    VarBuffer var_buffer2;
    var_buffer2.Append(buffer.get(), size);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `Write`

```
    auto *p = buffer.get();
    p += var_buffer.Write(p);
    EXPECT_EQ(p, buffer.get() + size);
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](var_buffer_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
