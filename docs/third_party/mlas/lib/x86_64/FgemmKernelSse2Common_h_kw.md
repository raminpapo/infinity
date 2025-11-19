# Keywords Index: FgemmKernelSse2Common.h

**Source:** `third_party/mlas/lib/x86_64/FgemmKernelSse2Common.h`
**Total Keywords:** 188

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `AccumulateAndStoreBlock`

```

        .macro AccumulateAndStoreBlock RowCount, VectorCount

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Alpha`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `accumulation`

```
    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `accumulators`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `actual`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `addpf`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 4, "movupf xmm7,XMMWORD PTR [rdx+rax+48]"
        EmitIfCount2GE \RowCount\(), 1, \VectorCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `address`

```

    rdx - Supplies the address of matrix C.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `alpha`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `and`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `argument`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## B

### `BYTE`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        movsf   .LFge...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `been`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `block`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `bytes`

```

    rax - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `CountK`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `CountM`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `CountN`

```

    CountN (r9) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `can`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `cmp`

```

        cmp     r8,2
        jb      .LProcessCountM1
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `columns`

```

    VectorCount - Supplies the number of vector columns to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `compute`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `contents`

```
    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `convert`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `data`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `definition`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## E

### `EmitIfCount2GE`

```
        jnz     .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "movupf xmm0,XMMWORD PTR [rdx]"
        EmitIfCou...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `eax`

```
.LExitKernel:
        mov     eax,r8d
        pop     r15
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `else`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `existing`

```
    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY \FunctionName\()

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Fallthrough`

```
        mov     r8d,2                       # return 2 rows handled
        ProcessCountM 2, Fallthrough

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `FgemmKernelSse2Common`

```

    FgemmKernelSse2Common.h

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `FgemmKernelSse2Function`

```

        .macro FgemmKernelSse2Function FunctionName

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `FunctionName`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `floating`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `for`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `frame`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `from`

```

    rax - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `function`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `generated`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `generates`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## H

### `handled`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `has`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `implementation`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `implements`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `inner`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `instructions`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `into`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `iterate`

```
    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## J

### `jnz`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `kernels`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## L

### `LExitKernel`

```

.LExitKernel:
        mov     eax,r8d
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `LFgemmElementShift`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `LFgemmKernelFrame_ZeroMode`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        movsf   .LFge...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `LFgemmKernelFrame_alpha`

```
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        movsf   .LFgemmKernelFrame_alpha[rsp],xmm0

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `LFgemmKernelFrame_lda`

```
        mov     r11,rdi
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `LFgemmKernelFrame_ldc`

```
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFrame_ldc[rsp]
        shl     rax,.LFgemmElementS...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `LProcessCountM1`

```
        cmp     r8,2
        jb      .LProcessCountM1
        mov     r8d,2                       # return 2 rows handled
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `LSkipAccumulateOutput`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `lda`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `ldc`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `length`

```

    rax - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `MlasSgemmCopyPackB`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `MlasSgemmTransposePackB`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `macro`

```

        .macro AccumulateAndStoreBlock RowCount, VectorCount

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `matrices`

```
//
// Process CountM rows of the matrices.
//
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `matrix`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `maximum`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `module`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `mov`

```
        jnz     .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "movupf xmm0,XMMWORD PTR [rdx]"
        EmitIfCou...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `movsf`

```
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        movsf   .LFgemmKernelFrame_alpha[rsp],xmm0

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `movupf`

```
        jnz     .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "movupf xmm0,XMMWORD PTR [rdx]"
        EmitIfCou...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `movzx`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        movsf   .LFge...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `multiplication`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `multiplier`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `multiply`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `name`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## O

### `operation`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `optional`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `output`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `over`

```
    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## P

### `PTR`

```
        jnz     .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "movupf xmm0,XMMWORD PTR [rdx]"
        EmitIfCou...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Process`

```
//
// Process CountM rows of the matrices.
//
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `ProcessCountM`

```
        cmp     r8,2
        jb      .LProcessCountM1
        mov     r8d,2                       # return 2 rows handled
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `packed`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `point`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `pop`

```
        mov     eax,r8d
        pop     r15
        pop     rbx
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `processed`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `r10`

```
        mov     r11,rdi
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `r11`

```
        push    r15
        mov     r11,rdi
        mov     r10,.LFgemmKernelFrame_lda[rsp]
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `r15`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `r15b`

```

        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput\@
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `r8d`

```
        jb      .LProcessCountM1
        mov     r8d,2                       # return 2 rows handled
        ProcessCountM 2, Fallthrough
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rax`

```

    rax - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rbx`

```
        push    rbp
        push    rbx
        push    r15
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rcx`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rdi`

```

    A (rdi) - Supplies the address of matrix A.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rdx`

```

    rdx - Supplies the address of matrix C.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `ret`

```
        jb      .LProcessCountM1
        mov     r8d,2                       # return 2 rows handled
        ProcessCountM 2, Fallthrough
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `return`

```
        jb      .LProcessCountM1
        mov     r8d,2                       # return 2 rows handled
        ProcessCountM 2, Fallthrough
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `row`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rsi`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `rsp`

```
        mov     r11,rdi
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `SSE2`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Stores`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `scalar`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `see`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `shl`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `stack`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `stores`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## T

### `The`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `This`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `test`

```

        test    r15b,r15b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput\@
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `that`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `this`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `uses`

```

    This implementation uses SSE2 instructions.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `using`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `VectorCount`

```

    VectorCount - Supplies the number of vector columns to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `vector`

```

    VectorCount - Supplies the number of vector columns to process.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## W

### `with`

```

    This stores the block accumulators to the output matrix with an optional
    accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## X

### `XMMWORD`

```
        jnz     .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "movupf xmm0,XMMWORD PTR [rdx]"
        EmitIfCou...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm0`

```
        jnz     .LSkipAccumulateOutput\@
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "movupf xmm0,XMMWORD PTR [rdx]"
        EmitIfCou...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm1`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm10`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 2, "addpf xmm9,xmm1"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 3, "addpf xmm10...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm11`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 3, "addpf xmm10,xmm2"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "addpf xmm1...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm12`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "addpf xmm11,xmm3"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "addpf xmm1...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm13`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "addpf xmm12,xmm4"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 2, "addpf xmm1...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm14`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 2, "addpf xmm13,xmm5"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 3, "addpf xmm1...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm15`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm2`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 2, "movupf xmm1,XMMWORD PTR [rdx+16]"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\()...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm3`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 3, "movupf xmm2,XMMWORD PTR [rdx+32]"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\()...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm4`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 4, "movupf xmm3,XMMWORD PTR [rdx+48]"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\()...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm5`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 1, "movupf xmm4,XMMWORD PTR [rdx+rax]"
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm6`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 2, "movupf xmm5,XMMWORD PTR [rdx+rax+16]"
        EmitIfCount2GE \RowCount\(), 2, \VectorCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm7`

```
        EmitIfCount2GE \RowCount\(), 2, \VectorCount\(), 3, "movupf xmm6,XMMWORD PTR [rdx+rax+32]"
        EmitIfCount2GE \RowCount\(), 2, \VectorCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm8`

```

    xmm8-xmm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `xmm9`

```
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 1, "addpf xmm8,xmm0"
        EmitIfCount2GE \RowCount\(), 1, \VectorCount\(), 2, "addpf xmm9,...
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


## Z

### `ZeroMode`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)

### `zero`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelSse2Common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
