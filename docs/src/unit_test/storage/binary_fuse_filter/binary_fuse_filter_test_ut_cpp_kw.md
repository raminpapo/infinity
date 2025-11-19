# Keywords Index: binary_fuse_filter_test_ut.cpp

**Source:** `src/unit_test/storage/binary_fuse_filter/binary_fuse_filter_test_ut.cpp`
**Total Keywords:** 97

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `array`

```
    constexpr u64 NUM = 2000;
    std::array<u64, NUM> data;
    for (u64 i = 0; i < NUM; ++i) {
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `BaseTest`

```
using namespace infinity;
class BinaryFuseFilterTest : public BaseTest {};

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `BinaryFuse`

```
using namespace infinity;
class BinaryFuseFilterTest : public BaseTest {};

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `BinaryFuseFilterTest`

```
using namespace infinity;
class BinaryFuseFilterTest : public BaseTest {};

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `Build`

```
    // test build
    EXPECT_NO_THROW(filter.Build(0, data.data(), NUM));
    // test contain
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :binary_fuse_filter;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `binary_fuse_filter`

```

module infinity_core:ut.binary_fuse_filter_test;

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `binary_fuse_filter_test`

```

module infinity_core:ut.binary_fuse_filter_test;

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `build`

```
    BinaryFuse filter;
    // test build
    EXPECT_NO_THROW(filter.Build(0, data.data(), NUM));
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `Contain`

```
        u64 item = i * NUM;
        EXPECT_EQ(filter.Contain(1, item), true);
    }
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `class`

```
using namespace infinity;
class BinaryFuseFilterTest : public BaseTest {};

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `constexpr`

```
    using namespace infinity;
    constexpr u64 NUM = 2000;
    std::array<u64, NUM> data;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `contain`

```
    EXPECT_NO_THROW(filter.Build(0, data.data(), NUM));
    // test contain
    for (u64 i = 0; i < NUM; ++i) {
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## D

### `data`

```
    constexpr u64 NUM = 2000;
    std::array<u64, NUM> data;
    for (u64 i = 0; i < NUM; ++i) {
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
        u64 item = i * NUM;
        EXPECT_EQ(filter.Contain(1, item), true);
    }
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `EXPECT_LT`

```
    f64 ratio = static_cast<f64>(fake_contain) / total_cnt;
    EXPECT_LT(ratio, 0.005);
}
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `EXPECT_NO_THROW`

```
    // test build
    EXPECT_NO_THROW(filter.Build(0, data.data(), NUM));
    // test contain
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## F

### `f64`

```
    }
    f64 ratio = static_cast<f64>(fake_contain) / total_cnt;
    EXPECT_LT(ratio, 0.005);
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `fake`

```
    }
    // test fake contain
    u64 fake_contain = 0;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `fake_contain`

```
    // test fake contain
    u64 fake_contain = 0;
    u64 total_cnt = 0;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `filter`

```

module infinity_core:ut.binary_fuse_filter_test;

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :binary_fuse_filter;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.binary_fuse_filter_test;

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.binary_fuse_filter_test;

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `item`

```
    for (u64 i = 0; i < NUM; ++i) {
        u64 item = i * NUM;
        EXPECT_EQ(filter.Contain(1, item), true);
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## N

### `NUM`

```
    using namespace infinity;
    constexpr u64 NUM = 2000;
    std::array<u64, NUM> data;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `namespace`

```

using namespace infinity;
class BinaryFuseFilterTest : public BaseTest {};
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `public`

```
using namespace infinity;
class BinaryFuseFilterTest : public BaseTest {};

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## R

### `ratio`

```
    }
    f64 ratio = static_cast<f64>(fake_contain) / total_cnt;
    EXPECT_LT(ratio, 0.005);
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `static_cast`

```
    }
    f64 ratio = static_cast<f64>(fake_contain) / total_cnt;
    EXPECT_LT(ratio, 0.005);
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `std`

```
    constexpr u64 NUM = 2000;
    std::array<u64, NUM> data;
    for (u64 i = 0; i < NUM; ++i) {
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(BinaryFuseFilterTest, test_2000) {
    using namespace infinity;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `test_2000`

```

TEST_F(BinaryFuseFilterTest, test_2000) {
    using namespace infinity;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `total_cnt`

```
    u64 fake_contain = 0;
    u64 total_cnt = 0;
    for (u64 i = 0; i < NUM * NUM; ++i) {
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `true`

```
        u64 item = i * NUM;
        EXPECT_EQ(filter.Contain(1, item), true);
    }
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `u64`

```
    using namespace infinity;
    constexpr u64 NUM = 2000;
    std::array<u64, NUM> data;
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class BinaryFuseFilterTest : public BaseTest {};
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_fuse_filter_test_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
