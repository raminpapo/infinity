# Keywords Index: sqnbitgemm_q8_block.h

**Source:** `third_party/mlas/lib/sqnbitgemm_q8_block.h`
**Total Keywords:** 63

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `aligned`

```
    // Currently, the strictest alignment requirement of a block is for a float.
    // Ensure contiguous blocks are suitably aligned.
    assert(BlkS...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `alignment`

```
    const size_t BlkSize = sizeof(float) + BlkLen * sizeof(int8_t);
    // Currently, the strictest alignment requirement of a block is for a float.
 ...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `alignof`

```
    // Ensure contiguous blocks are suitably aligned.
    assert(BlkSize % alignof(float) == 0);
    return BlkSize;
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `are`

```
    // Currently, the strictest alignment requirement of a block is for a float.
    // Ensure contiguous blocks are suitably aligned.
    assert(BlkS...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `assert`

```

#include <cassert>
#include <cstddef>
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## B

### `BlkLen`

```
constexpr size_t
Q8BlkSize(size_t BlkLen)
{
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `BlkPtr`

```
const float&
Q8BlkScale(const std::byte* BlkPtr)
{
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `BlkSize`

```
constexpr size_t
Q8BlkSize(size_t BlkLen)
{
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `block`

```

    sqnbitgemm_q8_block.h

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `blocks`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `byte`

```
const float&
Q8BlkScale(const std::byte* BlkPtr)
{
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `Currently`

```
    const size_t BlkSize = sizeof(float) + BlkLen * sizeof(int8_t);
    // Currently, the strictest alignment requirement of a block is for a float.
 ...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `cassert`

```

#include <cassert>
#include <cstddef>
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `const`

```
MLAS_FORCEINLINE
const float&
Q8BlkScale(const std::byte* BlkPtr)
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `constexpr`

```
MLAS_FORCEINLINE
constexpr size_t
Q8BlkSize(size_t BlkLen)
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `contiguous`

```
    // Currently, the strictest alignment requirement of a block is for a float.
    // Ensure contiguous blocks are suitably aligned.
    assert(BlkS...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `cstddef`

```
#include <cassert>
#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `cstdint`

```
#include <cstddef>
#include <cstdint>

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## E

### `Ensure`

```
    // Currently, the strictest alignment requirement of a block is for a float.
    // Ensure contiguous blocks are suitably aligned.
    assert(BlkS...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## F

### `float`

```
MLAS_FORCEINLINE
const float&
Q8BlkScale(const std::byte* BlkPtr)
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `for`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `functions`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## H

### `helper`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## I

### `include`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `includes`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `int8`

```
    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `int8_t`

```
MLAS_FORCEINLINE
const int8_t*
Q8BlkData(const std::byte* BlkPtr)
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `MLAS_FORCEINLINE`

```

MLAS_FORCEINLINE
const float&
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `manipulating`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `module`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## O

### `once`

```

#pragma once

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## P

### `pragma`

```

#pragma once

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## Q

### `Q8BlkAlignment`

```
constexpr size_t
Q8BlkAlignment()
{
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `Q8BlkData`

```
const int8_t*
Q8BlkData(const std::byte* BlkPtr)
{
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `Q8BlkScale`

```
const float&
Q8BlkScale(const std::byte* BlkPtr)
{
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `Q8BlkSize`

```
constexpr size_t
Q8BlkSize(size_t BlkLen)
{
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `quantized`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## R

### `reinterpret_cast`

```
{
    return *reinterpret_cast<const float*>(BlkPtr);
}
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `requirement`

```
    const size_t BlkSize = sizeof(float) + BlkLen * sizeof(int8_t);
    // Currently, the strictest alignment requirement of a block is for a float.
 ...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `return`

```
{
    return *reinterpret_cast<const float*>(BlkPtr);
}
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## S

### `size_t`

```
MLAS_FORCEINLINE
constexpr size_t
Q8BlkSize(size_t BlkLen)
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `sizeof`

```
{
    return reinterpret_cast<const int8_t*>(BlkPtr + sizeof(float));
}
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `sqnbitgemm_q8_block`

```

    sqnbitgemm_q8_block.h

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `std`

```
#include <cassert>
#include <cstddef>
#include <cstdint>
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `strictest`

```
    const size_t BlkSize = sizeof(float) + BlkLen * sizeof(int8_t);
    // Currently, the strictest alignment requirement of a block is for a float.
 ...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `suitably`

```
    // Currently, the strictest alignment requirement of a block is for a float.
    // Ensure contiguous blocks are suitably aligned.
    assert(BlkS...
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## T

### `This`

```

    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.
```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


## V

### `values`

```
    This module includes helper functions for manipulating blocks of quantized
    int8 (Q8) values.

```

[↑ Back to docs](sqnbitgemm_q8_block_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
