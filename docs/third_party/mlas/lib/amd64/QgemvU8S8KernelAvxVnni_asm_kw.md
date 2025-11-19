# Keywords Index: QgemvU8S8KernelAvxVnni.asm

**Source:** `third_party/mlas/lib/amd64/QgemvU8S8KernelAvxVnni.asm`
**Total Keywords:** 261

---


## A

### `AVXVNNI`

```
;
;   This implementation uses AVXVNNI instructions.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `AdvanceRowLoop4`

```

AdvanceRowLoop4:
        xor     r11,r11                     ; clear ZeroMode
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `All`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `AssembleAvxVnni`

```
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
        .list
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `above`

```
ProcessRemainingRows:
        add     r9,4                        ; correct for over-subtract above
        jnz     ProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `add`

```
        SavedXmm10 OWORD ?
        Padding QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `address`

```
;
;   A (rcx) - Supplies the address of vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `advance`

```
        mov     rdx,rsi                     ; reload matrix B
        lea     rsi,[rsi+rdi*4]             ; advance matrix B by 4 rows
        mov    ...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `alloc_stack`

```
        push_reg rdi
        alloc_stack (GemvU8S8KernelFrame.SavedRdi)
        save_xmm128 xmm6,GemvU8S8KernelFrame.SavedXmm6
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `and`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `any`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `are`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `asm`

```
;
;   QgemvU8S8KernelAvxVnni.asm
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `BYTE`

```
        je      ComputeOutput4BySmallN
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+2],2
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+rdi+2],6
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Broadcast`

```
;
; Broadcast the remaining 1 to 3 values from vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `BroadcastVectorARemainingBytes`

```
        vpinsrw xmm0,xmm5,WORD PTR [rcx],0
        je      BroadcastVectorARemainingBytes
        vpinsrb xmm0,xmm0,BYTE PTR [rcx+2],2
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `block`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `broadcast`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd ymm0,DWORD PTR [rcx]
        add     rcx,4                       ; ad...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `byte`

```
        vpbroadcastd ymm0,DWORD PTR [rcx]
        add     rcx,4                       ; advance matrix A by 4 bytes

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `bytes`

```
        vpbroadcastd ymm0,DWORD PTR [rcx]
        add     rcx,4                       ; advance matrix A by 4 bytes

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## C

### `ComputeOutput4BySmallN`

```
        vpinsrw xmm1,xmm1,WORD PTR [rax+rdi],6
        je      ComputeOutput4BySmallN
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+2],2
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ComputeOutputSmallKBy4`

```
        cmp     r9d,2
        jb      ComputeOutputSmallKBy4
        vpinsrd xmm1,xmm1,DWORD PTR [rsi+rdi],1
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ComputeOutputSmallKBySmallN`

```
        cmp     r9d,2
        jb      ComputeOutputSmallKBySmallN
        vpinsrb xmm1,xmm1,BYTE PTR [rsi+rdi],1
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `CountK`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `CountN`

```
        PreviousP4Home QWORD ?
        CountN QWORD ?
        ldb QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `clear`

```
AdvanceRowLoop4:
        xor     r11,r11                     ; clear ZeroMode
        sub     r9,4                        ; decrement CountK
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `cmp`

```
ProcessColumnLoop4By32:
        cmp     rbp,32
        jb      ProcessColumnLoop4By8
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `code`

```
;
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `column`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `columns`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `compute`

```
;
;   This routine is an inner kernel to compute matrix/vector multiplication.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `concatenate`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm1,ymm1,xmm2,1        ; concatenate vector
        vpxor ymm8,ymm8,ymm8
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `correct`

```
ProcessRemainingRows:
        add     r9,4                        ; correct for over-subtract above
        jnz     ProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `count`

```
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## D

### `DWORD`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd ymm0,DWORD PTR [rcx]
        add     rcx,4                       ; ad...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `data`

```
        vmovdqu ymm5,YMMWORD PTR [rax+rdi]
        vpunpcklbw ymm1,ymm2,ymm3           ; interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `dec`

```
        add     rbx,32*4                    ; advance matrix C by 32 columns
        sub     rbp,32                      ; decrement CountN
        jn...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `decrement`

```
        add     rbx,32*4                    ; advance matrix C by 32 columns
        sub     rbp,32                      ; decrement CountN
        jn...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `deferred`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `dimension`

```
;
;   ldb - Supplies the first dimension of matrix B.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## E

### `END`

```

GemvU8S8KernelFrame ENDS

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ENDS`

```

GemvU8S8KernelFrame ENDS

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `EXTERN`

```

        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasTranspose4x4BytesAvx:NEAR
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ExitKernel`

```

ExitKernel:
        vzeroupper
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `each`

```
;
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ebp`

```
ProcessColumnLoop4By8:
        cmp     ebp,8
        jb      ProcessColumn4By4
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `expensive`

```
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## F

### `final`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `first`

```
;
;   ldb - Supplies the first dimension of matrix B.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `for`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `frame`

```
;
; Stack frame layout for the U8S8 kernel.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `from`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## G

### `GemvU8S8KernelFrame`

```

GemvU8S8KernelFrame STRUCT

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Intel`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `implementation`

```
;
;   This implementation uses AVXVNNI instructions.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `implements`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `inner`

```
;
;   This routine is an inner kernel to compute matrix/vector multiplication.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `instructions`

```
;
;   This implementation uses AVXVNNI instructions.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `integer`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `interleave`

```
        vmovdqu ymm5,YMMWORD PTR [rax+rdi]
        vpunpcklbw ymm1,ymm2,ymm3           ; interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `iterate`

```
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## J

### `jae`

```
        cmp     r9,4                        ; final 4x32 block?
        jae     StoreOutput4By32
        vperm2i128 ymm4,ymm7,ymm8,31h       ; interle...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `jmp`

```
        jnz     ProcessColumnLoop4By8
        jmp     AdvanceRowLoop4

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `jnz`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By32
        vpaddd  ymm7,ymm7,YMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## K

### `keep`

```
ProcessRemainingSmallK:
        vpxor   xmm5,xmm5,xmm5              ; keep zero vector for vpinsrb/vpinsrw
        cmp     r9d,2
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `kernel`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `kernels`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `LoadVectorASingleRemainingByte`

```
        cmp     r9d,2
        jb      LoadVectorASingleRemainingByte
        vpinsrw xmm0,xmm5,WORD PTR [rcx],0
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `layout`

```
;
; Stack frame layout for the U8S8 kernel.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ldb`

```
        CountN QWORD ?
        ldb QWORD ?

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `lea`

```
        mov     rdx,rsi                     ; reload matrix B
        lea     rsi,[rsi+rdi*4]             ; advance matrix B by 4 rows
        mov    ...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `loop`

```
;
; Process 4 rows of matrix B in a loop.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `MlasGemvU8S8KernelAvxVnni`

```

        NESTED_ENTRY MlasGemvU8S8KernelAvxVnni, _TEXT

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `MlasMaskMoveAvx`

```

        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasTranspose4x4BytesAvx:NEAR
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `MlasTranspose4x4BytesAvx`

```
        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasTranspose4x4BytesAvx:NEAR

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `matrix`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
INCLUDE AssembleAvxVnni.inc
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `module`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `mov`

```

        mov     rsi,rdx
        mov     rdi,GemvU8S8KernelFrame.ldb[rsp]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `movaps`

```
        vperm2i128 ymm10,ymm9,ymm10,31h
        vmovaps ymm9,ymm4

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `multiple`

```
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `multiplication`

```
;
;   This routine is an inner kernel to compute matrix/vector multiplication.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `multiply`

```
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## N

### `NEAR`

```

        EXTERN  MlasMaskMoveAvx:NEAR
        EXTERN  MlasTranspose4x4BytesAvx:NEAR
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `NESTED_END`

```

        NESTED_END MlasGemvU8S8KernelAvxVnni, _TEXT

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemvU8S8KernelAvxVnni, _TEXT

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `non`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `number`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## O

### `OWORD`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `operation`

```
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `operations`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `over`

```
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## P

### `PTR`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd ymm0,DWORD PTR [rcx]
        add     rcx,4                       ; ad...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Padding`

```
        SavedXmm10 OWORD ?
        Padding QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountN QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Process`

```
;
; Process 4 rows of matrix B in a loop.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessColumn4By1`

```
        cmp     ebp,2                       ; (CountN & 2) != 0?
        jb      ProcessColumn4By1
        vpinsrw xmm1,xmm1,WORD PTR [rdx],0
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessColumn4By4`

```
        cmp     ebp,8
        jb      ProcessColumn4By4
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessColumn4BySmallN`

```
        test    ebp,4                       ; (CountN & 4) != 0?
        jz      ProcessColumn4BySmallN
        lea     rax,[rdx+rdi*2]             ; ...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessColumnLoop4By32`

```

ProcessColumnLoop4By32:
        cmp     rbp,32
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessColumnLoop4By8`

```
        cmp     rbp,32
        jb      ProcessColumnLoop4By8
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessColumnLoopSmallKBy4`

```

ProcessColumnLoopSmallKBy4:
        cmp     r10,4
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessColumnLoopSmallKBySmallN`

```
        cmp     r10,4
        jb      ProcessColumnLoopSmallKBySmallN
        vmovd   xmm1,DWORD PTR [rsi]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessRemainingRows`

```
        sub     r9,4
        jb      ProcessRemainingRows

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessRemainingSmallK`

```
        add     r9,4                        ; correct for over-subtract above
        jnz     ProcessRemainingSmallK

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ProcessRowLoop4`

```

ProcessRowLoop4:
        mov     rdx,rsi                     ; reload matrix B
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `path`

```
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `permute`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `permutes`

```
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `plus`

```
        jb      ProcessColumnLoop4By8
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `pop`

```

        pop     rdi
        pop     rsi
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## Q

### `QGEMV`

```
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `QWORD`

```
        SavedXmm10 OWORD ?
        Padding QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `QgemvU8S8KernelAvxVnni`

```
;
;   QgemvU8S8KernelAvxVnni.asm
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `quantized`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## R

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `r10`

```
        mov     rdi,GemvU8S8KernelFrame.ldb[rsp]
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     r11,rsp                     ; set...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `r11`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `r9d`

```
        vpxor   xmm5,xmm5,xmm5              ; keep zero vector for vpinsrb/vpinsrw
        cmp     r9d,2
        jb      LoadVectorASingleRemainingByt...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rax`

```
        jb      ProcessColumnLoop4By8
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rbp`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rbx`

```
        rex_push_reg rbp
        push_reg rbx
        push_reg rsi
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rcx`

```
;
;   A (rcx) - Supplies the address of vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rdi`

```
        push_reg rsi
        push_reg rdi
        alloc_stack (GemvU8S8KernelFrame.SavedRdi)
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rdx`

```
;
;   B (rdx) - Supplies the address of matrix B.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `reload`

```
ProcessRowLoop4:
        mov     rdx,rsi                     ; reload matrix B
        lea     rsi,[rsi+rdi*4]             ; advance matrix B by 4 row...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `remaining`

```
;
; Process the remaining 1 to 3 columns from the 4 rows.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `reserved`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `results`

```
        jae     StoreOutput4By32
        vperm2i128 ymm4,ymm7,ymm8,31h       ; interleave vector results
        vperm2i128 ymm7,ymm7,ymm8,20h
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rights`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix/vector multiplication.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `row`

```
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rows`

```
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rsi`

```
        push_reg rbx
        push_reg rsi
        push_reg rdi
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `rsp`

```
        mov     rsi,rdx
        mov     rdi,GemvU8S8KernelFrame.ldb[rsp]
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## S

### `STRUCT`

```

GemvU8S8KernelFrame STRUCT

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedRdi`

```
        Padding QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedXmm10`

```
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
        Padding QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedXmm6`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedXmm7`

```
        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedXmm8`

```
        SavedXmm7 OWORD ?
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SavedXmm9`

```
        SavedXmm8 OWORD ?
        SavedXmm9 OWORD ?
        SavedXmm10 OWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Single`

```
        cmp     r9d,2
        jb      LoadVectorASingleRemainingByte
        vpinsrw xmm0,xmm5,WORD PTR [rcx],0
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SkipAccumulateOutput4By32`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By32
        vpaddd  ymm7,ymm7,YMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SkipAccumulateOutput4By4`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By4
        vpaddd  xmm8,xmm8,XMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SkipAccumulateOutput4By8`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By8
        vpaddd  ymm8,ymm8,YMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SkipAccumulateOutputSmallKBy4`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutputSmallKBy4
        vpaddd  xmm8,xmm8,XMMWORD PTR [r8]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `SkipAccumulateOutputSmallKBySmallN`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutputSmallKBySmallN
        vmovd   xmm3,DWORD PTR [r8]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Some`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Stack`

```
;
; Stack frame layout for the U8S8 kernel.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `StoreOutput4By32`

```
        cmp     r9,4                        ; final 4x32 block?
        jae     StoreOutput4By32
        vperm2i128 ymm4,ymm7,ymm8,31h       ; interle...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `StoreOutput4BySmallN`

```
        test    r11,r11                     ; ZeroMode?
        jnz     StoreOutput4BySmallN
        vpmaskmovd xmm3,xmm2,XMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `Supplies`

```
;
;   A (rcx) - Supplies the address of vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `save_xmm128`

```
        alloc_stack (GemvU8S8KernelFrame.SavedRdi)
        save_xmm128 xmm6,GemvU8S8KernelFrame.SavedXmm6
        save_xmm128 xmm7,GemvU8S8KernelFrame...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `set`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `sets`

```
;
; Process sets of 32 columns from the 4 rows in a loop.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `size`

```
;
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `small`

```
;
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `step`

```
;
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `store`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `sub`

```

        sub     r9,4
        jb      ProcessRemainingRows
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `subtract`

```
ProcessRemainingRows:
        add     r9,4                        ; correct for over-subtract above
        jnz     ProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## T

### `This`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `test`

```
        VpdpbusdsYmmYmmYmm ymm10,ymm0,ymm2
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By32
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `these`

```
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `through`

```
;
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `typically`

```
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## U

### `U8S8`

```
;
;   QgemvU8S8KernelAvxVnni.asm
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `uncommon`

```
; Single step through each of the columns to keep code size small for the
; uncommon path (typically the row count is a multiple of 4).
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `until`

```
;
; Some permute operations are deferred until the final store of the 4x32 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `uses`

```
;
;   This implementation uses AVXVNNI instructions.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `VpdpbusdsXmmXmmXmm`

```
        vpxor xmm8,xmm8,xmm8
        VpdpbusdsXmmXmmXmm xmm8,xmm0,xmm1
        test    r11,r11                     ; ZeroMode?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `VpdpbusdsYmmYmmYmm`

```
        vpxor ymm10,ymm10,ymm10
        VpdpbusdsYmmYmmYmm ymm7,ymm0,ymm5
        VpdpbusdsYmmYmmYmm ymm8,ymm0,ymm1
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `value`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `values`

```
;
; Broadcast the remaining 1 to 3 values from vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vbroadcastss`

```
        mov     DWORD PTR GemvU8S8KernelFrame.CountN[rsp],ebp
        vbroadcastss xmm2,DWORD PTR GemvU8S8KernelFrame.CountN[rsp]
        vpcmpgtd xmm...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vector`

```
;
;   This module implements the kernels for the quantized integer matrix/vector
;   multiply operation (QGEMV).
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vinserti128`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm1,ymm1,xmm2,1        ; concatenate vector
        vpxor ymm8,ymm8,ymm8
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vmovaps`

```
        vperm2i128 ymm10,ymm9,ymm10,31h
        vmovaps ymm9,ymm4

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vmovd`

```
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rd...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vmovdqu`

```
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rd...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vmovq`

```
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
        vmovq   xmm2,QWORD PTR [rdx]
        vmovq   xmm3,QWORD PTR [rdx+rd...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpaddd`

```
        jnz     SkipAccumulateOutput4By32
        vpaddd  ymm7,ymm7,YMMWORD PTR [rbx]
        vpaddd  ymm8,ymm8,YMMWORD PTR [rbx+32]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpbroadcastd`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd ymm0,DWORD PTR [rcx]
        add     rcx,4                       ; ad...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpcmpgtd`

```
        vbroadcastss xmm2,DWORD PTR GemvU8S8KernelFrame.CountN[rsp]
        vpcmpgtd xmm2,xmm2,XMMWORD PTR [MlasMaskMoveAvx]
        vpxor   xmm1,xmm1...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vperm2i128`

```
        jae     StoreOutput4By32
        vperm2i128 ymm4,ymm7,ymm8,31h       ; interleave vector results
        vperm2i128 ymm7,ymm7,ymm8,20h
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpinsrb`

```
        je      ComputeOutput4BySmallN
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+2],2
        vpinsrb xmm1,xmm1,BYTE PTR [rdx+rdi+2],6
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpinsrd`

```
        vmovd   xmm1,DWORD PTR [rdx]
        vpinsrd xmm1,xmm1,DWORD PTR [rdx+rdi],1
        vpinsrd xmm1,xmm1,DWORD PTR [rax],2
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpinsrw`

```
        jb      ProcessColumn4By1
        vpinsrw xmm1,xmm1,WORD PTR [rdx],0
        vpinsrw xmm1,xmm1,WORD PTR [rdx+rdi],2
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpmaskmovd`

```
        jnz     StoreOutput4BySmallN
        vpmaskmovd xmm3,xmm2,XMMWORD PTR [rbx]
        vpaddd  xmm8,xmm8,xmm3
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpshufb`

```
        vpinsrd xmm1,xmm1,DWORD PTR [rax+rdi],3
        vpshufb xmm1,xmm1,XMMWORD PTR [MlasTranspose4x4BytesAvx]
        vpxor xmm8,xmm8,xmm8
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpshufd`

```
BroadcastVectorARemainingBytes:
        vpshufd xmm0,xmm0,0                 ; broadcast values

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw ymm1,ymm2,ymm3           ; interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
        vpxor ymm7,ymm7,ymm7
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpunpckhwd`

```
        vpunpcklwd ymm5,ymm1,ymm3           ; interleave row data words
        vpunpckhwd ymm1,ymm1,ymm3
        vpxor ymm9,ymm9,ymm9
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpunpcklbw`

```
        vmovdqu ymm5,YMMWORD PTR [rax+rdi]
        vpunpcklbw ymm1,ymm2,ymm3           ; interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpunpcklwd`

```
        vpxor ymm8,ymm8,ymm8
        vpunpcklwd ymm5,ymm1,ymm3           ; interleave row data words
        vpunpckhwd ymm1,ymm1,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vpxor`

```
        vpunpckhbw ymm2,ymm2,ymm3
        vpxor ymm7,ymm7,ymm7
        vpunpcklbw ymm3,ymm4,ymm5
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper
        movaps  xmm6,GemvU8S8KernelFrame.SavedXmm6[rsp]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## W

### `WORD`

```

        SavedXmm6 OWORD ?
        SavedXmm7 OWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `words`

```
        vpxor ymm8,ymm8,ymm8
        vpunpcklwd ymm5,ymm1,ymm3           ; interleave row data words
        vpunpckhwd ymm1,ymm1,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## X

### `XMMWORD`

```
        vpinsrd xmm1,xmm1,DWORD PTR [rax+rdi],3
        vpshufb xmm1,xmm1,XMMWORD PTR [MlasTranspose4x4BytesAvx]
        vpxor xmm8,xmm8,xmm8
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm0`

```
        vpxor xmm8,xmm8,xmm8
        VpdpbusdsXmmXmmXmm xmm8,xmm0,xmm1
        test    r11,r11                     ; ZeroMode?
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm1`

```
        alloc_stack (GemvU8S8KernelFrame.SavedRdi)
        save_xmm128 xmm6,GemvU8S8KernelFrame.SavedXmm6
        save_xmm128 xmm7,GemvU8S8KernelFrame...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm10`

```
        save_xmm128 xmm9,GemvU8S8KernelFrame.SavedXmm9
        save_xmm128 xmm10,GemvU8S8KernelFrame.SavedXmm10

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm2`

```
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
        vmovq   xmm2,QWORD PTR [rdx]
        vmovq   xmm3,QWORD PTR [rdx+rd...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm3`

```
        vmovq   xmm2,QWORD PTR [rdx]
        vmovq   xmm3,QWORD PTR [rdx+rdi]
        vmovq   xmm4,QWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm4`

```
        vmovq   xmm3,QWORD PTR [rdx+rdi]
        vmovq   xmm4,QWORD PTR [rax]
        vmovq   xmm5,QWORD PTR [rax+rdi]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm5`

```
        vmovq   xmm4,QWORD PTR [rax]
        vmovq   xmm5,QWORD PTR [rax+rdi]
        vpunpcklbw xmm2,xmm2,xmm3           ; interleave row data bytes
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm6`

```
        alloc_stack (GemvU8S8KernelFrame.SavedRdi)
        save_xmm128 xmm6,GemvU8S8KernelFrame.SavedXmm6
        save_xmm128 xmm7,GemvU8S8KernelFrame...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm7`

```
        save_xmm128 xmm6,GemvU8S8KernelFrame.SavedXmm6
        save_xmm128 xmm7,GemvU8S8KernelFrame.SavedXmm7
        save_xmm128 xmm8,GemvU8S8KernelF...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm8`

```
        save_xmm128 xmm7,GemvU8S8KernelFrame.SavedXmm7
        save_xmm128 xmm8,GemvU8S8KernelFrame.SavedXmm8
        save_xmm128 xmm9,GemvU8S8KernelF...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xmm9`

```
        save_xmm128 xmm8,GemvU8S8KernelFrame.SavedXmm8
        save_xmm128 xmm9,GemvU8S8KernelFrame.SavedXmm9
        save_xmm128 xmm10,GemvU8S8Kernel...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `xor`

```
        vpunpckhbw ymm2,ymm2,ymm3
        vpxor ymm7,ymm7,ymm7
        vpunpcklbw ymm3,ymm4,ymm5
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## Y

### `YMMWORD`

```
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rd...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm0`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd ymm0,DWORD PTR [rcx]
        add     rcx,4                       ; ad...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm1`

```
        vmovdqu ymm5,YMMWORD PTR [rax+rdi]
        vpunpcklbw ymm1,ymm2,ymm3           ; interleave row data bytes
        vpunpckhbw ymm2,ymm2,ymm3
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm10`

```
        vpunpckhwd ymm2,ymm2,ymm4
        vpxor ymm10,ymm10,ymm10
        VpdpbusdsYmmYmmYmm ymm7,ymm0,ymm5
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm2`

```
        lea     rax,[rdx+rdi*2]             ; compute matrix B plus 2 rows
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rd...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm3`

```
        vmovdqu ymm2,YMMWORD PTR [rdx]
        vmovdqu ymm3,YMMWORD PTR [rdx+rdi]
        vmovdqu ymm4,YMMWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm4`

```
        vmovdqu ymm3,YMMWORD PTR [rdx+rdi]
        vmovdqu ymm4,YMMWORD PTR [rax]
        vmovdqu ymm5,YMMWORD PTR [rax+rdi]
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm5`

```
        vmovdqu ymm4,YMMWORD PTR [rax]
        vmovdqu ymm5,YMMWORD PTR [rax+rdi]
        vpunpcklbw ymm1,ymm2,ymm3           ; interleave row data by...
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm7`

```
        vpunpckhbw ymm2,ymm2,ymm3
        vpxor ymm7,ymm7,ymm7
        vpunpcklbw ymm3,ymm4,ymm5
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm8`

```
        vpunpckhbw ymm4,ymm4,ymm5
        vpxor ymm8,ymm8,ymm8
        vpunpcklwd ymm5,ymm1,ymm3           ; interleave row data words
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `ymm9`

```
        vpunpckhwd ymm1,ymm1,ymm3
        vpxor ymm9,ymm9,ymm9
        vpunpcklwd ymm3,ymm2,ymm4
```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


## Z

### `ZeroMode`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)

### `zero`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value

```

[↑ Back to docs](QgemvU8S8KernelAvxVnni_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
