# Keywords Index: QgemmU8X8KernelAvx512Core.S

**Source:** `third_party/mlas/lib/x86_64/QgemmU8X8KernelAvx512Core.S`
**Total Keywords:** 364

---


## A

### `AVX512`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `AccumReg`

```

    AccumReg - Supplies the register to accumulate into.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `AddressOperand`

```

    AddressOperand - Supplies the address operand.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `AssembleAvx512Vnni`

```
#include "asmmacro.h"
#include "AssembleAvx512Vnni.h"

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Avx512Core`

```

    QgemmU8X8KernelAvx512Core.s

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Avx512Vnni`

```
#include "asmmacro.h"
#include "AssembleAvx512Vnni.h"

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `above`

```
.LProcessRemainingBlocks\@:
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `accumulate`

```

    AccumReg - Supplies the register to accumulate into.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `accumulated`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `accumulator`

```

    This macro generates code to multiply and accumulator a single cell of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `accumulators`

```

    zmm14-zmm31 - Supplies the block accumulators.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `actual`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `add`

```

    AddressOperand - Supplies the address operand.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `add_immed`

```
.endif
        add_immed r12,\ColumnCount\()*4     # advance ColumnSumBuffer by N columns
.else
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `address`

```

    AddressOperand - Supplies the address operand.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `advance`

```
        ComputeBlock U8S8, \Isa\(), \ColumnCount\(), \RowCount\(), 3*64, 12
        add     rdi,4*4                     # advance matrix A by 1 quad
....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `all`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `and`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `are`

```
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "AssembleAvx512Vnni.h"
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## B

### `BYTE`

```
        shl     rcx,2                       # convert to row length
        movzx   r10,BYTE PTR .LGemmU8X8KernelFrame_ZeroMode[rsp]
        mov     r...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `been`

```

    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `between`

```

    r14 - Supplies the stride in bytes of between packed blocks of matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `bit`

```

    zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `block`

```
    This macro generates code to multiply and accumulator a single cell of the
    output block.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `blocks`

```

    r14 - Supplies the stride in bytes of between packed blocks of matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `broadcasted`

```

    zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `buffer`

```

    r11 - Supplies the address of the row sum buffer.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `bytes`

```

    rcx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## C

### `C_UNDERSCORE`

```
        mov     eax,1
        jmp     C_UNDERSCORE(MlasGemmU8X8KernelAvx512Core)

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ColumnCount`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ColumnSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 56
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 64
        .equ    .LGemmU8X8KernelFrame...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ComputeBlock`

```

        .macro ComputeBlock Type, Isa, ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ComputeBlockLoopU8S8`

```

        .macro ComputeBlockLoopU8S8 Isa, ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ComputeBlockLoopU8U8`

```

        .macro ComputeBlockLoopU8U8 Isa, ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `CountM`

```

        .macro ProcessCountM RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `CountN`

```
        cmp     r9,16
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `can`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `cell`

```

    This macro generates code to multiply and accumulator a single cell of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `cmovg`

```
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        cmovg   r14,rbp                     # select matrix B packed stride

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `cmp`

```
.endif
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        je      .LProduceWithU8S8Avx512Core\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `code`

```

    This macro generates code to load packed data from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `codes`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `column`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `columns`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `convert`

```
        mov     rax,.LGemmU8X8KernelFrame_ldc[rsp]
        shl     rax,2                       # convert ldc to bytes
        shl     rcx,2           ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `core`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `correct`

```
.LProcessRemainingBlocks\@:
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## D

### `DWORD`

```
.endif
        EmitIfCountGE \RowCount\(), 1, "vpbroadcastd zmm3,DWORD PTR [rdi+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 1, \ColumnC...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `data`

```

    This macro generates code to load packed data from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `dec`

```
        add     rsi,4*64                    # advance matrix B
        sub     rbp,4*4                     # decrement quads remaining
        jae    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `decrement`

```
        add     rsi,4*64                    # advance matrix B
        sub     rbp,4*4                     # decrement quads remaining
        jae    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `dimension`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `discriminate`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## E

### `EmitIfCount2GE`

```
        EmitIfCountGE \RowCount\(), 1, "vpbroadcastd zmm3,DWORD PTR [rdi+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 1, \ColumnCount\()...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `EmitIfCountGE`

```
.endif
        EmitIfCountGE \RowCount\(), 1, "vpbroadcastd zmm3,DWORD PTR [rdi+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 1, \ColumnC...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `each`

```

    This macro generates code to multiply and accumulate each row of the output
    block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `eax`

```
        jnz     .LProcessRemainingCountN\@
        mov     eax,\RowCount\()
        jmp     .LExitKernel
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ebp`

```
        lea     rcx,[r9+16]                 # correct for over-subtract above
        mov     ebp,1
        shl     ebp,cl
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `else`

```
        LoadPackedMatrixB\Type\() zmm2,"[rsi+r14*2+\VectorOffset\()]"
.elseif \ColumnCount\() >= 32
        LoadPackedMatrixB\Type\() zmm1,"[rsi+\Vect...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `elseif`

```
        LoadPackedMatrixB\Type\() zmm2,"[rsi+r14*2+\VectorOffset\()]"
.elseif \ColumnCount\() >= 32
        LoadPackedMatrixB\Type\() zmm1,"[rsi+\Vect...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `end`

```

        .endm

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `endif`

```
        LoadPackedMatrixB\Type\() zmm2,"[rsi+\VectorOffset\()]"
.endif
        EmitIfCountGE \RowCount\(), 1, "vpbroadcastd zmm3,DWORD PTR [rdi+\Broad...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `equ`

```

        .equ    .LGemmU8X8KernelFrame_type, -8
        .equ    .LGemmU8X8KernelFrame_SavedR14, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `every`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmU8U8KernelAvx512Core

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `first`

```

    Mult1Reg - Supplies the first multiplication operand register.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `flag`

```

    r10b - Supplies the zero mode flag.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `frame`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `from`

```

    This macro generates code to load packed data from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## G

### `generate`

```

    This macro generates code to load packed data from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `generates`

```

    This macro generates code to load packed data from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## H

### `handled`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `has`

```

    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `have`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Initialize`

```
//
// Initialize the accumulators with the row and column sums.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Isa`

```

        .macro ComputeBlock Type, Isa, ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Iterate`

```
//
// Iterate over the length of a matrix A row to produce the output accumulators.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `implementation`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "AssembleAvx512Vnni.h"
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `instruction`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `instructions`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `intermediate`

```

    zmm4 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `into`

```

    VecReg - Supplies the register to load the data into.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `iterate`

```

    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## J

### `jae`

```
        sub     rbp,4*4                     # decrement quads remaining
        jae     .LComputeBlockBy4Loop\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `jbe`

```
        cmp     r9,16
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `jmp`

```
        EmitIfCount2GE \RowCount\(), 6, \ColumnCount\(), 48, "vpaddd zmm31,zmm2,zmm31"
        jmp     .LAccumulatorsInitialized\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `jnz`

```
        sub     rbp,4                       # decrement quads remaining
        jnz     .LComputeBlockBy1Loop\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `kmovw`

```
        dec     ebp
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no m...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## L

### `LAccumulatorsInitialized`

```
        EmitIfCount2GE \RowCount\(), 6, \ColumnCount\(), 48, "vpaddd zmm31,zmm2,zmm31"
        jmp     .LAccumulatorsInitialized\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LComputeBlockBy1Loop`

```

.LComputeBlockBy1Loop\@:
        ComputeBlock U8S8, \Isa\(), \ColumnCount\(), \RowCount\(), 0, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LComputeBlockBy4Loop`

```

.LComputeBlockBy4Loop\@:
        ComputeBlock U8S8, \Isa\(), \ColumnCount\(), \RowCount\(), 0*64, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LComputeBlockLoopExit`

```
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
.endif
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LExitKernel`

```
        mov     eax,\RowCount\()
        jmp     .LExitKernel

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LExitProduceOutputBlock`

```
        ComputeBlockLoopU8S8 Avx512Vnni, \ColumnCount\(), \RowCount\()
        jmp     .LExitProduceOutputBlock\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_ColumnSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 56
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 64
        .equ    .LGemmU8X8KernelFrame...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_ReturnAddress`

```
        .equ    .LGemmU8X8KernelFrame_SavedRbp, 32
        .equ    .LGemmU8X8KernelFrame_ReturnAddress, 40
        .equ    .LGemmU8X8KernelFrame_ldc, ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_RowSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_ldc, 48
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 56
        .equ    .LGemmU8X8KernelFrame_ColumnSumBu...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_SavedR12`

```
        .equ    .LGemmU8X8KernelFrame_SavedR13, 8
        .equ    .LGemmU8X8KernelFrame_SavedR12, 16
        .equ    .LGemmU8X8KernelFrame_SavedRbx, 2...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_SavedR13`

```
        .equ    .LGemmU8X8KernelFrame_SavedR14, 0
        .equ    .LGemmU8X8KernelFrame_SavedR13, 8
        .equ    .LGemmU8X8KernelFrame_SavedR12, 16
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_SavedR14`

```
        .equ    .LGemmU8X8KernelFrame_type, -8
        .equ    .LGemmU8X8KernelFrame_SavedR14, 0
        .equ    .LGemmU8X8KernelFrame_SavedR13, 8
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_SavedRbp`

```
        .equ    .LGemmU8X8KernelFrame_SavedRbx, 24
        .equ    .LGemmU8X8KernelFrame_SavedRbp, 32
        .equ    .LGemmU8X8KernelFrame_ReturnAddr...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_SavedRbx`

```
        .equ    .LGemmU8X8KernelFrame_SavedR12, 16
        .equ    .LGemmU8X8KernelFrame_SavedRbx, 24
        .equ    .LGemmU8X8KernelFrame_SavedRbp, ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_ZeroMode`

```
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 72
        .equ    .LGemmU8X8KernelFrame_ZeroMode, 80

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_ZeroPointB`

```
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 64
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 72
        .equ    .LGemmU8X8KernelFrame_Z...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_ldc`

```
        .equ    .LGemmU8X8KernelFrame_ReturnAddress, 40
        .equ    .LGemmU8X8KernelFrame_ldc, 48
        .equ    .LGemmU8X8KernelFrame_RowSumBuff...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LGemmU8X8KernelFrame_type`

```

        .equ    .LGemmU8X8KernelFrame_type, -8
        .equ    .LGemmU8X8KernelFrame_SavedR14, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LOutput16xNBlock`

```

.LOutput16xNBlock\@:
        sub     r9,16
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LOutput16xNBlockWithMask`

```
        sub     r9,16
        jae     .LOutput16xNBlockWithMask\@
        lea     rcx,[r9+16]                 # correct for over-subtract above
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LOutput32xNBlock`

```

.LOutput32xNBlock\@:
        test    r10b,r10b                   # ZeroMode?
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessCountM1`

```
        cmp     r8,1
        je      .LProcessCountM1

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessCountM2`

```

.LProcessCountM2:
        ProcessCountM 2
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessCountM3`

```
        ja      .LProcessCountM4
        je      .LProcessCountM3
        cmp     r8,1
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessCountM4`

```
        cmp     r8,3
        ja      .LProcessCountM4
        je      .LProcessCountM3
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessCountM5`

```
        ja      .LProcessCountM6
        je      .LProcessCountM5
        cmp     r8,3
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessCountM6`

```
        cmp     r8,5
        ja      .LProcessCountM6
        je      .LProcessCountM5
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessNextColumnLoop32xN`

```

.LProcessNextColumnLoop32xN\@:
        ProduceOutputBlock 32, \RowCount\()
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessNextColumnLoop48xN`

```
        cmp     r9,32
        ja      .LProcessNextColumnLoop48xN\@
        cmp     r9,16
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessRemainingBlocks`

```
        sub     rbp,4*4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProcessRemainingCountN`

```
        cmp     r9,16
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProduceWithU8S8Avx512Core`

```
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        je      .LProduceWithU8S8Avx512Core\@
        jg      .LProduceWithU8U8Avx512Core\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LProduceWithU8U8Avx512Core`

```
        je      .LProduceWithU8S8Avx512Core\@
        jg      .LProduceWithU8U8Avx512Core\@
        ComputeBlockLoopU8S8 Avx512Vnni, \ColumnCount\(), ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LSkipAccumulateOutput16xNBlockWithMask`

```
        test    r10b,r10b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput16xNBlockWithMask\@
        EmitIfCountGE \RowCount\(), ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LSkipAccumulateOutput32xNBlock`

```
        test    r10b,r10b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput32xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vpad...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LSkipAccumulateOutput48xNBlock`

```
        test    r10b,r10b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput48xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vpad...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LSkipScaleByZeroPointB`

```
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
.if \ColumnCount\() >= 32
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LoadPackedMatrixB`

```

        .macro LoadPackedMatrixBU8S8 VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LoadPackedMatrixBU8S8`

```

        .macro LoadPackedMatrixBU8S8 VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `LoadPackedMatrixBU8U8`

```

        .macro LoadPackedMatrixBU8U8 VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `layout`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ldc`

```
        .equ    .LGemmU8X8KernelFrame_ReturnAddress, 40
        .equ    .LGemmU8X8KernelFrame_ldc, 48
        .equ    .LGemmU8X8KernelFrame_RowSumBuff...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `lea`

```
.if \RowCount\() > 3
        lea     r8,[rcx*2+rcx]
        add     r8,rdi                      # compute matrix A plus 3 rows
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `length`

```

    rcx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `load`

```

    This macro generates code to load packed data from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `logic`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MlasGemmU8S8KernelAvx512Core`

```

        FUNCTION_ENTRY MlasGemmU8S8KernelAvx512Core

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MlasGemmU8S8KernelAvx512Vnni`

```

        FUNCTION_ENTRY MlasGemmU8S8KernelAvx512Vnni

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MlasGemmU8U8KernelAvx512Core`

```

        FUNCTION_ENTRY MlasGemmU8U8KernelAvx512Core

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MlasGemmU8X8CopyPackAAvx2`

```
    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MlasGemmU8X8CopyPackBAvx2`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmU8X8CopyPackBAvx2.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MlasGemmU8X8KernelAvx512Core`

```
        mov     eax,1
        jmp     C_UNDERSCORE(MlasGemmU8X8KernelAvx512Core)

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Mult1Reg`

```

    Mult1Reg - Supplies the first multiplication operand register.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Mult2Reg`

```

    Mult2Reg - Supplies the second multiplication operand register.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MultiplyAccumulateCell`

```

        .macro MultiplyAccumulateCellU8S8Avx512Core AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MultiplyAccumulateCellU8S8Avx512Core`

```

        .macro MultiplyAccumulateCellU8S8Avx512Core AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MultiplyAccumulateCellU8S8Avx512Vnni`

```

        .macro MultiplyAccumulateCellU8S8Avx512Vnni AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `MultiplyAccumulateCellU8U8Avx512Core`

```

        .macro MultiplyAccumulateCellU8U8Avx512Core AccumReg, Mult1Reg, Mult2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "AssembleAvx512Vnni.h"
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `mask`

```
        dec     ebp
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no m...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `matrices`

```
//
// Process CountM rows of the matrices.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `maximum`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `mode`

```

    r10b - Supplies the zero mode flag.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `more`

```
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no more columns remainin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `mov`

```

        vmovdqu32 \VecReg\(),ZMMWORD PTR \AddressOperand\()

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `movzx`

```

        vpmovzxbw \VecReg\(),YMMWORD PTR \AddressOperand\()

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `multiplication`

```

    Mult1Reg - Supplies the first multiplication operand register.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `multiplied`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `must`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `neg`

```
        kmovw   k1,ebp                      # update mask to write all columns
        neg     ebp
        vpbroadcastw zmm13,ebp              # gener...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `nullptr`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `number`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## O

### `Optionally`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Otherwise`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `offsets`

```
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `operand`

```

    AddressOperand - Supplies the address operand.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `outer`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `output`

```
    This macro generates code to multiply and accumulator a single cell of the
    output block.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `over`

```
.LProcessRemainingBlocks\@:
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## P

### `PTR`

```

        vmovdqu32 \VecReg\(),ZMMWORD PTR \AddressOperand\()

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `PackedCountK`

```

    PackedCountK (rcx) - Supplies the number of packed columns from matrix A and
        the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Process`

```
        sub     rbp,4*4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ProcessCountM`

```

        .macro ProcessCountM RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ProduceOutputBlock`

```

        .macro ProduceOutputBlock ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `packed`

```

    This macro generates code to load packed data from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `pair`

```
        ComputeBlock U8U8, \Isa\(), \ColumnCount\(), \RowCount\(), 0, 0
        add     rdi,4                       # advance matrix A by 1 pair
.if \...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `per`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `plus`

```

    r8 - Supplies the address into the matrix A data plus 3 rows.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `point`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `points`

```
.endif
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `pop`

```

        pop     r14
        pop     r13
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `pre`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `processed`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `produce`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `QgemmU8X8KernelAvx512Core`

```

    QgemmU8X8KernelAvx512Core.s

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `quad`

```
        ComputeBlock U8S8, \Isa\(), \ColumnCount\(), \RowCount\(), 3*64, 12
        add     rdi,4*4                     # advance matrix A by 1 quad
....
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `quads`

```
        add     rsi,4*64                    # advance matrix B
        sub     rbp,4*4                     # decrement quads remaining
        jae    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `quantization`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## R

### `Reduce`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Return`

```
        .equ    .LGemmU8X8KernelFrame_SavedRbp, 32
        .equ    .LGemmU8X8KernelFrame_ReturnAddress, 40
        .equ    .LGemmU8X8KernelFrame_ldc, ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `RowSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_ldc, 48
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 56
        .equ    .LGemmU8X8KernelFrame_ColumnSumBu...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `r10`

```

    r10b - Supplies the zero mode flag.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `r10b`

```

    r10b - Supplies the zero mode flag.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `r11`

```

    r11 - Supplies the address of the row sum buffer.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `r12`

```

    r12 - Supplies the address of the column sum buffer.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `r13`

```
.endif
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `r14`

```

    r14 - Supplies the stride in bytes of between packed blocks of matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rax`

```

    rax - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rbp`

```

        mov     rbp,rcx                     # reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rbx`

```

    rbx - Supplies the address of matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rcx`

```

    rcx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rdi`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rdx`

```
        lea     r8,[rax*2+rax]
        add     r8,rdx                      # compute matrix C plus 3 rows
.endif
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `register`

```

    VecReg - Supplies the register to load the data into.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `reload`

```

        mov     rbp,rcx                     # reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `remaining`

```

        mov     rbp,rcx                     # reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `results`

```

    zmm4 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `row`

```

    This macro generates code to multiply and accumulate each row of the output
    block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rsi`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `rsp`

```
.endif
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        je      .LProduceWithU8S8Avx512Core\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## S

### `Stack`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Supplies`

```

    VecReg - Supplies the register to load the data into.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `scaled`

```
    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `scratch`

```

    zmm4 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `second`

```

    Mult2Reg - Supplies the second multiplication operand register.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `select`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `selector`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `sharing`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `shl`

```
        mov     ebp,1
        shl     ebp,cl
        dec     ebp
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `sign`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `single`

```

    This macro generates code to multiply and accumulator a single cell of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `size`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `stride`

```

    r14 - Supplies the stride in bytes of between packed blocks of matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `string`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `sub`

```
.if  (\RowCount\() == 1) || ((\RowCount\() & 1) == 0)
        sub     rbp,4*4
        jb      .LProcessRemainingBlocks\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `subtract`

```
.LProcessRemainingBlocks\@:
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `sum`

```

    r11 - Supplies the address of the row sum buffer.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `sums`

```
//
// Initialize the accumulators with the row and column sums.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `supplies`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `switching`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## T

### `The`

```

    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `These`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Type`

```

        .macro ComputeBlock Type, Isa, ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `tensor`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `test`

```
.endif
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `that`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `these`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `this`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `times`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `types`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## U

### `U8S8`

```

        .macro LoadPackedMatrixBU8S8 VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `U8U8`

```

        .macro LoadPackedMatrixBU8U8 VecReg, AddressOperand

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `U8X8`

```

    QgemmU8X8KernelAvx512Core.s

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `update`

```
        dec     ebp
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no m...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `uses`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `using`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## V

### `VNNI`

```

    This implementation uses AVX512 core (BW/DQ/VL) and AVX512 VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `VecReg`

```

    VecReg - Supplies the register to load the data into.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `VpdpbusdsZmmZmmZmm`

```

        VpdpbusdsZmmZmmZmm \AccumReg\(),\Mult1Reg\(),\Mult2Reg\()

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `value`

```

    zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `values`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `various`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vector`

```
        neg     ebp
        vpbroadcastw zmm13,ebp              # generate 512-bit word vector [0x0001]
        lea     rbp,[rcx*8]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vmovdqu32`

```

        vmovdqu32 \VecReg\(),ZMMWORD PTR \AddressOperand\()

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vpaddd`

```
        vpmaddwd zmm4,zmm4,zmm13
        vpaddd  \AccumReg\(),\AccumReg\(),zmm4

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vpbroadcastd`

```
.endif
        EmitIfCountGE \RowCount\(), 1, "vpbroadcastd zmm3,DWORD PTR [rdi+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 1, \ColumnC...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vpbroadcastw`

```
        neg     ebp
        vpbroadcastw zmm13,ebp              # generate 512-bit word vector [0x0001]
        lea     rbp,[rcx*8]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vpmaddubsw`

```

        vpmaddubsw zmm4,\Mult1Reg\(),\Mult2Reg\()
        vpmaddwd zmm4,zmm4,zmm13
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vpmaddwd`

```
        vpmaddubsw zmm4,\Mult1Reg\(),\Mult2Reg\()
        vpmaddwd zmm4,zmm4,zmm13
        vpaddd  \AccumReg\(),\AccumReg\(),zmm4
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vpmovzxbw`

```

        vpmovzxbw \VecReg\(),YMMWORD PTR \AddressOperand\()

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vpmulld`

```
.endif
        EmitIfCount2GE \RowCount\(), 1, \ColumnCount\(), 16, "vpmulld zmm14,zmm3,DWORD PTR [r11]{1to16}"
        EmitIfCount2GE \RowCount\(), 1...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `vzeroupper`

```
.LExitKernel:
        vzeroupper

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## W

### `with`

```

    zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `word`

```

    zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `write`

```
        mov     ebp,-1
        kmovw   k1,ebp                      # update mask to write all columns
        neg     ebp
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## X

### `xor`

```
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no more columns remainin...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## Y

### `YMMWORD`

```

        vpmovzxbw \VecReg\(),YMMWORD PTR \AddressOperand\()

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


## Z

### `ZMMWORD`

```

        vmovdqu32 \VecReg\(),ZMMWORD PTR \AddressOperand\()

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ZeroMode`

```
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 72
        .equ    .LGemmU8X8KernelFrame_ZeroMode, 80

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `ZeroPointB`

```
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 64
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 72
        .equ    .LGemmU8X8KernelFrame_Z...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zero`

```
.endif
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm0`

```
.if \ColumnCount\() >= 48
        LoadPackedMatrixB\Type\() zmm0,"[rsi+\VectorOffset\()]"
        LoadPackedMatrixB\Type\() zmm1,"[rsi+r14+\VectorOffs...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm1`

```

    zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm13`

```

    zmm13 - Supplies a 512-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm14`

```

    zmm14-zmm31 - Supplies the block accumulators.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm15`

```
        EmitIfCount2GE \RowCount\(), 2, \ColumnCount\(), 32, "MultiplyAccumulateCell\Type\()\Isa\() zmm21,zmm3,zmm1"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm16`

```
        EmitIfCount2GE \RowCount\(), 3, \ColumnCount\(), 32, "MultiplyAccumulateCell\Type\()\Isa\() zmm22,zmm3,zmm1"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm17`

```
        EmitIfCount2GE \RowCount\(), 4, \ColumnCount\(), 32, "MultiplyAccumulateCell\Type\()\Isa\() zmm23,zmm3,zmm1"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm18`

```
        EmitIfCount2GE \RowCount\(), 5, \ColumnCount\(), 32, "MultiplyAccumulateCell\Type\()\Isa\() zmm24,zmm3,zmm1"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm19`

```
        EmitIfCount2GE \RowCount\(), 6, \ColumnCount\(), 32, "MultiplyAccumulateCell\Type\()\Isa\() zmm25,zmm3,zmm1"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm2`

```
        LoadPackedMatrixB\Type\() zmm1,"[rsi+r14+\VectorOffset\()]"
        LoadPackedMatrixB\Type\() zmm2,"[rsi+r14*2+\VectorOffset\()]"
.elseif \Col...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm20`

```
        EmitIfCount2GE \RowCount\(), 1, \ColumnCount\(), 48, "MultiplyAccumulateCell\Type\()\Isa\() zmm26,zmm3,zmm0"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm21`

```
        EmitIfCount2GE \RowCount\(), 2, \ColumnCount\(), 48, "MultiplyAccumulateCell\Type\()\Isa\() zmm27,zmm3,zmm0"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm22`

```
        EmitIfCount2GE \RowCount\(), 3, \ColumnCount\(), 48, "MultiplyAccumulateCell\Type\()\Isa\() zmm28,zmm3,zmm0"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm23`

```
        EmitIfCount2GE \RowCount\(), 4, \ColumnCount\(), 48, "MultiplyAccumulateCell\Type\()\Isa\() zmm29,zmm3,zmm0"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm24`

```
        EmitIfCount2GE \RowCount\(), 5, \ColumnCount\(), 48, "MultiplyAccumulateCell\Type\()\Isa\() zmm30,zmm3,zmm0"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm25`

```
        EmitIfCount2GE \RowCount\(), 6, \ColumnCount\(), 48, "MultiplyAccumulateCell\Type\()\Isa\() zmm31,zmm3,zmm0"
        EmitIfCount2GE \RowCount\...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm26`

```
        EmitIfCountGE \RowCount\(), 1, "vpbroadcastd zmm3,DWORD PTR [rdi+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 1, \ColumnCount\()...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm27`

```
        EmitIfCountGE \RowCount\(), 2, "vpbroadcastd zmm3,DWORD PTR [rdi+rcx+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 2, \ColumnCoun...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm28`

```
        EmitIfCountGE \RowCount\(), 3, "vpbroadcastd zmm3,DWORD PTR [rdi+rcx*2+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 3, \ColumnCo...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm29`

```
        EmitIfCountGE \RowCount\(), 4, "vpbroadcastd zmm3,DWORD PTR [r8+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 4, \ColumnCount\(),...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm3`

```

    zmm14-zmm31 - Supplies the block accumulators.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm30`

```
        EmitIfCountGE \RowCount\(), 5, "vpbroadcastd zmm3,DWORD PTR [r8+rcx+\BroadcastOffset\()]"
        EmitIfCount2GE \RowCount\(), 5, \ColumnCount...
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm31`

```

    zmm14-zmm31 - Supplies the block accumulators.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm4`

```

    zmm4 - Supplies a scratch register for intermediate results.

```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)

### `zmm5`

```
.if \ColumnCount\() >= 48
        vmovdqu32 zmm5,ZMMWORD PTR [r13]
        vmovdqu32 zmm4,ZMMWORD PTR [r13+64]
```

[↑ Back to docs](QgemmU8X8KernelAvx512Core_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
