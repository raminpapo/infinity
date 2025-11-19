# Keywords Index: QgemvU8S8KernelAvx512Common.inc

**Source:** `third_party/mlas/lib/amd64/QgemvU8S8KernelAvx512Common.inc`
**Total Keywords:** 246

---


## A

### `AVX512`

```
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `AVX512VNNI`

```
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 core and
;   AVX512VNNI kernels.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `AdvanceColumnLoop64`

```
        vextracti32x4 XMMWORD PTR [rbx+60*4],zmm23,3
        jmp     AdvanceColumnLoop64

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `AdvanceRowLoop4`

```

AdvanceRowLoop4:
        xor     r11,r11                     ; clear ZeroMode
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Avx512Core`

```
        mov     r11,rsp                     ; set ZeroMode to any non-zero value
IFIDNI <Isa>, <Avx512Core>
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `above`

```
ProcessRemainingRows:
        add     r9,4                        ; correct for over-subtract above
        jnz     ProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `add`

```
;
;   A (rcx) - Supplies the address of vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `address`

```
;
;   A (rcx) - Supplies the address of vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `advance`

```
        mov     rdx,rsi                     ; reload matrix B
        lea     rsi,[rsi+rcx*4]             ; advance matrix B by 4 rows
        mov    ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `any`

```
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value
IFIDNI <Isa>, <Avx51...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `architecture`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `are`

```
;
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `BYTE`

```
        je      BroadcastVectorARemainingBytes
        vpinsrb xmm0,xmm0,BYTE PTR [rdi+2],2
        jmp     BroadcastVectorARemainingBytes
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Broadcast`

```
;
; Broadcast the remaining 1 to 3 values from vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `BroadcastVectorARemainingBytes`

```
        vpinsrw xmm0,xmm0,WORD PTR [rdi],0
        je      BroadcastVectorARemainingBytes
        vpinsrb xmm0,xmm0,BYTE PTR [rdi+2],2
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `bit`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm5,ymm5,xmm1,1        ; concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `block`

```
;
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `broadcast`

```
        mov     eax,1
        vpbroadcastw zmm29,eax
ENDIF
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `bytes`

```
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       ; advance matrix A by 4 bytes

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## C

### `ComputeOutput4By16`

```
        vmovdqu xmm5,XMMWORD PTR [rax+rcx]
        jmp     ComputeOutput4By16

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ComputeOutputSmallKBy16`

```
        cmp     r9d,2
        jb      ComputeOutputSmallKBy16
        vmovdqu xmm3,XMMWORD PTR [rsi+rcx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `CountK`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `CountN`

```
        PreviousP4Home QWORD ?
        CountN QWORD ?
        ldb QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `clear`

```
AdvanceRowLoop4:
        xor     r11,r11                     ; clear ZeroMode
        sub     r9,4                        ; decrement CountK
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `cmp`

```
ProcessColumnLoop4By64:
        cmp     rbp,64
        jb      ProcessColumnLoop4By16
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `code`

```
;
;   This macro generates the common AVX512 code for the inner kernel to compute
;   matrix/vector multiplication.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `columns`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `compute`

```
;
;   This macro generates the common AVX512 code for the inner kernel to compute
;   matrix/vector multiplication.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `concatenate`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm5,ymm5,xmm1,1        ; concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `core`

```
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `correct`

```
ProcessRemainingRows:
        add     r9,4                        ; correct for over-subtract above
        jnz     ProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `count`

```
        mov     ecx,r10d
        and     ecx,15                      ; isolate unaligned count
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## D

### `DWORD`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       ; a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `data`

```
        vmovdqu32 zmm19,ZMMWORD PTR [rax+rcx]
        vpunpcklbw zmm20,zmm16,zmm17        ; interleave row data bytes
        vpunpckhbw zmm21,zmm16,z...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `dec`

```
        shl     eax,cl
        dec     eax
        kmovw   k1,eax                      ; compute vector load/store mask
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `decrement`

```
        add     rbx,64*4                    ; advance matrix C by 64 columns
        sub     rbp,64                      ; decrement CountN
        jn...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `deferred`

```
;
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `dimension`

```
;
;   ldb - Supplies the first dimension of matrix B.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## E

### `ELSE`

```
        vpmaddwd zmm23,zmm19,zmm29
ELSE
        vpxord zmm20,zmm20,zmm20
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ENDIF`

```
        vpbroadcastw zmm29,eax
ENDIF

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ENDS`

```

GemvU8S8KernelFrame ENDS

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `END_PROLOGUE`

```

        END_PROLOGUE

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ExitKernel`

```

ExitKernel:
        vzeroupper
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `eax`

```
        and     ecx,15                      ; isolate unaligned count
        mov     eax,1
        shl     eax,cl
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ebp`

```
        lea     rax,[rdx+rcx*2]             ; compute matrix B plus 2 rows
        cmp     ebp,16
        jb      LoadPartialVector4BySmallN
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ecx`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     ecx,r10d
        and     ecx,15                      ; isolate unaligned count
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `expensive`

```
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## F

### `final`

```
;
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `first`

```
;
;   ldb - Supplies the first dimension of matrix B.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `for`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `from`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `function`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## G

### `GemvU8S8KernelAvx512Function`

```

GemvU8S8KernelAvx512Function MACRO Isa

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `GemvU8S8KernelFrame`

```

GemvU8S8KernelFrame STRUCT

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `generates`

```
;
;   This macro generates the common AVX512 code for the inner kernel to compute
;   matrix/vector multiplication.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## I

### `IFIDNI`

```
        mov     r11,rsp                     ; set ZeroMode to any non-zero value
IFIDNI <Isa>, <Avx512Core>
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Isa`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `inc`

```
;
;   QgemvU8S8KernelAvx512Common.inc
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `inner`

```
;
;   This macro generates the common AVX512 code for the inner kernel to compute
;   matrix/vector multiplication.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `instruction`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `integer`

```
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `interleave`

```
        vmovdqu32 zmm19,ZMMWORD PTR [rax+rcx]
        vpunpcklbw zmm20,zmm16,zmm17        ; interleave row data bytes
        vpunpckhbw zmm21,zmm16,z...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `isolate`

```
        mov     ecx,r10d
        and     ecx,15                      ; isolate unaligned count
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `iterate`

```
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## J

### `jae`

```
        cmp     r9,4                        ; final 4x64 block?
        jae     StoreOutput4By64
        vextracti32x4 XMMWORD PTR [rbx],zmm20,0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `jmp`

```
        vextracti32x4 XMMWORD PTR [rbx+60*4],zmm23,3
        jmp     AdvanceColumnLoop64

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `jnz`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By64
        vpaddd  zmm20,zmm20,ZMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## K

### `kernel`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `kernels`

```
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 core and
;   AVX512VNNI kernels.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `kmovw`

```
        dec     eax
        kmovw   k1,eax                      ; compute vector load/store mask
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `LoadPartialVector4BySmallN`

```
        cmp     ebp,16
        jb      LoadPartialVector4BySmallN
        vmovdqu xmm2,XMMWORD PTR [rdx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `LoadPartialVectorSmallKBySmallN`

```
        cmp     r10d,16
        jb      LoadPartialVectorSmallKBySmallN
        vmovdqu xmm2,XMMWORD PTR [rsi]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `LoadVectorASingleRemainingByte`

```
        cmp     r9d,2
        jb      LoadVectorASingleRemainingByte
        vpinsrw xmm0,xmm0,WORD PTR [rdi],0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ldb`

```
        CountN QWORD ?
        ldb QWORD ?

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `lea`

```
        mov     rdx,rsi                     ; reload matrix B
        lea     rsi,[rsi+rcx*4]             ; advance matrix B by 4 rows
        mov    ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `load`

```
        dec     eax
        kmovw   k1,eax                      ; compute vector load/store mask
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `loop`

```
;
; Process 4 rows of matrix B in a loop.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## M

### `MACRO`

```

GemvU8S8KernelAvx512Function MACRO Isa

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `MlasGemvU8S8Kernel`

```

        NESTED_ENTRY MlasGemvU8S8Kernel&Isa&, _TEXT

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `macro`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `mask`

```
        dec     eax
        kmovw   k1,eax                      ; compute vector load/store mask
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `matrix`

```
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `mov`

```

        mov     rdi,rcx
        mov     rsi,rdx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `multiplication`

```
;   This macro generates the common AVX512 code for the inner kernel to compute
;   matrix/vector multiplication.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `multiply`

```
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasGemvU8S8Kernel&Isa&, _TEXT

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemvU8S8Kernel&Isa&, _TEXT

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `non`

```
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value
IFIDNI <Isa>, <Avx51...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `number`

```
;
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## O

### `operation`

```
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `operations`

```
;
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `optional`

```
ProcessColumnLoopSmallKBy16:
        vpxor   xmm3,xmm3,xmm3              ; clear optional row vectors
        vpxor   xmm4,xmm4,xmm4
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `over`

```
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## P

### `PTR`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       ; a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountN QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Process`

```
;
; Process 4 rows of matrix B in a loop.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ProcessColumnLoop4By16`

```
        cmp     rbp,64
        jb      ProcessColumnLoop4By16
        lea     rax,[rdx+rcx*2]             ; compute matrix B plus 2 rows
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ProcessColumnLoop4By64`

```

ProcessColumnLoop4By64:
        cmp     rbp,64
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ProcessColumnLoopSmallKBy16`

```

ProcessColumnLoopSmallKBy16:
        vpxor   xmm3,xmm3,xmm3              ; clear optional row vectors
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ProcessRemainingRows`

```
        sub     r9,4
        jb      ProcessRemainingRows

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ProcessRemainingSmallK`

```
        add     r9,4                        ; correct for over-subtract above
        jnz     ProcessRemainingSmallK

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ProcessRowLoop4`

```

ProcessRowLoop4:
        mov     rdx,rsi                     ; reload matrix B
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `permute`

```
;
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `permutes`

```
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `plus`

```
        jb      ProcessColumnLoop4By16
        lea     rax,[rdx+rcx*2]             ; compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `pop`

```

        pop     rdi
        pop     rsi
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `process`

```
;
; Process sets of 16 columns from the 4 rows in a loop or process the remaining
; 1 to 15 columns.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## Q

### `QGEMV`

```
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `QWORD`

```

        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `QgemvU8S8KernelAvx512Common`

```
;
;   QgemvU8S8KernelAvx512Common.inc
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `quantized`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## R

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `r10`

```
        mov     rsi,rdx
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     ecx,r10d
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `r10d`

```
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     ecx,r10d
        and     ecx,15                      ; isolate unaligned count
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `r11`

```
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value
IFIDNI <Isa>, <Avx51...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `r9d`

```
        vpxor   xmm0,xmm0,xmm0
        cmp     r9d,2
        jb      LoadVectorASingleRemainingByte
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rax`

```
        jb      ProcessColumnLoop4By16
        lea     rax,[rdx+rcx*2]             ; compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rbp`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rbx`

```
        rex_push_reg rbp
        push_reg rbx
        push_reg rsi
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rcx`

```
;
;   A (rcx) - Supplies the address of vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rdi`

```
        push_reg rsi
        push_reg rdi

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rdx`

```
;
;   B (rdx) - Supplies the address of matrix B.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `reload`

```
ProcessRowLoop4:
        mov     rdx,rsi                     ; reload matrix B
        lea     rsi,[rsi+rcx*4]             ; advance matrix B by 4 row...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `remaining`

```
;
; Process sets of 16 columns from the 4 rows in a loop or process the remaining
; 1 to 15 columns.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ret`

```
        pop     rbp
        ret

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rex_push_reg`

```

        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `routine`

```
;
;   This routine is an inner kernel to compute matrix/vector multiplication.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `row`

```
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rows`

```
;   CountK (r9) - Supplies the number of columns from vector A and the number
;       of rows from matrix B to iterate over.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rsi`

```
        push_reg rbx
        push_reg rsi
        push_reg rdi
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `rsp`

```
        mov     rsi,rdx
        mov     r10,GemvU8S8KernelFrame.CountN[rsp]
        mov     ecx,r10d
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## S

### `STRUCT`

```

GemvU8S8KernelFrame STRUCT

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SavedRdi`

```

        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SkipAccumulateOutput4By16`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By16
        vpaddd  zmm20,zmm20,ZMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SkipAccumulateOutput4By64`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By64
        vpaddd  zmm20,zmm20,ZMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SkipAccumulateOutput4BySmallN`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4BySmallN
        vpaddd  zmm20{k1}{z},zmm20,ZMMWORD PTR [...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SkipAccumulateOutputSmallKBy16`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutputSmallKBy16
        vpaddd  zmm20,zmm20,ZMMWORD PTR [r8]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `SkipAccumulateOutputSmallKBySmallN`

```
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutputSmallKBySmallN
        vpaddd  zmm20{k1}{z},zmm20,ZMMWORD ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Some`

```
;
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `StoreOutput4By64`

```
        cmp     r9,4                        ; final 4x64 block?
        jae     StoreOutput4By64
        vextracti32x4 XMMWORD PTR [rbx],zmm20,0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `StorePartialVector4BySmallN`

```
        cmp     ebp,16
        jb      StorePartialVector4BySmallN
        test    r11,r11                     ; ZeroMode?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `StorePartialVectorSmallKBySmallN`

```
        cmp     r10d,16
        jb      StorePartialVectorSmallKBySmallN
        test    r11,r11                     ; ZeroMode?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `Supplies`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `set`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `sets`

```
;
; Process sets of 64 columns from the 4 rows in a loop.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `shl`

```
        mov     eax,1
        shl     eax,cl
        dec     eax
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `store`

```
        dec     eax
        kmovw   k1,eax                      ; compute vector load/store mask
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `string`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `sub`

```

        sub     r9,4
        jb      ProcessRemainingRows
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `subtract`

```
ProcessRemainingRows:
        add     r9,4                        ; correct for over-subtract above
        jnz     ProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## T

### `This`

```
;
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 c...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `tags`

```
;
;   Isa - Supplies the instruction set architecture string for function tags.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `test`

```
ENDIF
        test    r11,r11                     ; ZeroMode?
        jnz     SkipAccumulateOutput4By64
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `these`

```
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## U

### `unaligned`

```
        mov     ecx,r10d
        and     ecx,15                      ; isolate unaligned count
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `until`

```
;
; Some permute operations are deferred until the final store of the 4x64 block
; as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `VpdpbusdsZmmZmmZmm`

```
        vpxord zmm23,zmm23,zmm23
        VpdpbusdsZmmZmmZmm zmm20,zmm28,zmm16
        VpdpbusdsZmmZmmZmm zmm21,zmm28,zmm17
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `value`

```
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value
IFIDNI <Isa>, <Avx51...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `values`

```
;
; Broadcast the remaining 1 to 3 values from vector A.
;
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vector`

```
;   This module contains common kernel macros and structures for the quantized
;   integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vectors`

```
ProcessColumnLoopSmallKBy16:
        vpxor   xmm3,xmm3,xmm3              ; clear optional row vectors
        vpxor   xmm4,xmm4,xmm4
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vextracti32x4`

```
        jae     StoreOutput4By64
        vextracti32x4 XMMWORD PTR [rbx],zmm20,0
        vextracti32x4 XMMWORD PTR [rbx+4*4],zmm21,0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vinserti128`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm5,ymm5,xmm1,1        ; concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vmovdqu`

```
        lea     rax,[rdx+rcx*2]             ; compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD P...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vmovdqu32`

```
        lea     rax,[rdx+rcx*2]             ; compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD P...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vmovdqu8`

```
LoadPartialVector4BySmallN:
        vmovdqu8 zmm2{k1}{z},ZMMWORD PTR [rdx]
        vmovdqu8 zmm3{k1}{z},ZMMWORD PTR [rdx+rcx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpaddd`

```
        jnz     SkipAccumulateOutput4By64
        vpaddd  zmm20,zmm20,ZMMWORD PTR [rbx]
        vpaddd  zmm21,zmm21,ZMMWORD PTR [rbx+16*4]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpbroadcastd`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       ; a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpbroadcastw`

```
        mov     eax,1
        vpbroadcastw zmm29,eax
ENDIF
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpinsrb`

```
        je      BroadcastVectorARemainingBytes
        vpinsrb xmm0,xmm0,BYTE PTR [rdi+2],2
        jmp     BroadcastVectorARemainingBytes
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpinsrw`

```
        jb      LoadVectorASingleRemainingByte
        vpinsrw xmm0,xmm0,WORD PTR [rdi],0
        je      BroadcastVectorARemainingBytes
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpmaddubsw`

```
IFIDNI <Isa>, <Avx512Core>
        vpmaddubsw zmm16,zmm28,zmm16
        vpmaddwd zmm20,zmm16,zmm29
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpmaddwd`

```
        vpmaddubsw zmm16,zmm28,zmm16
        vpmaddwd zmm20,zmm16,zmm29
        vpmaddubsw zmm17,zmm28,zmm17
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw zmm20,zmm16,zmm17        ; interleave row data bytes
        vpunpckhbw zmm21,zmm16,zmm17
        vpunpcklbw zmm22,zmm18,zmm19
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpunpckhwd`

```
        vpunpcklwd zmm16,zmm20,zmm22        ; interleave row data words
        vpunpckhwd zmm17,zmm20,zmm22
        vpunpcklwd zmm18,zmm21,zmm23
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpunpcklbw`

```
        vmovdqu32 zmm19,ZMMWORD PTR [rax+rcx]
        vpunpcklbw zmm20,zmm16,zmm17        ; interleave row data bytes
        vpunpckhbw zmm21,zmm16,z...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpunpcklwd`

```
        vpunpckhbw zmm23,zmm18,zmm19
        vpunpcklwd zmm16,zmm20,zmm22        ; interleave row data words
        vpunpckhwd zmm17,zmm20,zmm22
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpxor`

```
ELSE
        vpxord zmm20,zmm20,zmm20
        vpxord zmm21,zmm21,zmm21
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vpxord`

```
ELSE
        vpxord zmm20,zmm20,zmm20
        vpxord zmm21,zmm21,zmm21
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vshufi32x4`

```
        vinserti128 ymm3,ymm3,xmm2,1
        vshufi32x4 zmm16,zmm5,zmm3,044h     ; concatenate 512-bit vector
IFIDNI <Isa>, <Avx512Core>
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `vzeroupper`

```
ExitKernel:
        vzeroupper

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## W

### `WORD`

```

        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `words`

```
        vpunpckhbw zmm23,zmm18,zmm19
        vpunpcklwd zmm16,zmm20,zmm22        ; interleave row data words
        vpunpckhwd zmm17,zmm20,zmm22
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## X

### `XMMWORD`

```
        jae     StoreOutput4By64
        vextracti32x4 XMMWORD PTR [rbx],zmm20,0
        vextracti32x4 XMMWORD PTR [rbx+4*4],zmm21,0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `xmm0`

```
ProcessRemainingSmallK:
        vpxor   xmm0,xmm0,xmm0
        cmp     r9d,2
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `xmm1`

```
ComputeOutput4By16:
        vpunpcklbw xmm1,xmm2,xmm3           ; interleave row data bytes
        vpunpckhbw xmm2,xmm2,xmm3
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `xmm2`

```
        jb      LoadPartialVector4BySmallN
        vmovdqu xmm2,XMMWORD PTR [rdx]
        vmovdqu xmm3,XMMWORD PTR [rdx+rcx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `xmm3`

```
        vmovdqu xmm2,XMMWORD PTR [rdx]
        vmovdqu xmm3,XMMWORD PTR [rdx+rcx]
        vmovdqu xmm4,XMMWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `xmm4`

```
        vmovdqu xmm3,XMMWORD PTR [rdx+rcx]
        vmovdqu xmm4,XMMWORD PTR [rax]
        vmovdqu xmm5,XMMWORD PTR [rax+rcx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `xmm5`

```
        vmovdqu xmm4,XMMWORD PTR [rax]
        vmovdqu xmm5,XMMWORD PTR [rax+rcx]
        jmp     ComputeOutput4By16
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `xor`

```
ELSE
        vpxord zmm20,zmm20,zmm20
        vpxord zmm21,zmm21,zmm21
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## Y

### `ymm3`

```
        vinserti128 ymm5,ymm5,xmm1,1        ; concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
        vshufi32x4 zmm16,zmm5,zmm3,044h ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ymm5`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm5,ymm5,xmm1,1        ; concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


## Z

### `ZMMWORD`

```
        lea     rax,[rdx+rcx*2]             ; compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD P...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `ZeroMode`

```
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value
IFIDNI <Isa>, <Avx51...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zero`

```
        mov     rcx,GemvU8S8KernelFrame.ldb[rsp]
        mov     r11,rsp                     ; set ZeroMode to any non-zero value
IFIDNI <Isa>, <Avx51...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm16`

```
        lea     rax,[rdx+rcx*2]             ; compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD P...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm17`

```
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD PTR [rdx+rcx]
        vmovdqu32 zmm18,ZMMWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm18`

```
        vmovdqu32 zmm17,ZMMWORD PTR [rdx+rcx]
        vmovdqu32 zmm18,ZMMWORD PTR [rax]
        vmovdqu32 zmm19,ZMMWORD PTR [rax+rcx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm19`

```
        vmovdqu32 zmm18,ZMMWORD PTR [rax]
        vmovdqu32 zmm19,ZMMWORD PTR [rax+rcx]
        vpunpcklbw zmm20,zmm16,zmm17        ; interleave row d...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm2`

```
        mov     eax,1
        vpbroadcastw zmm29,eax
ENDIF
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm20`

```
        vmovdqu32 zmm19,ZMMWORD PTR [rax+rcx]
        vpunpcklbw zmm20,zmm16,zmm17        ; interleave row data bytes
        vpunpckhbw zmm21,zmm16,z...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm21`

```
        vpunpcklbw zmm20,zmm16,zmm17        ; interleave row data bytes
        vpunpckhbw zmm21,zmm16,zmm17
        vpunpcklbw zmm22,zmm18,zmm19
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm22`

```
        vpunpckhbw zmm21,zmm16,zmm17
        vpunpcklbw zmm22,zmm18,zmm19
        vpunpckhbw zmm23,zmm18,zmm19
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm23`

```
        vpunpcklbw zmm22,zmm18,zmm19
        vpunpckhbw zmm23,zmm18,zmm19
        vpunpcklwd zmm16,zmm20,zmm22        ; interleave row data words
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm28`

```
        mov     rbp,r10                     ; reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       ; a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm29`

```
        mov     eax,1
        vpbroadcastw zmm29,eax
ENDIF
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm3`

```
        vmovdqu8 zmm2{k1}{z},ZMMWORD PTR [rdx]
        vmovdqu8 zmm3{k1}{z},ZMMWORD PTR [rdx+rcx]
        vmovdqu8 zmm4{k1}{z},ZMMWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm4`

```
        vmovdqu8 zmm3{k1}{z},ZMMWORD PTR [rdx+rcx]
        vmovdqu8 zmm4{k1}{z},ZMMWORD PTR [rax]
        vmovdqu8 zmm5{k1}{z},ZMMWORD PTR [rax+rcx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)

### `zmm5`

```
        vmovdqu8 zmm4{k1}{z},ZMMWORD PTR [rax]
        vmovdqu8 zmm5{k1}{z},ZMMWORD PTR [rax+rcx]

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
