# Keywords Index: FgemmKernelAvxCommon.inc

**Source:** `third_party/mlas/lib/amd64/FgemmKernelAvxCommon.inc`
**Total Keywords:** 251

---


## A

### `AVX`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Avx`

```
;
;   FgemmKernelAvxCommon.inc
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `above`

```
ENDIF
        add     rbp,FgemmYmmElementCount    ; correct for over-subtract above

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `accumulated`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `accumulators`

```
;
;   ymm8-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `actual`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `add`

```
;
;   rbx - Supplies the address into the matrix A data plus 2 rows.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `address`

```
;
;   rbx - Supplies the address into the matrix A data plus 2 rows.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `advance`

```
        EmitIfCountGE RowCount, 4, <vmovupf YMMWORD PTR [rbx+rax+32],ymm15>
        add     r8,2*32                     ; advance matrix C by 2 YMMWOR...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `and`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `argument`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## B

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `been`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `blank`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `block`

```
;
;   ymm8-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `bytes`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## C

### `ComputeBlock`

```

ComputeBlockAvxBy2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ComputeBlockAvxBy1`

```

ComputeBlockAvxBy1 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ComputeBlockAvxBy2`

```

ComputeBlockAvxBy2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ComputeBlockAvxLoop`

```

ComputeBlockAvxLoop MACRO ComputeBlock, RowCount

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ComputeBlockLoop`

```
ENDIF
        ComputeBlockLoop ComputeBlock, RowCount, <RowCount GT 2>
IF RowCount GT 2
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `CountK`

```
;
;   CountK (r9) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `CountM`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `CountN`

```
        LOCAL   Store2xNBlock
        LOCAL   ProcessRemainingCountN
        LOCAL   Store1xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `can`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `cmp`

```

        cmp     rbp,FgemmYmmElementCount
        jbe     ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `code`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `columns`

```
;
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `correct`

```
ENDIF
        add     rbp,FgemmYmmElementCount    ; correct for over-subtract above

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## D

### `DGEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `data`

```
;
;   rbx - Supplies the address into the matrix A data plus 2 rows.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `definition`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `dimension`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## E

### `ELSE`

```
        vaddpf  ymm9,ymm9,ymm5
ELSE
        vmovapf ymm0,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ENDIF`

```
        EmitIfCountGE RowCount, 4, <vaddpf ymm15,ymm15,ymm7>
ENDIF

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `EmitIfCountGE`

```
        vmovapf ymm1,YMMWORD PTR [rdx+VectorOffset+32]
        EmitIfCountGE RowCount, 1, <vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]>
  ...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ExitKernel`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `element`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `else`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## F

### `Fallthrough`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `FgemmElementPtr`

```
IF RowCount EQ 1
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `FgemmElementSize`

```
        lea     rcx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm0,YMMWORD PTR [rcx+rbp*FgemmElementSize]
        test    r15b,r15b                   ;...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `FgemmKernelAvxCommon`

```
;
;   FgemmKernelAvxCommon.inc
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `FgemmKernelAvxFunction`

```

FgemmKernelAvxFunction MACRO Type

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `FgemmKernelEntry`

```

        FgemmKernelEntry Avx

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `FgemmKernelExit`

```
        vzeroupper
        FgemmKernelExit Avx

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `FgemmKernelFrame`

```

        vbroadcastsf ymm2,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `FgemmYmmElementCount`

```

        cmp     rbp,FgemmYmmElementCount
        jbe     ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `fall`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `false`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `first`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `fixed`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `floating`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `for`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `frame`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `from`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `function`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## G

### `generates`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## H

### `handled`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `has`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## I

### `IFB`

```
        EmitIfCountGE RowCount, 4, <vmaskmovpf YMMWORD PTR [rbx+rax],ymm0,ymm15>
IFB <Fallthrough>
        jmp     ExitKernel
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `implementation`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `implements`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `inc`

```
;
;   FgemmKernelAvxCommon.inc
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `initialized`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `inner`

```
;
;   This macro generates the inner kernel to compute matrix multiplication.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `instructions`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `into`

```
;
;   rbx - Supplies the address into the matrix A data plus 2 rows.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `iterate`

```
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## J

### `jbe`

```
        cmp     rbp,FgemmYmmElementCount
        jbe     ProcessRemainingCountN

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `jmp`

```
        EmitIfCountGE RowCount, 4, <vmovupf YMMWORD PTR [rbx+rax],ymm15>
        jmp     ExitKernel

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `jnz`

```
        test    r15b,r15b                   ; ZeroMode?
        jnz     Store2xNBlock
        EmitIfCountGE RowCount, 1, <vaddpf ymm8,ymm8,YMMWORD PTR...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## K

### `KernelAvx`

```
;
;   FgemmKernelAvxCommon.inc
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## L

### `LOCAL`

```

        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   Store2xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `label`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `lda`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ldc`

```
;
;   ldc - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `lea`

```
IF RowCount GT 2
        lea     rbx,[rcx+r10*2]             ; compute matrix A plus 2 rows
ENDIF
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `length`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## M

### `MACRO`

```

ComputeBlockAvxBy2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `MlasGemm`

```

        NESTED_ENTRY MlasGemm&Type&KernelAvx, _TEXT

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `MlasMaskMoveTableAvx`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `MlasSgemmCopyPackB`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `MlasSgemmTransposePackB`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `macro`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `matrices`

```
;
; Process 4 rows of the matrices.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `maximum`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `may`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `module`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `mov`

```
ELSE
        vmovapf ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovapf ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `multiplication`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `multiplier`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `multiply`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `must`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `NESTED_END`

```

        NESTED_END MlasGemm&Type&KernelAvx, _TEXT

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemm&Type&KernelAvx, _TEXT

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `neg`

```
OutputMasked1xNBlock:
        neg     rbp
        lea     rcx,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `non`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `number`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## O

### `Optionally`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `OutputMasked1xNBlock`

```
        LOCAL   StoreMasked2xNBlock
        LOCAL   OutputMasked1xNBlock
        LOCAL   StoreMasked1xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `OutputMasked2xNBlock`

```
        LOCAL   Store1xNBlock
        LOCAL   OutputMasked2xNBlock
        LOCAL   StoreMasked2xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `operation`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `output`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `over`

```
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## P

### `PTR`

```
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
        vaddpf  ymm8,ymm8,ymm...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `PrefetchOffset`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Process`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ProcessCountM`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ProcessCountMLessThan2`

```
        cmp     r11,2
        jb      ProcessCountMLessThan2
        mov     r11d,2                      ; return 2 rows handled
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ProcessCountMLessThan4`

```
        cmp     r11,4
        jb      ProcessCountMLessThan4
        mov     r11d,4                      ; return 4 rows handled
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ProcessNextColumnLoop2xN`

```

        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   Store2xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ProcessRemainingCountN`

```
        LOCAL   Store2xNBlock
        LOCAL   ProcessRemainingCountN
        LOCAL   Store1xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `packed`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `plus`

```
;
;   rbx - Supplies the address into the matrix A data plus 2 rows.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `point`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `prefetch`

```
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `processed`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `r10`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `r11`

```

        cmp     r11,4
        jb      ProcessCountMLessThan4
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `r11d`

```
        jb      ProcessCountMLessThan4
        mov     r11d,4                      ; return 4 rows handled
        ProcessCountM 4, Fallthrough
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `r15`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `r15b`

```
        jb      OutputMasked2xNBlock
        test    r15b,r15b                   ; ZeroMode?
        jnz     Store2xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rax`

```
IF RowCount GT 2
        lea     rbx,[r8+rax*2]              ; compute matrix C plus 2 rows
ENDIF
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rbp`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address into the matrix A data plus 2 rows.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `reload`

```
        add     r8,2*32                     ; advance matrix C by 2 YMMWORDs
        mov     rcx,rsi                     ; reload matrix A
        cmp...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `return`

```
        jb      ProcessCountMLessThan4
        mov     r11d,4                      ; return 4 rows handled
        ProcessCountM 4, Fallthrough
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `row`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rows`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rsi`

```
;
;   rsi - Supplies the address of matrix A.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `rsp`

```

        vbroadcastsf ymm2,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Store1xNBlock`

```
        LOCAL   ProcessRemainingCountN
        LOCAL   Store1xNBlock
        LOCAL   OutputMasked2xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Store2xNBlock`

```
        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   Store2xNBlock
        LOCAL   ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `StoreMasked1xNBlock`

```
        LOCAL   OutputMasked1xNBlock
        LOCAL   StoreMasked1xNBlock

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `StoreMasked2xNBlock`

```
        LOCAL   OutputMasked2xNBlock
        LOCAL   StoreMasked2xNBlock
        LOCAL   OutputMasked1xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Stores`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Supplies`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `scalar`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `see`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `set`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `single`

```
;
;   ComputeBlock - Supplies the macro to compute a single block.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `stack`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `string`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `sub`

```
        EmitIfCountGE RowCount, 4, <vmulpf ymm15,ymm15,ymm2>
        sub     rbp,2*FgemmYmmElementCount
        jb      OutputMasked2xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `subtract`

```
ENDIF
        add     rbp,FgemmYmmElementCount    ; correct for over-subtract above

```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `supplies`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## T

### `The`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `This`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `Type`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `tags`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `test`

```
        jb      OutputMasked2xNBlock
        test    r15b,r15b                   ; ZeroMode?
        jnz     Store2xNBlock
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `that`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `this`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `through`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `times`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `true`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `type`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `uses`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `using`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vaddpf`

```
        vmulpf  ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
        vaddpf  ymm8,ymm8,ymm4
        vmulpf  ymm5,ymm3,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `value`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vbroadcastsf`

```
IF RowCount EQ 1
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vmaskmovpf`

```
        jnz     StoreMasked1xNBlock
        EmitIfCountGE RowCount, 1, <vmaskmovpf ymm8,ymm0,YMMWORD PTR [r8]>
        EmitIfCountGE RowCount, 2, <vma...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vmovapf`

```
ELSE
        vmovapf ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovapf ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vmovdqu`

```
        lea     rcx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm0,YMMWORD PTR [rcx+rbp*FgemmElementSize]
        test    r15b,r15b                   ;...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vmovupf`

```
Store2xNBlock:
        EmitIfCountGE RowCount, 1, <vmovupf YMMWORD PTR [r8],ymm8>
        EmitIfCountGE RowCount, 1, <vmovupf YMMWORD PTR [r8+32],ymm9...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vmulpf`

```
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
        vaddpf  ymm8,ymm8,ymm...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vxorpf`

```
ProcessNextColumnLoop2xN:
        EmitIfCountGE RowCount, 1, <vxorpf xmm8,xmm8,xmm8>
        EmitIfCountGE RowCount, 1, <vxorpf xmm9,xmm9,xmm9>
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        FgemmKernelExit Avx
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## X

### `xmm10`

```
        EmitIfCountGE RowCount, 1, <vxorpf xmm9,xmm9,xmm9>
        EmitIfCountGE RowCount, 2, <vxorpf xmm10,xmm10,xmm10>
        EmitIfCountGE RowCoun...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `xmm11`

```
        EmitIfCountGE RowCount, 2, <vxorpf xmm10,xmm10,xmm10>
        EmitIfCountGE RowCount, 2, <vxorpf xmm11,xmm11,xmm11>
        EmitIfCountGE RowC...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `xmm12`

```
        EmitIfCountGE RowCount, 2, <vxorpf xmm11,xmm11,xmm11>
        EmitIfCountGE RowCount, 3, <vxorpf xmm12,xmm12,xmm12>
        EmitIfCountGE RowC...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `xmm13`

```
        EmitIfCountGE RowCount, 3, <vxorpf xmm12,xmm12,xmm12>
        EmitIfCountGE RowCount, 3, <vxorpf xmm13,xmm13,xmm13>
        EmitIfCountGE RowC...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `xmm14`

```
        EmitIfCountGE RowCount, 3, <vxorpf xmm13,xmm13,xmm13>
        EmitIfCountGE RowCount, 4, <vxorpf xmm14,xmm14,xmm14>
        EmitIfCountGE RowC...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `xmm15`

```
        EmitIfCountGE RowCount, 4, <vxorpf xmm14,xmm14,xmm14>
        EmitIfCountGE RowCount, 4, <vxorpf xmm15,xmm15,xmm15>
        ComputeBlockAvxLoo...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `xmm8`

```
ProcessNextColumnLoop2xN:
        EmitIfCountGE RowCount, 1, <vxorpf xmm8,xmm8,xmm8>
        EmitIfCountGE RowCount, 1, <vxorpf xmm9,xmm9,xmm9>
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `xmm9`

```
        EmitIfCountGE RowCount, 1, <vxorpf xmm8,xmm8,xmm8>
        EmitIfCountGE RowCount, 1, <vxorpf xmm9,xmm9,xmm9>
        EmitIfCountGE RowCount, ...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## Y

### `YMMWORD`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `YMMWORDs`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm0`

```
ELSE
        vmovapf ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovapf ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm1`

```
;
;   ymm8-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm10`

```
        EmitIfCountGE RowCount, 2, <vmulpf ymm6,ymm3,ymm0>
        EmitIfCountGE RowCount, 2, <vaddpf ymm10,ymm10,ymm6>
        EmitIfCountGE RowCount...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm11`

```
        EmitIfCountGE RowCount, 2, <vmulpf ymm7,ymm3,ymm1>
        EmitIfCountGE RowCount, 2, <vaddpf ymm11,ymm11,ymm7>
        EmitIfCountGE RowCount...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm12`

```
        EmitIfCountGE RowCount, 3, <vmulpf ymm4,ymm3,ymm0>
        EmitIfCountGE RowCount, 3, <vaddpf ymm12,ymm12,ymm4>
        EmitIfCountGE RowCount...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm13`

```
        EmitIfCountGE RowCount, 3, <vmulpf ymm5,ymm3,ymm1>
        EmitIfCountGE RowCount, 3, <vaddpf ymm13,ymm13,ymm5>
        EmitIfCountGE RowCount...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm14`

```
        EmitIfCountGE RowCount, 4, <vmulpf ymm6,ymm3,ymm0>
        EmitIfCountGE RowCount, 4, <vaddpf ymm14,ymm14,ymm6>
        EmitIfCountGE RowCount...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm15`

```
;
;   ymm8-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm2`

```
        ComputeBlockAvxLoop ComputeBlockAvxBy2, RowCount
        EmitIfCountGE RowCount, 1, <vmulpf ymm8,ymm8,ymm2>
        EmitIfCountGE RowCount, 1,...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm3`

```
IF RowCount EQ 1
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm4`

```
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
        vaddpf  ymm8,ymm8,ymm...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm5`

```
        vaddpf  ymm8,ymm8,ymm4
        vmulpf  ymm5,ymm3,YMMWORD PTR [rdx+VectorOffset+32]
        vaddpf  ymm9,ymm9,ymm5
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm6`

```
        EmitIfCountGE RowCount, 2, <vbroadcastsf ymm3,FgemmElementPtr [rcx+r10+BroadcastOffset]>
        EmitIfCountGE RowCount, 2, <vmulpf ymm6,ymm3,...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm7`

```
        EmitIfCountGE RowCount, 2, <vaddpf ymm10,ymm10,ymm6>
        EmitIfCountGE RowCount, 2, <vmulpf ymm7,ymm3,ymm1>
        EmitIfCountGE RowCount...
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm8`

```
;
;   ymm8-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `ymm9`

```
        vmulpf  ymm5,ymm3,YMMWORD PTR [rdx+VectorOffset+32]
        vaddpf  ymm9,ymm9,ymm5
ELSE
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


## Z

### `ZeroMode`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)

### `zero`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvxCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
