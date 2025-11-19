# Keywords Index: QgemmU8X8KernelAvx512Core.asm

**Source:** `third_party/mlas/lib/amd64/QgemmU8X8KernelAvx512Core.asm`
**Total Keywords:** 391

---


## A

### `AND`

```

IF (RowCount EQ 1) OR ((RowCount AND 1) EQ 0)
        sub     rsi,4*4
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `AVX512`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `AccumReg`

```
;
;   AccumReg - Supplies the register to accumulate into.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `AccumulatorsInitialized`

```
        LOCAL   SkipScaleByZeroPointB
        LOCAL   AccumulatorsInitialized
        LOCAL   ProduceWithU8S8Avx512Core
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `AddressOperand`

```
;
;   AddressOperand - Supplies the address operand.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `AssembleAvx512Vnni`

```
INCLUDE mlasi.inc
INCLUDE AssembleAvx512Vnni.inc
        .list
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Avx512Core`

```
;
;   QgemmU8X8KernelAvx512Core.asm
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Avx512Vnni`

```
INCLUDE mlasi.inc
INCLUDE AssembleAvx512Vnni.inc
        .list
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `above`

```
ProcessRemainingBlocks:
        add     rsi,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `accumulate`

```
;
;   AccumReg - Supplies the register to accumulate into.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `accumulated`

```
;       scaled by the per-column zero point offsets of matrix B. These values are
;       accumulated into every row of matrix C.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `accumulator`

```
;
;   This macro generates code to multiply and accumulator a single cell of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `accumulators`

```
;
;   zmm14-zmm31 - Supplies the block accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `actual`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `add`

```
;
;   AddressOperand - Supplies the address operand.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `add_immed`

```
ENDIF
        add_immed r12,ColumnCount*4         ; advance ColumnSumBuffer by N columns
ELSE
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `address`

```
;
;   AddressOperand - Supplies the address operand.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `advance`

```
        ComputeBlock U8S8, Isa, ColumnCount, RowCount, 3*64, 12
        add     rcx,4*4                     ; advance matrix A by 1 quad
IF RowCount G...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `advancing`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `all`

```
;
;   ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
;       B, else nullptr if the matrix B is using per-tensor quantiz...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `alloc_stack`

```
        push_reg r14
        alloc_stack (GemmU8X8KernelFrame.SavedR14)
        save_xmm128 xmm13,GemmU8X8KernelFrame.SavedXmm13
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `and`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `are`

```
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
;       scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `asm`

```
;
;   QgemmU8X8KernelAvx512Core.asm
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## B

### `BCST`

```
ENDIF
        EmitIfCount2GE RowCount, 1, ColumnCount, 16, <vpmulld zmm14,zmm3,DWORD BCST [r11]>
        EmitIfCount2GE RowCount, 1, ColumnCount, 32, ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `BYTE`

```
        shl     r9,2                        ; convert to row length
        movzx   r10,BYTE PTR GemmU8X8KernelFrame.ZeroMode[rsp]
        mov     r11...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `BroadcastOffset`

```
;
;   BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `been`

```
;
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `between`

```
;
;   r14 - Supplies the stride in bytes of between packed blocks of matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `bit`

```
;
;   zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `block`

```
;   This macro generates code to multiply and accumulator a single cell of the
;   output block.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `blocks`

```
;
;   r14 - Supplies the stride in bytes of between packed blocks of matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `broadcasted`

```
;
;   zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `buffer`

```
;
;   r11 - Supplies the address of the row sum buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `byte`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `bytes`

```
;
;   r9 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## C

### `ColumnCount`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ColumnSumBuffer`

```
        RowSumBuffer QWORD ?
        ColumnSumBuffer QWORD ?
        ZeroPointB QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ComputeBlock`

```

ComputeBlock MACRO Type, Isa, ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ComputeBlockBy1Loop`

```
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
        LOCAL   ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ComputeBlockBy4Loop`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopExit`

```
        LOCAL   ComputeBlockBy1Loop
        LOCAL   ComputeBlockLoopExit

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopU8S8`

```

ComputeBlockLoopU8S8 MACRO Isa, ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ComputeBlockLoopU8U8`

```

ComputeBlockLoopU8U8 MACRO Isa, ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `CountM`

```
        PreviousP4Home QWORD ?
        CountM QWORD ?
        CountN QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `CountN`

```
        CountM QWORD ?
        CountN QWORD ?
        ldc QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `can`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `cell`

```
;
;   This macro generates code to multiply and accumulator a single cell of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `cmovg`

```
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        cmovg   r14,rsi                     ; select matrix B packed stride

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `cmp`

```
ENDIF
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        je      ProduceWithU8S8Avx512Core
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `code`

```
;
;   This macro generates code to load packed data from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `codes`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `column`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `columns`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `compute`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `convert`

```
        mov     rax,GemmU8X8KernelFrame.ldc[rsp]
        shl     rax,2                       ; convert ldc to bytes
        shl     r9,2              ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `core`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `correct`

```
ProcessRemainingBlocks:
        add     rsi,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## D

### `DWORD`

```
ENDIF
        EmitIfCountGE RowCount, 1, <vpbroadcastd zmm3,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCount2GE RowCount, 1, ColumnCount, 48, <Mul...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `data`

```
;
;   This macro generates code to load packed data from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `dec`

```
        add     rdx,4*64                    ; advance matrix B
        sub     rsi,4*4                     ; decrement quads remaining
        jae    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `decrement`

```
        add     rdx,4*64                    ; advance matrix B
        sub     rsi,4*4                     ; decrement quads remaining
        jae    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `depends`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `dimension`

```
;
;   ldc - Supplies the first dimension of matrix C.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `discriminate`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## E

### `ELSE`

```
        LoadPackedMatrixB&Type& zmm2,[rdx+r14*2+VectorOffset]
ELSEIF ColumnCount GE 32
        LoadPackedMatrixB&Type& zmm1,[rdx+VectorOffset]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ELSEIF`

```
        LoadPackedMatrixB&Type& zmm2,[rdx+r14*2+VectorOffset]
ELSEIF ColumnCount GE 32
        LoadPackedMatrixB&Type& zmm1,[rdx+VectorOffset]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `END`

```

GemmU8X8KernelFrame ENDS

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ENDIF`

```
        LoadPackedMatrixB&Type& zmm2,[rdx+VectorOffset]
ENDIF
        EmitIfCountGE RowCount, 1, <vpbroadcastd zmm3,DWORD PTR [rcx+BroadcastOffset]>
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ENDS`

```

GemmU8X8KernelFrame ENDS

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `EmitIfCount2GE`

```
        EmitIfCountGE RowCount, 1, <vpbroadcastd zmm3,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCount2GE RowCount, 1, ColumnCount, 48, <MultiplyA...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `EmitIfCountGE`

```
ENDIF
        EmitIfCountGE RowCount, 1, <vpbroadcastd zmm3,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCount2GE RowCount, 1, ColumnCount, 48, <Mul...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ExitKernel`

```
        mov     eax,RowCount
        jmp     ExitKernel

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ExitProduceOutputBlock`

```
        LOCAL   ProduceWithU8U8Avx512Core
        LOCAL   ExitProduceOutputBlock

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `each`

```
;
;   This macro generates code to multiply and accumulate each row of the output
;   block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `eax`

```
        jnz     ProcessRemainingCountN
        mov     eax,RowCount
        jmp     ExitKernel
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ebp`

```
        jae     Output16xNBlockWithMask
        lea     ecx,[ebp+16]                ; correct for over-subtract above
        mov     esi,1
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ecx`

```
        jae     Output16xNBlockWithMask
        lea     ecx,[ebp+16]                ; correct for over-subtract above
        mov     esi,1
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `elements`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `else`

```
;   ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
;       B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `esi`

```
        lea     ecx,[ebp+16]                ; correct for over-subtract above
        mov     esi,1
        shl     esi,cl
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `every`

```
;       scaled by the per-column zero point offsets of matrix B. These values are
;       accumulated into every row of matrix C.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `execute`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## F

### `false`

```
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `fetch`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `first`

```
;
;   Mult1Reg - Supplies the first multiplication operand register.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `fixed`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `flag`

```
;
;   r10b - Supplies the zero mode flag.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `frame`

```
;
; Stack frame layout for the U8X8 kernel.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `from`

```
;
;   This macro generates code to load packed data from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## G

### `GemmU8X8KernelFrame`

```

GemmU8X8KernelFrame STRUCT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `generate`

```
;
;   This macro generates code to load packed data from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `generates`

```
;
;   This macro generates code to load packed data from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## H

### `handled`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `has`

```
;
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `have`

```
;
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvx512Vnni.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Initialize`

```
        LOCAL   SkipScaleByZeroPointB
        LOCAL   AccumulatorsInitialized
        LOCAL   ProduceWithU8S8Avx512Core
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Iterate`

```
;
; Iterate over the length of a matrix A row to produce the output accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvx512Vnni.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `initialized`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `inner`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `instruction`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `integer`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `intermediate`

```
;
;   zmm4 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `into`

```
;
;   VecReg - Supplies the register to load the data into.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `invocation`

```
;       matrix A and matrix C. The actual number of rows handled for this
;       invocation depends on the kernel implementation.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `iterate`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## J

### `jae`

```
        sub     rsi,4*4                     ; decrement quads remaining
        jae     ComputeBlockBy4Loop

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `jbe`

```
        cmp     rbp,16
        jbe     ProcessRemainingCountN

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `jmp`

```
        EmitIfCount2GE RowCount, 6, ColumnCount, 48, <vpaddd zmm31,zmm2,zmm31>
        jmp     AccumulatorsInitialized

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `jnz`

```
        sub     rsi,4                       ; decrement quads remaining
        jnz     ComputeBlockBy1Loop

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `kmovw`

```
        dec     esi
        kmovw   k1,esi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no m...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasGemmU8S8KernelAvx512Vnni, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasGemmU8S8KernelAvx512Vnni, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `LOCAL`

```

        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `LoadPackedMatrixB`

```

LoadPackedMatrixBU8S8 MACRO VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `LoadPackedMatrixBU8S8`

```

LoadPackedMatrixBU8S8 MACRO VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `LoadPackedMatrixBU8U8`

```

LoadPackedMatrixBU8U8 MACRO VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `layout`

```
;
; Stack frame layout for the U8X8 kernel.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ldc`

```
        CountN QWORD ?
        ldc QWORD ?
        RowSumBuffer QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `lea`

```
IF RowCount GT 3
        lea     rbx,[r9*2+r9]
        add     rbx,rcx                     ; compute matrix A plus 3 rows
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `length`

```
;
;   r9 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `load`

```
;
;   This macro generates code to load packed data from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `logic`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## M

### `MACRO`

```

LoadPackedMatrixBU8S8 MACRO VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MlasGemmU8S8KernelAvx512Core`

```

        LEAF_ENTRY MlasGemmU8S8KernelAvx512Core, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MlasGemmU8S8KernelAvx512Vnni`

```

        LEAF_ENTRY MlasGemmU8S8KernelAvx512Vnni, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MlasGemmU8U8KernelAvx512Core`

```

        LEAF_ENTRY MlasGemmU8U8KernelAvx512Core, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MlasGemmU8X8CopyPackAAvx2`

```
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MlasGemmU8X8CopyPackBAvx2`

```
;   B (rdx) - Supplies the address of matrix B. The matrix data has been packed
;       using MlasGemmU8X8CopyPackBAvx2.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MlasGemmU8X8KernelAvx512Core`

```
        mov     eax,-1
        jmp     MlasGemmU8X8KernelAvx512Core

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Mult1Reg`

```
;
;   Mult1Reg - Supplies the first multiplication operand register.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Mult2Reg`

```
;
;   Mult2Reg - Supplies the second multiplication operand register.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MultiplyAccumulateCell`

```

MultiplyAccumulateCellU8S8Avx512Core MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MultiplyAccumulateCellU8S8Avx512Core`

```

MultiplyAccumulateCellU8S8Avx512Core MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MultiplyAccumulateCellU8S8Avx512Vnni`

```

MultiplyAccumulateCellU8S8Avx512Vnni MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `MultiplyAccumulateCellU8U8Avx512Core`

```

MultiplyAccumulateCellU8U8Avx512Core MACRO AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `macro`

```
;
;   This macro generates code to load packed data from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `mask`

```
        dec     esi
        kmovw   k1,esi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no m...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `matrices`

```
;
; Process CountM rows of the matrices.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `maximum`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvx512Vnni.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `mode`

```
;
;   r10b - Supplies the zero mode flag.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `more`

```
        kmovw   k1,esi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no more columns remainin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `mov`

```

        vmovdqu32 VecReg,ZMMWORD PTR AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `movaps`

```
        vzeroupper
        movaps  xmm13,GemmU8X8KernelFrame.SavedXmm13[rsp]
        movaps  xmm14,GemmU8X8KernelFrame.SavedXmm14[rsp]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `movzx`

```

        vpmovzxbw VecReg,YMMWORD PTR AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `multiple`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `multiplication`

```
;
;   Mult1Reg - Supplies the first multiplication operand register.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `multiplied`

```
;
;   ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
;       by the zero point offset of matrix A. These values are accumu...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `must`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasGemmU8X8KernelAvx512Core, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemmU8X8KernelAvx512Core, _TEXT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `neg`

```
        kmovw   k1,esi                      ; update mask to write all columns
        neg     esi
        vpbroadcastw zmm13,esi              ; gener...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `nullptr`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `number`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## O

### `OWORD`

```

        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Optionally`

```
;
;   ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
;       B, else nullptr if the matrix B is using per-tensor quantiz...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Otherwise`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Output16xNBlock`

```
        LOCAL   SkipAccumulateOutput32xNBlock
        LOCAL   Output16xNBlock
        LOCAL   Output16xNBlockWithMask
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Output16xNBlockWithMask`

```
        LOCAL   Output16xNBlock
        LOCAL   Output16xNBlockWithMask
        LOCAL   SkipAccumulateOutput16xNBlockWithMask
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Output32xNBlock`

```
        LOCAL   ProcessNextColumnLoop32xN
        LOCAL   Output32xNBlock
        LOCAL   SkipAccumulateOutput32xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `offset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `offsets`

```
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
;       scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `operand`

```
;
;   AddressOperand - Supplies the address operand.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `outer`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `output`

```
;   This macro generates code to multiply and accumulator a single cell of the
;   output block.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `over`

```
ProcessRemainingBlocks:
        add     rsi,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## P

### `PTR`

```

        vmovdqu32 VecReg,ZMMWORD PTR AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `PackedCountK`

```
;
;   PackedCountK (r9) - Supplies the number of packed columns from matrix A and
;       the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountM QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Process`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessCountM`

```

ProcessCountM MACRO RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessCountM1`

```

ProcessCountM1:
        ProcessCountM 1
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessCountM2`

```
        cmp     rbx,1
        ja      ProcessCountM2

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessCountM3`

```
        ja      ProcessCountM4
        je      ProcessCountM3
        cmp     rbx,1
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessCountM4`

```
        cmp     rbx,3
        ja      ProcessCountM4
        je      ProcessCountM3
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessCountM5`

```
        ja      ProcessCountM6
        je      ProcessCountM5
        cmp     rbx,3
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessCountM6`

```
        cmp     rbx,5
        ja      ProcessCountM6
        je      ProcessCountM5
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessNextColumnLoop32xN`

```

        LOCAL   ProcessNextColumnLoop32xN
        LOCAL   Output32xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessNextColumnLoop48xN`

```
        LOCAL   ProcessRemainingCountN
        LOCAL   ProcessNextColumnLoop48xN
        LOCAL   SkipAccumulateOutput48xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessRemainingBlocks`

```
        LOCAL   ComputeBlockBy4Loop
        LOCAL   ProcessRemainingBlocks
        LOCAL   ComputeBlockBy1Loop
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProcessRemainingCountN`

```
        LOCAL   SkipAccumulateOutput16xNBlockWithMask
        LOCAL   ProcessRemainingCountN
        LOCAL   ProcessNextColumnLoop48xN
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProduceOutputBlock`

```

ProduceOutputBlock MACRO ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProduceWithU8S8Avx512Core`

```
        LOCAL   AccumulatorsInitialized
        LOCAL   ProduceWithU8S8Avx512Core
        LOCAL   ProduceWithU8U8Avx512Core
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ProduceWithU8U8Avx512Core`

```
        LOCAL   ProduceWithU8S8Avx512Core
        LOCAL   ProduceWithU8U8Avx512Core
        LOCAL   ExitProduceOutputBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `packed`

```
;
;   This macro generates code to load packed data from matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `pair`

```
        ComputeBlock U8U8, Isa, ColumnCount, RowCount, 0, 0
        add     rcx,4                       ; advance matrix A by 1 pair
IF RowCount GT 3
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `per`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `plus`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `point`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `pointers`

```
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `points`

```
ENDIF
        test    r13,r13                     ; per column zero points?
        jz      SkipScaleByZeroPointB
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `pop`

```

        pop     r14
        pop     r13
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `pre`

```
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `processed`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `produce`

```
;
;   ColumnCount - Supplies the number of columns to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## Q

### `QGEMM`

```
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `QWORD`

```
        SavedXmm15 OWORD ?
        SavedR14 QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `QgemmU8X8KernelAvx512Core`

```
;
;   QgemmU8X8KernelAvx512Core.asm
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `quad`

```
        ComputeBlock U8S8, Isa, ColumnCount, RowCount, 3*64, 12
        add     rcx,4*4                     ; advance matrix A by 1 quad
IF RowCount G...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `quads`

```
        add     rdx,4*64                    ; advance matrix B
        sub     rsi,4*4                     ; decrement quads remaining
        jae    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `quantization`

```
;   ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
;       B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `quantized`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## R

### `Reduce`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Returns`

```
;
;   Returns the number of rows handled.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `RowSumBuffer`

```
        ldc QWORD ?
        RowSumBuffer QWORD ?
        ColumnSumBuffer QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `r10`

```
;
;   r10b - Supplies the zero mode flag.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `r10b`

```
;
;   r10b - Supplies the zero mode flag.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `r11`

```
;
;   r11 - Supplies the address of the row sum buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `r12`

```
;
;   r12 - Supplies the address of the column sum buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `r13`

```
ENDIF
        test    r13,r13                     ; per column zero points?
        jz      SkipScaleByZeroPointB
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `r14`

```
;
;   r14 - Supplies the stride in bytes of between packed blocks of matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rax`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rbx`

```
;
;   rbx - Supplies the address into the matrix A data plus 3 rows.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address into the matrix A data.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rdi`

```
;
;   rdi - Supplies the address of matrix A.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `register`

```
;
;   VecReg - Supplies the register to load the data into.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `reload`

```

        mov     rsi,r9                      ; reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `remaining`

```

        mov     rsi,r9                      ; reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `results`

```
;
;   zmm4 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `row`

```
;
;   This macro generates code to multiply and accumulate each row of the output
;   block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rows`

```
;
;   RowCount - Supplies the number of rows to produce.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rsi`

```

        mov     rsi,r9                      ; reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `rsp`

```
ENDIF
        cmp     DWORD PTR GemmU8X8KernelFrame.PreviousP1Home[rsp],0
        je      ProduceWithU8S8Avx512Core
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## S

### `STRUCT`

```

GemmU8X8KernelFrame STRUCT

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedR12`

```
        SavedR13 QWORD ?
        SavedR12 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedR13`

```
        SavedR14 QWORD ?
        SavedR13 QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedR14`

```
        SavedXmm15 OWORD ?
        SavedR14 QWORD ?
        SavedR13 QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedRdi`

```
        SavedR12 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedXmm13`

```

        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedXmm14`

```
        SavedXmm13 OWORD ?
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SavedXmm15`

```
        SavedXmm14 OWORD ?
        SavedXmm15 OWORD ?
        SavedR14 QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SkipAccumulateOutput16xNBlockWithMask`

```
        LOCAL   Output16xNBlockWithMask
        LOCAL   SkipAccumulateOutput16xNBlockWithMask
        LOCAL   ProcessRemainingCountN
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SkipAccumulateOutput32xNBlock`

```
        LOCAL   Output32xNBlock
        LOCAL   SkipAccumulateOutput32xNBlock
        LOCAL   Output16xNBlock
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SkipAccumulateOutput48xNBlock`

```
        LOCAL   ProcessNextColumnLoop48xN
        LOCAL   SkipAccumulateOutput48xNBlock

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `SkipScaleByZeroPointB`

```

        LOCAL   SkipScaleByZeroPointB
        LOCAL   AccumulatorsInitialized
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Stack`

```
;
; Stack frame layout for the U8X8 kernel.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Supplies`

```
;
;   VecReg - Supplies the register to load the data into.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `save_xmm128`

```
        alloc_stack (GemmU8X8KernelFrame.SavedR14)
        save_xmm128 xmm13,GemmU8X8KernelFrame.SavedXmm13
        save_xmm128 xmm14,GemmU8X8KernelFr...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `scaled`

```
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `scratch`

```
;
;   zmm4 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `second`

```
;
;   Mult2Reg - Supplies the second multiplication operand register.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `select`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `selector`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `set`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `sharing`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `shl`

```
        mov     esi,1
        shl     esi,cl
        dec     esi
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `sign`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `single`

```
;
;   This macro generates code to multiply and accumulator a single cell of the
;   output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `size`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `stride`

```
;
;   r14 - Supplies the stride in bytes of between packed blocks of matrix B.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `string`

```
;
;   Isa - Supplies the instruction set architecture string.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `sub`

```
IF (RowCount EQ 1) OR ((RowCount AND 1) EQ 0)
        sub     rsi,4*4
        jb      ProcessRemainingBlocks
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `subtract`

```
ProcessRemainingBlocks:
        add     rsi,4*4                     ; correct for over-subtract above
        jz      ComputeBlockLoopExit
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `sum`

```
;
;   r11 - Supplies the address of the row sum buffer.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `sums`

```
;
; Initialize the accumulators with the row and column sums.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `supplies`

```
;
;   ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
;       B, else nullptr if the matrix B is using per-tensor quantiz...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `switching`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## T

### `The`

```
;
;   A (rcx) - Supplies the address of matrix A. The matrix data has been packed
;       using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `These`

```
;
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the quantized integer matrix/matrix
;   multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Type`

```
;
;   Type - Supplies the type of kernel to generate (U8S8 or U8U8).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `tensor`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `test`

```
ENDIF
        test    r13,r13                     ; per column zero points?
        jz      SkipScaleByZeroPointB
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `that`

```
;
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `these`

```
;       been pre-scaled by the zero point offset of matrix B if the offset is
;       per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `this`

```
;   CountM - Supplies the maximum number of rows that can be processed for
;       matrix A and matrix C. The actual number of rows handled for this
;...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `times`

```
;
;   This macro generates code to execute the block compute macro multiple times
;   and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `true`

```
;
;   ZeroMode - Supplies true if the output matrix must be zero initialized,
;       else false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `type`

```
;
;   Type - Supplies the type of kernel to generate (U8S8 or U8U8).
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `types`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## U

### `U8S8`

```

LoadPackedMatrixBU8S8 MACRO VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `U8U8`

```

LoadPackedMatrixBU8U8 MACRO VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `U8X8`

```
;
;   QgemmU8X8KernelAvx512Core.asm
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `update`

```
        dec     esi
        kmovw   k1,esi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no m...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `using`

```
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate)....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## V

### `VNNI`

```
;
;   This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `VecReg`

```
;
;   VecReg - Supplies the register to load the data into.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `VectorOffset`

```
;
;   VectorOffset - Supplies the byte offset from matrix B to fetch elements.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `VpdpbusdsZmmZmmZmm`

```

        VpdpbusdsZmmZmmZmm AccumReg,Mult1Reg,Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `value`

```
;
;   zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `values`

```
;
;   RowSumBuffer - Supplies the sum of each row from matrix A. These values have
;       been pre-scaled by the zero point offset of matrix B if the...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `various`

```
;
; Reduce code size for the various types of kernels by sharing the outer logic
; and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vector`

```
        neg     esi
        vpbroadcastw zmm13,esi              ; generate 512-bit word vector [0x0001]
        lea     rsi,[r9*8]                  ; ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vmovdqu32`

```

        vmovdqu32 VecReg,ZMMWORD PTR AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vpaddd`

```
        vpmaddwd zmm4,zmm4,zmm13
        vpaddd  AccumReg,AccumReg,zmm4

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vpbroadcastd`

```
ENDIF
        EmitIfCountGE RowCount, 1, <vpbroadcastd zmm3,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCount2GE RowCount, 1, ColumnCount, 48, <Mul...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vpbroadcastw`

```
        neg     esi
        vpbroadcastw zmm13,esi              ; generate 512-bit word vector [0x0001]
        lea     rsi,[r9*8]                  ; ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vpmaddubsw`

```

        vpmaddubsw zmm4,Mult1Reg,Mult2Reg
        vpmaddwd zmm4,zmm4,zmm13
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vpmaddwd`

```
        vpmaddubsw zmm4,Mult1Reg,Mult2Reg
        vpmaddwd zmm4,zmm4,zmm13
        vpaddd  AccumReg,AccumReg,zmm4
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vpmovzxbw`

```

        vpmovzxbw VecReg,YMMWORD PTR AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vpmulld`

```
ENDIF
        EmitIfCount2GE RowCount, 1, ColumnCount, 16, <vpmulld zmm14,zmm3,DWORD BCST [r11]>
        EmitIfCount2GE RowCount, 1, ColumnCount, 32, ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        movaps  xmm13,GemmU8X8KernelFrame.SavedXmm13[rsp]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## W

### `with`

```
;
;   zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `word`

```
;
;   zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `write`

```
        mov     esi,-1
        kmovw   k1,esi                      ; update mask to write all columns
        neg     esi
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `xmm13`

```
        alloc_stack (GemmU8X8KernelFrame.SavedR14)
        save_xmm128 xmm13,GemmU8X8KernelFrame.SavedXmm13
        save_xmm128 xmm14,GemmU8X8KernelFr...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `xmm14`

```
        save_xmm128 xmm13,GemmU8X8KernelFrame.SavedXmm13
        save_xmm128 xmm14,GemmU8X8KernelFrame.SavedXmm14
        save_xmm128 xmm15,GemmU8X8Ke...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `xmm15`

```
        save_xmm128 xmm14,GemmU8X8KernelFrame.SavedXmm14
        save_xmm128 xmm15,GemmU8X8KernelFrame.SavedXmm15

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `xor`

```
        kmovw   k1,esi                      ; update mask for remaining columns
        xor     ebp,ebp                     ; no more columns remainin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## Y

### `YMMWORD`

```

        vpmovzxbw VecReg,YMMWORD PTR AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


## Z

### `ZMMWORD`

```

        vmovdqu32 VecReg,ZMMWORD PTR AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ZeroMode`

```
        ZeroPointB QWORD ?
        ZeroMode QWORD ?

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `ZeroPointB`

```
        ColumnSumBuffer QWORD ?
        ZeroPointB QWORD ?
        ZeroMode QWORD ?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zero`

```
ENDIF
        test    r13,r13                     ; per column zero points?
        jz      SkipScaleByZeroPointB
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm0`

```
IF ColumnCount GE 48
        LoadPackedMatrixB&Type& zmm0,[rdx+VectorOffset]
        LoadPackedMatrixB&Type& zmm1,[rdx+r14+VectorOffset]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm1`

```
;
;   zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm13`

```
;
;   zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm14`

```
;
;   zmm14-zmm31 - Supplies the block accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm15`

```
        EmitIfCount2GE RowCount, 2, ColumnCount, 32, <MultiplyAccumulateCell&Type&&Isa& zmm21,zmm3,zmm1>
        EmitIfCount2GE RowCount, 2, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm16`

```
        EmitIfCount2GE RowCount, 3, ColumnCount, 32, <MultiplyAccumulateCell&Type&&Isa& zmm22,zmm3,zmm1>
        EmitIfCount2GE RowCount, 3, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm17`

```
        EmitIfCount2GE RowCount, 4, ColumnCount, 32, <MultiplyAccumulateCell&Type&&Isa& zmm23,zmm3,zmm1>
        EmitIfCount2GE RowCount, 4, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm18`

```
        EmitIfCount2GE RowCount, 5, ColumnCount, 32, <MultiplyAccumulateCell&Type&&Isa& zmm24,zmm3,zmm1>
        EmitIfCount2GE RowCount, 5, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm19`

```
        EmitIfCount2GE RowCount, 6, ColumnCount, 32, <MultiplyAccumulateCell&Type&&Isa& zmm25,zmm3,zmm1>
        EmitIfCount2GE RowCount, 6, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm2`

```
        LoadPackedMatrixB&Type& zmm1,[rdx+r14+VectorOffset]
        LoadPackedMatrixB&Type& zmm2,[rdx+r14*2+VectorOffset]
ELSEIF ColumnCount GE 32
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm20`

```
        EmitIfCount2GE RowCount, 1, ColumnCount, 48, <MultiplyAccumulateCell&Type&&Isa& zmm26,zmm3,zmm0>
        EmitIfCount2GE RowCount, 1, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm21`

```
        EmitIfCount2GE RowCount, 2, ColumnCount, 48, <MultiplyAccumulateCell&Type&&Isa& zmm27,zmm3,zmm0>
        EmitIfCount2GE RowCount, 2, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm22`

```
        EmitIfCount2GE RowCount, 3, ColumnCount, 48, <MultiplyAccumulateCell&Type&&Isa& zmm28,zmm3,zmm0>
        EmitIfCount2GE RowCount, 3, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm23`

```
        EmitIfCount2GE RowCount, 4, ColumnCount, 48, <MultiplyAccumulateCell&Type&&Isa& zmm29,zmm3,zmm0>
        EmitIfCount2GE RowCount, 4, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm24`

```
        EmitIfCount2GE RowCount, 5, ColumnCount, 48, <MultiplyAccumulateCell&Type&&Isa& zmm30,zmm3,zmm0>
        EmitIfCount2GE RowCount, 5, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm25`

```
        EmitIfCount2GE RowCount, 6, ColumnCount, 48, <MultiplyAccumulateCell&Type&&Isa& zmm31,zmm3,zmm0>
        EmitIfCount2GE RowCount, 6, ColumnCou...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm26`

```
        EmitIfCountGE RowCount, 1, <vpbroadcastd zmm3,DWORD PTR [rcx+BroadcastOffset]>
        EmitIfCount2GE RowCount, 1, ColumnCount, 48, <MultiplyA...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm27`

```
        EmitIfCountGE RowCount, 2, <vpbroadcastd zmm3,DWORD PTR [rcx+r9+BroadcastOffset]>
        EmitIfCount2GE RowCount, 2, ColumnCount, 48, <Multip...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm28`

```
        EmitIfCountGE RowCount, 3, <vpbroadcastd zmm3,DWORD PTR [rcx+r9*2+BroadcastOffset]>
        EmitIfCount2GE RowCount, 3, ColumnCount, 48, <Mult...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm29`

```
        EmitIfCountGE RowCount, 4, <vpbroadcastd zmm3,DWORD PTR [rbx+BroadcastOffset]>
        EmitIfCount2GE RowCount, 4, ColumnCount, 48, <MultiplyA...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm3`

```
;
;   zmm14-zmm31 - Supplies the block accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm30`

```
        EmitIfCountGE RowCount, 5, <vpbroadcastd zmm3,DWORD PTR [rbx+r9+BroadcastOffset]>
        EmitIfCount2GE RowCount, 5, ColumnCount, 48, <Multip...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm31`

```
;
;   zmm14-zmm31 - Supplies the block accumulators.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm4`

```
;
;   zmm4 - Supplies a scratch register for intermediate results.
;
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)

### `zmm5`

```
IF ColumnCount GE 48
        vmovdqu32 zmm5,ZMMWORD PTR [r13]
        vmovdqu32 zmm4,ZMMWORD PTR [r13+64]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
