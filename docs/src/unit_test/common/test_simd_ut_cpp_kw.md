# Keywords Index: test_simd_ut.cpp

**Source:** `src/unit_test/common/test_simd_ut.cpp`
**Total Keywords:** 40

---


## A

### `alignas`

```
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
    EXPECT_EQ(*reinterpret_cast<const...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `alignof`

```
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
    EXPECT_EQ(*reinterpret_cast<const...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `auto`

```
    std::cout << "Supported SIMD types:";
    for (const auto &simd_type : infinity::GetSupportedSimdTypesList()) {
        std::cout << " " << simd_t...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## B

### `BaseTest`

```

class SimdInitTest : public BaseTest {};

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :simd_init;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## C

### `check`

```
    std::cout << std::endl;
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `class`

```

class SimdInitTest : public BaseTest {};

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `common`

```
    std::cout << std::endl;
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `const`

```
    std::cout << "Supported SIMD types:";
    for (const auto &simd_type : infinity::GetSupportedSimdTypesList()) {
        std::cout << " " << simd_t...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `cout`

```
TEST_F(SimdInitTest, GetSupportedSimdTypesList) {
    std::cout << "Supported SIMD types:";
    for (const auto &simd_type : infinity::GetSupportedSim...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `cppm`

```
    std::cout << std::endl;
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    alignas(alignof(u16)) u8 v[2] = {1, 0};
    EXPECT_EQ(*reinterpret_cast<const u16 *>(v), 1u);
}
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `endianess`

```
    std::cout << std::endl;
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `endl`

```
    }
    std::cout << std::endl;
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## F

### `for`

```
    std::cout << "Supported SIMD types:";
    for (const auto &simd_type : infinity::GetSupportedSimdTypesList()) {
        std::cout << " " << simd_t...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## G

### `GetSupportedSimdTypesList`

```

TEST_F(SimdInitTest, GetSupportedSimdTypesList) {
    std::cout << "Supported SIMD types:";
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## I

### `import`

```

import :ut.base_test;
import :simd_init;
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.test_simd;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.test_simd;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## M

### `maxsim_simd_funcs`

```
    std::cout << std::endl;
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## P

### `public`

```

class SimdInitTest : public BaseTest {};

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## R

### `reinterpret_cast`

```
    alignas(alignof(u16)) u8 v[2] = {1, 0};
    EXPECT_EQ(*reinterpret_cast<const u16 *>(v), 1u);
}
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## S

### `SIMD`

```
TEST_F(SimdInitTest, GetSupportedSimdTypesList) {
    std::cout << "Supported SIMD types:";
    for (const auto &simd_type : infinity::GetSupportedSim...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `SimdInitTest`

```

class SimdInitTest : public BaseTest {};

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `Supported`

```

TEST_F(SimdInitTest, GetSupportedSimdTypesList) {
    std::cout << "Supported SIMD types:";
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `simd`

```

module infinity_core:ut.test_simd;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `simd_init`

```
import :ut.base_test;
import :simd_init;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `simd_type`

```
    std::cout << "Supported SIMD types:";
    for (const auto &simd_type : infinity::GetSupportedSimdTypesList()) {
        std::cout << " " << simd_t...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `src`

```
    std::cout << std::endl;
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `std`

```
TEST_F(SimdInitTest, GetSupportedSimdTypesList) {
    std::cout << "Supported SIMD types:";
    for (const auto &simd_type : infinity::GetSupportedSim...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(SimdInitTest, GetSupportedSimdTypesList) {
    std::cout << "Supported SIMD types:";
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `test_simd`

```

module infinity_core:ut.test_simd;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `types`

```
TEST_F(SimdInitTest, GetSupportedSimdTypesList) {
    std::cout << "Supported SIMD types:";
    for (const auto &simd_type : infinity::GetSupportedSim...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


## U

### `u16`

```
    // check endianess for src\common\simd\maxsim_simd_funcs.cppm:66
    alignas(alignof(u16)) u8 v[2] = {1, 0};
    EXPECT_EQ(*reinterpret_cast<const...
```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](test_simd_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
