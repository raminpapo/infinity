# Keywords Index: SgemmKernelCommon.inc

**Source:** `third_party/mlas/lib/amd64/SgemmKernelCommon.inc`
**Total Keywords:** 70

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

### `addpf`

```

addpf                   EQU     addps
movupf                  EQU     movups
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `addps`

```

addpf                   EQU     addps
movupf                  EQU     movups
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## B

### `BCST`

```
FgemmElementPtr         EQU     DWORD PTR
FgemmElementBcst        EQU     DWORD BCST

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
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     DWORD PTR
FgemmElementBcst        EQU     DWORD BCST
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `Define`

```
;
; Define the single precision parameters.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## E

### `EQU`

```

FgemmElementShift       EQU     2
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## F

### `FgemmElementBcst`

```
FgemmElementPtr         EQU     DWORD PTR
FgemmElementBcst        EQU     DWORD BCST

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `FgemmElementPtr`

```
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     DWORD PTR
FgemmElementBcst        EQU     DWORD BCST
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `FgemmElementShift`

```

FgemmElementShift       EQU     2
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `FgemmElementSize`

```
FgemmElementShift       EQU     2
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     DWORD PTR
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `FgemmKernelCommon`

```

INCLUDE FgemmKernelCommon.inc

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `for`

```
;
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## I

### `INCLUDE`

```

INCLUDE FgemmKernelCommon.inc

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `inc`

```
;
;   SgemmKernelCommon.inc
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `instructions`

```
;
; Define the typed instructions for single precision.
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


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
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

### `movupf`

```
addpf                   EQU     addps
movupf                  EQU     movups

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `movups`

```
addpf                   EQU     addps
movupf                  EQU     movups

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


## O

### `operation`

```
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## P

### `PTR`

```
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     DWORD PTR
FgemmElementBcst        EQU     DWORD BCST
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `parameters`

```
;
; Define the single precision parameters.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `precision`

```
;   This module contains common kernel macros and structures for the single
;   precision matrix/matrix multiply operation (SGEMM).
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


## R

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

### `SHL`

```
FgemmElementShift       EQU     2
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     DWORD PTR
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `SgemmKernelCommon`

```
;
;   SgemmKernelCommon.inc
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

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `typed`

```
;
; Define the typed instructions for single precision.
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

### `vaddpf`

```

vaddpf                  EQU     vaddps
vbroadcastsf            EQU     vbroadcastss
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vaddps`

```

vaddpf                  EQU     vaddps
vbroadcastsf            EQU     vbroadcastss
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vbroadcastsf`

```
vaddpf                  EQU     vaddps
vbroadcastsf            EQU     vbroadcastss
vfmadd213pf             EQU     vfmadd213ps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vbroadcastss`

```
vaddpf                  EQU     vaddps
vbroadcastsf            EQU     vbroadcastss
vfmadd213pf             EQU     vfmadd213ps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vfmadd213pf`

```
vbroadcastsf            EQU     vbroadcastss
vfmadd213pf             EQU     vfmadd213ps
vfmadd231pf             EQU     vfmadd231ps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vfmadd213ps`

```
vbroadcastsf            EQU     vbroadcastss
vfmadd213pf             EQU     vfmadd213ps
vfmadd231pf             EQU     vfmadd231ps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vfmadd231pf`

```
vfmadd213pf             EQU     vfmadd213ps
vfmadd231pf             EQU     vfmadd231ps
vmaskmovpf              EQU     vmaskmovps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vfmadd231ps`

```
vfmadd213pf             EQU     vfmadd213ps
vfmadd231pf             EQU     vfmadd231ps
vmaskmovpf              EQU     vmaskmovps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmaskmovpf`

```
vfmadd231pf             EQU     vfmadd231ps
vmaskmovpf              EQU     vmaskmovps
vmovapf                 EQU     vmovaps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmaskmovps`

```
vfmadd231pf             EQU     vfmadd231ps
vmaskmovpf              EQU     vmaskmovps
vmovapf                 EQU     vmovaps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmovapf`

```
vmaskmovpf              EQU     vmaskmovps
vmovapf                 EQU     vmovaps
vmovsf                  EQU     vmovss
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmovaps`

```
vmaskmovpf              EQU     vmaskmovps
vmovapf                 EQU     vmovaps
vmovsf                  EQU     vmovss
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmovsf`

```
vmovapf                 EQU     vmovaps
vmovsf                  EQU     vmovss
vmovupf                 EQU     vmovups
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmovss`

```
vmovapf                 EQU     vmovaps
vmovsf                  EQU     vmovss
vmovupf                 EQU     vmovups
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmovupf`

```
vmovsf                  EQU     vmovss
vmovupf                 EQU     vmovups
vmulpf                  EQU     vmulps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmovups`

```
vmovsf                  EQU     vmovss
vmovupf                 EQU     vmovups
vmulpf                  EQU     vmulps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmulpf`

```
vmovupf                 EQU     vmovups
vmulpf                  EQU     vmulps
vxorpf                  EQU     vxorps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vmulps`

```
vmovupf                 EQU     vmovups
vmulpf                  EQU     vmulps
vxorpf                  EQU     vxorps
```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vxorpf`

```
vmulpf                  EQU     vmulps
vxorpf                  EQU     vxorps

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)

### `vxorps`

```
vmulpf                  EQU     vmulps
vxorpf                  EQU     vxorps

```

[↑ Back to docs](SgemmKernelCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
