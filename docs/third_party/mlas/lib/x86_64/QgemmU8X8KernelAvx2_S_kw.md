# Keywords Index: QgemmU8X8KernelAvx2.S

**Source:** `third_party/mlas/lib/x86_64/QgemmU8X8KernelAvx2.S`
**Total Keywords:** 340

---


## A

### `AVX`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `AVX2`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `AssembleAvxVnni`

```
#include "asmmacro.h"
#include "AssembleAvxVnni.h"

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Avx2`

```

    QgemmU8X8KernelAvx2.s

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `AvxVnni`

```
#include "asmmacro.h"
#include "AssembleAvxVnni.h"

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `above`

```
.LProcessRemainingBlocks\@:
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `accumulate`

```

    This macro generates code to multiply and accumulate each row of the output
    block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `accumulated`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `accumulator`

```

    This macro generates code to multiply and accumulator a single row of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `accumulators`

```

    ymm4-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `actual`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `add`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `address`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `advance`

```
        ComputeBlockU8S8\Isa\() \ColumnCount\(), \RowCount\(), 3*64, 12
        add     rdi,4*4                     # advance matrix A by 4 quads
    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `and`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `are`

```
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"
#include "AssembleAvxVnni.h"
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## B

### `BYTE`

```
        shl     rcx,2                       # convert to row length
        movzx   r10,BYTE PTR .LGemmU8X8KernelFrame_ZeroMode[rsp]
        mov     r...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `been`

```

    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `bit`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `block`

```
    This macro generates code to multiply and accumulator a single row of the
    output block.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `broadcast`

```

    ymm2 - Supplies the broadcast value loaded from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `broadcasted`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `buffer`

```

    r11 - Supplies the address of the row sum buffer.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `bytes`

```

    rcx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## C

### `C_UNDERSCORE`

```
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*4]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ColumnCount`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ColumnSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 48
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 56
        .equ    .LGemmU8X8KernelFrame...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ComputeBlockLoopU8S8`

```

        .macro ComputeBlockLoopU8S8 Isa, ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ComputeBlockLoopU8U8`

```

        .macro ComputeBlockLoopU8U8 Isa, ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ComputeBlockU8S8`

```

        .macro ComputeBlockU8S8Avx2 ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ComputeBlockU8S8Avx2`

```

        .macro ComputeBlockU8S8Avx2 ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ComputeBlockU8S8AvxVnni`

```

        .macro ComputeBlockU8S8AvxVnni ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ComputeBlockU8U8`

```

        .macro ComputeBlockU8U8Avx2 ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ComputeBlockU8U8Avx2`

```

        .macro ComputeBlockU8U8Avx2 ColumnCount, RowCount, VectorOffset, BroadcastOffset

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `CountM`

```

        .macro ProcessCountM RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `CountN`

```
        cmp     r9,8
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `can`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `cmp`

```
.endif
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        jg      .LProduceWithU8U8Avx2\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `code`

```

    This macro generates code to multiply and accumulator a single row of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `codes`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `column`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `columns`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `convert`

```
        mov     rax,.LGemmU8X8KernelFrame_ldc[rsp]
        shl     rax,2                       # convert ldc to bytes
        shl     rcx,2           ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `correct`

```
.LProcessRemainingBlocks\@:
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## D

### `DWORD`

```
.if \RowCount\() == 1
        vpbroadcastd ymm2,DWORD PTR [rdi+\BroadcastOffset\()]
        vpmaddubsw ymm3,ymm2,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `data`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `dimension`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `discriminate`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## E

### `EmitIfCount2GE`

```
.endif
        EmitIfCount2GE \RowCount\(), 1, \ColumnCount\(), 16, "vpmulld ymm4,ymm5,ymm2"
        EmitIfCountGE \RowCount\(), 1, "vpmulld ymm5,ymm5...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `EmitIfCountGE`

```
        vmovdqu ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        EmitIfCountGE \ColumnCount\(), 16, "vmovdqu ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `each`

```

    This macro generates code to multiply and accumulate each row of the output
    block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `eax`

```
.LExitProcessCountM\@:
        mov     eax,\RowCount\()
        jmp     .LExitKernel
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `else`

```
        vpaddd  \Vec2Reg\(),\Vec2Reg\(),ymm2
.else
        vpaddd  \Vec2Reg\(),\Vec2Reg\(),ymm3
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `end`

```
        vpaddd  \Vec2Reg\(),\Vec2Reg\(),ymm3
.endif

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `endif`

```
        vpaddd  \Vec2Reg\(),\Vec2Reg\(),ymm3
.endif

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `equ`

```

        .equ    .LGemmU8X8KernelFrame_type, -8
        .equ    .LGemmU8X8KernelFrame_SavedR13, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `every`

```
        scaled by the per-column zero point offsets of matrix B. These values are
        accumulated into every row of matrix C.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `extra`

```
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        je      .LCheckCountM4OrMore        # U8S8 AVX2 kernel requires extra registers

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasGemmU8S8KernelAvxVnni

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `first`

```

    ymm0 - Supplies the first vector loaded from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `flag`

```

    r10b - Supplies the zero mode flag.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `for`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `frame`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `from`

```

    ymm0 - Supplies the first vector loaded from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## G

### `generate`

```

    This macro generates code to multiply and accumulator a single row of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `generates`

```

    This macro generates code to multiply and accumulator a single row of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## H

### `handled`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `has`

```

    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `have`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `high`

```

    Vec1Reg - Supplies the high block accumulator register (when ColumnCount
        is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Initialize`

```
//
// Initialize the accumulators with the row and column sums.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Isa`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Iterate`

```
//
// Iterate over the length of a matrix A row to produce the output accumulators.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `implementation`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `implements`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `include`

```

#include "asmmacro.h"
#include "AssembleAvxVnni.h"
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `instruction`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `instructions`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `integer`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `into`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `iterate`

```

    r9 - Supplies the number of columns from matrix B and matrix C to iterate
        over.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## J

### `jae`

```
        sub     rbp,4*4
        jae     .LComputeBlockBy4Loop\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `jbe`

```
        cmp     r9,8
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `jmp`

```
        EmitIfCountGE \RowCount\(), 6, "vpaddd ymm15,ymm1,ymm15"
        jmp     .LAccumulatorsInitialized\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `jnz`

```
        sub     rbp,4
        jnz     .LComputeBlockBy1Loop\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `kernels`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## L

### `LAccumulatorsInitialized`

```
        EmitIfCountGE \RowCount\(), 6, "vpaddd ymm15,ymm1,ymm15"
        jmp     .LAccumulatorsInitialized\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LCheckCountM4OrMore`

```
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        je      .LCheckCountM4OrMore        # U8S8 AVX2 kernel requires extra registers

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LCheckCountM6OrMore`

```

.LCheckCountM6OrMore:
        cmp     r8,5
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LComputeBlockBy1Loop`

```

.LComputeBlockBy1Loop\@:
        ComputeBlockU8S8\Isa\() \ColumnCount\(), \RowCount\(), 0, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LComputeBlockBy2Loop`

```

.LComputeBlockBy2Loop\@:
        ComputeBlockU8U8\Isa\() \ColumnCount\(), \RowCount\(), 0, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LComputeBlockBy4Loop`

```

.LComputeBlockBy4Loop\@:
        ComputeBlockU8S8\Isa\() \ColumnCount\(), \RowCount\(), 0*64, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LComputeBlockLoopExit`

```
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
.endif
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LExitKernel`

```
        mov     eax,\RowCount\()
        jmp     .LExitKernel

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LExitProcessCountM`

```

.LExitProcessCountM\@:
        mov     eax,\RowCount\()
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LExitProduceOutputBlock`

```
        ComputeBlockLoopU8S8 Avx2, \ColumnCount\(), \RowCount\()
        jmp     .LExitProduceOutputBlock\@
.endif
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_ColumnSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 48
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 56
        .equ    .LGemmU8X8KernelFrame...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_ReturnAddress`

```
        .equ    .LGemmU8X8KernelFrame_SavedRbp, 24
        .equ    .LGemmU8X8KernelFrame_ReturnAddress, 32
        .equ    .LGemmU8X8KernelFrame_ldc, ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_RowSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_ldc, 40
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 48
        .equ    .LGemmU8X8KernelFrame_ColumnSumBu...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_SavedR12`

```
        .equ    .LGemmU8X8KernelFrame_SavedR13, 0
        .equ    .LGemmU8X8KernelFrame_SavedR12, 8
        .equ    .LGemmU8X8KernelFrame_SavedRbx, 16
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_SavedR13`

```
        .equ    .LGemmU8X8KernelFrame_type, -8
        .equ    .LGemmU8X8KernelFrame_SavedR13, 0
        .equ    .LGemmU8X8KernelFrame_SavedR12, 8
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_SavedRbp`

```
        .equ    .LGemmU8X8KernelFrame_SavedRbx, 16
        .equ    .LGemmU8X8KernelFrame_SavedRbp, 24
        .equ    .LGemmU8X8KernelFrame_ReturnAddr...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_SavedRbx`

```
        .equ    .LGemmU8X8KernelFrame_SavedR12, 8
        .equ    .LGemmU8X8KernelFrame_SavedRbx, 16
        .equ    .LGemmU8X8KernelFrame_SavedRbp, 2...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_ZeroMode`

```
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 64
        .equ    .LGemmU8X8KernelFrame_ZeroMode, 72

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_ZeroPointB`

```
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 56
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 64
        .equ    .LGemmU8X8KernelFrame_Z...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_ldc`

```
        .equ    .LGemmU8X8KernelFrame_ReturnAddress, 32
        .equ    .LGemmU8X8KernelFrame_ldc, 40
        .equ    .LGemmU8X8KernelFrame_RowSumBuff...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LGemmU8X8KernelFrame_type`

```

        .equ    .LGemmU8X8KernelFrame_type, -8
        .equ    .LGemmU8X8KernelFrame_SavedR13, 0
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LOutputMasked16xNBlock`

```
        sub     r9,16
        jb      .LOutputMasked16xNBlock\@
        test    r10b,r10b                   # ZeroMode?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LOutputMasked8xNBlock`

```
        cmp     r9,8
        jb      .LOutputMasked8xNBlock\@
        test    r10b,r10b                   # ZeroMode?
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessCountM1`

```
        cmp     r8,1
        je      .LProcessCountM1

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessCountM2`

```

.LProcessCountM2:
        ProcessCountM 2
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessCountM3`

```
        ja      .LProcessCountM4
        je      .LProcessCountM3
        cmp     r8,1
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessCountM4`

```
        cmp     r8,3
        ja      .LProcessCountM4
        je      .LProcessCountM3
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessCountM5`

```
        ja      .LProcessCountM6
        je      .LProcessCountM5

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessCountM6`

```
        cmp     r8,5
        ja      .LProcessCountM6
        je      .LProcessCountM5
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessNextColumnLoop16xN`

```

.LProcessNextColumnLoop16xN\@:
        ProduceOutputBlock 16, \RowCount\()
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessRemainingBlocks`

```
        sub     rbp,4*4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProcessRemainingCountN`

```
        cmp     r9,8
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProduceWithU8S8AvxVnni`

```
.if \RowCount\() <= 4
        jl      .LProduceWithU8S8AvxVnni\@
        ComputeBlockLoopU8S8 Avx2, \ColumnCount\(), \RowCount\()
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LProduceWithU8U8Avx2`

```
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        jg      .LProduceWithU8U8Avx2\@
.if \RowCount\() <= 4
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutput16xNBlock`

```
        test    r10b,r10b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput16xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vpad...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutput8xNBlock`

```
        test    r10b,r10b                   # ZeroMode?
        jnz     .LSkipAccumulateOutput8xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vpadd...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutputMasked16xNBlock`

```
        test    r10b,r10b                   # ZeroMode?
        jnz     .LSkipAccumulateOutputMasked16xNBlock\@
        EmitIfCountGE \RowCount\(), 1,...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LSkipAccumulateOutputMasked8xNBlock`

```
        test    r10b,r10b                   # ZeroMode?
        jnz     .LSkipAccumulateOutputMasked8xNBlock\@
        EmitIfCountGE \RowCount\(), 1, ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `LSkipScaleByZeroPointB`

```
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
.if \ColumnCount\() == 16
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `layout`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ldc`

```
        .equ    .LGemmU8X8KernelFrame_ReturnAddress, 32
        .equ    .LGemmU8X8KernelFrame_ldc, 40
        .equ    .LGemmU8X8KernelFrame_RowSumBuff...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `lea`

```
.if \RowCount\() > 3
        lea     r8,[rcx*2+rcx]
        add     r8,rdi                      # compute matrix A plus 3 rows
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `length`

```

    rcx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `loaded`

```

    ymm0 - Supplies the first vector loaded from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `logic`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `low`

```

    Vec2Reg - Supplies the low block accumulator register.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MlasGemmU8S8KernelAvx2`

```

        FUNCTION_ENTRY MlasGemmU8S8KernelAvx2

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MlasGemmU8S8KernelAvxVnni`

```

        FUNCTION_ENTRY MlasGemmU8S8KernelAvxVnni

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MlasGemmU8U8KernelAvx2`

```

        FUNCTION_ENTRY MlasGemmU8U8KernelAvx2

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MlasGemmU8X8CopyPackAAvx2`

```
    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MlasGemmU8X8CopyPackBAvx2`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasGemmU8X8CopyPackBAvx2.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MlasGemmU8X8KernelAvx2`

```
        mov     eax,-1
        jmp     C_UNDERSCORE(MlasGemmU8X8KernelAvx2)

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MlasMaskMoveTableAvx`

```
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*4]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MultiplyAccumulateRowU8S8Avx2`

```

        .macro MultiplyAccumulateRowU8S8Avx2 ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MultiplyAccumulateRowU8S8AvxVnni`

```

        .macro MultiplyAccumulateRowU8S8AvxVnni ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `MultiplyAccumulateRowU8U8Avx2`

```

        .macro MultiplyAccumulateRowU8U8Avx2 ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `macro`

```

#include "asmmacro.h"
#include "AssembleAvxVnni.h"
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `matrices`

```
//
// Process CountM rows of the matrices.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `matrix`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `maximum`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `mode`

```

    r10b - Supplies the zero mode flag.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `module`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `mov`

```
.else
        vmovdqu ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        EmitIfCountGE \ColumnCount\(), 16, "vmovdqu ymm1,YMMWORD PTR [rsi+\VectorOffset\...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `movzx`

```

        vpmovzxbw ymm0,XMMWORD PTR [rsi+\VectorOffset\()]
        EmitIfCountGE \ColumnCount\(), 16, "vpmovzxbw ymm1,XMMWORD PTR [rsi+\VectorOffset\(...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `multiplied`

```

    ColumnSumBuffer - Supplies the sum of each column from matrix B multiplied
        by the zero point offset of matrix A. These values are accumul...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `multiply`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `must`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `neg`

```
.LOutputMasked8xNBlock\@:
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `nullptr`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `number`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## O

### `Optionally`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Otherwise`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `offsets`

```
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must be
        scaled by the per-column zero point offsets of matrix B. These val...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `operation`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `outer`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `output`

```
    This macro generates code to multiply and accumulator a single row of the
    output block.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `over`

```
.LProcessRemainingBlocks\@:
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## P

### `PTR`

```
.if \RowCount\() == 1
        vpbroadcastd ymm2,DWORD PTR [rdi+\BroadcastOffset\()]
        vpmaddubsw ymm3,ymm2,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `PackedCountK`

```

    PackedCountK (rcx) - Supplies the number of packed columns from matrix A
        and the number of packed rows from matrix B to iterate over.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Process`

```
        sub     rbp,4*4
        jb      .LProcessRemainingBlocks\@

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ProcessCountM`

```

        .macro ProcessCountM RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ProduceOutputBlock`

```

        .macro ProduceOutputBlock ColumnCount, RowCount

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `packed`

```

    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `pair`

```
        ComputeBlockU8U8\Isa\() \ColumnCount\(), \RowCount\(), 32, 4
        add     rdi,2*4                     # advance matrix A by 2 pairs
.if \Ro...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `pairs`

```
        ComputeBlockU8U8\Isa\() \ColumnCount\(), \RowCount\(), 32, 4
        add     rdi,2*4                     # advance matrix A by 2 pairs
.if \Ro...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `per`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `plus`

```

    r8 - Supplies the address into the matrix A data plus 3 rows.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `point`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `points`

```
.endif
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `pop`

```

        pop     r13
        pop     r12
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `pre`

```

        .intel_syntax noprefix

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `processed`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `produce`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## Q

### `QGEMM`

```
    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `QgemmU8X8KernelAvx2`

```

    QgemmU8X8KernelAvx2.s

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `quad`

```
        ComputeBlockU8S8\Isa\() \ColumnCount\(), \RowCount\(), 3*64, 12
        add     rdi,4*4                     # advance matrix A by 4 quads
    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `quads`

```
        ComputeBlockU8S8\Isa\() \ColumnCount\(), \RowCount\(), 3*64, 12
        add     rdi,4*4                     # advance matrix A by 4 quads
    ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `quantization`

```
    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantizat...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `quantized`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## R

### `Reduce`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Return`

```
        .equ    .LGemmU8X8KernelFrame_SavedRbp, 24
        .equ    .LGemmU8X8KernelFrame_ReturnAddress, 32
        .equ    .LGemmU8X8KernelFrame_ldc, ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `RowSumBuffer`

```
        .equ    .LGemmU8X8KernelFrame_ldc, 40
        .equ    .LGemmU8X8KernelFrame_RowSumBuffer, 48
        .equ    .LGemmU8X8KernelFrame_ColumnSumBu...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `r10`

```

    r10b - Supplies the zero mode flag.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `r10b`

```

    r10b - Supplies the zero mode flag.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `r11`

```

    r11 - Supplies the address of the row sum buffer.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `r12`

```

    r12 - Supplies the address of the column sum buffer.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `r13`

```
.endif
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rax`

```

    rax - Supplies the length in bytes of a row from matrix C.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rbp`

```

        mov     rbp,rcx                     # reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rbx`

```

    rbx - Supplies the address of matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rcx`

```

    rcx - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rdi`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rdx`

```
        lea     r8,[rax*2+rax]
        add     r8,rdx                      # compute matrix C plus 3 rows
.endif
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `register`

```

    Vec1Reg - Supplies the high block accumulator register (when ColumnCount
        is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `registers`

```
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        je      .LCheckCountM4OrMore        # U8S8 AVX2 kernel requires extra registers

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `reload`

```

        mov     rbp,rcx                     # reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `remaining`

```

        mov     rbp,rcx                     # reload row length remaining

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `requires`

```
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        je      .LCheckCountM4OrMore        # U8S8 AVX2 kernel requires extra registers

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ret`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `return`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rip`

```

Macro Description:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `row`

```

    This macro generates code to multiply and accumulator a single row of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rows`

```

    RowCount - Supplies the number of rows to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rsi`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `rsp`

```
.endif
        cmp     DWORD PTR .LGemmU8X8KernelFrame_type[rsp],0
        jg      .LProduceWithU8U8Avx2\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## S

### `Stack`

```
//
// Stack frame layout for the U8X8 kernel.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Supplies`

```

    ColumnCount - Supplies the number of columns to produce.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `scaled`

```
    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the o...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `second`

```

    ymm1 - Supplies the second vector loaded from matrix B (when ColumnCount
        is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `selector`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `sharing`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `shl`

```
        mov     rax,.LGemmU8X8KernelFrame_ldc[rsp]
        shl     rax,2                       # convert ldc to bytes
        shl     rcx,2           ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `sign`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `single`

```

    This macro generates code to multiply and accumulator a single row of the
    output block.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `size`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `string`

```

    Isa - Supplies the instruction set architecture string.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `sub`

```
.if (\ColumnCount\() == 16) && (\RowCount\() == 1)
        sub     rbp,4*4
        jb      .LProcessRemainingBlocks\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `subtract`

```
.LProcessRemainingBlocks\@:
        add     rbp,4*4                     # correct for over-subtract above
        jz      .LComputeBlockLoopExit\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `sum`

```

    r11 - Supplies the address of the row sum buffer.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `sums`

```
//
// Initialize the accumulators with the row and column sums.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `supplies`

```

    ZeroPointB - Optionally supplies the per-column zero point offsets of matrix
        B, else nullptr if the matrix B is using per-tensor quantiza...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `switching`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## T

### `The`

```

    A (rdi) - Supplies the address of matrix A. The matrix data has been packed
        using MlasGemmU8X8CopyPackAAvx2.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `These`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `This`

```

    This module implements the kernels for the quantized integer matrix/matrix
    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `tensor`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `test`

```
.endif
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `that`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `these`

```
        been pre-scaled by the zero point offset of matrix B if the offset is
        per-tensor (ZeroPointB is nullptr). Otherwise, these values must...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `this`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `times`

```

    This macro generates code to execute the block compute macro multiple times
    and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `types`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## U

### `U8S8`

```

        .macro MultiplyAccumulateRowU8S8Avx2 ColumnCount, Vec1Reg, Vec2Reg

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `U8X8`

```

    QgemmU8X8KernelAvx2.s

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `uses`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `using`

```
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discriminate...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## V

### `VNNI`

```

    This implementation uses AVX2 and AVX VNNI instructions.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Vec1Reg`

```

    Vec1Reg - Supplies the high block accumulator register (when ColumnCount
        is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `Vec2Reg`

```

    Vec2Reg - Supplies the low block accumulator register.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `VpdpbusdsYmmYmmYmm`

```
.if \ColumnCount\() == 16
        VpdpbusdsYmmYmmYmm \Vec1Reg\(),ymm2,ymm0
        VpdpbusdsYmmYmmYmm \Vec2Reg\(),ymm2,ymm1
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `value`

```

    ymm2 - Supplies the broadcast value loaded from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `values`

```

    RowSumBuffer - Supplies the sum of each row from matrix A. These values have
        been pre-scaled by the zero point offset of matrix B if the ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `various`

```
//
// Reduce code size for the various types of kernels by sharing the outer logic
// and switching on the selector codes (using sign bit to discrimin...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vector`

```

    ymm0 - Supplies the first vector loaded from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vmovdqu`

```
.else
        vmovdqu ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        EmitIfCountGE \ColumnCount\(), 16, "vmovdqu ymm1,YMMWORD PTR [rsi+\VectorOffset\...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpaddd`

```
.if \ColumnCount\() == 16
        vpaddd  \Vec1Reg\(),\Vec1Reg\(),ymm3
        vpmaddubsw ymm2,ymm2,ymm1
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpbroadcastd`

```
.if \RowCount\() == 1
        vpbroadcastd ymm2,DWORD PTR [rdi+\BroadcastOffset\()]
        vpmaddubsw ymm3,ymm2,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpcmpeqw`

```
        mov     r13,.LGemmU8X8KernelFrame_ZeroPointB[rsp]
        vpcmpeqw ymm12,ymm12,ymm12          # generate 256-bit word vector [0xFFFF]
        ...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpmaddubsw`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpmaddwd`

```
        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
.if \ColumnCount\() == 16
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpmaskmovd`

```
        jnz     .LSkipAccumulateOutputMasked8xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vpmaskmovd ymm4,ymm0,YMMWORD PTR [rdx]"
        EmitIfC...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpmovzxbw`

```

        vpmovzxbw ymm0,XMMWORD PTR [rsi+\VectorOffset\()]
        EmitIfCountGE \ColumnCount\(), 16, "vpmovzxbw ymm1,XMMWORD PTR [rsi+\VectorOffset\(...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpmulld`

```
.endif
        EmitIfCount2GE \RowCount\(), 1, \ColumnCount\(), 16, "vpmulld ymm4,ymm5,ymm2"
        EmitIfCountGE \RowCount\(), 1, "vpmulld ymm5,ymm5...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm12,ymm12,ymm12          # generate 256-bit word vector [0xFFFF]
        vpsrlw  ymm12,ymm12,15              # generate 256-bit wor...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `vzeroupper`

```
.LExitKernel:
        vzeroupper

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## W

### `when`

```

    Vec1Reg - Supplies the high block accumulator register (when ColumnCount
        is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `with`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `word`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## X

### `XMMWORD`

```

        vpmovzxbw ymm0,XMMWORD PTR [rsi+\VectorOffset\()]
        EmitIfCountGE \ColumnCount\(), 16, "vpmovzxbw ymm1,XMMWORD PTR [rsi+\VectorOffset\(...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `xor`

```

        xor     eax,eax
        jmp     C_UNDERSCORE(MlasGemmU8X8KernelAvx2)
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## Y

### `YMMWORD`

```
        vpbroadcastd ymm2,DWORD PTR [rdi+\BroadcastOffset\()]
        vpmaddubsw ymm3,ymm2,YMMWORD PTR [rsi+\VectorOffset\()]
        vpmaddwd ymm3,ym...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm0`

```

    ymm0 - Supplies the first vector loaded from matrix B.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm1`

```

    ymm1 - Supplies the second vector loaded from matrix B (when ColumnCount
        is 16).
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm10`

```
        EmitIfCountGE \RowCount\(), 4, "vpbroadcastd ymm2,DWORD PTR [r8+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 4, "MultiplyAccumula...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm11`

```

    ymm4-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm12`

```

    ymm12 - Supplies a 256-bit with the broadcasted word value 0x0001.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm13`

```
        EmitIfCountGE \RowCount\(), 5, "vpbroadcastd ymm2,DWORD PTR [r8+rcx+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 5, "MultiplyAccu...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm14`

```
        EmitIfCountGE \RowCount\(), 6, "vpbroadcastd ymm2,DWORD PTR [r8+rcx*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 6, "MultiplyAc...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm15`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm2`

```

    ymm2 - Supplies the broadcast value loaded from matrix A.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm3`

```

        vpmaddubsw ymm3,ymm2,ymm0
        vpmaddwd ymm3,ymm3,ymm12
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm4`

```

    ymm4-ymm11 - Supplies the block accumulators.

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm5`

```
        vpmaddwd ymm2,ymm2,ymm12
        vpaddd  ymm5,ymm5,ymm2
.else
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm6`

```
        EmitIfCountGE \RowCount\(), 2, "vpbroadcastd ymm2,DWORD PTR [rdi+rcx+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 2, "MultiplyAcc...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm7`

```
        EmitIfCountGE \RowCount\(), 2, "vpbroadcastd ymm2,DWORD PTR [rdi+rcx+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 2, "MultiplyAcc...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm8`

```
        EmitIfCountGE \RowCount\(), 3, "vpbroadcastd ymm2,DWORD PTR [rdi+rcx*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 3, "MultiplyA...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ymm9`

```
        EmitIfCountGE \RowCount\(), 3, "vpbroadcastd ymm2,DWORD PTR [rdi+rcx*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 3, "MultiplyA...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


## Z

### `ZeroMode`

```
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 64
        .equ    .LGemmU8X8KernelFrame_ZeroMode, 72

```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `ZeroPointB`

```
        .equ    .LGemmU8X8KernelFrame_ColumnSumBuffer, 56
        .equ    .LGemmU8X8KernelFrame_ZeroPointB, 64
        .equ    .LGemmU8X8KernelFrame_Z...
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)

### `zero`

```
.endif
        test    r13,r13                     # per column zero points?
        jz      .LSkipScaleByZeroPointB\@
```

[↑ Back to docs](QgemmU8X8KernelAvx2_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
