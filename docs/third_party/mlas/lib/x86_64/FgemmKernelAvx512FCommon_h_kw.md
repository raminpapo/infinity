# Keywords Index: FgemmKernelAvx512FCommon.h

**Source:** `third_party/mlas/lib/x86_64/FgemmKernelAvx512FCommon.h`
**Total Keywords:** 268

---


## A

### `AVX512F`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Alpha`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `above`

```
        lea     rcx,[r9+.LFgemmZmmElementCount]
                                            # correct for over-subtract above
        mov     ebp,1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `accumulators`

```

    zmm4-zmm27 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `actual`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `add`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `address`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `advance`

```
        ComputeBlockAvx512FLoop ComputeBlockAvx512FBy2, \RowCount\()
        add     rsi,r12                     # advance matrix B by 64*CountK bytes...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `all`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `alpha`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `and`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `argument`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## B

### `BYTE`

```
        kmovw   k1,ebp                      # update mask to write all columns
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        v...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `been`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `block`

```

    zmm4-zmm27 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `bytes`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## C

### `ComputeBlock`

```

        .macro ComputeBlockAvx512FBy2 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ComputeBlockAvx512FBy1`

```

        .macro ComputeBlockAvx512FBy1 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ComputeBlockAvx512FBy2`

```

        .macro ComputeBlockAvx512FBy2 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ComputeBlockAvx512FLoop`

```

        .macro ComputeBlockAvx512FLoop ComputeBlock, RowCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ComputeBlockLoop`

```
.endif
        ComputeBlockLoop \ComputeBlock\(), \RowCount\(), \RowCount\() > 3
.if \RowCount\() > 3
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `CountK`

```
        ComputeBlockAvx512FLoop ComputeBlockAvx512FBy2, \RowCount\()
        add     rsi,r12                     # advance matrix B by 64*CountK bytes...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `CountM`

```

        .macro ProcessCountM RowCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `CountN`

```
        cmp     r9,.LFgemmZmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `can`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `clear`

```
        EmitIfCountGE \RowCount\(), 12, "vmovapf zmm16,zmm4"
                                            # clear upper block accumulators
        Emit...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `cmp`

```

        cmp     r9,.LFgemmZmmElementCount
        jbe     .LProcessRemainingCountN\@
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `code`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `columns`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `convert`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `correct`

```
        lea     rcx,[r9+.LFgemmZmmElementCount]
                                            # correct for over-subtract above
        mov     ebp,1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `data`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `dec`

```
        shl     ebp,cl
        dec     ebp
        kmovw   k1,ebp                      # update mask for remaining columns
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `definition`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## E

### `EmitIfCountGE`

```
        vmovapf zmm1,ZMMWORD PTR [rsi+r12+\VectorOffset\()]
        EmitIfCountGE \RowCount\(), 1, "vbroadcastsf zmm3,[rdi+\BroadcastOffset\()]"
     ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `eax`

```
.LExitKernel:
        mov     eax,r8d
        mov     r12,.LFgemmKernelFrame_SavedR12[rsp]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ebp`

```
                                            # correct for over-subtract above
        mov     ebp,1
        shl     ebp,cl
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `else`

```
        vfmadd231pf zmm5,zmm3,ZMMWORD PTR [rsi+r12+\VectorOffset\()]
.else
        vmovapf zmm0,ZMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `endif`

```
        prefetcht0 [rsi+r12+\VectorOffset\()+\PrefetchOffset\()]
.endif
.if \RowCount\() == 1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY \FunctionName\()

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `FgemmKernelAvx512FCommon`

```

    FgemmKernelAvx512FCommon.h

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `FgemmKernelAvx512FFunction`

```

        .macro FgemmKernelAvx512FFunction FunctionName

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `FunctionName`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `floating`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `for`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `frame`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `function`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `generated`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `generates`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## H

### `handled`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `has`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ifnb`

```

.ifnb \PrefetchOffset\()
        prefetcht0 [rsi+\VectorOffset\()+\PrefetchOffset\()]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `implementation`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `implements`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `inner`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `instructions`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `into`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `iterate`

```
    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## J

### `jae`

```
        sub     r9,.LFgemmZmmElementCount
        jae     .LOutput1xNBlockWithMask\@
        lea     rcx,[r9+.LFgemmZmmElementCount]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `jbe`

```
        cmp     r9,.LFgemmZmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `jmp`

```
        EmitIfCountGE \RowCount\(), 12, "vfmadd213pf zmm26,zmm31,ZMMWORD PTR [r14+rax*2]"
        jmp     .LStore2xNBlock\@

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `jnz`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `kernels`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `kmovw`

```
        dec     ebp
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no m...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## L

### `LExitKernel`

```
        test    r9,r9
        jz      .LExitKernel

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LFgemmElementShift`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LFgemmKernelFrame_SavedR12`

```
        push    r15
        mov     .LFgemmKernelFrame_SavedR12[rsp],r12
        mov     .LFgemmKernelFrame_SavedR13[rsp],r13
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LFgemmKernelFrame_SavedR13`

```
        mov     .LFgemmKernelFrame_SavedR12[rsp],r12
        mov     .LFgemmKernelFrame_SavedR13[rsp],r13
        mov     .LFgemmKernelFrame_SavedR14[...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LFgemmKernelFrame_SavedR14`

```
        mov     .LFgemmKernelFrame_SavedR13[rsp],r13
        mov     .LFgemmKernelFrame_SavedR14[rsp],r14
        mov     r11,rdi
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LFgemmKernelFrame_ZeroMode`

```
        kmovw   k1,ebp                      # update mask to write all columns
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        v...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LFgemmKernelFrame_lda`

```
        mov     r11,rdi
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LFgemmKernelFrame_ldc`

```
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFrame_ldc[rsp]
        shl     rax,.LFgemmElementS...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LFgemmZmmElementCount`

```

        cmp     r9,.LFgemmZmmElementCount
        jbe     .LProcessRemainingCountN\@
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LMultiplyAlpha1xNBlockWithMask`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha1xNBlockWithMask\@
        EmitIfCountGE \RowCount\(), 1, "vfma...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LMultiplyAlpha2xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LOutput1xNBlock`

```

.LOutput1xNBlock\@:
        sub     r9,.LFgemmZmmElementCount
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LOutput1xNBlockWithMask`

```
        sub     r9,.LFgemmZmmElementCount
        jae     .LOutput1xNBlockWithMask\@
        lea     rcx,[r9+.LFgemmZmmElementCount]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessCountM1`

```
        cmp     r8,1
        je      .LProcessCountM1

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessCountM2`

```

.LProcessCountM2:
        ProcessCountM 2
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessCountM3`

```
        ja      .LProcessCountM4
        je      .LProcessCountM3
        cmp     r8,1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessCountM4`

```
        cmp     r8,3
        ja      .LProcessCountM4
        je      .LProcessCountM3
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessCountM5`

```
        ja      .LProcessCountM6
        je      .LProcessCountM5
        cmp     r8,3
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessCountM6`

```
        cmp     r8,5
        ja      .LProcessCountM6
        je      .LProcessCountM5
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessCountMLessThan12`

```
        cmp     r8,12
        jb      .LProcessCountMLessThan12
        mov     r8d,12                      # return 12 rows handled
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessNextColumnLoop2xN`

```

.LProcessNextColumnLoop2xN\@:
        EmitIfCountGE \RowCount\(), 12, "vmovapf zmm16,zmm4"
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LProcessRemainingCountN`

```
        cmp     r9,.LFgemmZmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LStore1xNBlockWithMask`

```
        EmitIfCountGE \RowCount\(), 12, "vfmadd213pf zmm27{k1},zmm31,ZMMWORD PTR [r14+rax*2]"
        jmp     .LStore1xNBlockWithMask\@

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `LStore2xNBlock`

```
        EmitIfCountGE \RowCount\(), 12, "vfmadd213pf zmm26,zmm31,ZMMWORD PTR [r14+rax*2]"
        jmp     .LStore2xNBlock\@

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `lda`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ldc`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `lea`

```
.if \RowCount\() > 3
        lea     rbx,[r10*2+r10]
.if \RowCount\() == 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `length`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `MlasSgemmCopyPackB`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `MlasSgemmTransposePackB`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `macro`

```

    This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `mask`

```
        dec     ebp
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no m...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `matrices`

```
//
// Process CountM rows of the matrices.
//
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `matrix`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `maximum`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `module`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `more`

```
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no more columns remainin...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `mov`

```
.else
        vmovapf zmm0,ZMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf zmm1,ZMMWORD PTR [rsi+r12+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `movzx`

```
        kmovw   k1,ebp                      # update mask to write all columns
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        v...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `multiplier`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `multiply`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `name`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `non`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## O

### `Optionally`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `operation`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `output`

```

    This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `over`

```
    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## P

### `PTR`

```
        vbroadcastsf zmm3,[rdi+\BroadcastOffset\()]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rsi+\VectorOffset\()]
        vfmadd231pf zmm5,zmm3,ZMM...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `PrefetchOffset`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Process`

```

        .macro ProcessCountM RowCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ProcessCountM`

```

        .macro ProcessCountM RowCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `packed`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `plus`

```

    rbx - Supplies the address into the matrix A data plus 3 rows.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `point`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `pop`

```
        mov     r14,.LFgemmKernelFrame_SavedR14[rsp]
        pop     r15
        pop     rbx
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `prefetch`

```
    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `prefetcht0`

```
.ifnb \PrefetchOffset\()
        prefetcht0 [rsi+\VectorOffset\()+\PrefetchOffset\()]
        prefetcht0 [rsi+r12+\VectorOffset\()+\PrefetchOffset\()]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `processed`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `r10`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `r11`

```

    r11 - Supplies the address of matrix A.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `r12`

```
        prefetcht0 [rsi+\VectorOffset\()+\PrefetchOffset\()]
        prefetcht0 [rsi+r12+\VectorOffset\()+\PrefetchOffset\()]
.endif
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `r13`

```

    r13 - Supplies the address into the matrix A data plus 6 rows.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `r14`

```

    r14 - Supplies the address into the matrix A data plus 9 rows.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `r15`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `r15b`

```
        add     rsi,r12                     # advance matrix B by 64*CountK bytes
        test    r15b,r15b                   # ZeroMode?
        jnz ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `r8d`

```
        jb      .LProcessCountMLessThan12
        mov     r8d,12                      # return 12 rows handled
        ProcessCountM 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rax`

```
.if \RowCount\() > 3
        lea     rbx,[rax*2+rax]
.if \RowCount\() == 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rbx`

```

    rbx - Supplies the address into the matrix A data plus 3 rows.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rcx`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rdi`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rdx`

```
.if \RowCount\() == 12
        lea     r13,[rdx+rbx*2]             # compute matrix C plus 6 rows
        lea     r14,[r13+rbx]               # comput...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `reload`

```
        add     rdx,64                      # advance matrix C by ZMMWORD
        mov     rdi,r11                     # reload matrix A
        vzeroa...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `remaining`

```
        dec     ebp
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no m...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ret`

```
        jb      .LProcessCountMLessThan12
        mov     r8d,12                      # return 12 rows handled
        ProcessCountM 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `return`

```
        jb      .LProcessCountMLessThan12
        mov     r8d,12                      # return 12 rows handled
        ProcessCountM 12
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `row`

```

    This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rows`

```

    This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rsi`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `rsp`

```
        push    r15
        mov     .LFgemmKernelFrame_SavedR12[rsp],r12
        mov     .LFgemmKernelFrame_SavedR13[rsp],r13
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Stores`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `scalar`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `see`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `shl`

```
        mov     ebp,1
        shl     ebp,cl
        dec     ebp
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `single`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `stack`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `sub`

```
.endif
        sub     r9,.LFgemmZmmElementCount

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `subtract`

```
        lea     rcx,[r9+.LFgemmZmmElementCount]
                                            # correct for over-subtract above
        mov     ebp,1
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `supplies`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## T

### `The`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `This`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `test`

```
        add     rsi,r12                     # advance matrix B by 64*CountK bytes
        test    r15b,r15b                   # ZeroMode?
        jnz ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `that`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `this`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `times`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `update`

```
        dec     ebp
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no m...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `upper`

```
        EmitIfCountGE \RowCount\(), 12, "vmovapf zmm16,zmm4"
                                            # clear upper block accumulators
        Emit...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `uses`

```

    This implementation uses AVX512F instructions.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `using`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `vbroadcastsf`

```
.if \RowCount\() == 1
        vbroadcastsf zmm3,[rdi+\BroadcastOffset\()]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `vfmadd213pf`

```
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf zmm4,zmm31,ZMMWORD PTR [rdx]"
        EmitIfCountGE \Row...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `vfmadd231pf`

```
        vbroadcastsf zmm3,[rdi+\BroadcastOffset\()]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rsi+\VectorOffset\()]
        vfmadd231pf zmm5,zmm3,ZMM...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `vfmadd231pf_bcst`

```
        vmovapf zmm0,ZMMWORD PTR [rsi+\VectorOffset\()]
        EmitIfCountGE \RowCount\(), 1, "vfmadd231pf_bcst zmm5,zmm0,[rdi+\BroadcastOffset\()]"
...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `vmovapf`

```
.else
        vmovapf zmm0,ZMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf zmm1,ZMMWORD PTR [rsi+r12+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `vmovupf`

```
.LStore2xNBlock\@:
        EmitIfCountGE \RowCount\(), 1, "vmovupf ZMMWORD PTR [rdx],zmm4"
        EmitIfCountGE \RowCount\(), 2, "vmovupf ZMMWORD PTR...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `vmulpf`

```
.LMultiplyAlpha2xNBlock\@:
        EmitIfCountGE \RowCount\(), 1, "vmulpf zmm4,zmm4,zmm31"
        EmitIfCountGE \RowCount\(), 2, "vmulpf zmm6,zmm6,zm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `vzeroall`

```
        mov     rdi,r11                     # reload matrix A
        vzeroall
        cmp     r9,.LFgemmZmmElementCount
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## W

### `write`

```
        mov     ebp,-1
        kmovw   k1,ebp                      # update mask to write all columns
        movzx   r15,BYTE PTR .LFgemmKernelFrame_...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## X

### `xmm0`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `xor`

```
        kmovw   k1,ebp                      # update mask for remaining columns
        xor     r9,r9                       # no more columns remainin...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


## Z

### `ZMMWORD`

```

    This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ZMMWORDs`

```

    This macro multiplies and accumulates for 2 ZMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `ZeroMode`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zero`

```
        mov     rdi,r11                     # reload matrix A
        vzeroall
        cmp     r9,.LFgemmZmmElementCount
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm0`

```
.else
        vmovapf zmm0,ZMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf zmm1,ZMMWORD PTR [rsi+r12+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm1`

```
        vmovapf zmm0,ZMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf zmm1,ZMMWORD PTR [rsi+r12+\VectorOffset\()]
        EmitIfCountGE \RowCount\()...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm10`

```
        EmitIfCountGE \RowCount\(), 4, "vbroadcastsf zmm3,[rbx+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 4, "vfmadd231pf zmm10,zmm3,zm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm11`

```
        EmitIfCountGE \RowCount\(), 4, "vfmadd231pf zmm10,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 4, "vfmadd231pf zmm11,zmm3,zmm1"
        Emit...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm12`

```
        EmitIfCountGE \RowCount\(), 5, "vbroadcastsf zmm3,[rbx+r10+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 5, "vfmadd231pf zmm12,zmm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm13`

```
        EmitIfCountGE \RowCount\(), 5, "vfmadd231pf zmm12,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 5, "vfmadd231pf zmm13,zmm3,zmm1"
        Emit...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm14`

```
        EmitIfCountGE \RowCount\(), 6, "vbroadcastsf zmm3,[rbx+r10*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 6, "vfmadd231pf zmm14,z...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm15`

```
        EmitIfCountGE \RowCount\(), 6, "vfmadd231pf zmm14,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 6, "vfmadd231pf zmm15,zmm3,zmm1"
        Emit...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm16`

```
        EmitIfCountGE \RowCount\(), 12, "vbroadcastsf zmm3,[r13+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm16,zmm3,...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm17`

```
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm16,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm17,zmm3,zmm1"
        Em...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm18`

```
        EmitIfCountGE \RowCount\(), 12, "vbroadcastsf zmm3,[r13+r10+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm18,z...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm19`

```
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm18,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm19,zmm3,zmm1"
        Em...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm20`

```
        EmitIfCountGE \RowCount\(), 12, "vbroadcastsf zmm3,[r13+r10*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm20...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm21`

```
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm20,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm21,zmm3,zmm1"
        Em...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm22`

```
        EmitIfCountGE \RowCount\(), 12, "vbroadcastsf zmm3,[r14+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm22,zmm3,...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm23`

```
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm22,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm23,zmm3,zmm1"
        Em...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm24`

```
        EmitIfCountGE \RowCount\(), 12, "vbroadcastsf zmm3,[r14+r10+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm24,z...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm25`

```
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm24,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm25,zmm3,zmm1"
        Em...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm26`

```
        EmitIfCountGE \RowCount\(), 12, "vbroadcastsf zmm3,[r14+r10*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 12, "vfmadd231pf zmm26...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm27`

```

    zmm4-zmm27 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm3`

```
.if \RowCount\() == 1
        vbroadcastsf zmm3,[rdi+\BroadcastOffset\()]
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm31`

```
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf zmm4,zmm31,ZMMWORD PTR [rdx]"
        EmitIfCountGE \Row...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm4`

```

    zmm4-zmm27 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm5`

```
        vfmadd231pf zmm4,zmm3,ZMMWORD PTR [rsi+\VectorOffset\()]
        vfmadd231pf zmm5,zmm3,ZMMWORD PTR [rsi+r12+\VectorOffset\()]
.else
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm6`

```
        EmitIfCountGE \RowCount\(), 2, "vbroadcastsf zmm3,[rdi+r10+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 2, "vfmadd231pf zmm6,zmm3...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm7`

```
        EmitIfCountGE \RowCount\(), 2, "vfmadd231pf zmm6,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 2, "vfmadd231pf zmm7,zmm3,zmm1"
        EmitIf...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm8`

```
        EmitIfCountGE \RowCount\(), 3, "vbroadcastsf zmm3,[rdi+r10*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 3, "vfmadd231pf zmm8,zm...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)

### `zmm9`

```
        EmitIfCountGE \RowCount\(), 3, "vfmadd231pf zmm8,zmm3,zmm0"
        EmitIfCountGE \RowCount\(), 3, "vfmadd231pf zmm9,zmm3,zmm1"
        EmitIf...
```

[↑ Back to docs](FgemmKernelAvx512FCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
