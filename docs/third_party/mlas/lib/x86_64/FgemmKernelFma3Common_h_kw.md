# Keywords Index: FgemmKernelFma3Common.h

**Source:** `third_party/mlas/lib/x86_64/FgemmKernelFma3Common.h`
**Total Keywords:** 260

---


## A

### `AVX`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Alpha`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `above`

```
.endif
        add     r9,.LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `accumulated`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `accumulates`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `accumulators`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `actual`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `add`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `address`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `advance`

```
        EmitIfCountGE \RowCount\(), 6, "vmovupf YMMWORD PTR [rbx+rax*2+32],ymm15"
        add     rdx,2*32                    # advance matrix C by 2 ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `advancing`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `alpha`

```
        ComputeBlockLoop \ComputeBlock\(), \RowCount\(), \RowCount\() > 3
        vbroadcastsf ymm2,[rsp+.LFgemmKernelFrame_alpha]
.if \RowCount\() > ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `and`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `argument`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## B

### `BYTE`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFge...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `BroadcastOffset`

```

    BroadcastOffset - Supplies the byte offset from matrix A to fetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `been`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `blank`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `block`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `byte`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `bytes`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## C

### `C_UNDERSCORE`

```
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*.LFgemmElementSize]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ComputeBlock`

```

        .macro ComputeBlockFma3By2 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ComputeBlockFma3By1`

```

        .macro ComputeBlockFma3By1 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ComputeBlockFma3By2`

```

        .macro ComputeBlockFma3By2 RowCount, VectorOffset, BroadcastOffset, PrefetchOffset

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ComputeBlockFma3Loop`

```

        .macro ComputeBlockFma3Loop ComputeBlock, RowCount

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ComputeBlockLoop`

```
.endif
        ComputeBlockLoop \ComputeBlock\(), \RowCount\(), \RowCount\() > 3
        vbroadcastsf ymm2,[rsp+.LFgemmKernelFrame_alpha]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `CountK`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `CountM`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `CountN`

```
        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `can`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `cmp`

```

        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `code`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `columns`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `compute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `convert`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `correct`

```
.endif
        add     r9,.LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## D

### `DGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `data`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `definition`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `depends`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `dimension`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## E

### `EmitIfCountGE`

```
        vmovapf ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]
        EmitIfCountGE \RowCount\(), 1, "vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]"
      ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ExitKernelAndZeroUpper`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `eax`

```
.LExitKernel:
        mov     eax,r8d
        pop     r15
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `elements`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `else`

```
        vfmadd231pf ymm5,ymm3,YMMWORD PTR [rsi+\VectorOffset\()+32]
.else
        vmovapf ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `endif`

```
        prefetcht0 [rsi+\VectorOffset\()+\PrefetchOffset\()]
.endif
.if \RowCount\() == 1
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `execute`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY \FunctionName\()

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Fallthrough`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `FgemmKernelFma3Common`

```

    FgemmKernelFma3Common.h

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `FgemmKernelFma3Function`

```

        .macro FgemmKernelFma3Function FunctionName

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `FunctionName`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `fall`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `false`

```
    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `fetch`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `first`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `fixed`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `floating`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `for`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `frame`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `from`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `function`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `fused`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## G

### `GEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `generated`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `generates`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## H

### `handled`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `has`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## I

### `Implicit`

```

Implicit Arguments:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ifb`

```
        EmitIfCountGE \RowCount\(), 6, "vmaskmovpf YMMWORD PTR [rbx+rax*2],ymm0,ymm15"
.ifb \Fallthrough\()
        jmp     .LExitKernelAndZeroUpper
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ifnb`

```

.ifnb \PrefetchOffset\()
        prefetcht0 [rsi+\VectorOffset\()+\PrefetchOffset\()]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `implementation`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `implements`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `initialized`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `inner`

```

    This macro generates the inner kernel to compute matrix multiplication.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `instructions`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `into`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `invocation`

```
        matrix A and matrix C. The actual number of rows handled for this
        invocation depends on the kernel implementation.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `iterate`

```
    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## J

### `jbe`

```
        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `jmp`

```
        EmitIfCountGE \RowCount\(), 6, "vfmadd213pf ymm15,ymm2,YMMWORD PTR [rbx+rax*2+32]"
        jmp     .LStore2xNBlock\@

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `jnz`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `kernels`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## L

### `LExitKernel`

```
        test    r9,r9
        jz      .LExitKernel

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LExitKernelAndZeroUpper`

```
        EmitIfCountGE \RowCount\(), 6, "vmovupf YMMWORD PTR [rbx+rax*2],ymm15"
        jmp     .LExitKernelAndZeroUpper

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LFgemmElementShift`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LFgemmElementSize`

```
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*.LFgemmElementSize]
        test    r15b,r15b...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LFgemmKernelFrame_ZeroMode`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFge...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LFgemmKernelFrame_alpha`

```
        ComputeBlockLoop \ComputeBlock\(), \RowCount\(), \RowCount\() > 3
        vbroadcastsf ymm2,[rsp+.LFgemmKernelFrame_alpha]
.if \RowCount\() > ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LFgemmKernelFrame_lda`

```
        mov     r11,rdi
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LFgemmKernelFrame_ldc`

```
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFrame_ldc[rsp]
        shl     rax,.LFgemmElementS...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LFgemmYmmElementCount`

```

        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LMultiplyAlpha1xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha1xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LMultiplyAlpha2xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LMultiplyAlphaMasked1xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlphaMasked1xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vmaskm...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LMultiplyAlphaMasked2xNBlock`

```
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlphaMasked2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LOutputMasked1xNBlock`

```
        cmp     r9,.LFgemmYmmElementCount
        jb      .LOutputMasked1xNBlock\@
        test    r15b,r15b                   # ZeroMode?
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LOutputMasked2xNBlock`

```
        sub     r9,2*.LFgemmYmmElementCount
        jb      .LOutputMasked2xNBlock\@
        test    r15b,r15b                   # ZeroMode?
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LProcessCountM1`

```
        cmp     r8,1
        je      .LProcessCountM1

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LProcessCountM2`

```

.LProcessCountM2:
        ProcessCountM 2
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LProcessCountM3`

```
        ja      .LProcessCountM4
        je      .LProcessCountM3
        cmp     r8,1
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LProcessCountM4`

```
        cmp     r8,3
        ja      .LProcessCountM4
        je      .LProcessCountM3
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LProcessCountM5`

```
        ja      .LProcessCountM6
        je      .LProcessCountM5
        cmp     r8,3
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LProcessCountM6`

```
        cmp     r8,5
        ja      .LProcessCountM6
        je      .LProcessCountM5
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LProcessNextColumnLoop2xN`

```

.LProcessNextColumnLoop2xN\@:
        ComputeBlockFma3Loop ComputeBlockFma3By2, \RowCount\()
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LProcessRemainingCountN`

```
        cmp     r9,.LFgemmYmmElementCount
        jbe     .LProcessRemainingCountN\@

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LStore1xNBlock`

```
        EmitIfCountGE \RowCount\(), 6, "vfmadd213pf ymm15,ymm2,YMMWORD PTR [rbx+rax*2]"
        jmp     .LStore1xNBlock\@

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LStore2xNBlock`

```
        EmitIfCountGE \RowCount\(), 6, "vfmadd213pf ymm15,ymm2,YMMWORD PTR [rbx+rax*2+32]"
        jmp     .LStore2xNBlock\@

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LStoreMasked1xNBlock`

```
        EmitIfCountGE \RowCount\(), 6, "vfmadd213pf ymm15,ymm2,ymm14"
        jmp     .LStoreMasked1xNBlock\@

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `LStoreMasked2xNBlock`

```
        EmitIfCountGE \RowCount\(), 6, "vfmadd213pf ymm14,ymm2,YMMWORD PTR [rbx+rax*2]"
        jmp     .LStoreMasked2xNBlock\@

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `label`

```
    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `lda`

```

    lda - Supplies the first dimension of matrix A.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ldc`

```

    ldc - Supplies the first dimension of matrix C.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `lea`

```
.if \RowCount\() > 3
        lea     rbx,[r10*2+r10]
        add     rbx,rdi                     # compute matrix A plus 3 rows
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `length`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `MlasMaskMoveTableAvx`

```
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*.LFgemmElementSize]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `MlasSgemmCopyPackB`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `MlasSgemmTransposePackB`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `macro`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `matrices`

```
//
// Process CountM rows of the matrices.
//
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `matrix`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `maximum`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `may`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `module`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `mov`

```
.else
        vmovapf ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `movzx`

```
        shl     rax,.LFgemmElementShift     # convert ldc to bytes
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFge...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `multiple`

```

    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `multiplication`

```

    This macro generates code to compute matrix multiplication for a fixed set
    of rows.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `multiplier`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `multiplies`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `multiply`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `must`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `name`

```

    FunctionName - Supplies the name for the generated function.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `neg`

```
.LOutputMasked1xNBlock\@:
        neg     r9
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `non`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `number`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## O

### `Optionally`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `offset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `operation`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `output`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `over`

```
    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## P

### `PTR`

```
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
        vfmadd231pf ymm5,ymm3,YMM...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `PrefetchOffset`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Process`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ProcessCountM`

```

        .macro ProcessCountM RowCount, Fallthrough

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `packed`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `plus`

```

    rbx - Supplies the address into the matrix A data plus 3 rows.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `point`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `pointers`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `pop`

```
        mov     eax,r8d
        pop     r15
        pop     rbx
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `prefetch`

```
    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `prefetcht0`

```
.ifnb \PrefetchOffset\()
        prefetcht0 [rsi+\VectorOffset\()+\PrefetchOffset\()]
.endif
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `process`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `processed`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## R

### `Restore`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Returns`

```

    Returns the number of rows handled.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `RowCount`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `r10`

```

    r10 - Supplies the length in bytes of a row from matrix A.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `r11`

```

    r11 - Supplies the address of matrix A.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `r15`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `r15b`

```
        jb      .LOutputMasked2xNBlock\@
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha2xNBlock\@
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `r8d`

```
.LProcessCountM6:
        mov     r8d,6                       # return 6 rows handled
        ProcessCountM 6, Fallthrough
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rax`

```
.if \RowCount\() > 3
        lea     rbx,[rax*2+rax]
        add     rbx,rdx                     # compute matrix C plus 3 rows
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rbx`

```

    rbx - Supplies the address into the matrix A data plus 3 rows.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rcx`

```

    rcx - Supplies the number of columns from matrix A and the number of rows
        from matrix B to iterate over.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rdi`

```

    rdi - Supplies the address into the matrix A data.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rdx`

```
        lea     rbx,[rax*2+rax]
        add     rbx,rdx                     # compute matrix C plus 3 rows
.endif
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `registers`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `reload`

```
        add     rdx,2*32                    # advance matrix C by 2 YMMWORDs
        mov     rdi,r11                     # reload matrix A
        vze...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ret`

```
.LProcessCountM6:
        mov     r8d,6                       # return 6 rows handled
        ProcessCountM 6, Fallthrough
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `return`

```
.LProcessCountM6:
        mov     r8d,6                       # return 6 rows handled
        ProcessCountM 6, Fallthrough
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rip`

```

Macro Description:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `row`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rows`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rsi`

```

    rsi - Supplies the address into the matrix B data.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `rsp`

```
        ComputeBlockLoop \ComputeBlock\(), \RowCount\(), \RowCount\() > 3
        vbroadcastsf ymm2,[rsp+.LFgemmKernelFrame_alpha]
.if \RowCount\() > ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Stores`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `Supplies`

```

    RowCount - Supplies the number of rows to process.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `scalar`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `see`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `set`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `shl`

```
        mov     r10,.LFgemmKernelFrame_lda[rsp]
        shl     r10,.LFgemmElementShift     # convert lda to bytes
        mov     rax,.LFgemmKernelFr...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `single`

```

    ComputeBlock - Supplies the macro to compute a single block.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `stack`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `sub`

```
        EmitIfCountGE \RowCount\(), 6, "prefetcht0 [rbx+rax*2+64]"
        sub     r9,2*.LFgemmYmmElementCount
        jb      .LOutputMasked2xNBlock\...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `subtract`

```
.endif
        add     r9,.LFgemmYmmElementCount   # correct for over-subtract above

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `supplies`

```

    PrefetchOffset - Optionally supplies the byte offset from matrix B to
        prefetch elements.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## T

### `The`

```

    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `This`

```

    This module implements the kernels for the floating point matrix/matrix
    multiply operation (SGEMM and DGEMM).
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `test`

```
        jb      .LOutputMasked2xNBlock\@
        test    r15b,r15b                   # ZeroMode?
        jnz     .LMultiplyAlpha2xNBlock\@
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `that`

```

    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `this`

```
    CountM (r8) - Supplies the maximum number of rows that can be processed for
        matrix A and matrix C. The actual number of rows handled for t...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `through`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `times`

```
    This macro generates code to execute the block compute macro multiple
    times and advancing the matrix A and matrix B data pointers.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `true`

```

    ZeroMode - Supplies true if the output matrix must be zero initialized,
        else false if the output matrix is accumulated into.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `uses`

```

    This implementation uses AVX fused multiply/add instructions.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `using`

```
    B (rsi) - Supplies the address of matrix B. The matrix data has been packed
        using MlasSgemmCopyPackB or MlasSgemmTransposePackB.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `VectorOffset`

```

    VectorOffset - Supplies the byte offset from matrix B to fetch elements.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `value`

```

    Fallthrough - Supplies a non-blank value if the macro may fall through to
        the ExitKernelAndZeroUpper label.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vbroadcastsf`

```
.if \RowCount\() == 1
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vfmadd213pf`

```
        jnz     .LMultiplyAlpha2xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vfmadd213pf ymm4,ymm2,YMMWORD PTR [rdx]"
        EmitIfCountGE \RowC...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vfmadd231pf`

```
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
        vfmadd231pf ymm5,ymm3,YMM...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vmaskmovpf`

```
        jnz     .LMultiplyAlphaMasked1xNBlock\@
        EmitIfCountGE \RowCount\(), 1, "vmaskmovpf ymm4,ymm0,YMMWORD PTR [rdx]"
        EmitIfCountGE ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vmovapf`

```
.else
        vmovapf ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vmovdqu`

```
        lea     rdi,C_UNDERSCORE(MlasMaskMoveTableAvx)[rip+8*4]
        vmovdqu ymm0,YMMWORD PTR [rdi+r9*.LFgemmElementSize]
        test    r15b,r15b...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vmovsf`

```
        movzx   r15,BYTE PTR .LFgemmKernelFrame_ZeroMode[rsp]
        vmovsf  .LFgemmKernelFrame_alpha[rsp],xmm0
        vzeroall
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vmovupf`

```
.LStore2xNBlock\@:
        EmitIfCountGE \RowCount\(), 1, "vmovupf YMMWORD PTR [rdx],ymm4"
        EmitIfCountGE \RowCount\(), 1, "vmovupf YMMWORD PTR...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vmulpf`

```
.LMultiplyAlpha2xNBlock\@:
        EmitIfCountGE \RowCount\(), 1, "vmulpf ymm4,ymm4,ymm2"
                                            # multiply by al...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `volatile`

```
//
// Restore non-volatile registers and return.
//
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vzeroall`

```
        mov     rdi,r11                     # reload matrix A
        vzeroall
        cmp     r9,.LFgemmYmmElementCount
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `vzeroupper`

```
.LExitKernelAndZeroUpper:
        vzeroupper

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## X

### `xmm0`

```

    Alpha (xmm0) - Supplies the scalar alpha multiplier (see GEMM definition).

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## Y

### `YMMWORD`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `YMMWORDs`

```

    This macro multiplies and accumulates for 2 YMMWORDs by N rows of the output
    matrix.
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm0`

```
.else
        vmovapf ymm0,YMMWORD PTR [rsi+\VectorOffset\()]
        vmovapf ymm1,YMMWORD PTR [rsi+\VectorOffset\()+32]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm1`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm10`

```
        EmitIfCountGE \RowCount\(), 4, "vbroadcastsf ymm3,[rbx+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 4, "vfmadd231pf ymm10,ymm3,ym...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm11`

```
        EmitIfCountGE \RowCount\(), 4, "vfmadd231pf ymm10,ymm3,ymm0"
        EmitIfCountGE \RowCount\(), 4, "vfmadd231pf ymm11,ymm3,ymm1"
        Emit...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm12`

```
        EmitIfCountGE \RowCount\(), 5, "vbroadcastsf ymm3,[rbx+r10+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 5, "vfmadd231pf ymm12,ymm...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm13`

```
        EmitIfCountGE \RowCount\(), 5, "vfmadd231pf ymm12,ymm3,ymm0"
        EmitIfCountGE \RowCount\(), 5, "vfmadd231pf ymm13,ymm3,ymm1"
        Emit...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm14`

```
        EmitIfCountGE \RowCount\(), 6, "vbroadcastsf ymm3,[rbx+r10*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 6, "vfmadd231pf ymm14,y...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm15`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm2`

```
        ComputeBlockLoop \ComputeBlock\(), \RowCount\(), \RowCount\() > 3
        vbroadcastsf ymm2,[rsp+.LFgemmKernelFrame_alpha]
.if \RowCount\() > ...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm3`

```
.if \RowCount\() == 1
        vbroadcastsf ymm3,[rdi+\BroadcastOffset\()]
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm4`

```

    ymm4-ymm15 - Supplies the block accumulators.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm5`

```
        vfmadd231pf ymm4,ymm3,YMMWORD PTR [rsi+\VectorOffset\()]
        vfmadd231pf ymm5,ymm3,YMMWORD PTR [rsi+\VectorOffset\()+32]
.else
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm6`

```
        EmitIfCountGE \RowCount\(), 2, "vbroadcastsf ymm3,[rdi+r10+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 2, "vfmadd231pf ymm6,ymm3...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm7`

```
        EmitIfCountGE \RowCount\(), 2, "vfmadd231pf ymm6,ymm3,ymm0"
        EmitIfCountGE \RowCount\(), 2, "vfmadd231pf ymm7,ymm3,ymm1"
        EmitIf...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm8`

```
        EmitIfCountGE \RowCount\(), 3, "vbroadcastsf ymm3,[rdi+r10*2+\BroadcastOffset\()]"
        EmitIfCountGE \RowCount\(), 3, "vfmadd231pf ymm8,ym...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `ymm9`

```
        EmitIfCountGE \RowCount\(), 3, "vfmadd231pf ymm8,ymm3,ymm0"
        EmitIfCountGE \RowCount\(), 3, "vfmadd231pf ymm9,ymm3,ymm1"
        EmitIf...
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


## Z

### `ZeroMode`

```

    r15 - Stores the ZeroMode argument from the stack frame.

```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)

### `zero`

```
        mov     rdi,r11                     # reload matrix A
        vzeroall
        cmp     r9,.LFgemmYmmElementCount
```

[↑ Back to docs](FgemmKernelFma3Common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
