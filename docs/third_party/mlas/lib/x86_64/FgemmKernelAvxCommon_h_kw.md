# Keywords Index: FgemmKernelAvxCommon.h

**Source:** `third_party/mlas/lib/x86_64/FgemmKernelAvxCommon.h`
**Total Keywords:** 255

---


## A

### `AVX`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Alpha`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `above`

```
.endif
        add     r9,.LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `accumulators`

```

    ymm8-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `actual`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `add`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `address`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `advance`

```
        EmitIfCountGE \RowCount\(), 4, "vmovupf YMMWORD PTR [rbx+rax+32],ymm15"
        add     rdx,2*32                    # advance matrix C by 2 YM...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `alpha`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `and`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `argument`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## B

### `BYTE`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFge...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `been`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `blank`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `block`

```

    ymm8-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `bytes`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## C

### `C_UNDERSCORE`

```
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*.LFgemmElementSize]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ComputeBlock`

```

        .macro ComputeBlockAvxBy16 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ComputeBlockAvxBy16`

```

        .macro ComputeBlockAvxBy16 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ComputeBlockAvxBy8`

```

        .macro ComputeBlockAvxBy8 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ComputeBlockAvxLoop`

```

        .macro ComputeBlockAvxLoop ComputeBlock, RowCount

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ComputeBlockLoop`

```
.endif
        ComputeBlockLoop \ComputeBlock\(), \RowCount\(), \RowCount\() > 2
.if \RowCount\() > 2
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `CountK`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `CountM`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `CountN`

```
        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `can`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `cmp`

```

        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `code`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `columns`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `convert`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `correct`

```
.endif
        add     r9,.LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `data`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `definition`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## E

### `EmitIfCountGE`

```
        vmovapf ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]
        EmitIfCountGE \RowCount\(), 1, "vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]"
      ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ExitKernel`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `eax`

```
        vzeroupper
        mov     eax,r8d
        pop     r15
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `else`

```
        vaddpf  ymm9,ymm9,ymm5
.else
        vmovapf ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `endif`

```
        EmitIfCountGE \RowCount\(), 4, "vaddpf ymm15,ymm15,ymm7"
.endif

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY \FunctionName\()

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Fallthrough`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `FgemmKernelAvxCommon`

```

    FgemmKernelAvxCommon.h

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `FgemmKernelAvxFunction`

```

        .macro FgemmKernelAvxFunction FunctionName

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `FunctionName`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `fall`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `floating`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `for`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `frame`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `function`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `generated`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `generates`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## H

### `handled`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `has`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ifb`

```
        EmitIfCountGE \RowCount\(), 4, "vmaskmovpf YMMWORD PTR [rbx+rax],ymm0,ymm15"
.ifb \Fallthrough\()
        jmp     .LExitKernel
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `implementation`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `implements`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `inner`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `instructions`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `into`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `iterate`

```
    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## J

### `jbe`

```
        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `jmp`

```
        EmitIfCountGE \RowCount\(), 4, "vmovupf YMMWORD PTR [rbx+rax],ymm15"
        jmp     .LExitKernel

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `jnz`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LStore2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vaddpf ymm8,ymm8,YMM...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `kernels`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## L

### `LExitKernel`

```
        test    r9,r9
        jz      .LExitKernel

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LFgemmElementShift`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LFgemmElementSize`

```
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*.LFgemmElementSize]
        test    r15b,r15b...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LFgemmKernelFrame_ZeroMode`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFge...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LFgemmKernelFrame_alpha`

```
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFgemmKernelFrame_alpha[rsp],xmm0
        vbroadcastsf ymm2,.LFgemmKern...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LFgemmKernelFrame_lda`

```
        mov     r11,rdi
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LFgemmKernelFrame_ldc`

```
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFrame_ldc[rsp]
        shl     rax,.LFgemmElementS...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LFgemmYmmElementCount`

```

        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LOutputMasked1xNBlock`

```
        cmp     r9,.LFgemmYmmElementCount
        jb      .LOutputMasked1xNBlock\@
        test    r15b,r15b                   # ZeroMode?
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LOutputMasked2xNBlock`

```
        sub     r9,2*.LFgemmYmmElementCount
        jb      .LOutputMasked2xNBlock\@
        test    r15b,r15b                   # ZeroMode?
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LProcessCountMLessThan2`

```
        cmp     r8,2
        jb      .LProcessCountMLessThan2
        mov     r8d,2                       # return 2 rows handled
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LProcessCountMLessThan4`

```
        cmp     r8,4
        jb      .LProcessCountMLessThan4
        mov     r8d,4                      # return 4 rows handled
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LProcessNextColumnLoop2xN`

```

.LProcessNextColumnLoop2xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxorpf xmm8,xmm8,xmm8"
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LProcessRemainingCountN`

```
        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LStore1xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LStore1xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vaddpf ymm9,ymm9,YMM...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LStore2xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LStore2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vaddpf ymm8,ymm8,YMM...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LStoreMasked1xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LStoreMasked1xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vmaskmovpf ymm...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `LStoreMasked2xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LStoreMasked2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vaddpf ymm8,ym...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `label`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `lda`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ldc`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `lea`

```
.if \RowCount\() > 2
        lea     rbx,[rdi+r10*2]             # compute matrix A plus 2 rows
.endif
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `length`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `MlasMaskMoveTableAvx`

```
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*.LFgemmElementSize]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `MlasSgemmCopyPackB`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `MlasSgemmTransposePackB`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `macro`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `matrices`

```
//
// Process 4 rows of the matrices.
//
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `matrix`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `maximum`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `may`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `module`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `mov`

```
.else
        vmovapf ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `movzx`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFge...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `multiplier`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `multiply`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `name`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `neg`

```
.LOutputMasked1xNBlock\@:
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `non`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## O

### `Optionally`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `operation`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `output`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `over`

```
    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## P

### `PTR`

```
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
        vaddpf  ymm8,ymm8,ymm4
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `PrefetchOffset`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Process`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ProcessCountM`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `packed`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `plus`

```

    rbx - Supplies the address into the matrix A data plus 2 rows.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `point`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `pop`

```
        mov     eax,r8d
        pop     r15
        pop     rbx
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `prefetch`

```
    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `processed`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `r10`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `r11`

```

    r11 - Supplies the address of matrix A.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `r15`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `r15b`

```
        jb      .LOutputMasked2xNBlock\@
        test    r15b,r15b                   # ZeroMode?
        jnz     .LStore2xNBlock\@
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `r8d`

```
        jb      .LProcessCountMLessThan4
        mov     r8d,4                      # return 4 rows handled
        ProcessCountM 4, Fallthrough
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rax`

```
.if \RowCount\() > 2
        lea     rbx,[rdx+rax*2]             # compute matrix C plus 2 rows
.endif
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rbx`

```

    rbx - Supplies the address into the matrix A data plus 2 rows.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rcx`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rdi`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rdx`

```
.if \RowCount\() > 2
        lea     rbx,[rdx+rax*2]             # compute matrix C plus 2 rows
.endif
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `reload`

```
        add     rdx,2*32                    # advance matrix C by 2 YMMWORDs
        mov     rdi,r11                     # reload matrix A
        cmp...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ret`

```
        jb      .LProcessCountMLessThan4
        mov     r8d,4                      # return 4 rows handled
        ProcessCountM 4, Fallthrough
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `return`

```
        jb      .LProcessCountMLessThan4
        mov     r8d,4                      # return 4 rows handled
        ProcessCountM 4, Fallthrough
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rip`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `row`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rows`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rsi`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `rsp`

```
        mov     r11,rdi
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Stores`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `scalar`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `see`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `shl`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `single`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `stack`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `sub`

```
        EmitIfCountGE \RowCount\(), 4, "vmulpf ymm15,ymm15,ymm2"
        sub     r9,2*.LFgemmYmmElementCount
        jb      .LOutputMasked2xNBlock\@
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `subtract`

```
.endif
        add     r9,.LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `supplies`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## T

### `The`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `This`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `test`

```
        jb      .LOutputMasked2xNBlock\@
        test    r15b,r15b                   # ZeroMode?
        jnz     .LStore2xNBlock\@
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `that`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `this`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `through`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `times`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `uses`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `using`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vaddpf`

```
        vmulpf  ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
        vaddpf  ymm8,ymm8,ymm4
        vmulpf  ymm5,ymm3,YMMWORD PTR [rsi+\VectorOffset\(...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `value`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernel label.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vbroadcastsf`

```
.if \RowCount\() == 1
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vmaskmovpf`

```
        jnz     .LStoreMasked1xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vmaskmovpf ymm8,ymm0,YMMWORD PTR [rdx]"
        EmitIfCountGE \RowCoun...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vmovapf`

```
.else
        vmovapf ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vmovdqu`

```
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*.LFgemmElementSize]
        test    r15b,r15b...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vmovsf`

```
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFgemmKernelFrame_alpha[rsp],xmm0
        vbroadcastsf ymm2,.LFgemmKern...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vmovupf`

```
.LStore2xNBlock\@:
        EmitIfCountGE \RowCount\(), 1, "vmovupf YMMWORD PTR [rdx],ymm8"
        EmitIfCountGE \RowCount\(), 1, "vmovupf YMMWORD PTR...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vmulpf`

```
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
        vaddpf  ymm8,ymm8,ymm4
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vxorpf`

```
.LProcessNextColumnLoop2xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxorpf xmm8,xmm8,xmm8"
        EmitIfCountGE \RowCount\(), 1, "vxorpf xmm9,xmm9,...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `vzeroupper`

```
.LExitKernel:
        vzeroupper
        mov     eax,r8d
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## X

### `xmm0`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `xmm10`

```
        EmitIfCountGE \RowCount\(), 1, "vxorpf xmm9,xmm9,xmm9"
        EmitIfCountGE \RowCount\(), 2, "vxorpf xmm10,xmm10,xmm10"
        EmitIfCountGE...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `xmm11`

```
        EmitIfCountGE \RowCount\(), 2, "vxorpf xmm10,xmm10,xmm10"
        EmitIfCountGE \RowCount\(), 2, "vxorpf xmm11,xmm11,xmm11"
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `xmm12`

```
        EmitIfCountGE \RowCount\(), 2, "vxorpf xmm11,xmm11,xmm11"
        EmitIfCountGE \RowCount\(), 3, "vxorpf xmm12,xmm12,xmm12"
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `xmm13`

```
        EmitIfCountGE \RowCount\(), 3, "vxorpf xmm12,xmm12,xmm12"
        EmitIfCountGE \RowCount\(), 3, "vxorpf xmm13,xmm13,xmm13"
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `xmm14`

```
        EmitIfCountGE \RowCount\(), 3, "vxorpf xmm13,xmm13,xmm13"
        EmitIfCountGE \RowCount\(), 4, "vxorpf xmm14,xmm14,xmm14"
        EmitIfCoun...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `xmm15`

```
        EmitIfCountGE \RowCount\(), 4, "vxorpf xmm14,xmm14,xmm14"
        EmitIfCountGE \RowCount\(), 4, "vxorpf xmm15,xmm15,xmm15"
        ComputeBlo...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `xmm8`

```
.LProcessNextColumnLoop2xN\@:
        EmitIfCountGE \RowCount\(), 1, "vxorpf xmm8,xmm8,xmm8"
        EmitIfCountGE \RowCount\(), 1, "vxorpf xmm9,xmm9,...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `xmm9`

```
        EmitIfCountGE \RowCount\(), 1, "vxorpf xmm8,xmm8,xmm8"
        EmitIfCountGE \RowCount\(), 1, "vxorpf xmm9,xmm9,xmm9"
        EmitIfCountGE \R...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## Y

### `YMMWORD`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `YMMWORDs`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm0`

```
.else
        vmovapf ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm1`

```

    ymm8-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm10`

```
        EmitIfCountGE \RowCount\(), 2, "vmulpf ymm6,ymm3,ymm0"
        EmitIfCountGE \RowCount\(), 2, "vaddpf ymm10,ymm10,ymm6"
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm11`

```
        EmitIfCountGE \RowCount\(), 2, "vmulpf ymm7,ymm3,ymm1"
        EmitIfCountGE \RowCount\(), 2, "vaddpf ymm11,ymm11,ymm7"
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm12`

```
        EmitIfCountGE \RowCount\(), 3, "vmulpf ymm4,ymm3,ymm0"
        EmitIfCountGE \RowCount\(), 3, "vaddpf ymm12,ymm12,ymm4"
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm13`

```
        EmitIfCountGE \RowCount\(), 3, "vmulpf ymm5,ymm3,ymm1"
        EmitIfCountGE \RowCount\(), 3, "vaddpf ymm13,ymm13,ymm5"
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm14`

```
        EmitIfCountGE \RowCount\(), 4, "vmulpf ymm6,ymm3,ymm0"
        EmitIfCountGE \RowCount\(), 4, "vaddpf ymm14,ymm14,ymm6"
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm15`

```

    ymm8-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm2`

```
        ComputeBlockAvxLoop ComputeBlockAvxBy16, \RowCount\()
        EmitIfCountGE \RowCount\(), 1, "vmulpf ymm8,ymm8,ymm2"
        EmitIfCountGE \Ro...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm3`

```
.if \RowCount\() == 1
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm4`

```
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vmulpf  ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
        vaddpf  ymm8,ymm8,ymm4
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm5`

```
        vaddpf  ymm8,ymm8,ymm4
        vmulpf  ymm5,ymm3,YMMWORD PTR [rsi+\VectorOffset\()+32]
        vaddpf  ymm9,ymm9,ymm5
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm6`

```
        EmitIfCountGE \RowCount\(), 2, "vbroadcastsf ymm3,[rdi+r10+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 2, "vmulpf ymm6,ymm3,ymm0...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm7`

```
        EmitIfCountGE \RowCount\(), 2, "vaddpf ymm10,ymm10,ymm6"
        EmitIfCountGE \RowCount\(), 2, "vmulpf ymm7,ymm3,ymm1"
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm8`

```

    ymm8-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `ymm9`

```
        vmulpf  ymm5,ymm3,YMMWORD PTR [rsi+\VectorOffset\()+32]
        vaddpf  ymm9,ymm9,ymm5
.else
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


## Z

### `ZeroMode`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)

### `zero`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelAvxCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
