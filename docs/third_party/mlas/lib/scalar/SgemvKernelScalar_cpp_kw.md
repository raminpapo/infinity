# Keywords Index: SgemvKernelScalar.cpp

**Source:** `third_party/mlas/lib/scalar/SgemvKernelScalar.cpp`
**Total Keywords:** 83

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `address`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `and`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `are`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `auto`

```
        const float A0 = A[0];
        auto N = CountN;
        constexpr size_t kWidth = 4;
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## B

### `bool`

```
    size_t ldb,
    bool ZeroMode
    )
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `CountK`

```
    float* C,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `CountN`

```
    size_t CountK,
    size_t CountN,
    size_t ldb,
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `case`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `columns`

```

    CountK - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `const`

```
MlasGemvFloatKernel(
    const float* A,
    const float* B,
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `constexpr`

```
        auto N = CountN;
        constexpr size_t kWidth = 4;
        for (; N >= kWidth; N -= kWidth) {
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `cpp`

```

    SgemvKernelScalar.cpp

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `dimension`

```

    ldb - Supplies the first dimension of matrix B.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## E

### `elements`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `else`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## F

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `first`

```

    ldb - Supplies the first dimension of matrix B.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `float`

```
MlasGemvFloatKernel(
    const float* A,
    const float* B,
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `from`

```

    CountK - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## H

### `handles`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## I

### `implements`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `include`

```

#include "mlasi.h"

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `into`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `iterate`

```
    CountK - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `ldb`

```
    size_t CountN,
    size_t ldb,
    bool ZeroMode
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `MLASCALL`

```
void
MLASCALL 
MlasGemvFloatKernel(
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `MlasGemvFloatKernel`

```
MLASCALL 
MlasGemvFloatKernel(
    const float* A,
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `mlasi`

```

#include "mlasi.h"

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `not`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `number`

```

    CountK - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## O

### `operation`

```
    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `output`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `over`

```
    CountK - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## P

### `precision`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## S

### `SGEMV`

```
    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `SgemvKernelScalar`

```

    SgemvKernelScalar.cpp

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `Supplies`

```

    A - Supplies the address of matrix A.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `size_t`

```
    float* C,
    size_t CountK,
    size_t CountN,
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `special`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## T

### `The`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `transposed`

```

    The elements in matrix B are not transposed.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `vector`

```

    This module implements the kernels for the single precision matrix/vector
    multiply operation (SGEMV).
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `void`

```

void
MLASCALL 
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


## Z

### `ZeroMode`

```
    size_t ldb,
    bool ZeroMode
    )
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)

### `zero`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](SgemvKernelScalar_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
