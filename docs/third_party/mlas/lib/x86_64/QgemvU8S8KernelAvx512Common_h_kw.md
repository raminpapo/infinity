# Keywords Index: QgemvU8S8KernelAvx512Common.h

**Source:** `third_party/mlas/lib/x86_64/QgemvU8S8KernelAvx512Common.h`
**Total Keywords:** 235

---


## A

### `AVX512`

```
    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `AVX512VNNI`

```
    integer matrix/vector multiply operation (QGEMV) for the AVX512 core and
    AVX512VNNI kernels.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Avx512Core`

```
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `above`

```
.LProcessRemainingRows:
        add     rcx,4                       # correct for over-subtract above
        jnz     .LProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `add`

```

    A (rdi) - Supplies the address of vector A.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `address`

```

    A (rdi) - Supplies the address of vector A.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `advance`

```
        mov     rdx,rsi                     # reload matrix B
        lea     rsi,[rsi+r9*4]              # advance matrix B by 4 rows
        mov    ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `any`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `architecture`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `are`

```
//
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## B

### `BYTE`

```
        je      .LBroadcastVectorARemainingBytes
        vpinsrb xmm0,xmm0,BYTE PTR [rdi+2],2
        jmp     .LBroadcastVectorARemainingBytes
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Broadcast`

```
//
// Broadcast the remaining 1 to 3 values from vector A.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `bit`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm5,ymm5,xmm1,1        # concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `block`

```
//
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `broadcast`

```
        mov     eax,1
        vpbroadcastw zmm29,eax
.endif
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `bytes`

```
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       # advance matrix A by 4 bytes

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## C

### `C_UNDERSCORE`

```

        .globl  C_UNDERSCORE(MlasGemvU8S8Kernel\Isa\())
C_UNDERSCORE(MlasGemvU8S8Kernel\Isa\()):
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `CountK`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `CountN`

```

    CountN (r8) - Supplies the number of columns from matrix B and matrix C to
        iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `clear`

```
.LAdvanceRowLoop4:
        xor     r11,r11                     # clear ZeroMode
        sub     rcx,4                       # decrement CountK
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `cmp`

```
.LProcessColumnLoop4By64:
        cmp     rbp,64
        jb      .LProcessColumnLoop4By16
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `code`

```

    This macro generates the common AVX512 code for the inner kernel to compute
    matrix/vector multiplication.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `columns`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `compute`

```

    This macro generates the common AVX512 code for the inner kernel to compute
    matrix/vector multiplication.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `concatenate`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm5,ymm5,xmm1,1        # concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `core`

```
    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `correct`

```
.LProcessRemainingRows:
        add     rcx,4                       # correct for over-subtract above
        jnz     .LProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `count`

```
        mov     ecx,r8d
        and     ecx,15                      # isolate unaligned count
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## D

### `DWORD`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       # a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `data`

```
        vmovdqu32 zmm19,ZMMWORD PTR [rax+r9]
        vpunpcklbw zmm20,zmm16,zmm17        # interleave row data bytes
        vpunpckhbw zmm21,zmm16,zm...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `dec`

```
        shl     eax,cl
        dec     eax
        kmovw   k1,eax                      # compute vector load/store mask
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `decrement`

```
        add     rbx,64*4                    # advance matrix C by 64 columns
        sub     rbp,64                      # decrement CountN
        jn...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `deferred`

```
//
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `dimension`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## E

### `eax`

```
        and     ecx,15                      # isolate unaligned count
        mov     eax,1
        shl     eax,cl
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `ebp`

```
        lea     rax,[rdx+r9*2]             # compute matrix B plus 2 rows
        cmp     ebp,16
        jb      .LLoadPartialVector4BySmallN
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `ecx`

```
        mov     rbx,rcx
        mov     ecx,r8d
        and     ecx,15                      # isolate unaligned count
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `else`

```
        vpmaddwd zmm23,zmm19,zmm29
.else
        vpxord zmm20,zmm20,zmm20
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `endif`

```
        vpbroadcastw zmm29,eax
.endif

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `equ`

```

        .equ    .LGemvU8S8KernelFrame_SavedRbx, 0
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `expensive`

```
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## F

### `final`

```
//
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `first`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `frame`

```
//
// Stack frame layout for the U8S8 kernel.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `from`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `function`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## G

### `GemvU8S8KernelAvx512Function`

```

        .macro GemvU8S8KernelAvx512Function Isa

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `generates`

```

    This macro generates the common AVX512 code for the inner kernel to compute
    matrix/vector multiplication.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `globl`

```

        .globl  C_UNDERSCORE(MlasGemvU8S8Kernel\Isa\())
C_UNDERSCORE(MlasGemvU8S8Kernel\Isa\()):
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## I

### `Isa`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `ifeqs`

```
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `inner`

```

    This macro generates the common AVX512 code for the inner kernel to compute
    matrix/vector multiplication.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `instruction`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `integer`

```
    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `interleave`

```
        vmovdqu32 zmm19,ZMMWORD PTR [rax+r9]
        vpunpcklbw zmm20,zmm16,zmm17        # interleave row data bytes
        vpunpckhbw zmm21,zmm16,zm...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `isolate`

```
        mov     ecx,r8d
        and     ecx,15                      # isolate unaligned count
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `iterate`

```
    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## J

### `jae`

```
        cmp     rcx,4                       # final 4x64 block?
        jae     .LStoreOutput4By64
        vextracti32x4 XMMWORD PTR [rbx],zmm20,0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `jmp`

```
        vextracti32x4 XMMWORD PTR [rbx+60*4],zmm23,3
        jmp     .LAdvanceColumnLoop64

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `jnz`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By64
        vpaddd  zmm20,zmm20,ZMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## K

### `kernel`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `kernels`

```
    integer matrix/vector multiply operation (QGEMV) for the AVX512 core and
    AVX512VNNI kernels.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `kmovw`

```
        dec     eax
        kmovw   k1,eax                      # compute vector load/store mask
        mov     rcx,rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## L

### `LAdvanceColumnLoop64`

```
        vextracti32x4 XMMWORD PTR [rbx+60*4],zmm23,3
        jmp     .LAdvanceColumnLoop64

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LAdvanceRowLoop4`

```

.LAdvanceRowLoop4:
        xor     r11,r11                     # clear ZeroMode
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LBroadcastVectorARemainingBytes`

```
        vpinsrw xmm0,xmm0,WORD PTR [rdi],0
        je      .LBroadcastVectorARemainingBytes
        vpinsrb xmm0,xmm0,BYTE PTR [rdi+2],2
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LComputeOutput4By16`

```
        vmovdqu xmm5,XMMWORD PTR [rax+r9]
        jmp     .LComputeOutput4By16

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LComputeOutputSmallKBy16`

```
        cmp     ecx,2
        jb      .LComputeOutputSmallKBy16
        vmovdqu xmm3,XMMWORD PTR [rsi+r9]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LExitKernel`

```

.LExitKernel:
        vzeroupper
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LGemvU8S8KernelFrame_ReturnAddress`

```
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
        .equ    .LGemvU8S8KernelFrame_ReturnAddress, 16

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LGemvU8S8KernelFrame_SavedRbp`

```
        .equ    .LGemvU8S8KernelFrame_SavedRbx, 0
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
        .equ    .LGemvU8S8KernelFrame_ReturnAddres...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LGemvU8S8KernelFrame_SavedRbx`

```

        .equ    .LGemvU8S8KernelFrame_SavedRbx, 0
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LLoadPartialVector4BySmallN`

```
        cmp     ebp,16
        jb      .LLoadPartialVector4BySmallN
        vmovdqu xmm2,XMMWORD PTR [rdx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LLoadPartialVectorSmallKBySmallN`

```
        cmp     r8d,16
        jb      .LLoadPartialVectorSmallKBySmallN
        vmovdqu xmm2,XMMWORD PTR [rsi]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LLoadVectorASingleRemainingByte`

```
        cmp     ecx,2
        jb      .LLoadVectorASingleRemainingByte
        vpinsrw xmm0,xmm0,WORD PTR [rdi],0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LProcessColumnLoop4By16`

```
        cmp     rbp,64
        jb      .LProcessColumnLoop4By16
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LProcessColumnLoop4By64`

```

.LProcessColumnLoop4By64:
        cmp     rbp,64
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LProcessColumnLoopSmallKBy16`

```

.LProcessColumnLoopSmallKBy16:
        vpxor   xmm3,xmm3,xmm3              # clear optional row vectors
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LProcessRemainingRows`

```
        sub     rcx,4
        jb      .LProcessRemainingRows

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LProcessRemainingSmallK`

```
        add     rcx,4                       # correct for over-subtract above
        jnz     .LProcessRemainingSmallK

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LProcessRowLoop4`

```

.LProcessRowLoop4:
        mov     rdx,rsi                     # reload matrix B
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LSkipAccumulateOutput4By16`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By16
        vpaddd  zmm20,zmm20,ZMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LSkipAccumulateOutput4By64`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By64
        vpaddd  zmm20,zmm20,ZMMWORD PTR [rbx]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LSkipAccumulateOutput4BySmallN`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4BySmallN
        vpaddd  zmm20{k1}{z},zmm20,ZMMWORD PTR...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LSkipAccumulateOutputSmallKBy16`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutputSmallKBy16
        vpaddd  zmm20,zmm20,ZMMWORD PTR [r10]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LSkipAccumulateOutputSmallKBySmallN`

```
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutputSmallKBySmallN
        vpaddd  zmm20{k1}{z},zmm20,ZMMWOR...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LStoreOutput4By64`

```
        cmp     rcx,4                       # final 4x64 block?
        jae     .LStoreOutput4By64
        vextracti32x4 XMMWORD PTR [rbx],zmm20,0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LStorePartialVector4BySmallN`

```
        cmp     ebp,16
        jb      .LStorePartialVector4BySmallN
        test    r11,r11                     # ZeroMode?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `LStorePartialVectorSmallKBySmallN`

```
        cmp     r8d,16
        jb      .LStorePartialVectorSmallKBySmallN
        test    r11,r11                     # ZeroMode?
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `layout`

```
//
// Stack frame layout for the U8S8 kernel.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `ldb`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `lea`

```
        mov     rdx,rsi                     # reload matrix B
        lea     rsi,[rsi+r9*4]              # advance matrix B by 4 rows
        mov    ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `load`

```
        dec     eax
        kmovw   k1,eax                      # compute vector load/store mask
        mov     rcx,rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `loop`

```
//
// Process 4 rows of matrix B in a loop.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `MlasGemvU8S8Kernel`

```

        .globl  C_UNDERSCORE(MlasGemvU8S8Kernel\Isa\())
C_UNDERSCORE(MlasGemvU8S8Kernel\Isa\()):
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `mask`

```
        dec     eax
        kmovw   k1,eax                      # compute vector load/store mask
        mov     rcx,rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `matrix`

```
    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `mov`

```

        mov     rbx,rcx
        mov     ecx,r8d
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `multiplication`

```
    This macro generates the common AVX512 code for the inner kernel to compute
    matrix/vector multiplication.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `multiply`

```
    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `non`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `number`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## O

### `operation`

```
    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `operations`

```
//
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `optional`

```
.LProcessColumnLoopSmallKBy16:
        vpxor   xmm3,xmm3,xmm3              # clear optional row vectors
        vpxor   xmm4,xmm4,xmm4
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `over`

```
    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## P

### `PTR`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       # a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Process`

```
//
// Process 4 rows of matrix B in a loop.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `permute`

```
//
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `permutes`

```
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `plus`

```
        jb      .LProcessColumnLoop4By16
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PT...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `pop`

```

        pop     rbx
        pop     rbp
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `process`

```
//
// Process sets of 16 columns from the 4 rows in a loop or process the remaining
// 1 to 15 columns.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `push`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## Q

### `QGEMV`

```
    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `QgemvU8S8KernelAvx512Common`

```

    QgemvU8S8KernelAvx512Common.h

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `quantized`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## R

### `Return`

```
        .equ    .LGemvU8S8KernelFrame_SavedRbp, 8
        .equ    .LGemvU8S8KernelFrame_ReturnAddress, 16

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `r10`

```
        mov     rcx,rbx
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `r11`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `r8d`

```
        mov     rbx,rcx
        mov     ecx,r8d
        and     ecx,15                      # isolate unaligned count
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rax`

```
        jb      .LProcessColumnLoop4By16
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PT...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rbp`

```

        push    rbp
        push    rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rbx`

```
        push    rbp
        push    rbx

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rcx`

```

    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rdi`

```

    A (rdi) - Supplies the address of vector A.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rdx`

```

    C (rdx) - Supplies the address of matrix C.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `reload`

```
.LProcessRowLoop4:
        mov     rdx,rsi                     # reload matrix B
        lea     rsi,[rsi+r9*4]              # advance matrix B by 4 r...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `remaining`

```
//
// Process sets of 16 columns from the 4 rows in a loop or process the remaining
// 1 to 15 columns.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `ret`

```
        pop     rbp
        ret

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix/vector multiplication.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `row`

```
    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rows`

```
    CountK (rcx) - Supplies the number of columns from vector A and the number
        of rows from matrix B to iterate over.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rsi`

```

    B (rsi) - Supplies the address of matrix B.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `rsp`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## S

### `Some`

```
//
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Stack`

```
//
// Stack frame layout for the U8S8 kernel.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `Supplies`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `set`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `sets`

```
//
// Process sets of 64 columns from the 4 rows in a loop.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `shl`

```
        mov     eax,1
        shl     eax,cl
        dec     eax
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `store`

```
        dec     eax
        kmovw   k1,eax                      # compute vector load/store mask
        mov     rcx,rbx
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `string`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `sub`

```

        sub     rcx,4
        jb      .LProcessRemainingRows
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `subtract`

```
.LProcessRemainingRows:
        add     rcx,4                       # correct for over-subtract above
        jnz     .LProcessRemainingSmallK
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## T

### `This`

```

    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 co...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `tags`

```

    Isa - Supplies the instruction set architecture string for function tags.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `test`

```
.endif
        test    r11,r11                     # ZeroMode?
        jnz     .LSkipAccumulateOutput4By64
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `these`

```
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## U

### `U8S8`

```

    QgemvU8S8KernelAvx512Common.h

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `unaligned`

```
        mov     ecx,r8d
        and     ecx,15                      # isolate unaligned count
        mov     eax,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `until`

```
//
// Some permute operations are deferred until the final store of the 4x64 block
// as these permutes are expensive.
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `VpdpbusdsZmmZmmZmm`

```
        vpxord zmm23,zmm23,zmm23
        VpdpbusdsZmmZmmZmm zmm20,zmm28,zmm16
        VpdpbusdsZmmZmmZmm zmm21,zmm28,zmm17
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `value`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `values`

```
//
// Broadcast the remaining 1 to 3 values from vector A.
//
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vector`

```
    This module contains common kernel macros and structures for the quantized
    integer matrix/vector multiply operation (QGEMV) for the AVX512 cor...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vectors`

```
.LProcessColumnLoopSmallKBy16:
        vpxor   xmm3,xmm3,xmm3              # clear optional row vectors
        vpxor   xmm4,xmm4,xmm4
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vextracti32x4`

```
        jae     .LStoreOutput4By64
        vextracti32x4 XMMWORD PTR [rbx],zmm20,0
        vextracti32x4 XMMWORD PTR [rbx+4*4],zmm21,0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vinserti128`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm5,ymm5,xmm1,1        # concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vmovdqu`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD P...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vmovdqu32`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD P...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vmovdqu8`

```
.LLoadPartialVector4BySmallN:
        vmovdqu8 zmm2{k1}{z},ZMMWORD PTR [rdx]
        vmovdqu8 zmm3{k1}{z},ZMMWORD PTR [rdx+r9]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpaddd`

```
        jnz     .LSkipAccumulateOutput4By64
        vpaddd  zmm20,zmm20,ZMMWORD PTR [rbx]
        vpaddd  zmm21,zmm21,ZMMWORD PTR [rbx+16*4]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpbroadcastd`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       # a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpbroadcastw`

```
        mov     eax,1
        vpbroadcastw zmm29,eax
.endif
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpinsrb`

```
        je      .LBroadcastVectorARemainingBytes
        vpinsrb xmm0,xmm0,BYTE PTR [rdi+2],2
        jmp     .LBroadcastVectorARemainingBytes
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpinsrw`

```
        jb      .LLoadVectorASingleRemainingByte
        vpinsrw xmm0,xmm0,WORD PTR [rdi],0
        je      .LBroadcastVectorARemainingBytes
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpmaddubsw`

```
.ifeqs "\Isa\()", "Avx512Core"
        vpmaddubsw zmm16,zmm28,zmm16
        vpmaddwd zmm20,zmm16,zmm29
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpmaddwd`

```
        vpmaddubsw zmm16,zmm28,zmm16
        vpmaddwd zmm20,zmm16,zmm29
        vpmaddubsw zmm17,zmm28,zmm17
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw zmm20,zmm16,zmm17        # interleave row data bytes
        vpunpckhbw zmm21,zmm16,zmm17
        vpunpcklbw zmm22,zmm18,zmm19
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpunpckhwd`

```
        vpunpcklwd zmm16,zmm20,zmm22        # interleave row data words
        vpunpckhwd zmm17,zmm20,zmm22
        vpunpcklwd zmm18,zmm21,zmm23
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpunpcklbw`

```
        vmovdqu32 zmm19,ZMMWORD PTR [rax+r9]
        vpunpcklbw zmm20,zmm16,zmm17        # interleave row data bytes
        vpunpckhbw zmm21,zmm16,zm...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpunpcklwd`

```
        vpunpckhbw zmm23,zmm18,zmm19
        vpunpcklwd zmm16,zmm20,zmm22        # interleave row data words
        vpunpckhwd zmm17,zmm20,zmm22
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpxor`

```
.else
        vpxord zmm20,zmm20,zmm20
        vpxord zmm21,zmm21,zmm21
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vpxord`

```
.else
        vpxord zmm20,zmm20,zmm20
        vpxord zmm21,zmm21,zmm21
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vshufi32x4`

```
        vinserti128 ymm3,ymm3,xmm2,1
        vshufi32x4 zmm16,zmm5,zmm3,0x44     # concatenate 512-bit vector
.ifeqs "\Isa\()", "Avx512Core"
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `vzeroupper`

```
.LExitKernel:
        vzeroupper

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## W

### `WORD`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       # a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `words`

```
        vpunpckhbw zmm23,zmm18,zmm19
        vpunpcklwd zmm16,zmm20,zmm22        # interleave row data words
        vpunpckhwd zmm17,zmm20,zmm22
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## X

### `XMMWORD`

```
        jae     .LStoreOutput4By64
        vextracti32x4 XMMWORD PTR [rbx],zmm20,0
        vextracti32x4 XMMWORD PTR [rbx+4*4],zmm21,0
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `xmm0`

```
.LProcessRemainingSmallK:
        vpxor   xmm0,xmm0,xmm0
        cmp     ecx,2
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `xmm1`

```
.LComputeOutput4By16:
        vpunpcklbw xmm1,xmm2,xmm3           # interleave row data bytes
        vpunpckhbw xmm2,xmm2,xmm3
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `xmm2`

```
        jb      .LLoadPartialVector4BySmallN
        vmovdqu xmm2,XMMWORD PTR [rdx]
        vmovdqu xmm3,XMMWORD PTR [rdx+r9]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `xmm3`

```
        vmovdqu xmm2,XMMWORD PTR [rdx]
        vmovdqu xmm3,XMMWORD PTR [rdx+r9]
        vmovdqu xmm4,XMMWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `xmm4`

```
        vmovdqu xmm3,XMMWORD PTR [rdx+r9]
        vmovdqu xmm4,XMMWORD PTR [rax]
        vmovdqu xmm5,XMMWORD PTR [rax+r9]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `xmm5`

```
        vmovdqu xmm4,XMMWORD PTR [rax]
        vmovdqu xmm5,XMMWORD PTR [rax+r9]
        jmp     .LComputeOutput4By16
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `xor`

```
.else
        vpxord zmm20,zmm20,zmm20
        vpxord zmm21,zmm21,zmm21
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## Y

### `ymm3`

```
        vinserti128 ymm5,ymm5,xmm1,1        # concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
        vshufi32x4 zmm16,zmm5,zmm3,0x44 ...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `ymm5`

```
        vpunpckhwd xmm2,xmm2,xmm4
        vinserti128 ymm5,ymm5,xmm1,1        # concatenate 256-bit vector
        vinserti128 ymm3,ymm3,xmm2,1
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


## Z

### `ZMMWORD`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD P...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `ZeroMode`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zero`

```
        mov     r10,rdx
        mov     r11,rsp                     # set ZeroMode to any non-zero value
.ifeqs "\Isa\()", "Avx512Core"
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm16`

```
        lea     rax,[rdx+r9*2]              # compute matrix B plus 2 rows
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD P...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm17`

```
        vmovdqu32 zmm16,ZMMWORD PTR [rdx]
        vmovdqu32 zmm17,ZMMWORD PTR [rdx+r9]
        vmovdqu32 zmm18,ZMMWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm18`

```
        vmovdqu32 zmm17,ZMMWORD PTR [rdx+r9]
        vmovdqu32 zmm18,ZMMWORD PTR [rax]
        vmovdqu32 zmm19,ZMMWORD PTR [rax+r9]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm19`

```
        vmovdqu32 zmm18,ZMMWORD PTR [rax]
        vmovdqu32 zmm19,ZMMWORD PTR [rax+r9]
        vpunpcklbw zmm20,zmm16,zmm17        # interleave row da...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm2`

```
        mov     eax,1
        vpbroadcastw zmm29,eax
.endif
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm20`

```
        vmovdqu32 zmm19,ZMMWORD PTR [rax+r9]
        vpunpcklbw zmm20,zmm16,zmm17        # interleave row data bytes
        vpunpckhbw zmm21,zmm16,zm...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm21`

```
        vpunpcklbw zmm20,zmm16,zmm17        # interleave row data bytes
        vpunpckhbw zmm21,zmm16,zmm17
        vpunpcklbw zmm22,zmm18,zmm19
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm22`

```
        vpunpckhbw zmm21,zmm16,zmm17
        vpunpcklbw zmm22,zmm18,zmm19
        vpunpckhbw zmm23,zmm18,zmm19
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm23`

```
        vpunpcklbw zmm22,zmm18,zmm19
        vpunpckhbw zmm23,zmm18,zmm19
        vpunpcklwd zmm16,zmm20,zmm22        # interleave row data words
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm28`

```
        mov     rbp,r8                      # reload CountN
        vpbroadcastd zmm28,DWORD PTR [rdi]
        add     rdi,4                       # a...
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm29`

```
        mov     eax,1
        vpbroadcastw zmm29,eax
.endif
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm3`

```
        vmovdqu8 zmm2{k1}{z},ZMMWORD PTR [rdx]
        vmovdqu8 zmm3{k1}{z},ZMMWORD PTR [rdx+r9]
        vmovdqu8 zmm4{k1}{z},ZMMWORD PTR [rax]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm4`

```
        vmovdqu8 zmm3{k1}{z},ZMMWORD PTR [rdx+r9]
        vmovdqu8 zmm4{k1}{z},ZMMWORD PTR [rax]
        vmovdqu8 zmm5{k1}{z},ZMMWORD PTR [rax+r9]
```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)

### `zmm5`

```
        vmovdqu8 zmm4{k1}{z},ZMMWORD PTR [rax]
        vmovdqu8 zmm5{k1}{z},ZMMWORD PTR [rax+r9]

```

[↑ Back to docs](QgemvU8S8KernelAvx512Common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
