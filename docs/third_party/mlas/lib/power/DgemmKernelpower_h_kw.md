# Keywords Index: DgemmKernelpower.h

**Source:** `third_party/mlas/lib/power/DgemmKernelpower.h`
**Total Keywords:** 69

---


## A

### `ABroadcast`

```
        MLAS_FLOAT64X2 AElements[RowCount];
        MLAS_FLOAT64X2 ABroadcast[RowCount];

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `AElements`

```
        MLAS_FLOAT64X2 Accumulators[RowCount][4];
        MLAS_FLOAT64X2 AElements[RowCount];
        MLAS_FLOAT64X2 ABroadcast[RowCount];
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `Accumulators`

```

        MLAS_FLOAT64X2 Accumulators[RowCount][4];
        MLAS_FLOAT64X2 AElements[RowCount];
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `AlphaBroadcast`

```
    size_t ldc,
    MLAS_FLOAT64X2 AlphaBroadcast,
    bool ZeroMode
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `accumulators`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## B

### `block`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `bool`

```
    MLAS_FLOAT64X2 AlphaBroadcast,
    bool ZeroMode
    )
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `break`

```

            break;
        }
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## C

### `Clear`

```
        //
        // Clear the block accumulators.
        //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `Compute`

```
        //
        // Compute the output block.
        //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `CountK`

```
    double* C,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `CountN`

```
    size_t CountK,
    size_t CountN,
    size_t lda,
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `columns`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `const`

```
MlasDgemmProcessCount(
    const double* A,
    const double* B,
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `DgemmKernelpower`

```

    DgemmKernelpower.h

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `double`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## E

### `else`

```

        } else {

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `entire`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## F

### `FgemmKernelpower`

```

#include "FgemmKernelpower.h"

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `for`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## I

### `implements`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `include`

```

#include "FgemmKernelpower.h"

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## K

### `kernels`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `lda`

```
    size_t CountN,
    size_t lda,
    size_t ldc,
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `ldc`

```
    size_t lda,
    size_t ldc,
    MLAS_FLOAT64X2 AlphaBroadcast,
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MLAS_FLOAT64X2`

```
    size_t ldc,
    MLAS_FLOAT64X2 AlphaBroadcast,
    bool ZeroMode
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MLAS_FORCEINLINE`

```
template<size_t RowCount>
MLAS_FORCEINLINE
size_t
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasDgemmProcessCount`

```
size_t
MlasDgemmProcessCount(
    const double* A,
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasFgemmBroadcastAElements`

```

            MlasLoopUnroll<RowCount, MlasFgemmBroadcastAElements>()(ABroadcast, a, lda);
            MlasFgemmComputeBlock<RowCount>(Accumulators, AB...
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasFgemmComputeBlock`

```
            MlasLoopUnroll<RowCount, MlasFgemmSplatAElements<0>>()(AElements, ABroadcast);
            MlasFgemmComputeBlock<RowCount>(Accumulators, A...
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasFgemmLoadAElements`

```

            MlasLoopUnroll<RowCount, MlasFgemmLoadAElements>()(AElements, a, lda);

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasFgemmMultiplyAlphaTrailing`

```

                MlasLoopUnroll<RowCount, MlasFgemmMultiplyAlphaTrailing>()(Accumulators, AlphaBroadcast);

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasFgemmSplatAElements`

```

            MlasLoopUnroll<RowCount, MlasFgemmSplatAElements<0>>()(AElements, ABroadcast);
            MlasFgemmComputeBlock<RowCount>(Accumulators, ...
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasFgemmStoreScalar`

```

                MlasLoopUnroll<RowCount, MlasFgemmStoreScalar<0>>()(Accumulators, C, ldc, ZeroMode);
            }
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasFgemmStoreVector`

```

            MlasLoopUnroll<RowCount, MlasFgemmStoreVector<4>>()(Accumulators, C, ldc, AlphaBroadcast, ZeroMode);

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasFgemmZeroAccumulators`

```

        MlasLoopUnroll<RowCount, MlasFgemmZeroAccumulators>()(Accumulators);

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `MlasLoopUnroll`

```

        MlasLoopUnroll<RowCount, MlasFgemmZeroAccumulators>()(Accumulators);

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `matrix`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `module`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `multiply`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## O

### `operation`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `output`

```
        //
        // Compute the output block.
        //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## P

### `partial`

```
            //
            // Store the partial output block.
            //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `precision`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## R

### `RowCount`

```

template<size_t RowCount>
MLAS_FORCEINLINE
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `remaining`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `return`

```

    return RowCount;
}
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## S

### `Store`

```
            //
            // Store the entire output block.
            //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `size_t`

```

template<size_t RowCount>
MLAS_FORCEINLINE
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## T

### `This`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `template`

```

template<size_t RowCount>
MLAS_FORCEINLINE
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## U

### `unaligned`

```
            //
            // Store the remaining unaligned columns.
            //
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## W

### `while`

```
        //
        while (k >= 2) {

```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


## Z

### `ZeroMode`

```
    MLAS_FLOAT64X2 AlphaBroadcast,
    bool ZeroMode
    )
```

[↑ Back to docs](DgemmKernelpower_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
