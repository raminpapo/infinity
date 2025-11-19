# Keywords Index: QgemmU8S8KernelAmx.asm

**Source:** `third_party/mlas/lib/amd64/QgemmU8S8KernelAmx.asm`
**Total Keywords:** 313

---


## A

### `AMX`

```
;
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `AVX2`

```
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Abstract`

```
;
;Abstract:
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `AlignedCountK`

```
        lea     r13,[r8+r8*2]                   ; compute ldb * 3
        lea     rax,[r11+r11*2]                 ; compute AlignedCountK * 3
        ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `All`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `above`

```
CopyPackB_ProcessRemainingRowsN16:
        add     rbx,4                       ; correct for over-subtract above
        jz      CopyPackB_StoreColumn...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `accumulate`

```
        vpmaddwd ymm18,ymm18,ymm0           ; horizontal word+word=dword per row
        vpaddd  ymm30,ymm30,ymm18           ; accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `accumulator`

```
CopyPackB_ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           ; clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `accumulators`

```
CopyPackB_ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           ; clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `add`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `address`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `adjust`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `advance`

```
        mov     rdx,rsi                     ; rdx -> B start of 16 columns
        add     rsi,16                      ; advance next matrix B by 16 c...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `align`

```
        add     r9,16                       ; correct for over-subtract above
        jnz     CopyPackB_ProcessColumnNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `along`

```
;   ColumnSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `and`

```
        neg     r12
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `are`

```
;
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `asm`

```
;
;    QgemmU8S8KernelAmx.asm
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## B

### `BEGIN_EPILOGUE`

```

        BEGIN_EPILOGUE
        pop     r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `BIsSigned`

```
        ColumnSumBuffer QWORD ?
        BIsSigned QWORD ?

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `BYTE`

```
        vpxor   xmm2,xmm2,xmm2              ; generate word vector [0x0000]
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
        j...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `beginning`

```
        vpxor   xmm3,xmm3,xmm3
        mov     rdx,rsi                         ; src = A row beginning
        mov     rcx,rdi                        ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `bit`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `buffer`

```
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `byte`

```
        vmovdqu64 YMMWORD PTR [rcx+32],ymm16
        vpmaddubsw ymm18,ymm1,ymm18         ; horizontal byte+byte=word per row
        vpmaddwd ymm18,ym...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `bytes`

```
        vpaddd  ymm31,ymm31,ymm16
        add     rcx,64                      ; advance matrix D by 64 bytes
        sub     rbx,4                    ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## C

### `ColumnSumBuffer`

```
        CountK QWORD ?
        ColumnSumBuffer QWORD ?
        BIsSigned QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Compute`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA`

```
;
; Stack frame layout for the U8S8 CopyPackA routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ExitRoutine`

```
        add     r9,4                            ; correct for over-subtract above
        jz      CopyPackA_ExitRoutine

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ProcessNextColumnLoopM1`

```

CopyPackA_ProcessNextColumnLoopM1:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ProcessNextColumnLoopM4`

```

CopyPackA_ProcessNextColumnLoopM4:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ProcessNextRowM1`

```

CopyPackA_ProcessNextRowM1:
        vpxor   xmm0,xmm0,xmm0                  ; clear row accumulator
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ProcessNextRowM4`

```

CopyPackA_ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0                  ; clear row accumulators
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ProcessRemainingColumnsM1`

```
        sub     rbx,64                          ; k -= 64
        jb      CopyPackA_ProcessRemainingColumnsM1

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ProcessRemainingColumnsM4`

```
        sub     rbx,64
        jb      CopyPackA_ProcessRemainingColumnsM4

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ProcessRemainingRows`

```
        sub     r9,4                            ; m -= 4
        jb      CopyPackA_ProcessRemainingRows

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ReduceRowSumBufferM1`

```
        add     rbx,64                          ; correct for over-subtract above
        jz      CopyPackA_ReduceRowSumBufferM1

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackA_ReduceRowSumBufferM4`

```
        add     rbx,64                          ; correct for over-subtract above
        jz      CopyPackA_ReduceRowSumBufferM4

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB`

```
;
; Stack frame layout for the U8S8 CopyPackB routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_ExitRoutine`

```

CopyPackB_ExitRoutine:
        vzeroupper
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_InterleaveRowDataN16`

```

CopyPackB_InterleaveRowDataN16:
        vpunpcklbw xmm3,xmm16,xmm17         ; interleave row data
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_InterleaveRowDataUnaligned`

```

CopyPackB_InterleaveRowDataUnaligned:
        vpunpcklbw xmm3,xmm16,xmm17         ; interleave row data
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_K64Padding`

```

CopyPackB_K64Padding:
        vmovdqu64 YMMWORD PTR [rcx],ymm30   ; store 0
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_N16K64Padding`

```
        test    r12,r12
        jz      CopyPackB_N16K64PaddingFinished
        mov     rax, r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_N16K64PaddingFinished`

```
        test    r12,r12
        jz      CopyPackB_N16K64PaddingFinished
        mov     rax, r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_ProcessColumnNUnaligned`

```
        add     r9,16                       ; correct for over-subtract above
        jnz     CopyPackB_ProcessColumnNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_ProcessNextColumnN16`

```

CopyPackB_ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           ; clear column accumulators
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_ProcessNextRowLoopN16`

```

CopyPackB_ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   ; load 4 rows
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_ProcessNextRowLoopNUnaligned`

```

CopyPackB_ProcessNextRowLoopNUnaligned:
        vmovdqu64 xmm16,xmm2
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_ProcessRemainingColumns`

```
        sub     r9,16                       ; CountN -= 16
        jb      CopyPackB_ProcessRemainingColumns

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_ProcessRemainingRowsN16`

```
        sub     rbx,4
        jb      CopyPackB_ProcessRemainingRowsN16

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_ProcessRemainingRowsNUnaligned`

```
        sub     r10,4
        jb      CopyPackB_ProcessRemainingRowsNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_SkipUnsignedBitFlipVector`

```
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
        jnz     CopyPackB_SkipUnsignedBitFlipVector
        vpsllw  ymm2,ymm1,7      ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_StoreColumnSumBufferN16`

```
        add     rbx,4                       ; correct for over-subtract above
        jz      CopyPackB_StoreColumnSumBufferN16
        vmovdqu64 xmm1...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CopyPackB_StoreColumnSumBufferNUnaligned`

```
        add     r10,4
        jz      CopyPackB_StoreColumnSumBufferNUnaligned

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Copyright`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Corporation`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CountK`

```
        PreviousP4Home QWORD ?
        CountK QWORD ?
        ColumnSumBuffer QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CountM`

```
;
;   CountM (r9) - Supplies the number of rows of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `CountN`

```
;
;   CountN (r9) - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `clear`

```
CopyPackB_ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           ; clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `cmp`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                ; gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `column`

```
;
;   CountN (r9) - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `columns`

```
;
;   CountN (r9) - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `compute`

```
        mov     rsi,rdx                     ; Save B
        lea     rdi,[r8+r8*2]               ; compute ldb * 3
        mov     r10,GemmU8S8CopyPac...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `copies`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `copy`

```
;
;   CountN (r9) - Supplies the number of columns of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `correct`

```
CopyPackB_ProcessRemainingRowsN16:
        add     rbx,4                       ; correct for over-subtract above
        jz      CopyPackB_StoreColumn...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## D

### `DWORD`

```
        vphaddd        xmm0,xmm0,xmm0
        vmovd          DWORD PTR [r12],xmm0
        add     r12,4                           ; advance row sum bu...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `data`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `dec`

```
        add     rcx,64
        dec     rax
        jnz     CopyPackB_N16K64Padding
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `decrement`

```
        add     r12,4                           ; advance row sum buffer by 1 dword
        dec     r9                              ; decrement rows r...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `destination`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `dst`

```
        mov     rdx,rsi                         ; src = A row beginning
        mov     rcx,rdi                         ; dst = D row beginning
      ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `dword`

```
        vpmaddubsw ymm18,ymm1,ymm18         ; horizontal byte+byte=word per row
        vpmaddwd ymm18,ymm18,ymm0           ; horizontal word+word=dwo...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `dwords`

```
CopyPackB_N16K64PaddingFinished:
        add     r11,16*4                    ; advance column sum buffer by 16 dwords
        sub     r9,16           ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## E

### `END`

```

GemmU8S8CopyPackBFrame ENDS

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ENDS`

```

GemmU8S8CopyPackBFrame ENDS

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `END_PROLOGUE`

```
        push_reg r12
        END_PROLOGUE

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `each`

```
;   ColumnSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ebx`

```
        vmovaps xmm19,xmm2
        xor     ebx,ebx                     ; no more rows remaining
        test    r10b,2                      ; (CountK ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ecx`

```
        mov     rcx,r9                      ; load left over N
        neg     ecx                         ; compute load mask for left over N
       ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `elements`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `else`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `extra`

```
        mov     r11,GemmU8S8CopyPackBFrame.ColumnSumBuffer[rsp]
        lea     r12,[r10+3]                 ; compute extra padding for 64|K
        s...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## F

### `false`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `flip`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `fold`

```
        vpmaddwd       zmm3,zmm3,zmm30
        vextracti64x4  ymm16,zmm0,1             ; fold zmm -> ymm
        vextracti64x4  ymm17,zmm1,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `for`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `four`

```
;
; Reduce the sums for the four rows of output.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `frame`

```
;
; Stack frame layout for the U8S8 CopyPackB routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `from`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `functions`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## G

### `GemmU8S8CopyPackAFrame`

```

GemmU8S8CopyPackAFrame STRUCT

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `GemmU8S8CopyPackBFrame`

```

GemmU8S8CopyPackBFrame STRUCT
        SavedR12 QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `generate`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                ; gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## H

### `has`

```
;
; Process the less than 4 remaining rows where the row has 16 columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `horizontal`

```
        vmovdqu64 YMMWORD PTR [rcx+32],ymm16
        vpmaddubsw ymm18,ymm1,ymm18         ; horizontal byte+byte=word per row
        vpmaddwd ymm18,ym...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `implementation`

```
;
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `implements`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `input`

```
;
; Compute the bit flip vector to adjust input from U8 to S8.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `instructions`

```
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `integer`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `interleave`

```
CopyPackB_InterleaveRowDataN16:
        vpunpcklbw xmm3,xmm16,xmm17         ; interleave row data
        vpunpckhbw xmm17,xmm16,xmm17
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `interleaved`

```
        vpxord  ymm16,ymm16,ymm2
        vmovdqu64 YMMWORD PTR [rcx],ymm18   ; store interleaved rows
        vmovdqu64 YMMWORD PTR [rcx+32],ymm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## J

### `jae`

```
        sub     rbx,4                       ; subtract rows remaining
        jae     CopyPackB_ProcessNextRowLoopN16

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `jmp`

```
        vmovdqu64 xmm18,XMMWORD PTR [rdx+r8*2]
        jmp     CopyPackB_InterleaveRowDataN16

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `jne`

```
        dec     rax
        jne     CopyPackB_K64Padding
        jmp     CopyPackB_ExitRoutine
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `jnz`

```
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
        jnz     CopyPackB_SkipUnsignedBitFlipVector
        vpsllw  ymm2,ymm1,7      ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## K

### `kernel`

```
;
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `kmovq`

```
        shr     rbx,cl
        kmovq   k1,rbx
        mov     rcx,rax                     ; restore rcx (D)
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## L

### `License`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Licensed`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `layout`

```
;
; Stack frame layout for the U8S8 CopyPackB routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `lda`

```
;
;   lda (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ldb`

```
;
;   ldb (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `lea`

```
        mov     rsi,rdx                     ; Save B
        lea     rdi,[r8+r8*2]               ; compute ldb * 3
        mov     r10,GemmU8S8CopyPac...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `left`

```
        mov     rax,rcx                     ; save rcx (D)
        mov     rcx,r9                      ; load left over N
        neg     ecx         ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `less`

```
;
; Process the less than 4 remaining rows where the row has 16 columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `load`

```
        add     rsi,16                      ; advance next matrix B by 16 columns
        mov     rbx,r10                     ; reload rows remaining
...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `loop`

```
;
; Process 16 columns of matrix B in a loop.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## M

### `MIT`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Microsoft`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `MlasGemmU8S8CopyPackAAmx`

```

        NESTED_ENTRY MlasGemmU8S8CopyPackAAmx, _TEXT

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `MlasGemmU8S8CopyPackBAmx`

```

        NESTED_ENTRY MlasGemmU8S8CopyPackBAmx, _TEXT
        rex_push_reg rbp
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Module`

```
;
;Module Name:
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `mask`

```
        mov     rcx,r9                      ; load left over N
        neg     ecx                         ; compute load mask for left over N
       ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `matrix`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `module`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `more`

```
        vmovaps xmm19,xmm2
        xor     ebx,ebx                     ; no more rows remaining
        test    r10b,2                      ; (CountK ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `mov`

```

        mov     rsi,rdx                     ; Save B
        lea     rdi,[r8+r8*2]               ; compute ldb * 3
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `multiply`

```
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## N

### `NESTED_END`

```

        NESTED_END MlasGemmU8S8CopyPackBAmx, _TEXT

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `NESTED_ENTRY`

```

        NESTED_ENTRY MlasGemmU8S8CopyPackBAmx, _TEXT
        rex_push_reg rbp
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `NOT`

```
        lea     r11,[r10+63]
        and     r11,NOT 63                      ; align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        ;...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Name`

```
;
;Module Name:
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `neg`

```
        shr     r12,2
        neg     r12
        and     r12,15
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `next`

```
        mov     rdx,rsi                     ; rdx -> B start of 16 columns
        add     rsi,16                      ; advance next matrix B by 16 c...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `non`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `number`

```
;
;   ldb (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## O

### `only`

```
;
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `operation`

```
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `optionally`

```
        vinserti64x2 ymm16,ymm16,xmm17,1
        vpxord  ymm18,ymm18,ymm2            ; optionally adjust unsigned data
        vpxord  ymm16,ymm16,ymm...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `output`

```
;
; Reduce the sums for the four rows of output.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `over`

```
CopyPackB_ProcessRemainingRowsN16:
        add     rbx,4                       ; correct for over-subtract above
        jz      CopyPackB_StoreColumn...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## P

### `PTR`

```
        vpxor   xmm2,xmm2,xmm2              ; generate word vector [0x0000]
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
        j...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `PreviousP1Home`

```
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `PreviousP2Home`

```
        PreviousP1Home QWORD ?
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `PreviousP3Home`

```
        PreviousP2Home QWORD ?
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `PreviousP4Home`

```
        PreviousP3Home QWORD ?
        PreviousP4Home QWORD ?
        CountK QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Process`

```
;
; Process 16 columns of matrix B in a loop.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `packed`

```
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `packing`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `padding`

```
        mov     r11,GemmU8S8CopyPackBFrame.ColumnSumBuffer[rsp]
        lea     r12,[r10+3]                 ; compute extra padding for 64|K
        s...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `per`

```
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `pop`

```
        BEGIN_EPILOGUE
        pop     r12
        pop     rdi
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `push_reg`

```
        NESTED_ENTRY MlasGemmU8S8CopyPackBAmx, _TEXT
        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## Q

### `QGEMM`

```
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `QWORD`

```
GemmU8S8CopyPackBFrame STRUCT
        SavedR12 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Qgemm`

```
;
;    QgemmU8S8KernelAmx.asm
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `QgemmU8S8KernelAmx`

```
;
;    QgemmU8S8KernelAmx.asm
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `quantized`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## R

### `Reduce`

```
        add     rbx,64                          ; correct for over-subtract above
        jz      CopyPackA_ReduceRowSumBufferM4

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Restore`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Return`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ReturnAddress`

```
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
        PreviousP1Home QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `RowSumBuffer`

```
        CountK QWORD ?
        RowSumBuffer QWORD ?

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `r10`

```
        lea     rdi,[r8+r8*2]               ; compute ldb * 3
        mov     r10,GemmU8S8CopyPackBFrame.CountK[rsp]
        mov     r11,GemmU8S8CopyP...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `r10b`

```
        xor     ebx,ebx                     ; no more rows remaining
        test    r10b,2                      ; (CountK & 2) != 0?
        jz      ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `r10d`

```
        lea     rax,[r11+r11*2]                 ; compute AlignedCountK * 3
        mov     ecx,r10d                        ; CountK
        neg     e...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `r11`

```
        mov     r10,GemmU8S8CopyPackBFrame.CountK[rsp]
        mov     r11,GemmU8S8CopyPackBFrame.ColumnSumBuffer[rsp]
        lea     r12,[r10+3]    ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `r12`

```
        push_reg rdi
        push_reg r12
        END_PROLOGUE
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `r13`

```
        push_reg r12
        push_reg r13
        END_PROLOGUE
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rax`

```
        jz      CopyPackB_N16K64PaddingFinished
        mov     rax, r12
        vpxord  xmm30,xmm30,xmm30
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rbp`

```
        NESTED_ENTRY MlasGemmU8S8CopyPackBAmx, _TEXT
        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rbx`

```
        rex_push_reg rbp
        push_reg rbx
        push_reg rsi
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rcx`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rdi`

```
        push_reg rsi
        push_reg rdi
        push_reg r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rdx`

```
;
;   B (rdx) - Supplies the address of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `receive`

```
;
;   ColumnSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the columns.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `reduce`

```
        vpaddd         ymm3,ymm3,ymm19
        vphaddd        ymm0,ymm0,ymm1           ; reduce and interleave Sum1/Sum0
        vphaddd        ymm1,y...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `reduction`

```
        vextracti128   xmm1,ymm0,1              ; fold ymm -> xmm
        vpaddd         xmm0,xmm0,xmm1           ; reduction
        vphaddd        x...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `registers`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `reload`

```
        add     rsi,16                      ; advance next matrix B by 16 columns
        mov     rbx,r10                     ; reload rows remaining
...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `remaining`

```
        add     rsi,16                      ; advance next matrix B by 16 columns
        mov     rbx,r10                     ; reload rows remaining
...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `reserved`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `restore`

```
        kmovq   k1,rbx
        mov     rcx,rax                     ; restore rcx (D)
        sub     r10,4
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ret`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `return`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rex_push_reg`

```
        NESTED_ENTRY MlasGemmU8S8CopyPackBAmx, _TEXT
        rex_push_reg rbp
        push_reg rbx
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rights`

```
;
;Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `routine`

```
;
; Stack frame layout for the U8S8 CopyPackB routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `row`

```
;
;   ldb (r8) - Supplies the number of elements per row of the source matrix.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rows`

```
;
;   CountK - Supplies the number of rows of the source matrix to copy.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rsi`

```
        push_reg rbx
        push_reg rsi
        push_reg rdi
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `rsp`

```
        lea     rdi,[r8+r8*2]               ; compute ldb * 3
        mov     r10,GemmU8S8CopyPackBFrame.CountK[rsp]
        mov     r11,GemmU8S8CopyP...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## S

### `STRUCT`

```

GemmU8S8CopyPackBFrame STRUCT
        SavedR12 QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Save`

```
GemmU8S8CopyPackBFrame STRUCT
        SavedR12 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `SavedR12`

```
GemmU8S8CopyPackBFrame STRUCT
        SavedR12 QWORD ?
        SavedRdi QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `SavedR13`

```

        SavedR13 QWORD ?
        SavedR12 QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `SavedRbp`

```
        SavedRbx QWORD ?
        SavedRbp QWORD ?
        ReturnAddress QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `SavedRbx`

```
        SavedRsi QWORD ?
        SavedRbx QWORD ?
        SavedRbp QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `SavedRdi`

```
        SavedR12 QWORD ?
        SavedRdi QWORD ?
        SavedRsi QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `SavedRsi`

```
        SavedRdi QWORD ?
        SavedRsi QWORD ?
        SavedRbx QWORD ?
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Stack`

```
;
; Stack frame layout for the U8S8 CopyPackB routine.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Sum0`

```
        vpaddd         ymm3,ymm3,ymm19
        vphaddd        ymm0,ymm0,ymm1           ; reduce and interleave Sum1/Sum0
        vphaddd        ymm1,y...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Sum1`

```
        vpaddd         ymm3,ymm3,ymm19
        vphaddd        ymm0,ymm0,ymm1           ; reduce and interleave Sum1/Sum0
        vphaddd        ymm1,y...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Sum2`

```
        vphaddd        ymm0,ymm0,ymm1           ; reduce and interleave Sum1/Sum0
        vphaddd        ymm1,ymm2,ymm3           ; reduce and interle...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Sum3`

```
        vphaddd        ymm0,ymm0,ymm1           ; reduce and interleave Sum1/Sum0
        vphaddd        ymm1,ymm2,ymm3           ; reduce and interle...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `Supplies`

```
;
;   D (rcx) - Supplies the address of the destination packed buffer.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `save`

```
        vpxord  xmm31,xmm31,xmm31
        mov     rax,rcx                     ; save rcx (D)
        mov     rcx,r9                      ; load left o...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `shr`

```
        lea     r12,[r10+3]                 ; compute extra padding for 64|K
        shr     r12,2
        neg     r12
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `signed`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `single`

```
;
; Process a single row of matrix A in a loop.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `source`

```
;
;   This routine copies elements from the source matrix to the destination
;   packed buffer.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `src`

```
        vpxor   xmm3,xmm3,xmm3
        mov     rdx,rsi                         ; src = A row beginning
        mov     rcx,rdi                        ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `start`

```
        vpxord  xmm31,xmm31,xmm31
        mov     rdx,rsi                     ; rdx -> B start of 16 columns
        add     rsi,16                   ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `store`

```
        vpxord  ymm16,ymm16,ymm2
        vmovdqu64 YMMWORD PTR [rcx],ymm18   ; store interleaved rows
        vmovdqu64 YMMWORD PTR [rcx+32],ymm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `sub`

```

        sub     r9,16                       ; CountN -= 16
        jb      CopyPackB_ProcessRemainingColumns
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `subtract`

```
        add     rcx,64                      ; advance matrix D by 64 bytes
        sub     rbx,4                       ; subtract rows remaining
     ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `suited`

```
;
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `sum`

```
;
;   ColumnSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the columns.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `sums`

```
;
;   ColumnSumBuffer - Supplies the address of the buffer to receive the sums of
;       the elements along each of the columns.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## T

### `The`

```
;
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `These`

```
;
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `This`

```
;
;    This module implements the packing functions for the quantized integer matrix/matrix
;    multiply operation (QGEMM).
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `test`

```
        xor     ebx,ebx                     ; no more rows remaining
        test    r10b,2                      ; (CountK & 2) != 0?
        jz      ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `than`

```
;
; Process the less than 4 remaining rows where the row has 16 columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `the`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `true`

```
;
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## U

### `U8S8`

```
;
;    QgemmU8S8KernelAmx.asm
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `under`

```
;
;Licensed under the MIT License.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `unsigned`

```
;   BIsSigned - Supplies true if the source matrix is signed data, else false
;       if the source matrix is unsigned data.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `uses`

```
;    These packing functions are suited for AMX Qgemm kernel. The implementation only
;    uses AVX2 instructions.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vector`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                ; gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vextracti128`

```
        vphaddd        ymm0,ymm0,ymm1           ; reduce and interleave Sum3/Sum2/Sum1/Sum0
        vextracti128   xmm1,ymm0,1              ; fold ymm...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vextracti64x4`

```
        vpmaddwd       zmm3,zmm3,zmm30
        vextracti64x4  ymm16,zmm0,1             ; fold zmm -> ymm
        vextracti64x4  ymm17,zmm1,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vinserti64x2`

```
        vpunpckhwd xmm17,xmm17,xmm19
        vinserti64x2 ymm18,ymm18,xmm3,1
        vinserti64x2 ymm16,ymm16,xmm17,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vmovaps`

```
        vmovdqu64 xmm16,XMMWORD PTR [rdx]
        vmovaps xmm17,xmm2
        vmovaps xmm18,xmm2
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vmovd`

```
CopyPackB_ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   ; load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vmovdqu`

```
CopyPackB_ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   ; load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vmovdqu64`

```
CopyPackB_ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   ; load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vmovdqu8`

```
        vmovdqu64 xmm16,xmm2
        vmovdqu8 xmm16 {k1},XMMWORD PTR [rsi]
        vmovdqu64 xmm17,xmm2
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `volatile`

```
;
; Restore non-volatile registers and return.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpaddd`

```
        vpmaddwd ymm18,ymm18,ymm0           ; horizontal word+word=dword per row
        vpaddd  ymm30,ymm30,ymm18           ; accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpaddw`

```
        vpmaddubsw zmm16,zmm16,zmm31            ; horizontal byte+byte=word per row
        vpaddw     zmm0,zmm0,zmm16              ; add words to row...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpcmpeqw`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                ; gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vphaddd`

```
        vpaddd         ymm3,ymm3,ymm19
        vphaddd        ymm0,ymm0,ymm1           ; reduce and interleave Sum1/Sum0
        vphaddd        ymm1,y...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpmaddubsw`

```
        vmovdqu64 YMMWORD PTR [rcx+32],ymm16
        vpmaddubsw ymm18,ymm1,ymm18         ; horizontal byte+byte=word per row
        vpmaddwd ymm18,ym...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpmaddwd`

```
        vpmaddubsw ymm18,ymm1,ymm18         ; horizontal byte+byte=word per row
        vpmaddwd ymm18,ymm18,ymm0           ; horizontal word+word=dwo...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpor`

```
        vpsllw  ymm1,ymm0,8                 ; generate word vector [0x0100]
        vpor    ymm1,ymm0,ymm1              ; generate word vector [0x0101...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpord`

```
        vpsllw  zmm31,zmm30,8                   ; generate word vector [0x0100]
        vpord   zmm31,zmm30,zmm31               ; generate word vector...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpsllw`

```
        vpsrlw  ymm0,ymm0,15                ; generate word vector [0x0001]
        vpsllw  ymm1,ymm0,8                 ; generate word vector [0x0100...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpsrlw`

```
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                ; generate word vector [0x0001...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpternlogd`

```
        and     r11,NOT 63                      ; align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        ; generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpunpckhbw`

```
        vpunpcklbw xmm3,xmm16,xmm17         ; interleave row data
        vpunpckhbw xmm17,xmm16,xmm17
        vpunpcklbw xmm16,xmm18,xmm19
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpunpckhwd`

```
        vpunpcklwd xmm18,xmm3,xmm16
        vpunpckhwd xmm3,xmm3,xmm16
        vpunpcklwd xmm16,xmm17,xmm19
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpunpcklbw`

```
CopyPackB_InterleaveRowDataN16:
        vpunpcklbw xmm3,xmm16,xmm17         ; interleave row data
        vpunpckhbw xmm17,xmm16,xmm17
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpunpcklwd`

```
        vpunpckhbw xmm19,xmm18,xmm19
        vpunpcklwd xmm18,xmm3,xmm16
        vpunpckhwd xmm3,xmm3,xmm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpxor`

```

        vpxor   xmm2,xmm2,xmm2              ; generate word vector [0x0000]
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vpxord`

```
CopyPackB_ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           ; clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `vzeroupper`

```
CopyPackB_ExitRoutine:
        vzeroupper

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## W

### `where`

```
;
; Process the less than 4 remaining rows where the row has 16 columns.
;
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `word`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                ; gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `words`

```
CopyPackB_N16K64PaddingFinished:
        add     r11,16*4                    ; advance column sum buffer by 16 dwords
        sub     r9,16           ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## X

### `XMMWORD`

```
CopyPackB_ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   ; load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm`

```

        vpxor   xmm2,xmm2,xmm2              ; generate word vector [0x0000]
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm0`

```
CopyPackA_ProcessNextRowM4:
        vpxor   xmm0,xmm0,xmm0                  ; clear row accumulators
        vpxor   xmm1,xmm1,xmm1
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm1`

```
CopyPackB_ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   ; load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm16`

```
CopyPackB_ProcessNextRowLoopN16:
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   ; load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm17`

```
        vmovdqu64 xmm16,XMMWORD PTR [rdx]   ; load 4 rows
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r8]
        vmovdqu64 xmm18,XMMWORD PTR [rdx+r8*2]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm18`

```
        vmovdqu64 xmm17,XMMWORD PTR [rdx+r8]
        vmovdqu64 xmm18,XMMWORD PTR [rdx+r8*2]
        vmovdqu64 xmm19,XMMWORD PTR [rdx+rdi]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm19`

```
        vmovdqu64 xmm18,XMMWORD PTR [rdx+r8*2]
        vmovdqu64 xmm19,XMMWORD PTR [rdx+rdi]
        lea     rdx,[rdx+r8*4]              ; advance mat...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm2`

```

        vpxor   xmm2,xmm2,xmm2              ; generate word vector [0x0000]
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm3`

```
CopyPackB_ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           ; clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm30`

```
CopyPackB_ProcessNextColumnN16:
        vpxord  xmm30,xmm30,xmm30           ; clear column accumulators
        vpxord  xmm31,xmm31,xmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xmm31`

```
        vpxord  xmm30,xmm30,xmm30           ; clear column accumulators
        vpxord  xmm31,xmm31,xmm31
        mov     rdx,rsi                     ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `xor`

```

        vpxor   xmm2,xmm2,xmm2              ; generate word vector [0x0000]
        cmp     BYTE PTR GemmU8S8CopyPackBFrame.BIsSigned[rsp],0
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## Y

### `YMMWORD`

```
        vpxord  ymm16,ymm16,ymm2
        vmovdqu64 YMMWORD PTR [rcx],ymm18   ; store interleaved rows
        vmovdqu64 YMMWORD PTR [rcx+32],ymm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                ; gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm0`

```
        and     r12,15
        vpcmpeqw ymm0,ymm0,ymm0             ; generate word vector [0xFFFF]
        vpsrlw  ymm0,ymm0,15                ; gener...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm1`

```
        vpsrlw  ymm0,ymm0,15                ; generate word vector [0x0001]
        vpsllw  ymm1,ymm0,8                 ; generate word vector [0x0100...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm16`

```
        vinserti64x2 ymm18,ymm18,xmm3,1
        vinserti64x2 ymm16,ymm16,xmm17,1
        vpxord  ymm18,ymm18,ymm2            ; optionally adjust unsig...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm17`

```
        vextracti64x4  ymm16,zmm0,1             ; fold zmm -> ymm
        vextracti64x4  ymm17,zmm1,1
        vextracti64x4  ymm18,zmm2,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm18`

```
        vpunpckhwd xmm17,xmm17,xmm19
        vinserti64x2 ymm18,ymm18,xmm3,1
        vinserti64x2 ymm16,ymm16,xmm17,1
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm19`

```
        vextracti64x4  ymm18,zmm2,1
        vextracti64x4  ymm19,zmm3,1
        vpaddd         ymm0,ymm0,ymm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm2`

```
        jnz     CopyPackB_SkipUnsignedBitFlipVector
        vpsllw  ymm2,ymm1,7                 ; generate word vector [0x8080]

```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm3`

```
        vpmaddwd ymm18,ymm18,ymm0           ; horizontal word+word=dword per row
        vpaddd  ymm30,ymm30,ymm18           ; accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm30`

```
        vpmaddwd ymm18,ymm18,ymm0           ; horizontal word+word=dword per row
        vpaddd  ymm30,ymm30,ymm18           ; accumulate per column
 ...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `ymm31`

```
        vpmaddwd ymm16,ymm16,ymm0
        vpaddd  ymm31,ymm31,ymm16
        add     rcx,64                      ; advance matrix D by 64 bytes
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


## Z

### `ZMMWORD`

```
CopyPackA_ProcessNextColumnLoopM4:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm`

```
        and     r11,NOT 63                      ; align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        ; generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm0`

```
        vpmaddubsw zmm16,zmm16,zmm31            ; horizontal byte+byte=word per row
        vpaddw     zmm0,zmm0,zmm16              ; add words to row...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm1`

```
CopyPackA_ProcessNextColumnLoopM4:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm16`

```
CopyPackA_ProcessNextColumnLoopM4:
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r8]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm17`

```
        vmovdqu64  zmm16,ZMMWORD PTR [rdx]
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r8]
        vmovdqu64  zmm18,ZMMWORD PTR [rdx+r8*2]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm18`

```
        vmovdqu64  zmm17,ZMMWORD PTR [rdx+r8]
        vmovdqu64  zmm18,ZMMWORD PTR [rdx+r8*2]
        vmovdqu64  zmm19,ZMMWORD PTR [rdx+r13]
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm19`

```
        vmovdqu64  zmm18,ZMMWORD PTR [rdx+r8*2]
        vmovdqu64  zmm19,ZMMWORD PTR [rdx+r13]
        vmovdqu64  ZMMWORD PTR [rcx],zmm16
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm2`

```
        vpmaddubsw zmm18,zmm18,zmm31
        vpaddw     zmm2,zmm2,zmm18
        vpmaddubsw zmm19,zmm19,zmm31
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm3`

```
        and     r11,NOT 63                      ; align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        ; generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm30`

```
        and     r11,NOT 63                      ; align CountK up to 64
        vpternlogd zmm30,zmm30,zmm30,255        ; generate word vector [0xFFFF...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)

### `zmm31`

```
        vpsrlw  zmm30,zmm30,15                  ; generate word vector [0x0001]
        vpsllw  zmm31,zmm30,8                   ; generate word vector...
```

[↑ Back to docs](QgemmU8S8KernelAmx_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
