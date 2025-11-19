# Keywords Index: FgemmKernelSse2Common.inc

**Source:** `third_party/mlas/lib/amd64/FgemmKernelSse2Common.inc`
**Total Keywords:** 179

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `AccumulateAndStoreBlock`

```

AccumulateAndStoreBlock MACRO RowCount, VectorCount

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `accumulated`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `accumulation`

```
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `accumulators`

```
;
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `actual`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `addpf`

```
        EmitIfCount2GE RowCount, 2, VectorCount, 4, <movupf xmm7,XMMWORD PTR [r8+rax+48]>
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <addpf x...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `address`

```
;
;   r8 - Supplies the address of matrix C.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `and`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `argument`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## B

### `been`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `block`

```
;
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `bytes`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `CountK`

```
;
;   CountK (r9d) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `CountM`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `CountN`

```
;
;   CountN - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `can`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `cmp`

```

        cmp     r11,2
        jb      ProcessCountM1
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `columns`

```
;
;   VectorCount - Supplies the number of vector columns to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `compute`

```
;
;   This macro generates the inner kernel to compute matrix multiplication.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `contents`

```
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## D

### `DGEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `data`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `definition`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `dimension`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## E

### `ENDM`

```

        ENDM

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `EmitIfCount2GE`

```
        jnz     SkipAccumulateOutput
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <movupf xmm0,XMMWORD PTR [r8]>
        EmitIfCount2GE RowCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `ExitKernel`

```

ExitKernel:
        FgemmKernelExit Sse
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `element`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `else`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `existing`

```
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## F

### `Fallthrough`

```
        mov     r11d,2                      ; return 2 rows handled
        ProcessCountM 2, Fallthrough

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `FgemmKernelEntry`

```

        FgemmKernelEntry Sse

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `FgemmKernelExit`

```
ExitKernel:
        FgemmKernelExit Sse

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `FgemmKernelSse2Common`

```
;
;   FgemmKernelSse2Common.inc
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `FgemmKernelSse2Function`

```

FgemmKernelSse2Function MACRO Type

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `false`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `first`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `floating`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `for`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `frame`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `from`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `function`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## G

### `generates`

```
;
;   This macro generates the inner kernel to compute matrix multiplication.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## H

### `handled`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `has`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## I

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `implementation`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `implements`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `inc`

```
;
;   FgemmKernelSse2Common.inc
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `initialized`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `inner`

```
;
;   This macro generates the inner kernel to compute matrix multiplication.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `instructions`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `into`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `iterate`

```
;   CountK (r9d) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## J

### `jnz`

```
        test    r15b,r15b                   ; ZeroMode?
        jnz     SkipAccumulateOutput
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <movu...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## K

### `KernelSse`

```
;
;   FgemmKernelSse2Common.inc
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## L

### `LOCAL`

```

        LOCAL   SkipAccumulateOutput

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `lda`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `ldc`

```
;
;   ldc - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `length`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## M

### `MACRO`

```

AccumulateAndStoreBlock MACRO RowCount, VectorCount

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `MlasGemm`

```

        NESTED_ENTRY MlasGemm&Type&KernelSse, _TEXT

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `MlasSgemmCopyPackB`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `MlasSgemmTransposePackB`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `macro`

```
;
;   This macro generates the inner kernel to compute matrix multiplication.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `matrices`

```
;
; Process CountM rows of the matrices.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `maximum`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `module`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `mov`

```
        jnz     SkipAccumulateOutput
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <movupf xmm0,XMMWORD PTR [r8]>
        EmitIfCount2GE RowCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `movupf`

```
        jnz     SkipAccumulateOutput
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <movupf xmm0,XMMWORD PTR [r8]>
        EmitIfCount2GE RowCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `multiplication`

```
;
;   This macro generates the inner kernel to compute matrix multiplication.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `multiplier`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `multiply`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `must`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasGemm&Type&KernelSse, _TEXT

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemm&Type&KernelSse, _TEXT

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `number`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## O

### `operation`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `optional`

```
;
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `output`

```
;
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `over`

```
;   CountK (r9d) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## P

### `PTR`

```
        jnz     SkipAccumulateOutput
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <movupf xmm0,XMMWORD PTR [r8]>
        EmitIfCount2GE RowCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Process`

```
;
; Process CountM rows of the matrices.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `ProcessCountM`

```
        cmp     r11,2
        jb      ProcessCountM1
        mov     r11d,2                      ; return 2 rows handled
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `ProcessCountM1`

```
        cmp     r11,2
        jb      ProcessCountM1
        mov     r11d,2                      ; return 2 rows handled
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `packed`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `point`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `processed`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `r11`

```

        cmp     r11,2
        jb      ProcessCountM1
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `r11d`

```
        jb      ProcessCountM1
        mov     r11d,2                      ; return 2 rows handled
        ProcessCountM 2, Fallthrough
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `r15`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `r15b`

```

        test    r15b,r15b                   ; ZeroMode?
        jnz     SkipAccumulateOutput
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `r9d`

```
;
;   CountK (r9d) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `rax`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `rcx`

```
;
;   A (rcx) - Supplies the address of matrix A.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `rdx`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `return`

```
        jb      ProcessCountM1
        mov     r11d,2                      ; return 2 rows handled
        ProcessCountM 2, Fallthrough
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `row`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `rows`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `SSE2`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `SkipAccumulateOutput`

```

        LOCAL   SkipAccumulateOutput

```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Sse`

```
;
;   FgemmKernelSse2Common.inc
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Stores`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Supplies`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `scalar`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `see`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `set`

```
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `stack`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `stores`

```
;
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `string`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## T

### `The`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `This`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `Type`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `tags`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `test`

```

        test    r15b,r15b                   ; ZeroMode?
        jnz     SkipAccumulateOutput
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `that`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `this`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `true`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `type`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `uses`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `using`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `VectorCount`

```
;
;   VectorCount - Supplies the number of vector columns to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `vector`

```
;
;   VectorCount - Supplies the number of vector columns to process.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## W

### `with`

```
;
;   This stores the block accumulators to the output matrix with an optional
;   accumulation of the existing contents of the output matrix.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## X

### `XMMWORD`

```
        jnz     SkipAccumulateOutput
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <movupf xmm0,XMMWORD PTR [r8]>
        EmitIfCount2GE RowCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm0`

```
        jnz     SkipAccumulateOutput
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <movupf xmm0,XMMWORD PTR [r8]>
        EmitIfCount2GE RowCoun...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm1`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm10`

```
        EmitIfCount2GE RowCount, 1, VectorCount, 2, <addpf xmm9,xmm1>
        EmitIfCount2GE RowCount, 1, VectorCount, 3, <addpf xmm10,xmm2>
        E...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm11`

```
        EmitIfCount2GE RowCount, 1, VectorCount, 3, <addpf xmm10,xmm2>
        EmitIfCount2GE RowCount, 1, VectorCount, 4, <addpf xmm11,xmm3>
        ...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm12`

```
        EmitIfCount2GE RowCount, 1, VectorCount, 4, <addpf xmm11,xmm3>
        EmitIfCount2GE RowCount, 2, VectorCount, 1, <addpf xmm12,xmm4>
        ...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm13`

```
        EmitIfCount2GE RowCount, 2, VectorCount, 1, <addpf xmm12,xmm4>
        EmitIfCount2GE RowCount, 2, VectorCount, 2, <addpf xmm13,xmm5>
        ...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm14`

```
        EmitIfCount2GE RowCount, 2, VectorCount, 2, <addpf xmm13,xmm5>
        EmitIfCount2GE RowCount, 2, VectorCount, 3, <addpf xmm14,xmm6>
        ...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm15`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm2`

```
        EmitIfCount2GE RowCount, 1, VectorCount, 2, <movupf xmm1,XMMWORD PTR [r8+16]>
        EmitIfCount2GE RowCount, 1, VectorCount, 3, <movupf xmm2...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm3`

```
        EmitIfCount2GE RowCount, 1, VectorCount, 3, <movupf xmm2,XMMWORD PTR [r8+32]>
        EmitIfCount2GE RowCount, 1, VectorCount, 4, <movupf xmm3...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm4`

```
        EmitIfCount2GE RowCount, 1, VectorCount, 4, <movupf xmm3,XMMWORD PTR [r8+48]>
        EmitIfCount2GE RowCount, 2, VectorCount, 1, <movupf xmm4...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm5`

```
        EmitIfCount2GE RowCount, 2, VectorCount, 1, <movupf xmm4,XMMWORD PTR [r8+rax]>
        EmitIfCount2GE RowCount, 2, VectorCount, 2, <movupf xmm...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm6`

```
        EmitIfCount2GE RowCount, 2, VectorCount, 2, <movupf xmm5,XMMWORD PTR [r8+rax+16]>
        EmitIfCount2GE RowCount, 2, VectorCount, 3, <movupf ...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm7`

```
        EmitIfCount2GE RowCount, 2, VectorCount, 3, <movupf xmm6,XMMWORD PTR [r8+rax+32]>
        EmitIfCount2GE RowCount, 2, VectorCount, 4, <movupf ...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm8`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `xmm9`

```
        EmitIfCount2GE RowCount, 1, VectorCount, 1, <addpf xmm8,xmm0>
        EmitIfCount2GE RowCount, 1, VectorCount, 2, <addpf xmm9,xmm1>
        Em...
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


## Z

### `ZeroMode`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)

### `zero`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelSse2Common_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
