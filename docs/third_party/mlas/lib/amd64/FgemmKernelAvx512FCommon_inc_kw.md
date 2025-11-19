# Keywords Index: FgemmKernelAvx512FCommon.inc

**Source:** `third_party/mlas/lib/amd64/FgemmKernelAvx512FCommon.inc`
**Total Keywords:** 269

---


## A

### `AVX512F`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Alpha`

```
        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   MultiplyAlpha2xNBlock
        LOCAL   Store2xNBlock
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Avx512F`

```
;
;   FgemmKernelAvx512FCommon.inc
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `above`

```
        lea     ecx,[ebp+FgemmZmmElementCount]
                                            ; correct for over-subtract above
        mov     edi,1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `accumulated`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `accumulators`

```
;
;   zmm4-zmm27 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `actual`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `add`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `address`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `advance`

```
        ComputeBlockAvx512FLoop ComputeBlockAvx512FBy2, RowCount
        add     rdx,r12                     ; advance matrix B by 64*CountK bytes
   ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `all`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `and`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `argument`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## B

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `been`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `block`

```
;
;   zmm4-zmm27 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `bytes`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## C

### `ComputeBlock`

```

ComputeBlockAvx512FBy2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ComputeBlockAvx512FBy1`

```

ComputeBlockAvx512FBy1 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ComputeBlockAvx512FBy2`

```

ComputeBlockAvx512FBy2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ComputeBlockAvx512FLoop`

```

ComputeBlockAvx512FLoop MACRO ComputeBlock, RowCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ComputeBlockLoop`

```
ENDIF
        ComputeBlockLoop ComputeBlock, RowCount, <RowCount GT 3>
IF RowCount GT 3
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `CountK`

```
        ComputeBlockAvx512FLoop ComputeBlockAvx512FBy2, RowCount
        add     rdx,r12                     ; advance matrix B by 64*CountK bytes
   ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `CountM`

```

ProcessCountM MACRO RowCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `CountN`

```
        LOCAL   Store1xNBlockWithMask
        LOCAL   ProcessRemainingCountN

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `can`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `clear`

```
        EmitIfCountGE RowCount, 12, <vmovapf zmm16,zmm4>
                                            ; clear upper block accumulators
        EmitIfCo...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `cmp`

```

        cmp     rbp,FgemmZmmElementCount
        jbe     ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `code`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `columns`

```
;
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `correct`

```
        lea     ecx,[ebp+FgemmZmmElementCount]
                                            ; correct for over-subtract above
        mov     edi,1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## D

### `DGEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `data`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `dec`

```
        shl     edi,cl
        dec     edi
        kmovw   k1,edi                      ; update mask for remaining columns
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `definition`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `dimension`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## E

### `ELSE`

```
        vfmadd231pf zmm5,zmm3,ZMMWORD PTR [rdx+r12+VectorOffset]
ELSE
        vmovapf zmm0,ZMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ENDIF`

```
        prefetcht0 [rdx+r12+VectorOffset+PrefetchOffset]
ENDIF
IF RowCount EQ 1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `EmitIfCountGE`

```
        vmovapf zmm1,ZMMWORD PTR [rdx+r12+VectorOffset]
        EmitIfCountGE RowCount, 1, <vbroadcastsf zmm3,FgemmElementPtr [rcx+BroadcastOffset]>
 ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ExitKernel`

```
        test    rbp,rbp
        jz      ExitKernel

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ebp`

```
        jae     Output1xNBlockWithMask
        lea     ecx,[ebp+FgemmZmmElementCount]
                                            ; correct for over-s...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ecx`

```
        jae     Output1xNBlockWithMask
        lea     ecx,[ebp+FgemmZmmElementCount]
                                            ; correct for over-s...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `edi`

```
                                            ; correct for over-subtract above
        mov     edi,1
        shl     edi,cl
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `element`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `else`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## F

### `FgemmElementBcst`

```
        vmovapf zmm0,ZMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE RowCount, 1, <vfmadd231pf zmm5,zmm0,FgemmElementBcst [rcx+BroadcastOffset]>
...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `FgemmElementPtr`

```
IF RowCount EQ 1
        vbroadcastsf zmm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `FgemmKernelAvx512FCommon`

```
;
;   FgemmKernelAvx512FCommon.inc
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `FgemmKernelAvx512FFunction`

```

FgemmKernelAvx512FFunction MACRO Type

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `FgemmKernelEntry`

```

        FgemmKernelEntry Avx512F

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `FgemmKernelExit`

```
ExitKernel:
        FgemmKernelExit Avx512F

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `FgemmKernelFrame`

```
        kmovw   k1,edi                      ; update mask to write all columns
        vbroadcastsf zmm31,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `FgemmZmmElementCount`

```

        cmp     rbp,FgemmZmmElementCount
        jbe     ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `false`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `first`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `fixed`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `floating`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `for`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `frame`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `from`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `function`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## G

### `generates`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## H

### `handled`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `has`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## I

### `IFNB`

```

IFNB <PrefetchOffset>
        prefetcht0 [rdx+VectorOffset+PrefetchOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `implementation`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `implements`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `inc`

```
;
;   FgemmKernelAvx512FCommon.inc
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `initialized`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `inner`

```
;
;   This macro generates the inner kernel to compute matrix multiplication.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `instructions`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `into`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `iterate`

```
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## J

### `jae`

```
        sub     rbp,FgemmZmmElementCount
        jae     Output1xNBlockWithMask
        lea     ecx,[ebp+FgemmZmmElementCount]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `jbe`

```
        cmp     rbp,FgemmZmmElementCount
        jbe     ProcessRemainingCountN

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `jmp`

```
        EmitIfCountGE RowCount, 12, <vfmadd213pf zmm26,zmm31,ZMMWORD PTR [r14+rax*2]>
        jmp     Store2xNBlock

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `jnz`

```
        test    r15b,r15b                   ; ZeroMode?
        jnz     MultiplyAlpha2xNBlock
        EmitIfCountGE RowCount, 1, <vfmadd213pf zmm4,zmm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## K

### `KernelAvx512F`

```
;
;   FgemmKernelAvx512FCommon.inc
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `kmovw`

```
        dec     edi
        kmovw   k1,edi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no m...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## L

### `LOCAL`

```

        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   MultiplyAlpha2xNBlock
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `lda`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ldc`

```
;
;   ldc - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `lea`

```
IF RowCount GT 3
        lea     rbx,[r10*2+r10]
IF RowCount EQ 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `length`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## M

### `MACRO`

```

ComputeBlockAvx512FBy2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `MlasGemm`

```

        NESTED_ENTRY MlasGemm&Type&KernelAvx512F, _TEXT

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `MlasSgemmCopyPackB`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `MlasSgemmTransposePackB`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `MultiplyAlpha1xNBlockWithMask`

```
        LOCAL   Output1xNBlockWithMask
        LOCAL   MultiplyAlpha1xNBlockWithMask
        LOCAL   Store1xNBlockWithMask
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `MultiplyAlpha2xNBlock`

```
        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   MultiplyAlpha2xNBlock
        LOCAL   Store2xNBlock
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `macro`

```
;
;   This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `mask`

```
        dec     edi
        kmovw   k1,edi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no m...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `matrices`

```
;
; Process CountM rows of the matrices.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `maximum`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `module`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `more`

```
        kmovw   k1,edi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no more columns remainin...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `mov`

```
ELSE
        vmovapf zmm0,ZMMWORD PTR [rdx+VectorOffset]
        vmovapf zmm1,ZMMWORD PTR [rdx+r12+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `multiplication`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `multiplier`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `multiply`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `must`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasGemm&Type&KernelAvx512F, _TEXT

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemm&Type&KernelAvx512F, _TEXT

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `number`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## O

### `Optionally`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Output1xNBlock`

```
        LOCAL   Store2xNBlock
        LOCAL   Output1xNBlock
        LOCAL   Output1xNBlockWithMask
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Output1xNBlockWithMask`

```
        LOCAL   Output1xNBlock
        LOCAL   Output1xNBlockWithMask
        LOCAL   MultiplyAlpha1xNBlockWithMask
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `operation`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `output`

```
;
;   This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `over`

```
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## P

### `PTR`

```
        vbroadcastsf zmm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rdx+VectorOffset]
        vfmadd231pf zmm5,...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `PrefetchOffset`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Process`

```

ProcessCountM MACRO RowCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessCountM`

```

ProcessCountM MACRO RowCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessCountM1`

```
        cmp     r11,1
        je      ProcessCountM1

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessCountM2`

```

ProcessCountM2:
        ProcessCountM 2
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessCountM3`

```
        ja      ProcessCountM4
        je      ProcessCountM3
        cmp     r11,1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessCountM4`

```
        cmp     r11,3
        ja      ProcessCountM4
        je      ProcessCountM3
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessCountM5`

```
        ja      ProcessCountM6
        je      ProcessCountM5
        cmp     r11,3
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessCountM6`

```
        cmp     r11,5
        ja      ProcessCountM6
        je      ProcessCountM5
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessCountMLessThan12`

```
        cmp     r11,12
        jb      ProcessCountMLessThan12
        mov     r11d,12                     ; return 12 rows handled
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessNextColumnLoop2xN`

```

        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   MultiplyAlpha2xNBlock
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ProcessRemainingCountN`

```
        LOCAL   Store1xNBlockWithMask
        LOCAL   ProcessRemainingCountN

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `packed`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `plus`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `point`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `prefetch`

```
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `prefetcht0`

```
IFNB <PrefetchOffset>
        prefetcht0 [rdx+VectorOffset+PrefetchOffset]
        prefetcht0 [rdx+r12+VectorOffset+PrefetchOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `processed`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `r10`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `r11`

```

        cmp     r11,12
        jb      ProcessCountMLessThan12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `r11d`

```
        jb      ProcessCountMLessThan12
        mov     r11d,12                     ; return 12 rows handled
        ProcessCountM 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `r12`

```
        prefetcht0 [rdx+VectorOffset+PrefetchOffset]
        prefetcht0 [rdx+r12+VectorOffset+PrefetchOffset]
ENDIF
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `r13`

```
;
;   r13 - Supplies the address into the matrix A data plus 6 rows.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `r14`

```
;
;   r14 - Supplies the address into the matrix A data plus 9 rows.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `r15`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `r15b`

```
        add     rdx,r12                     ; advance matrix B by 64*CountK bytes
        test    r15b,r15b                   ; ZeroMode?
        jnz ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rax`

```
IF RowCount GT 3
        lea     rbx,[rax*2+rax]
IF RowCount EQ 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rbp`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `reload`

```
        add     r8,64                       ; advance matrix C by ZMMWORD
        mov     rcx,rsi                     ; reload matrix A
        vzeroa...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `remaining`

```
        dec     edi
        kmovw   k1,edi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no m...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `return`

```
        jb      ProcessCountMLessThan12
        mov     r11d,12                     ; return 12 rows handled
        ProcessCountM 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `row`

```
;
;   This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rows`

```
;
;   This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rsi`

```
;
;   rsi - Supplies the address of matrix A.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `rsp`

```
        kmovw   k1,edi                      ; update mask to write all columns
        vbroadcastsf zmm31,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Store1xNBlockWithMask`

```
        LOCAL   MultiplyAlpha1xNBlockWithMask
        LOCAL   Store1xNBlockWithMask
        LOCAL   ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Store2xNBlock`

```
        LOCAL   MultiplyAlpha2xNBlock
        LOCAL   Store2xNBlock
        LOCAL   Output1xNBlock
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Stores`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Supplies`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `scalar`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `see`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see SGEMM definition).
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `set`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `shl`

```
        mov     edi,1
        shl     edi,cl
        dec     edi
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `single`

```
;
;   ComputeBlock - Supplies the macro to compute a single block.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `stack`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `string`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `sub`

```
ENDIF
        sub     rbp,FgemmZmmElementCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `subtract`

```
        lea     ecx,[ebp+FgemmZmmElementCount]
                                            ; correct for over-subtract above
        mov     edi,1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `supplies`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## T

### `The`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `This`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `Type`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `tags`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `test`

```
        add     rdx,r12                     ; advance matrix B by 64*CountK bytes
        test    r15b,r15b                   ; ZeroMode?
        jnz ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `that`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `this`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `times`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `true`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `type`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `update`

```
        dec     edi
        kmovw   k1,edi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no m...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `upper`

```
        EmitIfCountGE RowCount, 12, <vmovapf zmm16,zmm4>
                                            ; clear upper block accumulators
        EmitIfCo...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `uses`

```
;
;   This implementation uses AVX512F instructions.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `using`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `vbroadcastsf`

```
IF RowCount EQ 1
        vbroadcastsf zmm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `vfmadd213pf`

```
        jnz     MultiplyAlpha2xNBlock
        EmitIfCountGE RowCount, 1, <vfmadd213pf zmm4,zmm31,ZMMWORD PTR [r8]>
        EmitIfCountGE RowCount, 2, ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `vfmadd231pf`

```
        vbroadcastsf zmm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rdx+VectorOffset]
        vfmadd231pf zmm5,...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `vmovapf`

```
ELSE
        vmovapf zmm0,ZMMWORD PTR [rdx+VectorOffset]
        vmovapf zmm1,ZMMWORD PTR [rdx+r12+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `vmovupf`

```
Store2xNBlock:
        EmitIfCountGE RowCount, 1, <vmovupf ZMMWORD PTR [r8],zmm4>
        EmitIfCountGE RowCount, 2, <vmovupf ZMMWORD PTR [r8+rax],zmm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `vmulpf`

```
MultiplyAlpha2xNBlock:
        EmitIfCountGE RowCount, 1, <vmulpf zmm4,zmm4,zmm31>
        EmitIfCountGE RowCount, 2, <vmulpf zmm6,zmm6,zmm31>
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `vzeroall`

```
        mov     rcx,rsi                     ; reload matrix A
        vzeroall
        cmp     rbp,FgemmZmmElementCount
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## W

### `write`

```
        mov     edi,-1
        kmovw   k1,edi                      ; update mask to write all columns
        vbroadcastsf zmm31,FgemmElementPtr Fgemm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## X

### `xor`

```
        kmovw   k1,edi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no more columns remainin...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## Y

### `ymm15`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ymm4`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


## Z

### `ZMMWORD`

```
;
;   This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ZMMWORDs`

```
;
;   This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `ZeroMode`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zero`

```
        mov     rcx,rsi                     ; reload matrix A
        vzeroall
        cmp     rbp,FgemmZmmElementCount
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm0`

```
ELSE
        vmovapf zmm0,ZMMWORD PTR [rdx+VectorOffset]
        vmovapf zmm1,ZMMWORD PTR [rdx+r12+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm1`

```
        vmovapf zmm0,ZMMWORD PTR [rdx+VectorOffset]
        vmovapf zmm1,ZMMWORD PTR [rdx+r12+VectorOffset]
        EmitIfCountGE RowCount, 1, <vbroad...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm10`

```
        EmitIfCountGE RowCount, 4, <vbroadcastsf zmm3,FgemmElementPtr [rbx+BroadcastOffset]>
        EmitIfCountGE RowCount, 4, <vfmadd231pf zmm10,zmm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm11`

```
        EmitIfCountGE RowCount, 4, <vfmadd231pf zmm10,zmm3,zmm0>
        EmitIfCountGE RowCount, 4, <vfmadd231pf zmm11,zmm3,zmm1>
        EmitIfCountG...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm12`

```
        EmitIfCountGE RowCount, 5, <vbroadcastsf zmm3,FgemmElementPtr [rbx+r10+BroadcastOffset]>
        EmitIfCountGE RowCount, 5, <vfmadd231pf zmm12...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm13`

```
        EmitIfCountGE RowCount, 5, <vfmadd231pf zmm12,zmm3,zmm0>
        EmitIfCountGE RowCount, 5, <vfmadd231pf zmm13,zmm3,zmm1>
        EmitIfCountG...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm14`

```
        EmitIfCountGE RowCount, 6, <vbroadcastsf zmm3,FgemmElementPtr [rbx+r10*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 6, <vfmadd231pf zmm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm15`

```
        EmitIfCountGE RowCount, 6, <vfmadd231pf zmm14,zmm3,zmm0>
        EmitIfCountGE RowCount, 6, <vfmadd231pf zmm15,zmm3,zmm1>
        EmitIfCountG...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm16`

```
        EmitIfCountGE RowCount, 12, <vbroadcastsf zmm3,FgemmElementPtr [r13+BroadcastOffset]>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm16,z...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm17`

```
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm16,zmm3,zmm0>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm17,zmm3,zmm1>
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm18`

```
        EmitIfCountGE RowCount, 12, <vbroadcastsf zmm3,FgemmElementPtr [r13+r10+BroadcastOffset]>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm19`

```
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm18,zmm3,zmm0>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm19,zmm3,zmm1>
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm20`

```
        EmitIfCountGE RowCount, 12, <vbroadcastsf zmm3,FgemmElementPtr [r13+r10*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 12, <vfmadd231pf z...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm21`

```
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm20,zmm3,zmm0>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm21,zmm3,zmm1>
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm22`

```
        EmitIfCountGE RowCount, 12, <vbroadcastsf zmm3,FgemmElementPtr [r14+BroadcastOffset]>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm22,z...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm23`

```
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm22,zmm3,zmm0>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm23,zmm3,zmm1>
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm24`

```
        EmitIfCountGE RowCount, 12, <vbroadcastsf zmm3,FgemmElementPtr [r14+r10+BroadcastOffset]>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm25`

```
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm24,zmm3,zmm0>
        EmitIfCountGE RowCount, 12, <vfmadd231pf zmm25,zmm3,zmm1>
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm26`

```
        EmitIfCountGE RowCount, 12, <vbroadcastsf zmm3,FgemmElementPtr [r14+r10*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 12, <vfmadd231pf z...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm27`

```
;
;   zmm4-zmm27 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm3`

```
IF RowCount EQ 1
        vbroadcastsf zmm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm31`

```
        jnz     MultiplyAlpha2xNBlock
        EmitIfCountGE RowCount, 1, <vfmadd213pf zmm4,zmm31,ZMMWORD PTR [r8]>
        EmitIfCountGE RowCount, 2, ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm4`

```
;
;   zmm4-zmm27 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm5`

```
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rdx+VectorOffset]
        vfmadd231pf zmm5,zmm3,ZMMWORD PTR [rdx+r12+VectorOffset]
ELSE
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm6`

```
        EmitIfCountGE RowCount, 2, <vbroadcastsf zmm3,FgemmElementPtr [rcx+r10+BroadcastOffset]>
        EmitIfCountGE RowCount, 2, <vfmadd231pf zmm6,...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm7`

```
        EmitIfCountGE RowCount, 2, <vfmadd231pf zmm6,zmm3,zmm0>
        EmitIfCountGE RowCount, 2, <vfmadd231pf zmm7,zmm3,zmm1>
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm8`

```
        EmitIfCountGE RowCount, 3, <vbroadcastsf zmm3,FgemmElementPtr [rcx+r10*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 3, <vfmadd231pf zmm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)

### `zmm9`

```
        EmitIfCountGE RowCount, 3, <vfmadd231pf zmm8,zmm3,zmm0>
        EmitIfCountGE RowCount, 3, <vfmadd231pf zmm9,zmm3,zmm1>
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
