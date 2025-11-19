# Keywords Index: SgemmKernelCommon.inc

**Source:** `third_party/mlas/lib/i386/SgemmKernelCommon.inc`
**Total Keywords:** 92

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Alpha`

```
        ldc DWORD ?
        Alpha DWORD ?
        ZeroMode DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `address`

```
;
;   ecx - Stores the address of the matrix A data from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `are`

```
;
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `argument`

```
;
;   ebp - Stores the CountN argument from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `available`

```
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `CountK`

```
        MatrixC DWORD ?
        CountK DWORD ?
        CountM DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `CountM`

```
        CountK DWORD ?
        CountM DWORD ?
        CountN DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `CountN`

```
        CountM DWORD ?
        CountN DWORD ?
        lda DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `code`

```
;
;   This macro implements the common prologue code for the SGEMM kernels.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## D

### `DWORD`

```

        SavedEdi DWORD ?
        SavedEsi DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `data`

```
;
;   ecx - Stores the address of the matrix A data from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## E

### `ENDM`

```

        ENDM

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `ENDS`

```

SgemmKernelFrame ENDS

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `ebp`

```
;
;   ebp - Stores the CountN argument from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `ebx`

```
;
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `ecx`

```
;
;   ecx - Stores the address of the matrix A data from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `edi`

```
;
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `edx`

```
;
;   edx - Stores the address of the matrix B data from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `epilogue`

```
;
;   This macro implements the common epilogue code for the SGEMM kernels.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `esi`

```
;
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `esp`

```
        push    edi
        mov     edx,SgemmKernelFrame.MatrixB[esp]
        mov     esi,SgemmKernelFrame.MatrixC[esp]
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## F

### `for`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `frame`

```
;
; Stack frame layout for the SGEMM kernels.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `from`

```
;
;   ecx - Stores the address of the matrix A data from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## I

### `implements`

```
;
;   This macro implements the common prologue code for the SGEMM kernels.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `inc`

```
;
;   SgemmKernelCommon.inc
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## K

### `kernel`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `kernels`

```
;
; Stack frame layout for the SGEMM kernels.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `layout`

```
;
; Stack frame layout for the SGEMM kernels.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `lda`

```
        CountN DWORD ?
        lda DWORD ?
        ldc DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `ldc`

```
        lda DWORD ?
        ldc DWORD ?
        Alpha DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## M

### `MACRO`

```

SgemmKernelEntry MACRO

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `MatrixA`

```
        ReturnAddress DWORD ?
        MatrixA DWORD ?
        MatrixB DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `MatrixB`

```
        MatrixA DWORD ?
        MatrixB DWORD ?
        MatrixC DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `MatrixC`

```
        MatrixB DWORD ?
        MatrixC DWORD ?
        CountK DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `macro`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `matrix`

```
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `mov`

```
        push    edi
        mov     edx,SgemmKernelFrame.MatrixB[esp]
        mov     esi,SgemmKernelFrame.MatrixC[esp]
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `multiply`

```
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `None`

```
;
;   None.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## O

### `operation`

```
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## P

### `Previous`

```
;
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `pop`

```

        pop     edi
        pop     esi
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `precision`

```
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `prologue`

```
;
;   This macro implements the common prologue code for the SGEMM kernels.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `push`

```

        push    ebp
        push    ebx
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## R

### `Registers`

```
;
; Return Registers:
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Return`

```
        SavedEbp DWORD ?
        ReturnAddress DWORD ?
        MatrixA DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `ReturnAddress`

```
        SavedEbp DWORD ?
        ReturnAddress DWORD ?
        MatrixA DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `registers`

```
;
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## S

### `SGEMM`

```
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `STRUCT`

```

SgemmKernelFrame STRUCT

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SavedEbp`

```
        SavedEbx DWORD ?
        SavedEbp DWORD ?
        ReturnAddress DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SavedEbx`

```
        SavedEsi DWORD ?
        SavedEbx DWORD ?
        SavedEbp DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SavedEdi`

```

        SavedEdi DWORD ?
        SavedEsi DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SavedEsi`

```
        SavedEdi DWORD ?
        SavedEsi DWORD ?
        SavedEbx DWORD ?
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SgemmKernelCommon`

```
;
;   SgemmKernelCommon.inc
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SgemmKernelEntry`

```

SgemmKernelEntry MACRO

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SgemmKernelExit`

```

SgemmKernelExit MACRO

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SgemmKernelFrame`

```

SgemmKernelFrame STRUCT

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Stack`

```
;
; Stack frame layout for the SGEMM kernels.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Stores`

```
;
;   ecx - Stores the address of the matrix A data from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `single`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `stack`

```
;
;   ecx - Stores the address of the matrix A data from the stack frame.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `stored`

```
;
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## T

### `This`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `temporaries`

```
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## V

### `values`

```
;
;   ebx, esi, edi - Previous values stored on the stack and the registers are
;       available as temporaries.
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## Z

### `ZeroMode`

```
        Alpha DWORD ?
        ZeroMode DWORD ?

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
