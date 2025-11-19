# Keywords Index: DgemmKernelSse2.asm

**Source:** `third_party/mlas/lib/amd64/DgemmKernelSse2.asm`
**Total Keywords:** 175

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `AccumulateAndStoreBlock`

```
        jb      OutputPartial8xNBlock
        AccumulateAndStoreBlock RowCount, 4
        add     r8,8*8                      ; advance matrix C by 8 ...
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Alpha`

```
Output8xNBlock:
        movsd   xmm2,QWORD PTR FgemmKernelFrame.Alpha[rsp]
        movlhps xmm2,xmm2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `above`

```
OutputPartial8xNBlock:
        add     rbp,8                       ; correct for over-subtract above
        cmp     ebp,2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `accumulates`

```
;
;   This macro multiplies and accumulates for a 8xN block of the output matrix.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `accumulators`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `add`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `addpd`

```
        mulpd   xmm5,xmm0
        addpd   xmm8,xmm4
        addpd   xmm9,xmm5
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `address`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `addsd`

```
        jnz     SkipAccumulateOutput1xN
        EmitIfCountGE RowCount, 1, <addsd xmm8,QWORD PTR [r8]>
        EmitIfCountGE RowCount, 2, <addsd xmm12...
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `advance`

```
        ComputeBlockSseBy8 RowCount
        add     rdx,8*8                     ; advance matrix B by 8 columns
        add     rcx,8                 ...
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `alpha`

```
        EmitIfCountGE RowCount, 1, <mulpd xmm8,xmm2>
                                            ; multiply by alpha
        EmitIfCountGE RowCount, 1...
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `and`

```
;
;   This macro multiplies and accumulates for a 8xN block of the output matrix.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `argument`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `asm`

```
;
;   DgemmKernelSse2.asm
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## B

### `blank`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `block`

```
;
;   This macro multiplies and accumulates for a 8xN block of the output matrix.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `bytes`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## C

### `Compute8xNBlockBy1Loop`

```
        LOCAL   ProcessNextColumnLoop8xN
        LOCAL   Compute8xNBlockBy1Loop
        LOCAL   Output8xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `ComputeBlockSseBy8`

```

ComputeBlockSseBy8 MACRO RowCount

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `CountK`

```
        EmitIfCountGE RowCount, 2, <xorpd xmm15,xmm15>
        mov     rdi,r9                      ; reload CountK

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `check`

```
        AccumulateAndStoreBlock RowCount, 3
        test    ebp,1                       ; check if remaining count is small
        jz      ExitKernel
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `cmp`

```
        add     rbp,8                       ; correct for over-subtract above
        cmp     ebp,2
        jb      OutputPartial1xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `code`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `column`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `columns`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `compute`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `correct`

```
OutputPartial8xNBlock:
        add     rbp,8                       ; correct for over-subtract above
        cmp     ebp,2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `count`

```
        AccumulateAndStoreBlock RowCount, 3
        test    ebp,1                       ; check if remaining count is small
        jz      ExitKernel
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## D

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `DgemmKernelCommon`

```
INCLUDE mlasi.inc
INCLUDE DgemmKernelCommon.inc
INCLUDE FgemmKernelSse2Common.inc
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `DgemmKernelSse2`

```
;
;   DgemmKernelSse2.asm
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Double`

```

FgemmKernelSse2Function Double

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `data`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `dec`

```
        add     rcx,8                       ; advance matrix A by 1 column
        dec     rdi
        jne     Compute8xNBlockBy1Loop
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `double`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `down`

```
        EmitIfCountGE RowCount, 1, <movapd xmm8,xmm11>
                                            ; shift remaining elements down
        EmitIfCount...
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## E

### `END`

```
        movapd  xmm7,xmm5
ENDIF
        mulpd   xmm4,xmm0
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `ENDIF`

```
        movapd  xmm7,xmm5
ENDIF
        mulpd   xmm4,xmm0
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `EmitIfCountGE`

```
ProcessNextColumnLoop8xN:
        EmitIfCountGE RowCount, 1, <xorpd xmm8,xmm8>
        EmitIfCountGE RowCount, 1, <xorpd xmm9,xmm9>
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `ExitKernel`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `ebp`

```
        add     rbp,8                       ; correct for over-subtract above
        cmp     ebp,2
        jb      OutputPartial1xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `elements`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## F

### `Fallthrough`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `FgemmKernelFrame`

```
Output8xNBlock:
        movsd   xmm2,QWORD PTR FgemmKernelFrame.Alpha[rsp]
        movlhps xmm2,xmm2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `FgemmKernelSse2Common`

```
INCLUDE DgemmKernelCommon.inc
INCLUDE FgemmKernelSse2Common.inc
        .list
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `FgemmKernelSse2Function`

```

FgemmKernelSse2Function Double

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `fall`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `fixed`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `four`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `frame`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `from`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## G

### `GEMM`

```
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Generate`

```
;
; Generate the GEMM kernel.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `generates`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## I

### `IFB`

```
        EmitIfCountGE RowCount, 2, <movsd QWORD PTR [r8+rax],xmm12>
IFB <Fallthrough>
        jmp     ExitKernel
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE DgemmKernelCommon.inc
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Implicit`

```
;
; Implicit Arguments:
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `implementation`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE DgemmKernelCommon.inc
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `instructions`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `into`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `iterate`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## J

### `jmp`

```
        jnz     ProcessNextColumnLoop8xN
        jmp     ExitKernel

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `jne`

```
        dec     rdi
        jne     Compute8xNBlockBy1Loop

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `jnz`

```
        test    rbp,rbp
        jnz     ProcessNextColumnLoop8xN
        jmp     ExitKernel
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## L

### `LOCAL`

```

        LOCAL   ProcessNextColumnLoop8xN
        LOCAL   Compute8xNBlockBy1Loop
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `label`

```
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `length`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `loaded`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## M

### `MACRO`

```

ComputeBlockSseBy8 MACRO RowCount

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `macro`

```
;
;   This macro multiplies and accumulates for a 8xN block of the output matrix.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `may`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE DgemmKernelCommon.inc
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `mov`

```

        movapd  xmm4,XMMWORD PTR [rdx]
        movapd  xmm5,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `movapd`

```

        movapd  xmm4,XMMWORD PTR [rdx]
        movapd  xmm5,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `movlhps`

```
        EmitIfCountGE RowCount, 1, <movsd xmm0,QWORD PTR [rcx]>
        EmitIfCountGE RowCount, 1, <movlhps xmm0,xmm0>
        EmitIfCountGE RowCount,...
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `movsd`

```
Compute8xNBlockBy1Loop:
        EmitIfCountGE RowCount, 1, <movsd xmm0,QWORD PTR [rcx]>
        EmitIfCountGE RowCount, 1, <movlhps xmm0,xmm0>
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `mulpd`

```
ENDIF
        mulpd   xmm4,xmm0
        mulpd   xmm5,xmm0
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `multiplication`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `multiplies`

```
;
;   This macro multiplies and accumulates for a 8xN block of the output matrix.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `non`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `number`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## O

### `Output`

```
        LOCAL   Compute8xNBlockBy1Loop
        LOCAL   Output8xNBlock
        LOCAL   OutputPartial8xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Output8xNBlock`

```
        LOCAL   Compute8xNBlockBy1Loop
        LOCAL   Output8xNBlock
        LOCAL   OutputPartial8xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `OutputPartial1xNBlock`

```
        LOCAL   OutputPartialLessThan4xNBlock
        LOCAL   OutputPartial1xNBlock
        LOCAL   SkipAccumulateOutput1xN
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `OutputPartial8xNBlock`

```
        LOCAL   Output8xNBlock
        LOCAL   OutputPartial8xNBlock
        LOCAL   OutputPartialLessThan6xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `OutputPartialLessThan4xNBlock`

```
        LOCAL   OutputPartialLessThan6xNBlock
        LOCAL   OutputPartialLessThan4xNBlock
        LOCAL   OutputPartial1xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `OutputPartialLessThan6xNBlock`

```
        LOCAL   OutputPartial8xNBlock
        LOCAL   OutputPartialLessThan6xNBlock
        LOCAL   OutputPartialLessThan4xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `one`

```
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `output`

```
;
;   This macro multiplies and accumulates for a 8xN block of the output matrix.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `over`

```
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## P

### `PTR`

```

        movapd  xmm4,XMMWORD PTR [rdx]
        movapd  xmm5,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `ProcessCountM`

```

ProcessCountM MACRO RowCount, Fallthrough

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `ProcessNextColumnLoop8xN`

```

        LOCAL   ProcessNextColumnLoop8xN
        LOCAL   Compute8xNBlockBy1Loop
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `partial`

```
;
; Output a partial 8xN block to the matrix.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `plus`

```
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `process`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## Q

### `QWORD`

```
Compute8xNBlockBy1Loop:
        EmitIfCountGE RowCount, 1, <movsd xmm0,QWORD PTR [rcx]>
        EmitIfCountGE RowCount, 1, <movlhps xmm0,xmm0>
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## R

### `RowCount`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `r10`

```
;
;   r10 - Supplies the length in bytes of a row from matrix A.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `r15`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `r15b`

```
OutputPartial1xNBlock:
        test    r15b,r15b                   ; ZeroMode?
        jnz     SkipAccumulateOutput1xN
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rax`

```
;
;   rax - Supplies the length in bytes of a row from matrix C.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rbp`

```
;
;   rbp - Supplies the number of columns from matrix B and matrix C to iterate
;       over.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rcx`

```
;
;   rcx - Supplies the address of matrix A.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rdi`

```
        EmitIfCountGE RowCount, 2, <xorpd xmm15,xmm15>
        mov     rdi,r9                      ; reload CountK

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rdx`

```
;
;   rdx - Supplies the address into the matrix B data.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `reload`

```
        EmitIfCountGE RowCount, 2, <xorpd xmm15,xmm15>
        mov     rdi,r9                      ; reload CountK

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `remaining`

```
        AccumulateAndStoreBlock RowCount, 3
        test    ebp,1                       ; check if remaining count is small
        jz      ExitKernel
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `row`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rows`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rsi`

```
;
;   rsi - Supplies the address of matrix A.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `rsp`

```
Output8xNBlock:
        movsd   xmm2,QWORD PTR FgemmKernelFrame.Alpha[rsp]
        movlhps xmm2,xmm2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `SSE2`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `SkipAccumulateOutput1xN`

```
        LOCAL   OutputPartial1xNBlock
        LOCAL   SkipAccumulateOutput1xN

```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Stores`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `Supplies`

```
;
;   RowCount - Supplies the number of rows to process.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `set`

```
;
;   This macro generates code to compute matrix multiplication for a fixed set
;   of rows.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `shift`

```
        EmitIfCountGE RowCount, 1, <movapd xmm8,xmm11>
                                            ; shift remaining elements down
        EmitIfCount...
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `small`

```
        AccumulateAndStoreBlock RowCount, 3
        test    ebp,1                       ; check if remaining count is small
        jz      ExitKernel
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `stack`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `sub`

```
        EmitIfCountGE RowCount, 2, <mulpd xmm15,xmm2>
        sub     rbp,8
        jb      OutputPartial8xNBlock
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `subtract`

```
OutputPartial8xNBlock:
        add     rbp,8                       ; correct for over-subtract above
        cmp     ebp,2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## T

### `This`

```
;
;   This module implements the kernels for the double precision matrix/matrix
;   multiply operation (SGEMM).
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `test`

```
        mov     rcx,rsi                     ; reload matrix A
        test    rbp,rbp
        jnz     ProcessNextColumnLoop8xN
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `through`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `uses`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## V

### `value`

```
;
;   Fallthrough - Supplies a non-blank value if the macro may fall through to
;       the ExitKernel label.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## X

### `XMMWORD`

```

        movapd  xmm4,XMMWORD PTR [rdx]
        movapd  xmm5,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm0`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm1`

```
;
;   xmm0-xmm1 - Supplies up to four elements loaded from matrix A and matrix A
;       plus one row.
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm10`

```
        mulpd   xmm5,xmm0
        addpd   xmm10,xmm4
        addpd   xmm11,xmm5
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm11`

```
        addpd   xmm10,xmm4
        addpd   xmm11,xmm5
IF RowCount EQ 2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm12`

```
        mulpd   xmm7,xmm1
        addpd   xmm12,xmm6
        addpd   xmm13,xmm7
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm13`

```
        addpd   xmm12,xmm6
        addpd   xmm13,xmm7
ENDIF
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm14`

```
        mulpd   xmm7,xmm1
        addpd   xmm14,xmm6
        addpd   xmm15,xmm7
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm15`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm2`

```
Output8xNBlock:
        movsd   xmm2,QWORD PTR FgemmKernelFrame.Alpha[rsp]
        movlhps xmm2,xmm2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm4`

```

        movapd  xmm4,XMMWORD PTR [rdx]
        movapd  xmm5,XMMWORD PTR [rdx+16]
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm5`

```
        movapd  xmm4,XMMWORD PTR [rdx]
        movapd  xmm5,XMMWORD PTR [rdx+16]
IF RowCount EQ 2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm6`

```
IF RowCount EQ 2
        movapd  xmm6,xmm4
        movapd  xmm7,xmm5
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm7`

```
        movapd  xmm6,xmm4
        movapd  xmm7,xmm5
ENDIF
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm8`

```
;
;   xmm8-xmm15 - Supplies the block accumulators.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xmm9`

```
        addpd   xmm8,xmm4
        addpd   xmm9,xmm5
IF RowCount EQ 2
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)

### `xorpd`

```
ProcessNextColumnLoop8xN:
        EmitIfCountGE RowCount, 1, <xorpd xmm8,xmm8>
        EmitIfCountGE RowCount, 1, <xorpd xmm9,xmm9>
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


## Z

### `ZeroMode`

```
;
;   r15 - Stores the ZeroMode argument from the stack frame.
;
```

[↑ Back to docs](DgemmKernelSse2_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
