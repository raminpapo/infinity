# Keywords Index: FgemmKernelLsxCommon.h

**Source:** `third_party/mlas/lib/loongarch64/FgemmKernelLsxCommon.h`
**Total Keywords:** 165

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `AccumulateAndStoreBlock`

```

        .macro AccumulateAndStoreBlock RowCount, VectorCount

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Alpha`

```

    Alpha (f0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `accumulated`

```
    ZeroMode (sp 0) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `accumulation`

```
    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `accumulators`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `actual`

```
    CountM (a4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `addi`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "vldx $vr4, $a2, $t6"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 2, "addi.d ...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `address`

```

    a2 - Supplies the address of matrix C.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `alpha`

```

    Alpha (f0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `and`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `argument`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## B

### `been`

```

    B (a1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `block`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `blt`

```
    li.d    $s0, 2
    blt     $a4, $s0, .LProcessCountM1

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `bnez`

```
        and    $s0, $t5,$t5                   # ZeroMode?
        bnez    $s0 , .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \Vect...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `bytes`

```

    t5 - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## C

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `CountK`

```

    CountK (a3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `CountM`

```

    CountM (a4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `CountN`

```

    CountN (a5) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `can`

```

    CountM (a4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `columns`

```

    VectorCount - Supplies the number of vector columns to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `compute`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `contents`

```
    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `convert`

```
    move    $t1, $a0
    slli.d  $t0, $a6, 2   //convert lda to bytes
    slli.d  $t6, $a7, 2   //convert ldc to bytes
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `data`

```

    B (a1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `definition`

```

    Alpha (f0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `destroyed`

```
    ld.d    $t5, $sp, 64
    fmov.s    $f24, $f0     //f0 destroyed by lsx

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `dimension`

```

    lda (a6) Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## E

### `EmitIfCount2GE`

```
        bnez    $s0 , .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "vld $vr0, $a2, 0"
        EmitIfCount2GE \...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `else`

```
    ZeroMode (sp 0) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `endm`

```

        .endm
/*++
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `existing`

```
    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

FUNCTION_ENTRY \FunctionName\()
    addi.d  $sp, $sp, -64
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Fallthrough`

```
    li.d    $a4, 2
    ProcessCountM 2, Fallthrough

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `FgemmKernelCommon`

```

#include "FgemmKernelCommon.h"
/*++
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `FgemmKernelLsxCommon`

```

    FgemmKernelLsxCommon.h

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `FgemmKernelLsxFunction`

```

        .macro FgemmKernelLsxFunction FunctionName

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `FunctionName`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `f24`

```
    ld.d    $t5, $sp, 64
    fmov.s    $f24, $f0     //f0 destroyed by lsx

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `false`

```
    ZeroMode (sp 0) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `first`

```

    lda (a6) Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `floating`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `fmov`

```
    ld.d    $t5, $sp, 64
    fmov.s    $f24, $f0     //f0 destroyed by lsx

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `for`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `frame`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `from`

```

    t5 - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `function`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `generated`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `generates`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## H

### `handled`

```
    CountM (a4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `has`

```

    B (a1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `implementation`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `implements`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `include`

```

#include "FgemmKernelCommon.h"
/*++
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `initialized`

```

    ZeroMode (sp 0) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `inner`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `instructions`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `into`

```
    ZeroMode (sp 0) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `iterate`

```
    CountK (a3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `kernels`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## L

### `LExitKernel`

```

.LExitKernel:
    ld.d    $t5, $sp, 0
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `LProcessCountM1`

```
    li.d    $s0, 2
    blt     $a4, $s0, .LProcessCountM1

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `LSkipAccumulateOutput`

```
        and    $s0, $t5,$t5                   # ZeroMode?
        bnez    $s0 , .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \Vect...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Lsx`

```

    FgemmKernelLsxCommon.h

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `lda`

```

    lda (a6) Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `ldc`

```

    ldc (a7) Supplies the first dimension of matrix C.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `length`

```

    t5 - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `lsx`

```
    ld.d    $t5, $sp, 64
    fmov.s    $f24, $f0     //f0 destroyed by lsx

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `MlasSgemmCopyPackB`

```
    B (a1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `MlasSgemmTransposePackB`

```
    B (a1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `macro`

```

        .macro AccumulateAndStoreBlock RowCount, VectorCount

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `matrix`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `maximum`

```

    CountM (a4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `module`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `move`

```
    st.d    $s3, $sp, 4*8
    move    $t1, $a0
    slli.d  $t0, $a6, 2   //convert lda to bytes
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `multiplication`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `multiplier`

```

    Alpha (f0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `multiply`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `must`

```

    ZeroMode (sp 0) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `name`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## O

### `operation`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `optional`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `output`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `over`

```
    CountK (a3) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## P

### `ProcessCountM`

```
    li.d    $s0, 2
    blt     $a4, $s0, .LProcessCountM1

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `packed`

```

    B (a1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `point`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `processed`

```

    CountM (a4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `row`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Stores`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `scalar`

```

    Alpha (f0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `see`

```

    Alpha (f0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `slli`

```
    move    $t1, $a0
    slli.d  $t0, $a6, 2   //convert lda to bytes
    slli.d  $t6, $a7, 2   //convert ldc to bytes
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `stack`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `stores`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `The`

```

    B (a1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `This`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `that`

```

    CountM (a4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `this`

```
    CountM (a4) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `true`

```

    ZeroMode (sp 0) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `uses`

```

    This implementation uses Lsx instructions.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `using`

```
    B (a1) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `VectorCount`

```

    VectorCount - Supplies the number of vector columns to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vector`

```

    VectorCount - Supplies the number of vector columns to process.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vfadd`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 4, "vldx $vr7, $a2, $s0"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "vfadd $...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vld`

```
        bnez    $s0 , .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "vld $vr0, $a2, 0"
        EmitIfCount2GE \...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vldx`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "vld $vr3, $a2, 48"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "vldx $vr4...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr0`

```
        bnez    $s0 , .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "vld $vr0, $a2, 0"
        EmitIfCount2GE \...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr1`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr10`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 2, "vfadd $vr9, $vr9, $vr1"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 3, "vfad...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr11`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 3, "vfadd $vr10,$vr10,$vr2"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "vfad...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr12`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "vfadd $vr11,$vr11,$vr3"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "vfad...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr13`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "vfadd $vr12,$vr12,$vr4"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 2, "vfad...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr14`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 2, "vfadd $vr13,$vr13,$vr5"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 3, "vfad...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr15`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr2`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 2, "vld $vr1, $a2, 16"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 3, "vld $vr2,...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr3`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 3, "vld $vr2, $a2, 32"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "vld $vr3,...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr4`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "vld $vr3, $a2, 48"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "vldx $vr4...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr5`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 2, "addi.d $s0, $t6, 16"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 2, "vldx $v...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr6`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 3, "addi.d $s0, $t6, 32"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 3, "vldx $v...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr7`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 4, "addi.d $s0, $t6, 48"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 4, "vldx $v...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr8`

```

    vr8-vr15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vr9`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "vfadd $vr8, $vr8, $vr0"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 2, "vfad...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vst`

```
.LSkipAccumulateOutput\@:
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "vst $vr8, $a2, 0"
        EmitIfCount2GE \RowCount\(), 1, \Vect...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `vstx`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "vst $vr11, $a2, 48"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "vstx $vr...
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## W

### `with`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


## Z

### `ZeroMode`

```

    s3 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)

### `zero`

```

    ZeroMode (sp 0) - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelLsxCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
