# Keywords Index: fp16_ut.cpp

**Source:** `src/unit_test/parser/type/fp16_ut.cpp`
**Total Keywords:** 69

---


## B

### `BaseTest`

```
using namespace infinity;
class FP16TypeTest : public BaseTest {};

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## C

### `class`

```
using namespace infinity;
class FP16TypeTest : public BaseTest {};

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `const`

```

    const uint16_t min_po2_f16 = UINT16_C(0x0400);
    const uint16_t eighths_f16 = UINT16_C(0x3000);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## E

### `EXPECT_EQ`

```
    float16_t fp16 = (float16_t)min_po2_value;
    EXPECT_EQ((float16_t)min_po2_f16, fp16);

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `eight_f16`

```
    const uint16_t four_f16 = UINT16_C(0x4400);
    const uint16_t eight_f16 = UINT16_C(0x4800);
    const uint16_t sixteen_f16 = UINT16_C(0x4C00);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `eight_f32`

```
    const uint32_t four_f32 = UINT32_C(0x40800000);
    const uint32_t eight_f32 = UINT32_C(0x41000000);
    const uint32_t sixteen_f32 = UINT32_C(0x4...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `eight_value`

```

    float eight_value;
    memcpy(&eight_value, &eight_f32, sizeof(eight_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `eighths_f16`

```
    const uint16_t min_po2_f16 = UINT16_C(0x0400);
    const uint16_t eighths_f16 = UINT16_C(0x3000);
    const uint16_t quarter_f16 = UINT16_C(0x3400...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `eighths_f32`

```
    const uint32_t min_po2_f32 = UINT32_C(0x38800000);
    const uint32_t eighths_f32 = UINT32_C(0x3E000000);
    const uint32_t quarter_f32 = UINT32_...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `eighths_value`

```

    float eighths_value;
    memcpy(&eighths_value, &eighths_f32, sizeof(eighths_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## F

### `FP16TypeTest`

```
using namespace infinity;
class FP16TypeTest : public BaseTest {};

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `float`

```
import global_resource_usage;
import float16;

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `float16`

```
import global_resource_usage;
import float16;

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `float16_t`

```
    memcpy(&min_po2_value, &min_po2_f32, sizeof(min_po2_value));
    float16_t fp16 = (float16_t)min_po2_value;
    EXPECT_EQ((float16_t)min_po2_f16, ...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `four_f16`

```
    const uint16_t two_f16 = UINT16_C(0x4000);
    const uint16_t four_f16 = UINT16_C(0x4400);
    const uint16_t eight_f16 = UINT16_C(0x4800);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `four_f32`

```
    const uint32_t two_f32 = UINT32_C(0x40000000);
    const uint32_t four_f32 = UINT32_C(0x40800000);
    const uint32_t eight_f32 = UINT32_C(0x41000...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `four_value`

```

    float four_value;
    memcpy(&four_value, &four_f32, sizeof(four_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `fp16`

```

module infinity_core:ut.fp16;

```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## G

### `global_resource_usage`

```

import global_resource_usage;
import float16;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## H

### `half_f16`

```
    const uint16_t quarter_f16 = UINT16_C(0x3400);
    const uint16_t half_f16 = UINT16_C(0x3800);
    const uint16_t one_f16 = UINT16_C(0x3C00);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `half_f32`

```
    const uint32_t quarter_f32 = UINT32_C(0x3E800000);
    const uint32_t half_f32 = UINT32_C(0x3F000000);
    const uint32_t one_f32 = UINT32_C(0x3F8...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `half_value`

```

    float half_value;
    memcpy(&half_value, &half_f32, sizeof(half_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## I

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.fp16;

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.fp16;

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## L

### `logger`

```
import third_party;
import :logger;
import :infinity_context;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## M

### `max_po2_f16`

```
    const uint16_t sixtyfour_f16 = UINT16_C(0x5400);
    const uint16_t max_po2_f16 = UINT16_C(0x7800);

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `max_po2_f32`

```
    const uint32_t sixtyfour_f32 = UINT32_C(0x42800000);
    const uint32_t max_po2_f32 = UINT32_C(0x47000000);
    float min_po2_value;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `max_po2_value`

```

    float max_po2_value;
    memcpy(&max_po2_value, &max_po2_f32, sizeof(max_po2_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `memcpy`

```
    float min_po2_value;
    memcpy(&min_po2_value, &min_po2_f32, sizeof(min_po2_value));
    float16_t fp16 = (float16_t)min_po2_value;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `min_po2_f16`

```

    const uint16_t min_po2_f16 = UINT16_C(0x0400);
    const uint16_t eighths_f16 = UINT16_C(0x3000);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `min_po2_f32`

```

    const uint32_t min_po2_f32 = UINT32_C(0x38800000);
    const uint32_t eighths_f32 = UINT32_C(0x3E000000);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `min_po2_value`

```
    const uint32_t max_po2_f32 = UINT32_C(0x47000000);
    float min_po2_value;
    memcpy(&min_po2_value, &min_po2_f32, sizeof(min_po2_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `module`

```
module;

```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;
class FP16TypeTest : public BaseTest {};
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## O

### `one_f16`

```
    const uint16_t half_f16 = UINT16_C(0x3800);
    const uint16_t one_f16 = UINT16_C(0x3C00);
    const uint16_t two_f16 = UINT16_C(0x4000);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `one_f32`

```
    const uint32_t half_f32 = UINT32_C(0x3F000000);
    const uint32_t one_f32 = UINT32_C(0x3F800000);
    const uint32_t two_f32 = UINT32_C(0x4000000...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `one_value`

```

    float one_value;
    memcpy(&one_value, &one_f32, sizeof(one_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## P

### `public`

```
using namespace infinity;
class FP16TypeTest : public BaseTest {};

```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## Q

### `quarter_f16`

```
    const uint16_t eighths_f16 = UINT16_C(0x3000);
    const uint16_t quarter_f16 = UINT16_C(0x3400);
    const uint16_t half_f16 = UINT16_C(0x3800);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `quarter_f32`

```
    const uint32_t eighths_f32 = UINT32_C(0x3E000000);
    const uint32_t quarter_f32 = UINT32_C(0x3E800000);
    const uint32_t half_f32 = UINT32_C(0...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `quarter_value`

```

    float quarter_value;
    memcpy(&quarter_value, &quarter_f32, sizeof(quarter_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## S

### `sixteen_f16`

```
    const uint16_t eight_f16 = UINT16_C(0x4800);
    const uint16_t sixteen_f16 = UINT16_C(0x4C00);
    const uint16_t thirtytwo_f16 = UINT16_C(0x5000...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `sixteen_f32`

```
    const uint32_t eight_f32 = UINT32_C(0x41000000);
    const uint32_t sixteen_f32 = UINT32_C(0x41800000);
    const uint32_t thirtytwo_f32 = UINT32_...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `sixteen_value`

```

    float sixteen_value;
    memcpy(&sixteen_value, &sixteen_f32, sizeof(sixteen_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `sixtyfour_f16`

```
    const uint16_t thirtytwo_f16 = UINT16_C(0x5000);
    const uint16_t sixtyfour_f16 = UINT16_C(0x5400);
    const uint16_t max_po2_f16 = UINT16_C(0x...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `sixtyfour_f32`

```
    const uint32_t thirtytwo_f32 = UINT32_C(0x42000000);
    const uint32_t sixtyfour_f32 = UINT32_C(0x42800000);
    const uint32_t max_po2_f32 = UIN...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `sixtyfour_value`

```

    float sixtyfour_value;
    memcpy(&sixtyfour_value, &sixtyfour_f32, sizeof(sixtyfour_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `sizeof`

```
    float min_po2_value;
    memcpy(&min_po2_value, &min_po2_f32, sizeof(min_po2_value));
    float16_t fp16 = (float16_t)min_po2_value;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(FP16TypeTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `test1`

```

TEST_F(FP16TypeTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `thirtytwo_f16`

```
    const uint16_t sixteen_f16 = UINT16_C(0x4C00);
    const uint16_t thirtytwo_f16 = UINT16_C(0x5000);
    const uint16_t sixtyfour_f16 = UINT16_C(0x...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `thirtytwo_f32`

```
    const uint32_t sixteen_f32 = UINT32_C(0x41800000);
    const uint32_t thirtytwo_f32 = UINT32_C(0x42000000);
    const uint32_t sixtyfour_f32 = UIN...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `thirtytwo_value`

```

    float thirtytwo_value;
    memcpy(&thirtytwo_value, &thirtytwo_f32, sizeof(thirtytwo_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `two_f16`

```
    const uint16_t one_f16 = UINT16_C(0x3C00);
    const uint16_t two_f16 = UINT16_C(0x4000);
    const uint16_t four_f16 = UINT16_C(0x4400);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `two_f32`

```
    const uint32_t one_f32 = UINT32_C(0x3F800000);
    const uint32_t two_f32 = UINT32_C(0x40000000);
    const uint32_t four_f32 = UINT32_C(0x4080000...
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `two_value`

```

    float two_value;
    memcpy(&two_value, &two_f32, sizeof(two_value));
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


## U

### `UINT16_C`

```

    const uint16_t min_po2_f16 = UINT16_C(0x0400);
    const uint16_t eighths_f16 = UINT16_C(0x3000);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `UINT32_C`

```

    const uint32_t min_po2_f32 = UINT32_C(0x38800000);
    const uint32_t eighths_f32 = UINT32_C(0x3E000000);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `uint16_t`

```

    const uint16_t min_po2_f16 = UINT16_C(0x0400);
    const uint16_t eighths_f16 = UINT16_C(0x3000);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `uint32_t`

```

    const uint32_t min_po2_f32 = UINT32_C(0x38800000);
    const uint32_t eighths_f32 = UINT32_C(0x3E000000);
```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](fp16_ut_cpp_docs.md)

### `using`

```

using namespace infinity;
class FP16TypeTest : public BaseTest {};
```

[↑ Back to docs](fp16_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
