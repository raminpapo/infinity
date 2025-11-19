# Keywords Index: cvtfp16a.asm

**Source:** `third_party/mlas/lib/amd64/cvtfp16a.asm`
**Total Keywords:** 147

---


## A

### `ALIGN`

```

        ALIGN   16
MlasFp16MaskSign                DD      4 DUP (00007FFFh)
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `add`

```
;
;   Source (rcx) - Supplies the address of the source buffer of half-precision
;       floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `address`

```
;
;   Source (rcx) - Supplies the address of the source buffer of half-precision
;       floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `adjust`

```
        paddd   xmm1,XMMWORD PTR [MlasFp16AdjustExponent]
        paddd   xmm1,xmm2                   ; adjust exponent again for infinity/NaNs
      ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `advance`

```
        movq    xmm0,QWORD PTR [rcx]
        add     rcx,4*2                     ; advance S by 4 elements

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `again`

```
        paddd   xmm1,XMMWORD PTR [MlasFp16AdjustExponent]
        paddd   xmm1,xmm2                   ; adjust exponent again for infinity/NaNs
      ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `and`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `are`

```
MlasFp16MaskSign                DD      4 DUP (00007FFFh)
MlasFp16CompareInfinity         DD      4 DUP (00007C00h)
MlasFp16CompareSmallest         DD...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `asm`

```
;
;   cvtfp16a.asm
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## B

### `between`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `bit`

```
        pand    xmm1,XMMWORD PTR [MlasFp16MaskSign]
        pxor    xmm0,xmm1                   ; isolate sign bit
        movaps  xmm2,XMMWORD PTR [M...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `blend`

```
        pandn   xmm3,xmm1                   ; select elements that are not denormals
        por     xmm3,xmm4                   ; blend the selected ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `buffer`

```

        SUBTTL  "Convert buffer of half-precision floats to single-precision floats"
;++
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## C

### `Convert`

```

        SUBTTL  "Convert buffer of half-precision floats to single-precision floats"
;++
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `ConvertHalfToFloat`

```

        LEAF_ENTRY MlasConvertHalfToFloatBuffer, _TEXT

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Count`

```
;
;   Count (r8) - Supplies the number of elements to convert.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `cmp`

```
        jz      ExitRoutine
        cmp     r8,4
        jb      LoadPartialVector
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `const`

```

        .const

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `convert`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `converts`

```
;
;   This routine converts the source buffer of half-precision floats to the
;   destination buffer of single-precision floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `cvtfp16a`

```
;
;   cvtfp16a.asm
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## D

### `DUP`

```
        ALIGN   16
MlasFp16MaskSign                DD      4 DUP (00007FFFh)
MlasFp16CompareInfinity         DD      4 DUP (00007C00h)
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `DWORD`

```
ConvertHalfToFloat:
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `DWORDs`

```
ConvertHalfToFloat:
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Description`

```
;
; Routine Description:
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Destination`

```
;
;   Destination (edx) - Supplies the address of the destination buffer of
;       single-precision floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `denormals`

```
        movaps  xmm3,XMMWORD PTR [MlasFp16CompareSmallest]
        pcmpgtd xmm3,xmm1                   ; test for denormals
        pandn   xmm2,XMMWO...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `destination`

```
;   This routine converts the source buffer of half-precision floats to the
;   destination buffer of single-precision floats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `down`

```
        je      ExitRoutine
        movhlps xmm0,xmm0                   ; shift third element down
        add     rdx,4*2                     ; advan...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `duplicate`

```
ConvertHalfToFloat:
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## E

### `END`

```

        LEAF_END MlasConvertHalfToFloatBuffer, _TEXT

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `ExitRoutine`

```
        test    r8,r8
        jz      ExitRoutine
        cmp     r8,4
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `edx`

```
;
;   Destination (edx) - Supplies the address of the destination buffer of
;       single-precision floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `element`

```
;
;   Count (r8) - Supplies the number of elements to convert.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `elements`

```
;
;   Count (r8) - Supplies the number of elements to convert.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `exponent`

```
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate exponent/mantissa
  ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## F

### `FP16`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `FP32`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `floats`

```

        SUBTTL  "Convert buffer of half-precision floats to single-precision floats"
;++
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `for`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `formats`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `full`

```

        cmp     r8,4                        ; storing full vector?
        jb      StorePartialVector
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## H

### `half`

```

        SUBTTL  "Convert buffer of half-precision floats to single-precision floats"
;++
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `implementation`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `implements`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `inc`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `infinity`

```
        movaps  xmm2,XMMWORD PTR [MlasFp16CompareInfinity]
        pcmpgtd xmm2,xmm1                   ; test for infinity/NaNs
        movaps  xmm3,X...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `instructions`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `into`

```
        pandn   xmm2,XMMWORD PTR [MlasFp16AdjustExponent]
        pslld   xmm1,13                     ; shift exponent/mask into place
        movaps ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `isolate`

```
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate exponent/mantissa
  ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## J

### `jae`

```
        cmp     r8,4
        jae     LoadFullVector

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `jmp`

```
        pinsrw  xmm0,WORD PTR [rcx+4],2
        jmp     ConvertHalfToFloat

```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## L

### `LEAF_END`

```

        LEAF_END MlasConvertHalfToFloatBuffer, _TEXT

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `LEAF_ENTRY`

```

        LEAF_ENTRY MlasConvertHalfToFloatBuffer, _TEXT

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `LoadFullVector`

```

LoadFullVector:
        movq    xmm0,QWORD PTR [rcx]
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `LoadPartialVector`

```
        cmp     r8,4
        jb      LoadPartialVector

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `list`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `MlasConvertHalfToFloatBuffer`

```

        LEAF_ENTRY MlasConvertHalfToFloatBuffer, _TEXT

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `MlasFp16AdjustExponent`

```
MlasFp16CompareSmallest         DD      4 DUP (00000400h)
MlasFp16AdjustExponent          DD      4 DUP (38000000h)
MlasFp16MagicDenormal           DD...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `MlasFp16CompareInfinity`

```
MlasFp16MaskSign                DD      4 DUP (00007FFFh)
MlasFp16CompareInfinity         DD      4 DUP (00007C00h)
MlasFp16CompareSmallest         DD...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `MlasFp16CompareSmallest`

```
MlasFp16CompareInfinity         DD      4 DUP (00007C00h)
MlasFp16CompareSmallest         DD      4 DUP (00000400h)
MlasFp16AdjustExponent          DD...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `MlasFp16MagicDenormal`

```
MlasFp16AdjustExponent          DD      4 DUP (38000000h)
MlasFp16MagicDenormal           DD      4 DUP (38800000h)

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `MlasFp16MaskSign`

```
        ALIGN   16
MlasFp16MaskSign                DD      4 DUP (00007FFFh)
MlasFp16CompareInfinity         DD      4 DUP (00007C00h)
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `mantissa`

```
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate exponent/mantissa
  ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `mask`

```
        pandn   xmm2,XMMWORD PTR [MlasFp16AdjustExponent]
        pslld   xmm1,13                     ; shift exponent/mask into place
        movaps ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `merge`

```
        por     xmm3,xmm4                   ; blend the selected values together
        por     xmm0,xmm3                   ; merge sign into exponen...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `mlasi`

```
        .xlist
INCLUDE mlasi.inc
        .list
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `module`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `movaps`

```
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate exponent/mantissa
  ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `movhlps`

```
        je      ExitRoutine
        movhlps xmm0,xmm0                   ; shift third element down
        add     rdx,4*2                     ; advan...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `movq`

```
LoadFullVector:
        movq    xmm0,QWORD PTR [rcx]
        add     rcx,4*2                     ; advance S by 4 elements
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `movsd`

```
        jb      StoreLastElement
        movsd   QWORD PTR [rdx],xmm0
        je      ExitRoutine
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `movss`

```
StoreLastElement:
        movss   DWORD PTR [rdx],xmm0

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `movups`

```
        jb      StorePartialVector
        movups  XMMWORD PTR [rdx],xmm0
        add     rdx,4*4                     ; advance D by 4 elements
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## N

### `NaNs`

```
        movaps  xmm2,XMMWORD PTR [MlasFp16CompareInfinity]
        pcmpgtd xmm2,xmm1                   ; test for infinity/NaNs
        movaps  xmm3,X...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `not`

```
        pand    xmm4,xmm3                   ; select elements that are denormals
        pandn   xmm3,xmm1                   ; select elements that ar...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `number`

```
;
;   Count (r8) - Supplies the number of elements to convert.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## P

### `PTR`

```
LoadFullVector:
        movq    xmm0,QWORD PTR [rcx]
        add     rcx,4*2                     ; advance S by 4 elements
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `paddd`

```
        movaps  xmm4,xmm1
        paddd   xmm1,XMMWORD PTR [MlasFp16AdjustExponent]
        paddd   xmm1,xmm2                   ; adjust exponent agai...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `pand`

```
        movaps  xmm1,xmm0                   ; isolate exponent/mantissa
        pand    xmm1,XMMWORD PTR [MlasFp16MaskSign]
        pxor    xmm0,xmm1 ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `pandn`

```
        pcmpgtd xmm3,xmm1                   ; test for denormals
        pandn   xmm2,XMMWORD PTR [MlasFp16AdjustExponent]
        pslld   xmm1,13    ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `pcmpgtd`

```
        movaps  xmm2,XMMWORD PTR [MlasFp16CompareInfinity]
        pcmpgtd xmm2,xmm1                   ; test for infinity/NaNs
        movaps  xmm3,X...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `pinsrw`

```
        pxor    xmm0,xmm0
        pinsrw  xmm0,WORD PTR [rcx],0
        cmp     r8,2
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `place`

```
        pandn   xmm2,XMMWORD PTR [MlasFp16AdjustExponent]
        pslld   xmm1,13                     ; shift exponent/mask into place
        movaps ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `por`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `precision`

```

        SUBTTL  "Convert buffer of half-precision floats to single-precision floats"
;++
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `pslld`

```
        pandn   xmm2,XMMWORD PTR [MlasFp16AdjustExponent]
        pslld   xmm1,13                     ; shift exponent/mask into place
        movaps ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `punpcklwd`

```
ConvertHalfToFloat:
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `pxor`

```
        pand    xmm1,XMMWORD PTR [MlasFp16MaskSign]
        pxor    xmm0,xmm1                   ; isolate sign bit
        movaps  xmm2,XMMWORD PTR [M...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## Q

### `QWORD`

```
LoadFullVector:
        movq    xmm0,QWORD PTR [rcx]
        add     rcx,4*2                     ; advance S by 4 elements
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## R

### `Return`

```
;
; Return Value:
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Routine`

```
;
; Routine Description:
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `rcx`

```
;
;   Source (rcx) - Supplies the address of the source buffer of half-precision
;       floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `rdx`

```
        jb      StorePartialVector
        movups  XMMWORD PTR [rdx],xmm0
        add     rdx,4*4                     ; advance D by 4 elements
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `ret`

```
ExitRoutine:
        ret

```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `routine`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `routines`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## S

### `SSE2`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `SUBTTL`

```

        SUBTTL  "Convert buffer of half-precision floats to single-precision floats"
;++
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Source`

```
;
;   Source (rcx) - Supplies the address of the source buffer of half-precision
;       floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `StoreLastElement`

```
        cmp     r8,2
        jb      StoreLastElement
        movsd   QWORD PTR [rdx],xmm0
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `StorePartialVector`

```
        cmp     r8,4                        ; storing full vector?
        jb      StorePartialVector
        movups  XMMWORD PTR [rdx],xmm0
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `Supplies`

```
;
;   Source (rcx) - Supplies the address of the source buffer of half-precision
;       floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `select`

```
        subps   xmm4,XMMWORD PTR [MlasFp16MagicDenormal]
        pand    xmm4,xmm3                   ; select elements that are denormals
        pand...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `selected`

```
        pandn   xmm3,xmm1                   ; select elements that are not denormals
        por     xmm3,xmm4                   ; blend the selected ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `shift`

```
        pandn   xmm2,XMMWORD PTR [MlasFp16AdjustExponent]
        pslld   xmm1,13                     ; shift exponent/mask into place
        movaps ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `sign`

```
        pand    xmm1,XMMWORD PTR [MlasFp16MaskSign]
        pxor    xmm0,xmm1                   ; isolate sign bit
        movaps  xmm2,XMMWORD PTR [M...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `single`

```

        SUBTTL  "Convert buffer of half-precision floats to single-precision floats"
;++
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `source`

```
;
;   This routine converts the source buffer of half-precision floats to the
;   destination buffer of single-precision floats.
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `storing`

```

        cmp     r8,4                        ; storing full vector?
        jb      StorePartialVector
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `sub`

```
        pslld   xmm0,16                     ; shift sign into place
        subps   xmm4,XMMWORD PTR [MlasFp16MagicDenormal]
        pand    xmm4,xmm3...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `subps`

```
        pslld   xmm0,16                     ; shift sign into place
        subps   xmm4,XMMWORD PTR [MlasFp16MagicDenormal]
        pand    xmm4,xmm3...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## T

### `This`

```
;
;   This module implements routines to convert between FP16 and FP32 formats.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `test`

```

        test    r8,r8
        jz      ExitRoutine
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `that`

```
        subps   xmm4,XMMWORD PTR [MlasFp16MagicDenormal]
        pand    xmm4,xmm3                   ; select elements that are denormals
        pand...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `third`

```
        je      ExitRoutine
        movhlps xmm0,xmm0                   ; shift third element down
        add     rdx,4*2                     ; advan...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `together`

```
        pandn   xmm3,xmm1                   ; select elements that are not denormals
        por     xmm3,xmm4                   ; blend the selected ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `uses`

```
;
;   This implementation uses SSE2 instructions.
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## V

### `Value`

```
;
; Return Value:
;
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `values`

```
        pandn   xmm3,xmm1                   ; select elements that are not denormals
        por     xmm3,xmm4                   ; blend the selected ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `vector`

```

        cmp     r8,4                        ; storing full vector?
        jb      StorePartialVector
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## W

### `WORD`

```
LoadFullVector:
        movq    xmm0,QWORD PTR [rcx]
        add     rcx,4*2                     ; advance S by 4 elements
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `WORDs`

```
ConvertHalfToFloat:
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


## X

### `XMMWORD`

```
        movaps  xmm1,xmm0                   ; isolate exponent/mantissa
        pand    xmm1,XMMWORD PTR [MlasFp16MaskSign]
        pxor    xmm0,xmm1 ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `xlist`

```

        .xlist
INCLUDE mlasi.inc
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `xmm0`

```
LoadFullVector:
        movq    xmm0,QWORD PTR [rcx]
        add     rcx,4*2                     ; advance S by 4 elements
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `xmm1`

```
        punpcklwd xmm0,xmm0                 ; duplicate 4 WORDs to 4 DWORDs
        movaps  xmm1,xmm0                   ; isolate exponent/mantissa
  ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `xmm2`

```
        pxor    xmm0,xmm1                   ; isolate sign bit
        movaps  xmm2,XMMWORD PTR [MlasFp16CompareInfinity]
        pcmpgtd xmm2,xmm1   ...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `xmm3`

```
        pcmpgtd xmm2,xmm1                   ; test for infinity/NaNs
        movaps  xmm3,XMMWORD PTR [MlasFp16CompareSmallest]
        pcmpgtd xmm3,x...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)

### `xmm4`

```
        pslld   xmm1,13                     ; shift exponent/mask into place
        movaps  xmm4,xmm1
        paddd   xmm1,XMMWORD PTR [MlasFp16Adjus...
```

[↑ Back to docs](cvtfp16a_asm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
