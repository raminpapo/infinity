# Keywords Index: QgemmU8X8KernelAvx2.asm

**Source:** `third_party/mlas/lib/amd64/QgemmU8X8KernelAvx2.asm`
**Total Keywords:** 382

---


## A

### `AND`

```

IF (ColumnCount EQ 16) AND (RowCount EQ 1)
        sub     rsi,4*4
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `AVX`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `AVX2`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `AccumulatorsInitialized`

```
        LOCAL   SkipScaleByZeroPointB
        LOCAL   AccumulatorsInitialized
        LOCAL   ProduceWithU8S8AvxVnni
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `AssembleAvxVnni`

```
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
        .list
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Avx2`

```
;
;   QgemmU8X8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `AvxVnni`

```
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
        .list
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `above`

```
ProcessRemainingBlocks:
        add     rsi,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `accumulate`

```
;
;   This macro generates code to multiply and accumulate each row of the output
;   block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `accumulated`

```
;       scaled by the per-column zero point offsets of matrix B. These values are
;       accumulated into every row of matrix C.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `accumulator`

```
;
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `accumulators`

```
;
;   ymm4-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `actual`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `add`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `address`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `advance`

```
        ComputeBlockU8S8&Isa& ColumnCount, RowCount, 3*64, 12
        add     rcx,4*4                     ; advance matrix A by 4 quads
        add   ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `alloc_stack`

```
        push_reg r13
        alloc_stack (GemmU8X8KernelFrame.SavedR13)
        save_xmm128 xmm6,GemmU8X8KernelFrame.SavedXmm6
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `and`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `are`

```
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
;       scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `asm`

```
;
;   QgemmU8X8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `BYTE`

```
        shl     r9,2                        ; convert to row length
        movzx   r10,BYTE PTR GemmU8X8KernelFrame.ZeroMode[rsp]
        mov     r11...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `been`

```
;
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `bit`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `block`

```
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `broadcast`

```
;
;   ymm2 - Supplies the broadcast value loaded from matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `broadcasted`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `buffer`

```
;
;   r11 - Supplies the address of the row sum buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `bytes`

```
;
;   r9 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## C

### `CheckCountM4OrMore`

```
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        je      CheckCountM4OrMore          ; U8S8 AVX2 kernel requires extra regi...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `CheckCountM6OrMore`

```

CheckCountM6OrMore:
        cmp     rbx,5
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ColumnCount`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ColumnSumBuffer`

```
        RowSumBuffer QWORD ?
        ColumnSumBuffer QWORD ?
        ZeroPointB QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockBy1Loop`

```
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
        LOCAL   ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockBy2Loop`

```

        LOCAL   ComputeBlockBy2Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockBy4Loop`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockLoopExit`

```
        LOCAL   ComputeBlockBy1Loop
        LOCAL   ComputeBlockLoopExit

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockLoopU8S8`

```

ComputeBlockLoopU8S8 MACRO Isa, ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockLoopU8U8`

```

ComputeBlockLoopU8U8 MACRO Isa, ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockU8S8`

```

ComputeBlockU8S8Avx2 MACRO ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockU8S8Avx2`

```

ComputeBlockU8S8Avx2 MACRO ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockU8S8AvxVnni`

```

ComputeBlockU8S8AvxVnni MACRO ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockU8U8`

```

ComputeBlockU8U8Avx2 MACRO ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ComputeBlockU8U8Avx2`

```

ComputeBlockU8U8Avx2 MACRO ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `CountM`

```
        PreviousP4Home QWORD ?
        CountM QWORD ?
        CountN QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `CountN`

```
        CountM QWORD ?
        CountN QWORD ?
        ldc QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `can`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `cmp`

```
ENDIF
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        jg      ProduceWithU8U8Avx2
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `code`

```
;
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `codes`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `column`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `columns`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `convert`

```
        mov     rax,GemmU8X8KernelFrame.ldc[rsp]
        shl     rax,2                       ; convert ldc to bytes
        shl     r9,2              ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `correct`

```
ProcessRemainingBlocks:
        add     rsi,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## D

### `DWORD`

```
IF RowCount EQ 1
        vpbroadcastd ymm2,DWORD PTR [rcx+BroadcastOffset]
        vpmaddubsw ymm3,ymm2,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `data`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `dimension`

```
;
;   ldc - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `discriminate`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## E

### `ELSE`

```
        vpaddd  Vec2Reg,Vec2Reg,ymm2
ELSE
        vpaddd  Vec2Reg,Vec2Reg,ymm3
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `END`

```

GemmU8X8KernelFrame ENDS

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ENDIF`

```
        vpaddd  Vec2Reg,Vec2Reg,ymm3
ENDIF

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ENDS`

```

GemmU8X8KernelFrame ENDS

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `EmitIfCount2GE`

```
ENDIF
        EmitIfCount2GE RowCount, 1, ColumnCount, 16, <vpmulld ymm4,ymm5,ymm2>
        EmitIfCountGE RowCount, 1, <vpmulld ymm5,ymm5,ymm3>
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `EmitIfCountGE`

```
        vmovdqu ymm0,YMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE ColumnCount, 16, <vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]>
        Em...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ExitComputeBlockLoop`

```
        LOCAL   ComputeBlockBy1Loop
        LOCAL   ExitComputeBlockLoop

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ExitKernel`

```
        mov     eax,RowCount
        jmp     ExitKernel

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ExitProcessCountM`

```
        LOCAL   OutputMasked16xNBlock
        LOCAL   ExitProcessCountM
        LOCAL   ProcessRemainingCountN
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ExitProduceOutputBlock`

```
        LOCAL   ProduceWithU8U8Avx2
        LOCAL   ExitProduceOutputBlock

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `each`

```
;
;   This macro generates code to multiply and accumulate each row of the output
;   block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `eax`

```
ExitProcessCountM:
        mov     eax,RowCount
        jmp     ExitKernel
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `else`

```
;   ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
;       B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `every`

```
;       scaled by the per-column zero point offsets of matrix B. These values are
;       accumulated into every row of matrix C.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `extra`

```
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        je      CheckCountM4OrMore          ; U8S8 AVX2 kernel requires extra regi...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## F

### `Fallthrough`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `false`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `first`

```
;
;   ymm0 - Supplies the first vector loaded from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `fixed`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `flag`

```
;
;   r10b - Supplies the zero mode flag.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `frame`

```
;
; Stack frame layout for the U8X8 kernel.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `from`

```
;
;   ymm0 - Supplies the first vector loaded from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## G

### `GemmU8X8KernelFrame`

```

GemmU8X8KernelFrame STRUCT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `generate`

```
;
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `generates`

```
;
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## H

### `handled`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `has`

```
;
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `have`

```
;
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `high`

```
;
;   Vec1Reg - Supplies the high block accumulator register (when ColumnCount
;       is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Initialize`

```
        LOCAL   SkipScaleByZeroPointB
        LOCAL   AccumulatorsInitialized
        LOCAL   ProduceWithU8S8AvxVnni
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Iterate`

```
;
; Iterate over the length of a matrix A row to produce the output accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `initialized`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `inner`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `instruction`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `integer`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `into`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `iterate`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## J

### `jae`

```
        sub     rsi,4*4
        jae     ComputeBlockBy4Loop

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `jbe`

```
        cmp     rbp,8
        jbe     ProcessRemainingCountN

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `jmp`

```
        EmitIfCountGE RowCount, 6, <vpaddd ymm15,ymm1,ymm15>
        jmp     AccumulatorsInitialized

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `jnz`

```
        sub     rsi,4
        jnz     ComputeBlockBy1Loop

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasGemmU8S8KernelAvxVnni, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasGemmU8S8KernelAvxVnni, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `LOCAL`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `layout`

```
;
; Stack frame layout for the U8X8 kernel.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ldc`

```
        CountN QWORD ?
        ldc QWORD ?
        RowSumBuffer QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `lea`

```
IF RowCount GT 3
        lea     rbx,[r9*2+r9]
        add     rbx,rcx                     ; compute matrix A plus 3 rows
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `length`

```
;
;   r9 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `loaded`

```
;
;   ymm0 - Supplies the first vector loaded from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `logic`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `low`

```
;
;   Vec2Reg - Supplies the low block accumulator register.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## M

### `MACRO`

```

MultiplyAccumulateRowU8S8Avx2 MACRO ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MlasGemmU8S8KernelAvx2`

```

        LEAF_ENTRY MlasGemmU8S8KernelAvx2, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MlasGemmU8S8KernelAvxVnni`

```

        LEAF_ENTRY MlasGemmU8S8KernelAvxVnni, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MlasGemmU8U8KernelAvx2`

```

        LEAF_ENTRY MlasGemmU8U8KernelAvx2, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MlasGemmU8X8CopyPackAAvx2`

```
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MlasGemmU8X8CopyPackBAvx2`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasGemmU8X8CopyPackBAvx2.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MlasGemmU8X8KernelAvx2`

```
        mov     eax,-1
        jmp     MlasGemmU8X8KernelAvx2

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MlasMaskMoveTableAvx`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MultiplyAccumulateRowU8S8Avx2`

```

MultiplyAccumulateRowU8S8Avx2 MACRO ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MultiplyAccumulateRowU8S8AvxVnni`

```

MultiplyAccumulateRowU8S8AvxVnni MACRO ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `MultiplyAccumulateRowU8U8Avx2`

```

MultiplyAccumulateRowU8U8Avx2 MACRO ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `macro`

```
;
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `matrices`

```
;
; Process CountM rows of the matrices.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `maximum`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `mode`

```
;
;   r10b - Supplies the zero mode flag.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `mov`

```
ELSE
        vmovdqu ymm0,YMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE ColumnCount, 16, <vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]>
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `movaps`

```
        vzeroupper
        movaps  xmm6,GemmU8X8KernelFrame.SavedXmm6[rsp]
        movaps  xmm7,GemmU8X8KernelFrame.SavedXmm7[rsp]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `movzx`

```

        vpmovzxbw ymm0,XMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE ColumnCount, 16, <vpmovzxbw ymm1,XMMWORD PTR [rdx+VectorOffset+16]>
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `multiplication`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `multiplied`

```
;
;   ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
;       by the zero point offset of matrix A. These values are accumu...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `must`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveTableAvx:NEAR

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `NESTED_END`

```

        NESTED_END MlasGemmU8X8KernelAvx2, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemmU8X8KernelAvx2, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `neg`

```
OutputMasked8xNBlock:
        neg     rbp
        lea     rcx,MlasMaskMoveTableAvx+8*4
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `nullptr`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `number`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## O

### `OWORD`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Optionally`

```
;
;   r13 - Optionally supplies the address of the matrix B zero point buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Otherwise`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `OutputMasked16xNBlock`

```
        LOCAL   SkipAccumulateOutput16xNBlock
        LOCAL   OutputMasked16xNBlock
        LOCAL   ExitProcessCountM
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `OutputMasked8xNBlock`

```
        LOCAL   SkipAccumulateOutputMasked16xNBlock
        LOCAL   OutputMasked8xNBlock
        LOCAL   SkipAccumulateOutputMasked8xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `offsets`

```
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
;       scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `outer`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `output`

```
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `over`

```
ProcessRemainingBlocks:
        add     rsi,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## P

### `PTR`

```
IF RowCount EQ 1
        vpbroadcastd ymm2,DWORD PTR [rcx+BroadcastOffset]
        vpmaddubsw ymm3,ymm2,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `PackedCountK`

```
;
;   PackedCountK (r9) - Supplies the number of packed columns from matrix A and
;       the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Padding`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountM QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Process`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessCountM`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessCountM1`

```
        cmp     rbx,1
        je      ProcessCountM1

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessCountM2`

```

ProcessCountM2:
        ProcessCountM 2
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessCountM3`

```
        ja      ProcessCountM4
        je      ProcessCountM3
        cmp     rbx,1
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessCountM4`

```
        cmp     rbx,3
        ja      ProcessCountM4
        je      ProcessCountM3
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessCountM5`

```
        ja      ProcessCountM6
        je      ProcessCountM5

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessCountM6`

```
        cmp     rbx,5
        ja      ProcessCountM6
        je      ProcessCountM5
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessNextColumnLoop16xN`

```

        LOCAL   ProcessNextColumnLoop16xN
        LOCAL   SkipAccumulateOutput16xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessRemainingBlocks`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProcessRemainingCountN`

```
        LOCAL   ExitProcessCountM
        LOCAL   ProcessRemainingCountN
        LOCAL   SkipAccumulateOutput8xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProduceOutputBlock`

```

ProduceOutputBlock MACRO ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProduceWithU8S8AvxVnni`

```
        LOCAL   AccumulatorsInitialized
        LOCAL   ProduceWithU8S8AvxVnni
        LOCAL   ProduceWithU8U8Avx2
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ProduceWithU8U8Avx2`

```
        LOCAL   ProduceWithU8S8AvxVnni
        LOCAL   ProduceWithU8U8Avx2
        LOCAL   ExitProduceOutputBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `packed`

```
;
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `pair`

```
        ComputeBlockU8U8&Isa& ColumnCount, RowCount, 32, 4
        add     rcx,2*4                     ; advance matrix A by 2 pairs
IF RowCount GT 3
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `pairs`

```
        ComputeBlockU8U8&Isa& ColumnCount, RowCount, 32, 4
        add     rcx,2*4                     ; advance matrix A by 2 pairs
IF RowCount GT 3
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `per`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `plus`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `point`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `points`

```
ENDIF
        test    r13,r13                     ; per column zero points?
        jz      SkipScaleByZeroPointB
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `pop`

```

        pop     r13
        pop     r12
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `pre`

```
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `processed`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `produce`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## Q

### `QGEMM`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `QWORD`

```
        SavedXmm15 OWORD ?
        Padding QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `QgemmU8X8KernelAvx2`

```
;
;   QgemmU8X8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `quad`

```
        ComputeBlockU8S8&Isa& ColumnCount, RowCount, 3*64, 12
        add     rcx,4*4                     ; advance matrix A by 4 quads
        add   ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `quads`

```
        ComputeBlockU8S8&Isa& ColumnCount, RowCount, 3*64, 12
        add     rcx,4*4                     ; advance matrix A by 4 quads
        add   ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `quantization`

```
;   ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
;       B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `quantized`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## R

### `Reduce`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `RowSumBuffer`

```
        ldc QWORD ?
        RowSumBuffer QWORD ?
        ColumnSumBuffer QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `r10`

```
;
;   r10b - Supplies the zero mode flag.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `r10b`

```
;
;   r10b - Supplies the zero mode flag.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `r11`

```
;
;   r11 - Supplies the address of the row sum buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `r12`

```
;
;   r12 - Supplies the address of the column sum buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `r13`

```
;
;   r13 - Optionally supplies the address of the matrix B zero point buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rax`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rdi`

```
;
;   rdi - Supplies the address of matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `register`

```
;
;   Vec1Reg - Supplies the high block accumulator register (when ColumnCount
;       is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `registers`

```
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        je      CheckCountM4OrMore          ; U8S8 AVX2 kernel requires extra regi...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `reload`

```

        mov     rsi,r9                      ; reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `remaining`

```

        mov     rsi,r9                      ; reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `requires`

```
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        je      CheckCountM4OrMore          ; U8S8 AVX2 kernel requires extra regi...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `row`

```
;
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rows`

```
;
;   RowCount - Supplies the number of rows to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rsi`

```

        mov     rsi,r9                      ; reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `rsp`

```
ENDIF
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        jg      ProduceWithU8U8Avx2
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## S

### `STRUCT`

```

GemmU8X8KernelFrame STRUCT

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedR12`

```
        SavedR13 QWORD ?
        SavedR12 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedR13`

```
        Padding QWORD ?
        SavedR13 QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedRdi`

```
        SavedR12 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm10`

```
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm11`

```
        SavedXmm10 OWORD ?
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm12`

```
        SavedXmm11 OWORD ?
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm13`

```
        SavedXmm12 OWORD ?
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm14`

```
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm15`

```
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
        Padding QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm6`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SavedXmm9`

```
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SkipAccumulateOutput16xNBlock`

```
        LOCAL   ProcessNextColumnLoop16xN
        LOCAL   SkipAccumulateOutput16xNBlock
        LOCAL   OutputMasked16xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SkipAccumulateOutput8xNBlock`

```
        LOCAL   ProcessRemainingCountN
        LOCAL   SkipAccumulateOutput8xNBlock
        LOCAL   SkipAccumulateOutputMasked16xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SkipAccumulateOutputMasked16xNBlock`

```
        LOCAL   SkipAccumulateOutput8xNBlock
        LOCAL   SkipAccumulateOutputMasked16xNBlock
        LOCAL   OutputMasked8xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SkipAccumulateOutputMasked8xNBlock`

```
        LOCAL   OutputMasked8xNBlock
        LOCAL   SkipAccumulateOutputMasked8xNBlock

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `SkipScaleByZeroPointB`

```

        LOCAL   SkipScaleByZeroPointB
        LOCAL   AccumulatorsInitialized
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Stack`

```
;
; Stack frame layout for the U8X8 kernel.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Supplies`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `save_xmm128`

```
        alloc_stack (GemmU8X8KernelFrame.SavedR13)
        save_xmm128 xmm6,GemmU8X8KernelFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8X8KernelFrame...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `scaled`

```
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `second`

```
;
;   ymm1 - Supplies the second vector loaded from matrix B (when ColumnCount
;       is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `selector`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `set`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `sharing`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `shl`

```
        mov     rax,GemmU8X8KernelFrame.ldc[rsp]
        shl     rax,2                       ; convert ldc to bytes
        shl     r9,2              ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `sign`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `single`

```
;
;   This macro generates code to multiply and accumulator a single row of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `size`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `string`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `sub`

```
IF (ColumnCount EQ 16) AND (RowCount EQ 1)
        sub     rsi,4*4
        jb      ProcessRemainingBlocks
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `subtract`

```
ProcessRemainingBlocks:
        add     rsi,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `sum`

```
;
;   r11 - Supplies the address of the row sum buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `sums`

```
;
; Initialize the accumulators with the row and column sums.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `supplies`

```
;
;   r13 - Optionally supplies the address of the matrix B zero point buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `switching`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## T

### `The`

```
;
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `These`

```
;
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `tensor`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `test`

```
ENDIF
        test    r13,r13                     ; per column zero points?
        jz      SkipScaleByZeroPointB
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `that`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `these`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `this`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `times`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `true`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `types`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## U

### `U8S8`

```

MultiplyAccumulateRowU8S8Avx2 MACRO ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `U8X8`

```
;
;   QgemmU8X8KernelAvx2.asm
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `using`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## V

### `VNNI`

```
;
;   This implementation uses AVX2 and AVX VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Vec1Reg`

```
;
;   Vec1Reg - Supplies the high block accumulator register (when ColumnCount
;       is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `Vec2Reg`

```
;
;   Vec2Reg - Supplies the low block accumulator register.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `VpdpbusdsYmmYmmYmm`

```
IF ColumnCount EQ 16
        VpdpbusdsYmmYmmYmm Vec1Reg,ymm2,ymm0
        VpdpbusdsYmmYmmYmm Vec2Reg,ymm2,ymm1
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `value`

```
;
;   ymm2 - Supplies the broadcast value loaded from matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `values`

```
;
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `various`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vector`

```
;
;   ymm0 - Supplies the first vector loaded from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vmovdqu`

```
ELSE
        vmovdqu ymm0,YMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE ColumnCount, 16, <vmovdqu ymm1,YMMWORD PTR [rdx+VectorOffset+32]>
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpaddd`

```
IF ColumnCount EQ 16
        vpaddd  Vec1Reg,Vec1Reg,ymm3
        vpmaddubsw ymm2,ymm2,ymm1
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpbroadcastd`

```
IF RowCount EQ 1
        vpbroadcastd ymm2,DWORD PTR [rcx+BroadcastOffset]
        vpmaddubsw ymm3,ymm2,YMMWORD PTR [rdx+VectorOffset]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpcmpeqw`

```
        mov     r13,GemmU8X8KernelFrame.ZeroPointB[rsp]
        vpcmpeqw ymm12,ymm12,ymm12          ; generate 256-bit word vector [0xFFFF]
        vp...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpmaddubsw`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpmaddwd`

```
        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
IF ColumnCount EQ 16
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpmaskmovd`

```
        jnz     SkipAccumulateOutputMasked8xNBlock
        EmitIfCountGE RowCount, 1, <vpmaskmovd ymm4,ymm0,YMMWORD PTR [r8]>
        EmitIfCountGE Ro...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpmovzxbw`

```

        vpmovzxbw ymm0,XMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE ColumnCount, 16, <vpmovzxbw ymm1,XMMWORD PTR [rdx+VectorOffset+16]>
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpmulld`

```
ENDIF
        EmitIfCount2GE RowCount, 1, ColumnCount, 16, <vpmulld ymm4,ymm5,ymm2>
        EmitIfCountGE RowCount, 1, <vpmulld ymm5,ymm5,ymm3>
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm12,ymm12,ymm12          ; generate 256-bit word vector [0xFFFF]
        vpsrlw  ymm12,ymm12,15              ; generate 256-bit wor...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        movaps  xmm6,GemmU8X8KernelFrame.SavedXmm6[rsp]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## W

### `when`

```
;
;   Vec1Reg - Supplies the high block accumulator register (when ColumnCount
;       is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `with`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `word`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## X

### `XMMWORD`

```

        vpmovzxbw ymm0,XMMWORD PTR [rdx+VectorOffset]
        EmitIfCountGE ColumnCount, 16, <vpmovzxbw ymm1,XMMWORD PTR [rdx+VectorOffset+16]>
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm10`

```
        save_xmm128 xmm9,GemmU8X8KernelFrame.SavedXmm9
        save_xmm128 xmm10,GemmU8X8KernelFrame.SavedXmm10
        save_xmm128 xmm11,GemmU8X8Kern...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm11`

```
        save_xmm128 xmm10,GemmU8X8KernelFrame.SavedXmm10
        save_xmm128 xmm11,GemmU8X8KernelFrame.SavedXmm11
        save_xmm128 xmm12,GemmU8X8Ke...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm12`

```
        alloc_stack (GemmU8X8KernelFrame.SavedR13)
        save_xmm128 xmm6,GemmU8X8KernelFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8X8KernelFrame...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm13`

```
        save_xmm128 xmm12,GemmU8X8KernelFrame.SavedXmm12
        save_xmm128 xmm13,GemmU8X8KernelFrame.SavedXmm13
        save_xmm128 xmm14,GemmU8X8Ke...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,GemmU8X8KernelFrame.SavedXmm13
        save_xmm128 xmm14,GemmU8X8KernelFrame.SavedXmm14
        save_xmm128 xmm15,GemmU8X8Ke...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,GemmU8X8KernelFrame.SavedXmm14
        save_xmm128 xmm15,GemmU8X8KernelFrame.SavedXmm15

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm6`

```
        alloc_stack (GemmU8X8KernelFrame.SavedR13)
        save_xmm128 xmm6,GemmU8X8KernelFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8X8KernelFrame...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,GemmU8X8KernelFrame.SavedXmm6
        save_xmm128 xmm7,GemmU8X8KernelFrame.SavedXmm7
        save_xmm128 xmm8,GemmU8X8KernelF...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,GemmU8X8KernelFrame.SavedXmm7
        save_xmm128 xmm8,GemmU8X8KernelFrame.SavedXmm8
        save_xmm128 xmm9,GemmU8X8KernelF...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,GemmU8X8KernelFrame.SavedXmm8
        save_xmm128 xmm9,GemmU8X8KernelFrame.SavedXmm9
        save_xmm128 xmm10,GemmU8X8Kernel...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `xor`

```

        xor     eax,eax
        jmp     MlasGemmU8X8KernelAvx2
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## Y

### `YMMWORD`

```
        vpbroadcastd ymm2,DWORD PTR [rcx+BroadcastOffset]
        vpmaddubsw ymm3,ymm2,YMMWORD PTR [rdx+VectorOffset]
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm0`

```
;
;   ymm0 - Supplies the first vector loaded from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm1`

```
;
;   ymm1 - Supplies the second vector loaded from matrix B (when ColumnCount
;       is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm10`

```
        EmitIfCountGE RowCount, 4, <vpbroadcastd ymm2,DWORD PTR [rbx+BroadcastOffset]>
        EmitIfCountGE RowCount, 4, <MultiplyAccumulateRowU8S8Av...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm11`

```
;
;   ymm4-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm12`

```
;
;   ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm13`

```
        EmitIfCountGE RowCount, 5, <vpbroadcastd ymm2,DWORD PTR [rbx+r9+BroadcastOffset]>
        EmitIfCountGE RowCount, 5, <MultiplyAccumulateRowU8S...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm14`

```
        EmitIfCountGE RowCount, 6, <vpbroadcastd ymm2,DWORD PTR [rbx+r9*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 6, <MultiplyAccumulateRowU...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm15`

```
;
;   ymm4-ymm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm2`

```
;
;   ymm2 - Supplies the broadcast value loaded from matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm3`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm4`

```
;
;   ymm4-ymm11 - Supplies the block accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm5`

```
        vpmaddwd ymm2,ymm2,ymm12
        vpaddd  ymm5,ymm5,ymm2
ELSE
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm6`

```
        EmitIfCountGE RowCount, 2, <vpbroadcastd ymm2,DWORD PTR [rcx+r9+BroadcastOffset]>
        EmitIfCountGE RowCount, 2, <MultiplyAccumulateRowU8S...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm7`

```
        EmitIfCountGE RowCount, 2, <vpbroadcastd ymm2,DWORD PTR [rcx+r9+BroadcastOffset]>
        EmitIfCountGE RowCount, 2, <MultiplyAccumulateRowU8S...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm8`

```
        EmitIfCountGE RowCount, 3, <vpbroadcastd ymm2,DWORD PTR [rcx+r9*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 3, <MultiplyAccumulateRowU...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ymm9`

```
        EmitIfCountGE RowCount, 3, <vpbroadcastd ymm2,DWORD PTR [rcx+r9*2+BroadcastOffset]>
        EmitIfCountGE RowCount, 3, <MultiplyAccumulateRowU...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


## Z

### `ZeroMode`

```
        ZeroPointB QWORD ?
        ZeroMode QWORD ?

```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `ZeroPointB`

```
        ColumnSumBuffer QWORD ?
        ZeroPointB QWORD ?
        ZeroMode QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)

### `zero`

```
;
;   r13 - Optionally supplies the address of the matrix B zero point buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
