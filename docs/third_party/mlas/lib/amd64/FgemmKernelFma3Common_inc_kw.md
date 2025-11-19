# Keywords Index: FgemmKernelFma3Common.inc

**Source:** `third_party/mlas/lib/amd64/FgemmKernelFma3Common.inc`
**Total Keywords:** 257

---


## A

### `AVX`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Alpha`

```
        ComputeBlockLoop ComputeBlock, RowCount, <RowCount GT 3>
        vbroadcastsf ymm2,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]
IF RowCount GT ...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `above`

```
ENDIF
        add     rbp,FgemmYmmElementCount    ; correct for over-subtract above

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `accumulated`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `accumulators`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `actual`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `add`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `address`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `advance`

```
        EmitIfCountGE RowCount, 6, <vmovupf YMMWORD PTR [rbx+rax*2+32],ymm15>
        add     r8,2*32                     ; advance matrix C by 2 YMMW...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `alpha`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see GEMM definition).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `and`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `argument`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## B

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `been`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `blank`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `block`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `bytes`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## C

### `ComputeBlock`

```

ComputeBlockFma3By2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ComputeBlockFma3By1`

```

ComputeBlockFma3By1 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ComputeBlockFma3By2`

```

ComputeBlockFma3By2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ComputeBlockFma3Loop`

```

ComputeBlockFma3Loop MACRO ComputeBlock, RowCount

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ComputeBlockLoop`

```
ENDIF
        ComputeBlockLoop ComputeBlock, RowCount, <RowCount GT 3>
        vbroadcastsf ymm2,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `CountK`

```
;
;   CountK (r9) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `CountM`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `CountN`

```
        LOCAL   Store2xNBlock
        LOCAL   ProcessRemainingCountN
        LOCAL   MultiplyAlpha1xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `can`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `cmp`

```

        cmp     rbp,FgemmYmmElementCount
        jbe     ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `code`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `columns`

```
;
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `correct`

```
ENDIF
        add     rbp,FgemmYmmElementCount    ; correct for over-subtract above

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## D

### `DGEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `data`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `definition`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see GEMM definition).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `dimension`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## E

### `ELSE`

```
        vfmadd231pf ymm5,ymm3,YMMWORD PTR [rdx+VectorOffset+32]
ELSE
        vmovapf ymm0,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ENDIF`

```
        prefetcht0 [rdx+VectorOffset+PrefetchOffset]
ENDIF
IF RowCount EQ 1
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `EmitIfCountGE`

```
        vmovapf ymm1,YMMWORD PTR [rdx+VectorOffset+32]
        EmitIfCountGE RowCount, 1, <vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]>
  ...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ExitKernel`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ExitKernelAndZeroUpper`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `element`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `else`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## F

### `Fallthrough`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `FgemmElementPtr`

```
IF RowCount EQ 1
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `FgemmElementSize`

```
        lea     rcx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm0,YMMWORD PTR [rcx+rbp*FgemmElementSize]
        test    r15b,r15b                   ;...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `FgemmKernelEntry`

```

        FgemmKernelEntry Fma3

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `FgemmKernelExit`

```
ExitKernel:
        FgemmKernelExit Fma3

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `FgemmKernelFma3Common`

```
;
;   FgemmKernelFma3Common.inc
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `FgemmKernelFma3Function`

```

FgemmKernelFma3Function MACRO Type

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `FgemmKernelFrame`

```
        ComputeBlockLoop ComputeBlock, RowCount, <RowCount GT 3>
        vbroadcastsf ymm2,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]
IF RowCount GT ...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `FgemmYmmElementCount`

```

        cmp     rbp,FgemmYmmElementCount
        jbe     ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Fma3`

```
;
;   FgemmKernelFma3Common.inc
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `fall`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `false`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `first`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `fixed`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `floating`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `for`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `frame`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `from`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `function`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `fused`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## G

### `GEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `generates`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## H

### `handled`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `has`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## I

### `IFB`

```
        EmitIfCountGE RowCount, 6, <vmaskmovpf YMMWORD PTR [rbx+rax*2],ymm0,ymm15>
IFB <Fallthrough>
        jmp     ExitKernelAndZeroUpper
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `IFNB`

```

IFNB <PrefetchOffset>
        prefetcht0 [rdx+VectorOffset+PrefetchOffset]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `implementation`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `implements`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `inc`

```
;
;   FgemmKernelFma3Common.inc
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `initialized`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `inner`

```
;
;   This macro generates the inner kernel to compute matrix multiplication.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `instructions`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `into`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `iterate`

```
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## J

### `jbe`

```
        cmp     rbp,FgemmYmmElementCount
        jbe     ProcessRemainingCountN

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `jmp`

```
        EmitIfCountGE RowCount, 6, <vfmadd213pf ymm15,ymm2,YMMWORD PTR [rbx+rax*2+32]>
        jmp     Store2xNBlock

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `jnz`

```
        test    r15b,r15b                   ; ZeroMode?
        jnz     MultiplyAlpha2xNBlock
        EmitIfCountGE RowCount, 1, <vfmadd213pf ymm4,ymm...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## K

### `KernelFma3`

```
;
;   FgemmKernelFma3Common.inc
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## L

### `LOCAL`

```

        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   MultiplyAlpha2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `label`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `lda`

```
;
;   lda - Supplies the first dimension of matrix A.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ldc`

```
;
;   ldc - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `lea`

```
IF RowCount GT 3
        lea     rbx,[r10*2+r10]
        add     rbx,rcx                     ; compute matrix A plus 3 rows
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `length`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## M

### `MACRO`

```

ComputeBlockFma3By2 MACRO RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MlasGemm`

```

        NESTED_ENTRY MlasGemm&Type&KernelFma3, _TEXT

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MlasMaskMoveTableAvx`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MlasSgemmCopyPackB`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MlasSgemmTransposePackB`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MultiplyAlpha1xNBlock`

```
        LOCAL   ProcessRemainingCountN
        LOCAL   MultiplyAlpha1xNBlock
        LOCAL   Store1xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MultiplyAlpha2xNBlock`

```
        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   MultiplyAlpha2xNBlock
        LOCAL   Store2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MultiplyAlphaMasked1xNBlock`

```
        LOCAL   OutputMasked1xNBlock
        LOCAL   MultiplyAlphaMasked1xNBlock
        LOCAL   StoreMasked1xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `MultiplyAlphaMasked2xNBlock`

```
        LOCAL   OutputMasked2xNBlock
        LOCAL   MultiplyAlphaMasked2xNBlock
        LOCAL   StoreMasked2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `macro`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `matrices`

```
;
; Process CountM rows of the matrices.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `maximum`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `may`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `module`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `mov`

```
ELSE
        vmovapf ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovapf ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `multiplication`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `multiplier`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see GEMM definition).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `multiply`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `must`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `NESTED_END`

```

        NESTED_END MlasGemm&Type&KernelFma3, _TEXT

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemm&Type&KernelFma3, _TEXT

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `neg`

```
OutputMasked1xNBlock:
        neg     rbp
        lea     rcx,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `non`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `number`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## O

### `Optionally`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `OutputMasked1xNBlock`

```
        LOCAL   StoreMasked2xNBlock
        LOCAL   OutputMasked1xNBlock
        LOCAL   MultiplyAlphaMasked1xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `OutputMasked2xNBlock`

```
        LOCAL   Store1xNBlock
        LOCAL   OutputMasked2xNBlock
        LOCAL   MultiplyAlphaMasked2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `operation`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `output`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `over`

```
;   r9 - Supplies the number of columns from matrix A and the number of rows
;       from matrix B to iterate over.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## P

### `PTR`

```
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
        vfmadd231pf ymm5,...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `PrefetchOffset`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Process`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessCountM`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessCountM1`

```
        cmp     r11,1
        je      ProcessCountM1

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessCountM2`

```

ProcessCountM2:
        ProcessCountM 2
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessCountM3`

```
        ja      ProcessCountM4
        je      ProcessCountM3
        cmp     r11,1
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessCountM4`

```
        cmp     r11,3
        ja      ProcessCountM4
        je      ProcessCountM3
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessCountM5`

```
        ja      ProcessCountM6
        je      ProcessCountM5
        cmp     r11,3
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessCountM6`

```
        cmp     r11,5
        ja      ProcessCountM6
        je      ProcessCountM5
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessNextColumnLoop2xN`

```

        LOCAL   ProcessNextColumnLoop2xN
        LOCAL   MultiplyAlpha2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ProcessRemainingCountN`

```
        LOCAL   Store2xNBlock
        LOCAL   ProcessRemainingCountN
        LOCAL   MultiplyAlpha1xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `packed`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `plus`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `point`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `prefetch`

```
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `prefetcht0`

```
IFNB <PrefetchOffset>
        prefetcht0 [rdx+VectorOffset+PrefetchOffset]
ENDIF
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `processed`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `r10`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `r11`

```

        cmp     r11,5
        ja      ProcessCountM6
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `r11d`

```
ProcessCountM6:
        mov     r11d,6                      ; return 6 rows handled
        ProcessCountM 6, Fallthrough
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `r15`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `r15b`

```
        jb      OutputMasked2xNBlock
        test    r15b,r15b                   ; ZeroMode?
        jnz     MultiplyAlpha2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rax`

```
IF RowCount GT 3
        lea     rbx,[rax*2+rax]
        add     rbx,r8                      ; compute matrix C plus 3 rows
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rbp`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `reload`

```
        add     r8,2*32                     ; advance matrix C by 2 YMMWORDs
        mov     rcx,rsi                     ; reload matrix A
        vze...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `return`

```
ProcessCountM6:
        mov     r11d,6                      ; return 6 rows handled
        ProcessCountM 6, Fallthrough
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `row`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rows`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rsi`

```
;
;   rsi - Supplies the address of matrix A.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `rsp`

```
        ComputeBlockLoop ComputeBlock, RowCount, <RowCount GT 3>
        vbroadcastsf ymm2,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]
IF RowCount GT ...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Store1xNBlock`

```
        LOCAL   MultiplyAlpha1xNBlock
        LOCAL   Store1xNBlock
        LOCAL   OutputMasked2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Store2xNBlock`

```
        LOCAL   MultiplyAlpha2xNBlock
        LOCAL   Store2xNBlock
        LOCAL   ProcessRemainingCountN
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `StoreMasked1xNBlock`

```
        LOCAL   MultiplyAlphaMasked1xNBlock
        LOCAL   StoreMasked1xNBlock

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `StoreMasked2xNBlock`

```
        LOCAL   MultiplyAlphaMasked2xNBlock
        LOCAL   StoreMasked2xNBlock
        LOCAL   OutputMasked1xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Stores`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Supplies`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `scalar`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see GEMM definition).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `see`

```
;
;   Alpha - Supplies the scalar alpha multiplier (see GEMM definition).
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `set`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `single`

```
;
;   ComputeBlock - Supplies the macro to compute a single block.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `stack`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `string`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `sub`

```
        EmitIfCountGE RowCount, 6, <prefetcht0 [rbx+rax*2+64]>
        sub     rbp,2*FgemmYmmElementCount
        jb      OutputMasked2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `subtract`

```
ENDIF
        add     rbp,FgemmYmmElementCount    ; correct for over-subtract above

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `supplies`

```
;
;   PrefetchOffset - Optionally supplies the byte offset from matrix B to
;       prefetch elements.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## T

### `The`

```
;
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `This`

```
;
;   This module implements the kernels for the floating point matrix/matrix
;   multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `Type`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `tags`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `test`

```
        jb      OutputMasked2xNBlock
        test    r15b,r15b                   ; ZeroMode?
        jnz     MultiplyAlpha2xNBlock
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `that`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `this`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `through`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `times`

```
;   This macro generates code to execute the block compute macro multiple
;   times and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `true`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `type`

```
;
;   Type - Supplies the element type string for function tags.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `uses`

```
;
;   This implementation uses AVX fused multiply/add instructions.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `using`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `value`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vbroadcastsf`

```
IF RowCount EQ 1
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vfmadd213pf`

```
        jnz     MultiplyAlpha2xNBlock
        EmitIfCountGE RowCount, 1, <vfmadd213pf ymm4,ymm2,YMMWORD PTR [r8]>
        EmitIfCountGE RowCount, 1, <...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vfmadd231pf`

```
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
        vfmadd231pf ymm5,...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vmaskmovpf`

```
        jnz     MultiplyAlphaMasked1xNBlock
        EmitIfCountGE RowCount, 1, <vmaskmovpf ymm4,ymm0,YMMWORD PTR [r8]>
        EmitIfCountGE RowCount,...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vmovapf`

```
ELSE
        vmovapf ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovapf ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vmovdqu`

```
        lea     rcx,MlasMaskMoveTableAvx+8*4
        vmovdqu ymm0,YMMWORD PTR [rcx+rbp*FgemmElementSize]
        test    r15b,r15b                   ;...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vmovupf`

```
Store2xNBlock:
        EmitIfCountGE RowCount, 1, <vmovupf YMMWORD PTR [r8],ymm4>
        EmitIfCountGE RowCount, 1, <vmovupf YMMWORD PTR [r8+32],ymm5...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vmulpf`

```
MultiplyAlpha2xNBlock:
        EmitIfCountGE RowCount, 1, <vmulpf ymm4,ymm4,ymm2>
        EmitIfCountGE RowCount, 1, <vmulpf ymm5,ymm5,ymm2>
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vzeroall`

```
        mov     rcx,rsi                     ; reload matrix A
        vzeroall
        cmp     rbp,FgemmYmmElementCount
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `vzeroupper`

```
ExitKernelAndZeroUpper:
        vzeroupper

```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## Y

### `YMMWORD`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `YMMWORDs`

```
;
;   This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
;   matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm0`

```
ELSE
        vmovapf ymm0,YMMWORD PTR [rdx+VectorOffset]
        vmovapf ymm1,YMMWORD PTR [rdx+VectorOffset+32]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm1`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm10`

```
        EmitIfCountGE RowCount, 4, <vbroadcastsf ymm3,FgemmElementPtr [rbx+BroadcastOffset]>
        EmitIfCountGE RowCount, 4, <vfmadd231pf ymm10,ymm...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm11`

```
        EmitIfCountGE RowCount, 4, <vfmadd231pf ymm10,ymm3,ymm0>
        EmitIfCountGE RowCount, 4, <vfmadd231pf ymm11,ymm3,ymm1>
        EmitIfCountG...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm12`

```
        EmitIfCountGE RowCount, 5, <vbroadcastsf ymm3,FgemmElementPtr [rbx+r10+BroadcastOffset]>
        EmitIfCountGE RowCount, 5, <vfmadd231pf ymm12...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm13`

```
        EmitIfCountGE RowCount, 5, <vfmadd231pf ymm12,ymm3,ymm0>
        EmitIfCountGE RowCount, 5, <vfmadd231pf ymm13,ymm3,ymm1>
        EmitIfCountG...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm14`

```
        EmitIfCountGE RowCount, 6, <vbroadcastsf ymm3,FgemmElementPtr [rbx+r10*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 6, <vfmadd231pf ymm...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm15`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm2`

```
        ComputeBlockLoop ComputeBlock, RowCount, <RowCount GT 3>
        vbroadcastsf ymm2,FgemmElementPtr FgemmKernelFrame.Alpha[rsp]
IF RowCount GT ...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm3`

```
IF RowCount EQ 1
        vbroadcastsf ymm3,FgemmElementPtr [rcx+BroadcastOffset]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm4`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm5`

```
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rdx+VectorOffset]
        vfmadd231pf ymm5,ymm3,YMMWORD PTR [rdx+VectorOffset+32]
ELSE
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm6`

```
        EmitIfCountGE RowCount, 2, <vbroadcastsf ymm3,FgemmElementPtr [rcx+r10+BroadcastOffset]>
        EmitIfCountGE RowCount, 2, <vfmadd231pf ymm6,...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm7`

```
        EmitIfCountGE RowCount, 2, <vfmadd231pf ymm6,ymm3,ymm0>
        EmitIfCountGE RowCount, 2, <vfmadd231pf ymm7,ymm3,ymm1>
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm8`

```
        EmitIfCountGE RowCount, 3, <vbroadcastsf ymm3,FgemmElementPtr [rcx+r10*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 3, <vfmadd231pf ymm...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `ymm9`

```
        EmitIfCountGE RowCount, 3, <vfmadd231pf ymm8,ymm3,ymm0>
        EmitIfCountGE RowCount, 3, <vfmadd231pf ymm9,ymm3,ymm1>
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


## Z

### `ZeroMode`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)

### `zero`

```
        mov     rcx,rsi                     ; reload matrix A
        vzeroall
        cmp     rbp,FgemmYmmElementCount
```

[↑ Back to docs](FgemmKernelFma3Common_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
