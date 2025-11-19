# Keywords Index: SconvKernelAvxCommon.h

**Source:** `third_party/mlas/lib/x86_64/SconvKernelAvxCommon.h`
**Total Keywords:** 72

---


## A

### `AVX`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `accumulators`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## B

### `block`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `blocks`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## C

### `ClearBlock`

```

        .macro ClearBlock FilterCount, OutputCount

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `clear`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `code`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `convolution`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## E

### `EmitIfCount2GE`

```

        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vxorps xmm0,xmm0,xmm0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 2,...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## F

### `FMA3`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `FilterCount`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `filter`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `from`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## G

### `generates`

```

    This macro generates code to clear the block accumulators.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `include`

```

#include "SconvKernelCommon.h"

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## K

### `kernel`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `kernels`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `number`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## O

### `OutputCount`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `operation`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `output`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## P

### `precision`

```
    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `process`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `produce`

```

    OutputCount - Supplies the number of output blocks to produce.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## R

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `rows`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## S

### `SconvKernelAvxCommon`

```

    SconvKernelAvxCommon.h

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `SconvKernelCommon`

```

#include "SconvKernelCommon.h"

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `Supplies`

```

    FilterCount - Supplies the number of rows from the filter to process.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `single`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## T

### `This`

```

    This module contains common kernel macros and structures for the single
    precision convolution operation for the AVX and FMA3 kernels.
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## V

### `vxorps`

```

        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vxorps xmm0,xmm0,xmm0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 2,...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## X

### `xmm0`

```

        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vxorps xmm0,xmm0,xmm0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 2,...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm1`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 3, "vxorps xmm8,xmm8,xmm8"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm10`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 2, "vxorps xmm6,xmm6,xmm6"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 3, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm11`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 2, "vxorps xmm7,xmm7,xmm7"
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 3, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm2`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 3, "vxorps xmm9,xmm9,xmm9"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm3`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 3, "vxorps xmm10,xmm10,xmm10"
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm4`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 1, "vxorps xmm0,xmm0,xmm0"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 2, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm5`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 1, "vxorps xmm1,xmm1,xmm1"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 2, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm6`

```
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 1, "vxorps xmm2,xmm2,xmm2"
        EmitIfCount2GE \FilterCount\(), 3, \OutputCount\(), 2, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm7`

```
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 1, "vxorps xmm3,xmm3,xmm3"
        EmitIfCount2GE \FilterCount\(), 4, \OutputCount\(), 2, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm8`

```
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 2, "vxorps xmm4,xmm4,xmm4"
        EmitIfCount2GE \FilterCount\(), 1, \OutputCount\(), 3, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `xmm9`

```
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 2, "vxorps xmm5,xmm5,xmm5"
        EmitIfCount2GE \FilterCount\(), 2, \OutputCount\(), 3, ...
```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


## Y

### `ymm0`

```

    ymm0-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)

### `ymm11`

```

    ymm0-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](SconvKernelAvxCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
