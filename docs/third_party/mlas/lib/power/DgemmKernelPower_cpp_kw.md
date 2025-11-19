# Keywords Index: DgemmKernelPower.cpp

**Source:** `third_party/mlas/lib/power/DgemmKernelPower.cpp`
**Total Keywords:** 101

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `AlphaBroadcast`

```

    MLAS_FLOAT64X2 AlphaBroadcast = MlasBroadcastFloat64x2(alpha);

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `actual`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `address`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `alpha`

```
    size_t ldc,
    double alpha,
    bool ZeroMode
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `and`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## B

### `been`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `bool`

```
    double alpha,
    bool ZeroMode
    )
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `CountK`

```
    double* C,
    size_t CountK,
    size_t CountM,
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `CountM`

```
    size_t CountK,
    size_t CountM,
    size_t CountN,
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `CountN`

```
    size_t CountM,
    size_t CountN,
    size_t lda,
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `can`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `columns`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `const`

```
MlasDgemmKernel(
    const double* A,
    const double* B,
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `cpp`

```

    DgemmKernelPower.cpp

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `DgemmKernelPower`

```

    DgemmKernelPower.cpp

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `DgemmKernelpower`

```
--*/
#include "DgemmKernelpower.h"

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `data`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `definition`

```

    alpha - Supplies the scalar multiplier (see DGEMM definition).

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `double`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## E

### `else`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## F

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `for`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `from`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## H

### `handled`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `has`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## I

### `implementation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `implements`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `include`

```
--*/
#include "DgemmKernelpower.h"

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `into`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `iterate`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `kernels`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `lda`

```
    size_t CountN,
    size_t lda,
    size_t ldc,
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `ldc`

```
    size_t lda,
    size_t ldc,
    double alpha,
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `MLASCALL`

```
size_t
MLASCALL
MlasDgemmKernel(
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `MLAS_FLOAT64X2`

```

    MLAS_FLOAT64X2 AlphaBroadcast = MlasBroadcastFloat64x2(alpha);

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `MlasBroadcastFloat64x2`

```

    MLAS_FLOAT64X2 AlphaBroadcast = MlasBroadcastFloat64x2(alpha);

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `MlasDgemmCopyPackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `MlasDgemmKernel`

```
MLASCALL
MlasDgemmKernel(
    const double* A,
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `MlasDgemmProcessCount`

```
    if (CountM >= 4) {
        RowsHandled = MlasDgemmProcessCount<4>(A, B, C, CountK, CountN, lda, ldc, AlphaBroadcast, ZeroMode);
    } else if (Cou...
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `MlasDgemmTransposePackB`

```
    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `matrix`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `maximum`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `module`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `multiplier`

```

    alpha - Supplies the scalar multiplier (see DGEMM definition).

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `multiply`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `number`

```

    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## O

### `operation`

```
    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `output`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `over`

```
    CountK - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## P

### `packed`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `precision`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `processed`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `RowsHandled`

```
{
    size_t RowsHandled;

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `return`

```

    return RowsHandled;
}
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## S

### `Supplies`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `scalar`

```

    alpha - Supplies the scalar multiplier (see DGEMM definition).

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `see`

```

    alpha - Supplies the scalar multiplier (see DGEMM definition).

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `size_t`

```

size_t
MLASCALL
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## T

### `The`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `This`

```

    This module implements the kernels for the double precision matrix/matrix
    multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `that`

```

    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `this`

```
    CountM - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for this
 ...
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `using`

```

    B - Supplies the address of matrix B. The matrix data has been packed using
        MlasDgemmCopyPackB or MlasDgemmTransposePackB.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


## Z

### `ZeroMode`

```
    double alpha,
    bool ZeroMode
    )
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)

### `zero`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](DgemmKernelPower_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
