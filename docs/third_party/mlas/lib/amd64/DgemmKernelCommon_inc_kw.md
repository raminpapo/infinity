# Keywords Index: DgemmKernelCommon.inc

**Source:** `third_party/mlas/lib/amd64/DgemmKernelCommon.inc`
**Total Keywords:** 70

---


## A

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `addpd`

```

addpf                   EQU     addpd
movupf                  EQU     movupd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `addpf`

```

addpf                   EQU     addpd
movupf                  EQU     movupd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## B

### `BCST`

```
FgemmElementPtr         EQU     QWORD PTR
FgemmElementBcst        EQU     QWORD BCST

```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## D

### `DGEMM`

```
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `Define`

```
;
; Define the double precision parameters.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `DgemmKernelCommon`

```
;
;   DgemmKernelCommon.inc
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `double`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## E

### `EQU`

```

FgemmElementShift       EQU     3
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## F

### `FgemmElementBcst`

```
FgemmElementPtr         EQU     QWORD PTR
FgemmElementBcst        EQU     QWORD BCST

```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `FgemmElementPtr`

```
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     QWORD PTR
FgemmElementBcst        EQU     QWORD BCST
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `FgemmElementShift`

```

FgemmElementShift       EQU     3
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `FgemmElementSize`

```
FgemmElementShift       EQU     3
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     QWORD PTR
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `FgemmKernelCommon`

```

INCLUDE FgemmKernelCommon.inc

```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `for`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## I

### `INCLUDE`

```

INCLUDE FgemmKernelCommon.inc

```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `inc`

```
;
;   DgemmKernelCommon.inc
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `instructions`

```
;
; Define the typed instructions for double precision.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## K

### `kernel`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## L

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## M

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `matrix`

```
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `movupd`

```
addpf                   EQU     addpd
movupf                  EQU     movupd

```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `movupf`

```
addpf                   EQU     addpd
movupf                  EQU     movupd

```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `multiply`

```
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## O

### `operation`

```
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## P

### `PTR`

```
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     QWORD PTR
FgemmElementBcst        EQU     QWORD BCST
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `parameters`

```
;
; Define the double precision parameters.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `precision`

```
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## Q

### `QWORD`

```
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     QWORD PTR
FgemmElementBcst        EQU     QWORD BCST
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## R

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## S

### `SHL`

```
FgemmElementShift       EQU     3
FgemmElementSize        EQU     (1 SHL FgemmElementShift)
FgemmElementPtr         EQU     QWORD PTR
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## T

### `This`

```
;
;   This module contains common kernel macros and structures for the double
;   precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `typed`

```
;
; Define the typed instructions for double precision.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


## V

### `vaddpd`

```

vaddpf                  EQU     vaddpd
vbroadcastsf            EQU     vbroadcastsd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vaddpf`

```

vaddpf                  EQU     vaddpd
vbroadcastsf            EQU     vbroadcastsd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vbroadcastsd`

```
vaddpf                  EQU     vaddpd
vbroadcastsf            EQU     vbroadcastsd
vfmadd213pf             EQU     vfmadd213pd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vbroadcastsf`

```
vaddpf                  EQU     vaddpd
vbroadcastsf            EQU     vbroadcastsd
vfmadd213pf             EQU     vfmadd213pd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vfmadd213pd`

```
vbroadcastsf            EQU     vbroadcastsd
vfmadd213pf             EQU     vfmadd213pd
vfmadd231pf             EQU     vfmadd231pd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vfmadd213pf`

```
vbroadcastsf            EQU     vbroadcastsd
vfmadd213pf             EQU     vfmadd213pd
vfmadd231pf             EQU     vfmadd231pd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vfmadd231pd`

```
vfmadd213pf             EQU     vfmadd213pd
vfmadd231pf             EQU     vfmadd231pd
vmaskmovpf              EQU     vmaskmovpd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vfmadd231pf`

```
vfmadd213pf             EQU     vfmadd213pd
vfmadd231pf             EQU     vfmadd231pd
vmaskmovpf              EQU     vmaskmovpd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmaskmovpd`

```
vfmadd231pf             EQU     vfmadd231pd
vmaskmovpf              EQU     vmaskmovpd
vmovapf                 EQU     vmovapd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmaskmovpf`

```
vfmadd231pf             EQU     vfmadd231pd
vmaskmovpf              EQU     vmaskmovpd
vmovapf                 EQU     vmovapd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmovapd`

```
vmaskmovpf              EQU     vmaskmovpd
vmovapf                 EQU     vmovapd
vmovsf                  EQU     vmovsd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmovapf`

```
vmaskmovpf              EQU     vmaskmovpd
vmovapf                 EQU     vmovapd
vmovsf                  EQU     vmovsd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmovsd`

```
vmovapf                 EQU     vmovapd
vmovsf                  EQU     vmovsd
vmovupf                 EQU     vmovupd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmovsf`

```
vmovapf                 EQU     vmovapd
vmovsf                  EQU     vmovsd
vmovupf                 EQU     vmovupd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmovupd`

```
vmovsf                  EQU     vmovsd
vmovupf                 EQU     vmovupd
vmulpf                  EQU     vmulpd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmovupf`

```
vmovsf                  EQU     vmovsd
vmovupf                 EQU     vmovupd
vmulpf                  EQU     vmulpd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmulpd`

```
vmovupf                 EQU     vmovupd
vmulpf                  EQU     vmulpd
vxorpf                  EQU     vxorpd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vmulpf`

```
vmovupf                 EQU     vmovupd
vmulpf                  EQU     vmulpd
vxorpf                  EQU     vxorpd
```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vxorpd`

```
vmulpf                  EQU     vmulpd
vxorpf                  EQU     vxorpd

```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)

### `vxorpf`

```
vmulpf                  EQU     vmulpd
vxorpf                  EQU     vxorpd

```

[↑ Back to docs](DgemmKernelCommon_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
