# Keywords Index: test_croaring_ut.cpp

**Source:** `src/unit_test/third_party/test_croaring_ut.cpp`
**Total Keywords:** 194

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `add`

```
    {
        std::cout << "=== add range" << std::endl;
        roaring::Roaring r;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `after`

```
    uint32_t compact_size = r1.getSizeInBytes();
    std::cout << "size before run optimize " << size << " bytes, and after " << compact_size << " byt...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `all`

```
        std::cout << "size = " << r.getSizeInBytes() << std::endl;
        std::cout << "call runOptimize" << std::endl;
        r.runOptimize();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `allmybitmaps`

```
    // we can compute a big union
    const Roaring *allmybitmaps[] = {&r1, &r2, &r3};
    Roaring bigunion = Roaring::fastunion(3, allmybitmaps);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `also`

```

    // we can also create a bitmap from a pointer to 32-bit integers
    const uint32_t values[] = {2, 3, 4};
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `arr1`

```
    uint64_t card1 = r1.cardinality();
    uint32_t *arr1 = new uint32_t[card1];
    r1.toUint32Array(arr1);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `arrays`

```

    // we can also go in reverse and go from arrays to bitmaps
    uint64_t card1 = r1.cardinality();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `assert`

```
    // check whether a value is contained
    assert(r1.contains(500));

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `BaseTest`

```

class CRoaringTest : public infinity::BaseTest {};

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `before`

```
    uint32_t compact_size = r1.getSizeInBytes();
    std::cout << "size before run optimize " << size << " bytes, and after " << compact_size << " byt...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `begin`

```
    counter = 0;
    for (Roaring::const_iterator i = t.begin(); i != t.end(); i++) {
        ++counter;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `big`

```

    // we can compute a big union
    const Roaring *allmybitmaps[] = {&r1, &r2, &r3};
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `bigunion`

```
    const Roaring *allmybitmaps[] = {&r1, &r2, &r3};
    Roaring bigunion = Roaring::fastunion(3, allmybitmaps);
    assert(r1_2_3 == bigunion);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `bit`

```

    // compute how many bits there are:
    uint32_t cardinality = r1.cardinality();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `bitmap`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `bitmaps`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `bits`

```

    // compute how many bits there are:
    uint32_t cardinality = r1.cardinality();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `bytes`

```
    uint32_t compact_size = r1.getSizeInBytes();
    std::cout << "size before run optimize " << size << " bytes, and after " << compact_size << " byt...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `CRoaringTest`

```

class CRoaringTest : public infinity::BaseTest {};

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `Cardinality`

```
    uint32_t cardinality = r1.cardinality();
    std::cout << "Cardinality = " << cardinality << std::endl;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `call`

```
        std::cout << "size = " << r.getSizeInBytes() << std::endl;
        std::cout << "call runOptimize" << std::endl;
        r.runOptimize();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `calling`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `can`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `card1`

```
    // we can also go in reverse and go from arrays to bitmaps
    uint64_t card1 = r1.cardinality();
    uint32_t *arr1 = new uint32_t[card1];
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `cardinality`

```
        r.addRange(0, 8192);
        std::cout << "cardinality = " << r.cardinality() << std::endl;
        std::cout << "size = " << r.getSizeInBytes...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `char`

```
    uint32_t expectedsize = r1.getSizeInBytes();
    char *serializedbytes = new char[expectedsize];
    r1.write(serializedbytes);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `check`

```

    // check whether a value is contained
    assert(r1.contains(500));
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `class`

```

class CRoaringTest : public infinity::BaseTest {};

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `compact_size`

```

    uint32_t compact_size = r1.getSizeInBytes();
    std::cout << "size before run optimize " << size << " bytes, and after " << compact_size << " by...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `compare`

```

    // we can copy and compare bitmaps
    Roaring z(r3);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `compress`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `compute`

```

    // compute how many bits there are:
    uint32_t cardinality = r1.cardinality();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `const`

```
    // we can also create a bitmap from a pointer to 32-bit integers
    const uint32_t values[] = {2, 3, 4};
    Roaring r3(3, values);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `const_iterator`

```
    counter = 0;
    for (Roaring::const_iterator i = t.begin(); i != t.end(); i++) {
        ++counter;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `contained`

```

    // check whether a value is contained
    assert(r1.contains(500));
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `contains`

```
    // check whether a value is contained
    assert(r1.contains(500));

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `copies`

```

    // you can enable "copy-on-write" for fast and shallow copies
    r1.setCopyOnWrite(true);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `counter`

```
    // we can iterate over all values using custom functions
    uint32_t counter = 0;
    r1.iterate(
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `cout`

```
    {
        std::cout << "=== add range" << std::endl;
        roaring::Roaring r;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `create`

```

    // create a new bitmap with varargs
    Roaring r2 = Roaring::bitmapOf(5, 1, 2, 3, 5, 6);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `custom`

```

    // we can iterate over all values using custom functions
    uint32_t counter = 0;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## D

### `delete`

```
    Roaring r1f(card1, arr1);
    delete[] arr1;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `enable`

```

    // you can enable "copy-on-write" for fast and shallow copies
    r1.setCopyOnWrite(true);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `end`

```
    {
        std::cout << "=== add range" << std::endl;
        roaring::Roaring r;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `endl`

```
    {
        std::cout << "=== add range" << std::endl;
        roaring::Roaring r;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `equal`

```

    // bitmaps shall be equal
    assert(r1 == r1f);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `equalorlarger`

```
    Roaring::const_iterator j = rogue.begin();
    j.equalorlarger(4); // *j == 4
}
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `expectedsize`

```
    // we can write a bitmap to a pointer and recover it later
    uint32_t expectedsize = r1.getSizeInBytes();
    char *serializedbytes = new char[e...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## F

### `fast`

```

    // you can enable "copy-on-write" for fast and shallow copies
    r1.setCopyOnWrite(true);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `fastunion`

```
    const Roaring *allmybitmaps[] = {&r1, &r2, &r3};
    Roaring bigunion = Roaring::fastunion(3, allmybitmaps);
    assert(r1_2_3 == bigunion);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `follows`

```
    // readSafe will not overflow, but the resulting bitmap
    // is only valid and usable if the input follows the
    // Roaring specification: htt...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `from`

```

    // we can also create a bitmap from a pointer to 32-bit integers
    const uint32_t values[] = {2, 3, 4};
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `functions`

```

    // we can iterate over all values using custom functions
    uint32_t counter = 0;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## G

### `github`

```
    // is only valid and usable if the input follows the
    // Roaring specification: https://github.com/RoaringBitmap/RoaringFormatSpec/
    Roaring...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## H

### `have`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `how`

```

    // compute how many bits there are:
    uint32_t cardinality = r1.cardinality();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `i1_2`

```
    // we can compute intersection two-by-two
    Roaring i1_2 = r1 & r2;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_croaring;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_croaring;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `initializer`

```

    // create a new bitmap with initializer list
    Roaring r2i = Roaring::bitmapOfList({1, 2, 3, 5, 6});
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `input`

```
    // readSafe will not overflow, but the resulting bitmap
    // is only valid and usable if the input follows the
    // Roaring specification: htt...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `integers`

```

    // we can also create a bitmap from a pointer to 32-bit integers
    const uint32_t values[] = {2, 3, 4};
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `intersection`

```

    // we can compute intersection two-by-two
    Roaring i1_2 = r1 & r2;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `iterate`

```

    // we can iterate over all values using custom functions
    uint32_t counter = 0;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `iterators`

```

    // we can move iterators to skip values
    const uint32_t manyvalues[] = {2, 3, 4, 7, 8};
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `later`

```

    // we can write a bitmap to a pointer and recover it later
    uint32_t expectedsize = r1.getSizeInBytes();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `list`

```

    // create a new bitmap with initializer list
    Roaring r2i = Roaring::bitmapOfList({1, 2, 3, 5, 6});
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `long`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## M

### `many`

```

    // compute how many bits there are:
    uint32_t cardinality = r1.cardinality();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `manyvalues`

```
    // we can move iterators to skip values
    const uint32_t manyvalues[] = {2, 3, 4, 7, 8};
    Roaring rogue(5, manyvalues);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `move`

```

    // we can move iterators to skip values
    const uint32_t manyvalues[] = {2, 3, 4, 7, 8};
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace roaring;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `new`

```

    // create a new bitmap with varargs
    Roaring r2 = Roaring::bitmapOf(5, 1, 2, 3, 5, 6);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `one`

```
    {
        std::cout << "\n=== add one-by-one" << std::endl;
        roaring::Roaring r;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `only`

```
    // readSafe will not overflow, but the resulting bitmap
    // is only valid and usable if the input follows the
    // Roaring specification: htt...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `optimize`

```
    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
    uint32_t size = r1.getSizeInBytes();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `over`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `overflow`

```
    r1.write(serializedbytes);
    // readSafe will not overflow, but the resulting bitmap
    // is only valid and usable if the input follows the
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## P

### `param`

```
    r1.iterate(
        [](uint32_t value, void *param) {
            *(uint32_t *)param += value;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `pointer`

```

    // we can also create a bitmap from a pointer to 32-bit integers
    const uint32_t values[] = {2, 3, 4};
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `printf`

```

    r2.printf();
    printf("\n");
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `public`

```

class CRoaringTest : public infinity::BaseTest {};

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## R

### `Roaring`

```

class CRoaringTest : public infinity::BaseTest {};

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `Roaring64Map`

```

    roaring::Roaring64Map r2;
    for (uint64_t i = 18000000000000000100ull; i < 18000000000000001000ull; i++) {
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `RoaringBitmap`

```
    // is only valid and usable if the input follows the
    // Roaring specification: https://github.com/RoaringBitmap/RoaringFormatSpec/
    Roaring...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `RoaringFormatSpec`

```
    // is only valid and usable if the input follows the
    // Roaring specification: https://github.com/RoaringBitmap/RoaringFormatSpec/
    Roaring...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `r1_2_3`

```
    // we can compute union two-by-two
    Roaring r1_2_3 = r1 | r2;
    r1_2_3 |= r3;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `r1f`

```
    r1.toUint32Array(arr1);
    Roaring r1f(card1, arr1);
    delete[] arr1;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `r2i`

```
    // create a new bitmap with initializer list
    Roaring r2i = Roaring::bitmapOfList({1, 2, 3, 5, 6});

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `range`

```
    {
        std::cout << "=== add range" << std::endl;
        roaring::Roaring r;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `recover`

```

    // we can write a bitmap to a pointer and recover it later
    uint32_t expectedsize = r1.getSizeInBytes();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `resulting`

```
    r1.write(serializedbytes);
    // readSafe will not overflow, but the resulting bitmap
    // is only valid and usable if the input follows the
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `return`

```
            *(uint32_t *)param += value;
            return true;
        },
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `reverse`

```

    // we can also go in reverse and go from arrays to bitmaps
    uint64_t card1 = r1.cardinality();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `roaring`

```

module infinity_core:ut.test_croaring;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `rogue`

```
    const uint32_t manyvalues[] = {2, 3, 4, 7, 8};
    Roaring rogue(5, manyvalues);
    Roaring::const_iterator j = rogue.begin();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `run`

```
        std::cout << "size = " << r.getSizeInBytes() << std::endl;
        std::cout << "call runOptimize" << std::endl;
        r.runOptimize();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `run_optimize`

```
    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
    uint32_t size = r1.getSizeInBytes();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `runs`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `serializedbytes`

```
    uint32_t expectedsize = r1.getSizeInBytes();
    char *serializedbytes = new char[expectedsize];
    r1.write(serializedbytes);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `shall`

```

    // you can enable "copy-on-write" for fast and shallow copies
    r1.setCopyOnWrite(true);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `shallow`

```

    // you can enable "copy-on-write" for fast and shallow copies
    r1.setCopyOnWrite(true);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `size`

```

TEST_F(CRoaringTest, test_size) {
    {
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `skip`

```

    // we can move iterators to skip values
    const uint32_t manyvalues[] = {2, 3, 4, 7, 8};
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `specification`

```
    // is only valid and usable if the input follows the
    // Roaring specification: https://github.com/RoaringBitmap/RoaringFormatSpec/
    Roaring...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `std`

```
    {
        std::cout << "=== add range" << std::endl;
        roaring::Roaring r;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(CRoaringTest, test_size) {
    {
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `test1`

```

TEST_F(CRoaringTest, test1) {
    roaring::Roaring r1;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `test2`

```

TEST_F(CRoaringTest, test2) {
    Roaring r1;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `test_croaring`

```

module infinity_core:ut.test_croaring;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `test_size`

```

TEST_F(CRoaringTest, test_size) {
    {
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `them`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `there`

```

    // compute how many bits there are:
    uint32_t cardinality = r1.cardinality();
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `true`

```
    // you can enable "copy-on-write" for fast and shallow copies
    r1.setCopyOnWrite(true);

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `two`

```

    // we can compute union two-by-two
    Roaring r1_2_3 = r1 | r2;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `uint32_t`

```
        roaring::Roaring r;
        for (uint32_t i = 0; i < 8192; ++i) {
            r.add(i);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `uint64_t`

```
    roaring::Roaring64Map r2;
    for (uint64_t i = 18000000000000000100ull; i < 18000000000000001000ull; i++) {
        r2.add(i);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `union`

```

    // we can compute union two-by-two
    Roaring r1_2_3 = r1 | r2;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `usable`

```
    // readSafe will not overflow, but the resulting bitmap
    // is only valid and usable if the input follows the
    // Roaring specification: htt...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `using`

```

using namespace roaring;

```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `valid`

```
    // readSafe will not overflow, but the resulting bitmap
    // is only valid and usable if the input follows the
    // Roaring specification: htt...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `value`

```

    // check whether a value is contained
    assert(r1.contains(500));
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `values`

```
    // we can also create a bitmap from a pointer to 32-bit integers
    const uint32_t values[] = {2, 3, 4};
    Roaring r3(3, values);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `varargs`

```

    // create a new bitmap with varargs
    Roaring r2 = Roaring::bitmapOf(5, 1, 2, 3, 5, 6);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `void`

```
    r1.iterate(
        [](uint32_t value, void *param) {
            *(uint32_t *)param += value;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `way`

```

    // we can also iterate the C++ way
    counter = 0;
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `whether`

```

    // check whether a value is contained
    assert(r1.contains(500));
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `will`

```
    r1.write(serializedbytes);
    // readSafe will not overflow, but the resulting bitmap
    // is only valid and usable if the input follows the
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `write`

```

    // you can enable "copy-on-write" for fast and shallow copies
    r1.setCopyOnWrite(true);
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)

### `your`

```

    // if your bitmaps have long runs, you can compress them by calling
    // run_optimize
```

[↑ Back to docs](test_croaring_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
