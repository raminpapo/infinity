# Keywords Index: SgemmKernelM1Avx.asm

**Source:** `third_party/mlas/lib/amd64/SgemmKernelM1Avx.asm`
**Total Keywords:** 225

---


## A

### `AVX`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `accumulate`

```
;
; Compute the initial results mask for zeroing or accumulate mode.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `accumulators`

```
ProcessRowLoop4:
        vxorps  xmm2,xmm2,xmm2              ; clear row accumulators
        vxorps  xmm3,xmm3,xmm3
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `add`

```
;
;   A (rcx) - Supplies the address of matrix A.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `address`

```
;
;   A (rcx) - Supplies the address of matrix A.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `advance`

```
        vbroadcastss ymm5,DWORD PTR [rcx+12]
        add     rcx,4*4                     ; advance matrix A by 4 columns
        lea     r11,[rdx+rbx*...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `alloc_stack`

```
        push_reg rsi
        alloc_stack (SgemmKernelM1Frame.SavedRsi)
        save_xmm128 xmm6,SgemmKernelM1Frame.SavedXmm6
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `and`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `are`

```
;
;   The elements in matrix B are not transposed.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `asm`

```
;
;   SgemmKernelM1Avx.asm
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Beta`

```
        ldb QWORD ?
        Beta QWORD ?

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `beta`

```
;
;   Beta - Supplies the scalar beta multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `bytes`

```
        mov     rbx,SgemmKernelM1Frame.ldb[rsp]
        shl     rbx,2                       ; convert ldb to bytes
        mov     r10,r8
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## C

### `Compute`

```
;
; Compute the initial results mask for zeroing or accumulate mode.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `CountK`

```
;
;   CountK (r9) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `CountN`

```
        PreviousP4Home QWORD ?
        CountN QWORD ?
        ldb QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `case`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `clear`

```
ProcessRowLoop4:
        vxorps  xmm2,xmm2,xmm2              ; clear row accumulators
        vxorps  xmm3,xmm3,xmm3
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `columns`

```
;
;   CountK (r9) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `compute`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `conditional`

```
;
; Compute the conditional load/store mask for an unaligned CountN.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `convert`

```
        mov     rbx,SgemmKernelM1Frame.ldb[rsp]
        shl     rbx,2                       ; convert ldb to bytes
        mov     r10,r8
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## D

### `DWORD`

```
        vxorps  xmm0,xmm0,xmm0
        vcmpeqss xmm0,xmm0,DWORD PTR SgemmKernelM1Frame.Beta[rsp]
        vshufps xmm0,xmm0,xmm0,0
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `definition`

```
;
;   Beta - Supplies the scalar beta multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `dimension`

```
;
;   ldb - Supplies the first dimension of matrix B.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## E

### `END`

```

SgemmKernelM1Frame ENDS

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ENDS`

```

SgemmKernelM1Frame ENDS

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveAvx:NEAR

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ExitKernel`

```

ExitKernel:
        vzeroupper
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `eax`

```

        mov     eax,ebp
        and     eax,7
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ebp`

```

        mov     eax,ebp
        and     eax,7
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `elements`

```
;
;   The elements in matrix B are not transposed.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## F

### `first`

```
;
;   ldb - Supplies the first dimension of matrix B.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `frame`

```
;
; Stack frame layout for the SGEMM M=1 kernels.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `from`

```
;
;   CountK (r9) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## H

### `handles`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `initial`

```
;
; Compute the initial results mask for zeroing or accumulate mode.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `inner`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `iterate`

```
;   CountK (r9) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## J

### `jae`

```
        sub     rax,16
        jae     ProcessColumnLoop4

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `jmp`

```
        vmaskmovps YMMWORD PTR [r8],ymm7,ymm1
        jmp     ExitKernel

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `jnz`

```
        test    r9d,2
        jnz     ProcessRowLoop2
        test    r9d,1
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## K

### `kernel`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `layout`

```
;
; Stack frame layout for the SGEMM M=1 kernels.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ldb`

```
        CountN QWORD ?
        ldb QWORD ?
        Beta QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `lea`

```
        add     rcx,4*4                     ; advance matrix A by 4 columns
        lea     r11,[rdx+rbx*4]             ; advance matrix B by 4 rows
 ...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `load`

```
;
; Compute the conditional load/store mask for an unaligned CountN.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `loop`

```
;
; Process 4 rows of the matrices in a loop.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `MlasMaskMoveAvx`

```

        EXTERN  MlasMaskMoveAvx:NEAR

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `MlasSgemmKernelM1Avx`

```

        NESTED_ENTRY MlasSgemmKernelM1Avx, _TEXT

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `MlasSgemmKernelM1TransposeBAvx`

```

        NESTED_ENTRY MlasSgemmKernelM1TransposeBAvx, _TEXT

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `mask`

```
;
; Compute the initial results mask for zeroing or accumulate mode.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `matrices`

```
;
; Process 4 rows of the matrices in a loop.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `mode`

```
;
; Compute the initial results mask for zeroing or accumulate mode.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `mov`

```

        mov     rbx,SgemmKernelM1Frame.ldb[rsp]
        shl     rbx,2                       ; convert ldb to bytes
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `movaps`

```
        vzeroupper
        movaps  xmm6,SgemmKernelM1Frame.SavedXmm6[rsp]
        movaps  xmm7,SgemmKernelM1Frame.SavedXmm7[rsp]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `multiplication`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `multiplier`

```
;
;   Beta - Supplies the scalar beta multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveAvx:NEAR

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `NESTED_END`

```

        NESTED_END MlasSgemmKernelM1Avx, _TEXT

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasSgemmKernelM1Avx, _TEXT

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `not`

```
;
;   The elements in matrix B are not transposed.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `number`

```
;
;   CountK (r9) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## O

### `OWORD`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Output1x1Block`

```
        test    al,7                        ; test for unaligned columns
        jz      Output1x1Block
        vmaskmovps ymm1,ymm7,YMMWORD PTR [rcx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Output2x1Block`

```
        test    al,7                        ; test for unaligned columns
        jz      Output2x1Block
        vmaskmovps ymm1,ymm7,YMMWORD PTR [rcx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Output4x1Block`

```
        test    al,7                        ; test for unaligned columns
        jz      Output4x1Block
        lea     rsi,[rdx+rbx*2]             ; ...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `output`

```
;
; Reduce and output the row accumulators.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `over`

```
;   CountK (r9) - Supplies the number of columns from matrix A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## P

### `PTR`

```
        vxorps  xmm0,xmm0,xmm0
        vcmpeqss xmm0,xmm0,DWORD PTR SgemmKernelM1Frame.Beta[rsp]
        vshufps xmm0,xmm0,xmm0,0
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountN QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Process`

```
;
; Process 4 rows of the matrices in a loop.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessColumnLoop1`

```

ProcessColumnLoop1:
        vmulps  ymm1,ymm2,YMMWORD PTR [rdx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessColumnLoop2`

```

ProcessColumnLoop2:
        vmulps  ymm1,ymm2,YMMWORD PTR [rdx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessColumnLoop4`

```

ProcessColumnLoop4:
        lea     rsi,[rdx+rbx*2]             ; compute matrix B plus 2 rows
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountK`

```
        sub     r9,4
        jb      ProcessRemainingCountK

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountK1`

```
        sub     rax,8
        jb      ProcessRemainingCountK1

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountK2`

```
        sub     rax,8
        jb      ProcessRemainingCountK2

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountK4`

```
        sub     rax,8
        jb      ProcessRemainingCountK4

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountN`

```
        sub     rax,16
        jb      ProcessRemainingCountN4

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountN1`

```
        sub     rax,8
        jb      ProcessRemainingCountN1

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountN2`

```
        sub     rax,8
        jb      ProcessRemainingCountN2

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountN4`

```
        sub     rax,16
        jb      ProcessRemainingCountN4

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRemainingCountNSmall4`

```
        test    al,8                        ; CountN >= 8?
        jz      ProcessRemainingCountNSmall4
        lea     rsi,[rdx+rbx*2]             ; ...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRowLoop1`

```
        test    r9d,1
        jnz     ProcessRowLoop1

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRowLoop2`

```
        test    r9d,2
        jnz     ProcessRowLoop2
        test    r9d,1
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessRowLoop4`

```

ProcessRowLoop4:
        vbroadcastss ymm2,DWORD PTR [rcx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessedRemainingCountN2`

```
        test    al,7                        ; test for unaligned columns
        jz      ProcessedRemainingCountN2
        vmaskmovps ymm6,ymm7,YMMWOR...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ProcessedRemainingCountN4`

```
        test    al,15                       ; test for unaligned columns
        jz      ProcessedRemainingCountN4
        test    al,8               ...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `plus`

```
ProcessColumnLoop4:
        lea     rsi,[rdx+rbx*2]             ; compute matrix B plus 2 rows
        vmulps  ymm1,ymm2,YMMWORD PTR [rdx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `pop`

```

        pop     rsi
        pop     rbx
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `precision`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## Q

### `QWORD`

```
        SavedXmm8 OWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## R

### `Reduce`

```
;
; Reduce and output the row accumulators.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `r10`

```
        shl     rbx,2                       ; convert ldb to bytes
        mov     r10,r8
        mov     r11,rdx
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `r11`

```
        mov     r10,r8
        mov     r11,rdx
        mov     rbp,SgemmKernelM1Frame.CountN[rsp]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `r9d`

```
ProcessRemainingCountK:
        test    r9d,2
        jnz     ProcessRowLoop2
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rax`

```
        vbroadcastss ymm2,DWORD PTR [rcx]
        mov     rax,rbp                     ; reload CountN
        vbroadcastss ymm3,DWORD PTR [rcx+4]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rbp`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rbx`

```
        rex_push_reg rbp
        push_reg rbx
        push_reg rsi
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rcx`

```
;
;   A (rcx) - Supplies the address of matrix A.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rdx`

```
;
;   B (rdx) - Supplies the address of matrix B.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `reduce`

```
Output2x1Block:
        vunpcklps ymm4,ymm2,ymm3            ; reduce row accumulators
        vunpckhps ymm2,ymm2,ymm3
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `reload`

```
        vbroadcastss ymm2,DWORD PTR [rcx]
        mov     rax,rbp                     ; reload CountN
        vbroadcastss ymm3,DWORD PTR [rcx+4]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `results`

```
;
; Compute the initial results mask for zeroing or accumulate mode.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ret`

```
        pop     rbp
        ret

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `row`

```
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows. This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rows`

```
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows. This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rsi`

```
        push_reg rbx
        push_reg rsi
        alloc_stack (SgemmKernelM1Frame.SavedRsi)
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `rsp`

```

        mov     rbx,SgemmKernelM1Frame.ldb[rsp]
        shl     rbx,2                       ; convert ldb to bytes
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## S

### `SGEMM`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `STRUCT`

```

SgemmKernelM1Frame STRUCT

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `SavedRsi`

```
        SavedXmm8 OWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `SavedXmm6`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `SgemmKernelM1Avx`

```
;
;   SgemmKernelM1Avx.asm
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `SgemmKernelM1Frame`

```

SgemmKernelM1Frame STRUCT

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Stack`

```
;
; Stack frame layout for the SGEMM M=1 kernels.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `Supplies`

```
;
;   A (rcx) - Supplies the address of matrix A.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `save_xmm128`

```
        alloc_stack (SgemmKernelM1Frame.SavedRsi)
        save_xmm128 xmm6,SgemmKernelM1Frame.SavedXmm6
        save_xmm128 xmm7,SgemmKernelM1Frame.Sa...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `scalar`

```
;
;   Beta - Supplies the scalar beta multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `see`

```
;
;   Beta - Supplies the scalar beta multiplier (see SGEMM definition).
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `set`

```
;   This routine is an inner kernel to compute matrix multiplication for a
;   set of rows. This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `shl`

```
        mov     rbx,SgemmKernelM1Frame.ldb[rsp]
        shl     rbx,2                       ; convert ldb to bytes
        mov     r10,r8
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `single`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `special`

```
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `store`

```
;
; Compute the conditional load/store mask for an unaligned CountN.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `sub`

```

        sub     r9,4
        jb      ProcessRemainingCountK
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `switch`

```
ProcessedRemainingCountN4:
        vxorps  xmm0,xmm0,xmm0              ; switch to accumulate mode
        sub     r9,4
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## T

### `The`

```
;
;   The elements in matrix B are not transposed.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `This`

```
;
;   This module implements the kernels for the single precision matrix/matrix
;   multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `test`

```
ProcessRemainingCountN4:
        test    al,15                       ; test for unaligned columns
        jz      ProcessedRemainingCountN4
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `transpose`

```
;
;   The elements in matrix B are not transposed.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `transposed`

```
;
;   The elements in matrix B are not transposed.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## U

### `unaligned`

```
;
; Compute the conditional load/store mask for an unaligned CountN.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVX instructions.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vaddps`

```
        vmulps  ymm8,ymm3,YMMWORD PTR [rdx+rbx]
        vaddps  ymm1,ymm1,ymm8
        vmulps  ymm8,ymm3,YMMWORD PTR [rdx+rbx+32]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vaddss`

```
        vextractf128 xmm4,ymm2,1
        vaddss  xmm2,xmm2,xmm4
        vmovss  xmm3,DWORD PTR [r8]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vandnps`

```
        vaddps  ymm6,ymm6,ymm8
        vandnps ymm8,ymm0,YMMWORD PTR [r8]
        vaddps  ymm1,ymm1,ymm8
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vbroadcastss`

```
ProcessRowLoop4:
        vbroadcastss ymm2,DWORD PTR [rcx]
        mov     rax,rbp                     ; reload CountN
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vcmpeqss`

```
        vxorps  xmm0,xmm0,xmm0
        vcmpeqss xmm0,xmm0,DWORD PTR SgemmKernelM1Frame.Beta[rsp]
        vshufps xmm0,xmm0,xmm0,0
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vextractf128`

```
        vaddps  ymm4,ymm4,ymm2
        vextractf128 xmm5,ymm4,1
        vaddps  xmm4,xmm4,xmm5
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vhaddps`

```
Output1x1Block:
        vhaddps ymm2,ymm2,ymm2              ; reduce row accumulators
        vhaddps ymm2,ymm2,ymm2
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vinsertf128`

```
        vshufps xmm0,xmm0,xmm0,0
        vinsertf128 ymm0,ymm0,xmm0,1

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vmaskmovps`

```
        lea     rsi,[rdx+rbx*2]             ; compute matrix B plus 2 rows
        vmaskmovps ymm6,ymm7,YMMWORD PTR [rdx]
        vmulps  ymm1,ymm2,ym...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vmovd`

```
        and     eax,7
        vmovd   xmm7,eax
        vshufps xmm7,xmm7,xmm7,0
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vmovhlps`

```
        vaddps  xmm2,xmm2,xmm4
        vmovhlps xmm4,xmm2,xmm2
        vaddps  xmm2,xmm2,xmm4
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vmovsd`

```
        vaddps  xmm2,xmm2,xmm4
        vmovsd  xmm3,QWORD PTR [r8]
        vandnps xmm3,xmm0,xmm3
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vmovss`

```
        vaddss  xmm2,xmm2,xmm4
        vmovss  xmm3,DWORD PTR [r8]
        vandnps xmm3,xmm0,xmm3
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vmovups`

```
        vaddps  ymm6,ymm6,ymm8
        vmovups YMMWORD PTR [r8],ymm1
        vmovups YMMWORD PTR [r8+32],ymm6
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vmulps`

```
        lea     rsi,[rdx+rbx*2]             ; compute matrix B plus 2 rows
        vmulps  ymm1,ymm2,YMMWORD PTR [rdx]
        vmulps  ymm6,ymm2,YMMWO...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vpcmpgtd`

```
        vshufps xmm7,xmm7,xmm7,0
        vpcmpgtd xmm6,xmm7,XMMWORD PTR [MlasMaskMoveAvx+16]
        vpcmpgtd xmm7,xmm7,XMMWORD PTR [MlasMaskMoveAvx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vshufps`

```
        vcmpeqss xmm0,xmm0,DWORD PTR SgemmKernelM1Frame.Beta[rsp]
        vshufps xmm0,xmm0,xmm0,0
        vinsertf128 ymm0,ymm0,xmm0,1
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vunpckhpd`

```
        vunpcklpd ymm4,ymm6,ymm2
        vunpckhpd ymm5,ymm6,ymm2
        vaddps  ymm4,ymm4,ymm5
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vunpckhps`

```
        vunpcklps ymm6,ymm2,ymm3            ; transpose row accumulators
        vunpckhps ymm1,ymm2,ymm3
        vunpcklps ymm2,ymm4,ymm5
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vunpcklpd`

```
        vunpckhps ymm3,ymm4,ymm5
        vunpcklpd ymm4,ymm6,ymm2
        vunpckhpd ymm5,ymm6,ymm2
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vunpcklps`

```
Output4x1Block:
        vunpcklps ymm6,ymm2,ymm3            ; transpose row accumulators
        vunpckhps ymm1,ymm2,ymm3
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vxorps`

```

        vxorps  xmm0,xmm0,xmm0
        vcmpeqss xmm0,xmm0,DWORD PTR SgemmKernelM1Frame.Beta[rsp]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        movaps  xmm6,SgemmKernelM1Frame.SavedXmm6[rsp]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## X

### `XMMWORD`

```
        vshufps xmm7,xmm7,xmm7,0
        vpcmpgtd xmm6,xmm7,XMMWORD PTR [MlasMaskMoveAvx+16]
        vpcmpgtd xmm7,xmm7,XMMWORD PTR [MlasMaskMoveAvx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xmm0`

```

        vxorps  xmm0,xmm0,xmm0
        vcmpeqss xmm0,xmm0,DWORD PTR SgemmKernelM1Frame.Beta[rsp]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xmm2`

```
ProcessRowLoop4:
        vxorps  xmm2,xmm2,xmm2              ; clear row accumulators
        vxorps  xmm3,xmm3,xmm3
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xmm3`

```
        vxorps  xmm2,xmm2,xmm2              ; clear row accumulators
        vxorps  xmm3,xmm3,xmm3
        vxorps  xmm4,xmm4,xmm4
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xmm4`

```
        vxorps  xmm3,xmm3,xmm3
        vxorps  xmm4,xmm4,xmm4
        vxorps  xmm5,xmm5,xmm5
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xmm5`

```
        vxorps  xmm4,xmm4,xmm4
        vxorps  xmm5,xmm5,xmm5
        mov     rcx,r10                     ; reload matrix A
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xmm6`

```
        alloc_stack (SgemmKernelM1Frame.SavedRsi)
        save_xmm128 xmm6,SgemmKernelM1Frame.SavedXmm6
        save_xmm128 xmm7,SgemmKernelM1Frame.Sa...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,SgemmKernelM1Frame.SavedXmm6
        save_xmm128 xmm7,SgemmKernelM1Frame.SavedXmm7
        save_xmm128 xmm8,SgemmKernelM1Fram...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,SgemmKernelM1Frame.SavedXmm7
        save_xmm128 xmm8,SgemmKernelM1Frame.SavedXmm8

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## Y

### `YMMWORD`

```
        lea     rsi,[rdx+rbx*2]             ; compute matrix B plus 2 rows
        vmulps  ymm1,ymm2,YMMWORD PTR [rdx]
        vmulps  ymm6,ymm2,YMMWO...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm0`

```
        vshufps xmm0,xmm0,xmm0,0
        vinsertf128 ymm0,ymm0,xmm0,1

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm1`

```
        lea     rsi,[rdx+rbx*2]             ; compute matrix B plus 2 rows
        vmulps  ymm1,ymm2,YMMWORD PTR [rdx]
        vmulps  ymm6,ymm2,YMMWO...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm2`

```
ProcessRowLoop4:
        vbroadcastss ymm2,DWORD PTR [rcx]
        mov     rax,rbp                     ; reload CountN
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm3`

```
        mov     rax,rbp                     ; reload CountN
        vbroadcastss ymm3,DWORD PTR [rcx+4]
        mov     rdx,r11                     ; ...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm4`

```
        mov     rdx,r11                     ; reload matrix B
        vbroadcastss ymm4,DWORD PTR [rcx+8]
        mov     r8,r10                      ...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm5`

```
        mov     r8,r10                      ; reload matrix C
        vbroadcastss ymm5,DWORD PTR [rcx+12]
        add     rcx,4*4                    ...
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm6`

```
        vmulps  ymm1,ymm2,YMMWORD PTR [rdx]
        vmulps  ymm6,ymm2,YMMWORD PTR [rdx+32]
        vmulps  ymm8,ymm3,YMMWORD PTR [rdx+rbx]
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm7`

```
        vpcmpgtd xmm7,xmm7,XMMWORD PTR [MlasMaskMoveAvx]
        vinsertf128 ymm7,ymm7,xmm6,1

```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)

### `ymm8`

```
        vmulps  ymm6,ymm2,YMMWORD PTR [rdx+32]
        vmulps  ymm8,ymm3,YMMWORD PTR [rdx+rbx]
        vaddps  ymm1,ymm1,ymm8
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


## Z

### `zeroing`

```
;
; Compute the initial results mask for zeroing or accumulate mode.
;
```

[↑ Back to docs](SgemmKernelM1Avx_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
