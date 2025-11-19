# Keywords Index: DgemmKernelCommon.h

**Source:** `third_party/mlas/lib/x86_64/DgemmKernelCommon.h`
**Total Keywords:** 72

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `Address`

```

        .macro vfmadd231pf_bcst DestReg, SrcReg, Address

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `addpd`

```

FGEMM_TYPED_INSTRUCTION(addpf, addpd)
FGEMM_TYPED_INSTRUCTION(movsf, movsd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `addpf`

```

FGEMM_TYPED_INSTRUCTION(addpf, addpd)
FGEMM_TYPED_INSTRUCTION(movsf, movsd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## D

### `DGEMM`

```
    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `Define`

```
//
// Define the double precision parameters.
//
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `DestReg`

```

        .macro vfmadd231pf_bcst DestReg, SrcReg, Address

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `DgemmKernelCommon`

```

    DgemmKernelCommon.h

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `double`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## E

### `endm`

```

        .endm

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `equ`

```

        .equ    .LFgemmElementShift, 3
        .equ    .LFgemmElementSize, 1 << .LFgemmElementShift
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## F

### `FGEMM_TYPED_INSTRUCTION`

```

FGEMM_TYPED_INSTRUCTION(addpf, addpd)
FGEMM_TYPED_INSTRUCTION(movsf, movsd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `FgemmKernelCommon`

```

#include "FgemmKernelCommon.h"

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## I

### `include`

```

#include "FgemmKernelCommon.h"

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `instructions`

```
//
// Define the typed instructions for double precision.
//
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## K

### `kernel`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## L

### `LFgemmElementShift`

```

        .equ    .LFgemmElementShift, 3
        .equ    .LFgemmElementSize, 1 << .LFgemmElementShift
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `LFgemmElementSize`

```
        .equ    .LFgemmElementShift, 3
        .equ    .LFgemmElementSize, 1 << .LFgemmElementShift

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `matrix`

```
    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `movsd`

```
FGEMM_TYPED_INSTRUCTION(addpf, addpd)
FGEMM_TYPED_INSTRUCTION(movsf, movsd)
FGEMM_TYPED_INSTRUCTION(movupf, movupd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `movsf`

```
FGEMM_TYPED_INSTRUCTION(addpf, addpd)
FGEMM_TYPED_INSTRUCTION(movsf, movsd)
FGEMM_TYPED_INSTRUCTION(movupf, movupd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `movupd`

```
FGEMM_TYPED_INSTRUCTION(movsf, movsd)
FGEMM_TYPED_INSTRUCTION(movupf, movupd)

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `movupf`

```
FGEMM_TYPED_INSTRUCTION(movsf, movsd)
FGEMM_TYPED_INSTRUCTION(movupf, movupd)

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `multiply`

```
    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## O

### `operation`

```
    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## P

### `parameters`

```
//
// Define the double precision parameters.
//
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `precision`

```
    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## R

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## S

### `SrcReg`

```

        .macro vfmadd231pf_bcst DestReg, SrcReg, Address

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## T

### `This`

```

    This module contains common kernel macros and structures for the double
    precision matrix/matrix multiply operation (DGEMM).
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `typed`

```
//
// Define the typed instructions for double precision.
//
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


## V

### `vaddpd`

```

FGEMM_TYPED_INSTRUCTION(vaddpf, vaddpd)
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastsd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vaddpf`

```

FGEMM_TYPED_INSTRUCTION(vaddpf, vaddpd)
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastsd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vbroadcastsd`

```
FGEMM_TYPED_INSTRUCTION(vaddpf, vaddpd)
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastsd)
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213pd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vbroadcastsf`

```
FGEMM_TYPED_INSTRUCTION(vaddpf, vaddpd)
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastsd)
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213pd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vfmadd213pd`

```
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastsd)
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213pd)
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231pd...
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vfmadd213pf`

```
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastsd)
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213pd)
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231pd...
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vfmadd231pd`

```
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213pd)
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231pd)
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovpd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vfmadd231pf`

```
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213pd)
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231pd)
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovpd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vfmadd231pf_bcst`

```

        .macro vfmadd231pf_bcst DestReg, SrcReg, Address

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmaskmovpd`

```
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231pd)
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovpd)
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovapd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmaskmovpf`

```
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231pd)
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovpd)
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovapd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmovapd`

```
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovpd)
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovapd)
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovsd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmovapf`

```
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovpd)
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovapd)
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovsd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmovsd`

```
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovapd)
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovsd)
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovupd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmovsf`

```
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovapd)
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovsd)
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovupd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmovupd`

```
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovsd)
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovupd)
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulpd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmovupf`

```
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovsd)
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovupd)
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulpd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmulpd`

```
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovupd)
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulpd)
FGEMM_TYPED_INSTRUCTION(vxorpf, vxorpd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vmulpf`

```
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovupd)
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulpd)
FGEMM_TYPED_INSTRUCTION(vxorpf, vxorpd)
```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vxorpd`

```
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulpd)
FGEMM_TYPED_INSTRUCTION(vxorpf, vxorpd)

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)

### `vxorpf`

```
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulpd)
FGEMM_TYPED_INSTRUCTION(vxorpf, vxorpd)

```

[↑ Back to docs](DgemmKernelCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
