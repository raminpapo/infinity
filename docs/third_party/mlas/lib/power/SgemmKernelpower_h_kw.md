# Keywords Index: SgemmKernelpower.h

**Source:** `third_party/mlas/lib/power/SgemmKernelpower.h`
**Total Keywords:** 70

---


## A

### `ABroadcast`

```
        MLAS_FLOAT32X4 AElements[RowCount];
        MLAS_FLOAT32X4 ABroadcast[RowCount];

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `AElements`

```
        MLAS_FLOAT32X4 Accumulators[RowCount][4];
        MLAS_FLOAT32X4 AElements[RowCount];
        MLAS_FLOAT32X4 ABroadcast[RowCount];
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Accumulators`

```

        MLAS_FLOAT32X4 Accumulators[RowCount][4];
        MLAS_FLOAT32X4 AElements[RowCount];
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `AlphaBroadcast`

```
    size_t ldc,
    MLAS_FLOAT32X4 AlphaBroadcast,
    bool ZeroMode
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `accumulators`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## B

### `block`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `bool`

```
    MLAS_FLOAT32X4 AlphaBroadcast,
    bool ZeroMode
    )
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `break`

```

            break;
        }
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## C

### `Clear`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Compute`

```
        //
        // Compute the output block.
        //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `CountK`

```
    float* C,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `CountN`

```
    size_t CountK,
    size_t CountN,
    size_t lda,
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `columns`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `const`

```
MlasSgemmProcessCount(
    const float* A,
    const float* B,
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## E

### `else`

```

        } else {

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `entire`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## F

### `FgemmKernelpower`

```

#include "FgemmKernelpower.h"

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `float`

```
MlasSgemmProcessCount(
    const float* A,
    const float* B,
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## I

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `include`

```

#include "FgemmKernelpower.h"

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## K

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `lda`

```
    size_t CountN,
    size_t lda,
    size_t ldc,
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `ldc`

```
    size_t lda,
    size_t ldc,
    MLAS_FLOAT32X4 AlphaBroadcast,
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MLAS_FLOAT32X4`

```
    size_t ldc,
    MLAS_FLOAT32X4 AlphaBroadcast,
    bool ZeroMode
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MLAS_FORCEINLINE`

```
template<size_t RowCount>
MLAS_FORCEINLINE
size_t
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasFgemmBroadcastAElements`

```

            MlasLoopUnroll<RowCount, MlasFgemmBroadcastAElements>()(ABroadcast, a, lda);
            MlasFgemmComputeBlock<RowCount>(Accumulators, AB...
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasFgemmComputeBlock`

```
            MlasLoopUnroll<RowCount, MlasFgemmSplatAElements<0>>()(AElements, ABroadcast);
            MlasFgemmComputeBlock<RowCount>(Accumulators, A...
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasFgemmLoadAElements`

```

            MlasLoopUnroll<RowCount, MlasFgemmLoadAElements>()(AElements, a, lda);

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasFgemmMultiplyAlphaTrailing`

```

                MlasLoopUnroll<RowCount, MlasFgemmMultiplyAlphaTrailing>()(Accumulators, AlphaBroadcast);

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasFgemmSplatAElements`

```

            MlasLoopUnroll<RowCount, MlasFgemmSplatAElements<0>>()(AElements, ABroadcast);
            MlasFgemmComputeBlock<RowCount>(Accumulators, ...
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasFgemmStoreScalar`

```

                MlasLoopUnroll<RowCount, MlasFgemmStoreScalar<0>>()(Accumulators, C, ldc, ZeroMode);

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasFgemmStoreVector`

```

            MlasLoopUnroll<RowCount, MlasFgemmStoreVector<4>>()(Accumulators, C, ldc, AlphaBroadcast, ZeroMode);

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasFgemmZeroAccumulators`

```

        MlasLoopUnroll<RowCount, MlasFgemmZeroAccumulators>()(Accumulators);

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasLoopUnroll`

```

        MlasLoopUnroll<RowCount, MlasFgemmZeroAccumulators>()(Accumulators);

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `MlasSgemmProcessCount`

```
size_t
MlasSgemmProcessCount(
    const float* A,
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## O

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `output`

```
        //
        // Compute the output block.
        //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## P

### `partial`

```
            //
            // Store the partial output block.
            //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## R

### `RowCount`

```

template<size_t RowCount>
MLAS_FORCEINLINE
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `remaining`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `return`

```

    return RowCount;
}
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `SgemmKernelpower`

```

    SgemmKernelpower.h

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `Store`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `size_t`

```

template<size_t RowCount>
MLAS_FORCEINLINE
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## T

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `template`

```

template<size_t RowCount>
MLAS_FORCEINLINE
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## U

### `unaligned`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## W

### `while`

```

        while (k >= 4) {

```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


## Z

### `ZeroMode`

```
    MLAS_FLOAT32X4 AlphaBroadcast,
    bool ZeroMode
    )
```

[↑ Back to docs](SgemmKernelpower_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
