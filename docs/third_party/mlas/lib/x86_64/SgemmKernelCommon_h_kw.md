# Keywords Index: SgemmKernelCommon.h

**Source:** `third_party/mlas/lib/x86_64/SgemmKernelCommon.h`
**Total Keywords:** 72

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `Address`

```

        .macro vfmadd231pf_bcst DestReg, SrcReg, Address

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `addpf`

```

FGEMM_TYPED_INSTRUCTION(addpf, addps)
FGEMM_TYPED_INSTRUCTION(movsf, movss)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `addps`

```

FGEMM_TYPED_INSTRUCTION(addpf, addps)
FGEMM_TYPED_INSTRUCTION(movsf, movss)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `and`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `common`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `contains`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## D

### `Define`

```
//
// Define the single precision parameters.
//
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `DestReg`

```

        .macro vfmadd231pf_bcst DestReg, SrcReg, Address

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## E

### `endm`

```

        .endm

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `equ`

```

        .equ    .LFgemmElementShift, 2
        .equ    .LFgemmElementSize, 1 << .LFgemmElementShift
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## F

### `FGEMM_TYPED_INSTRUCTION`

```

FGEMM_TYPED_INSTRUCTION(addpf, addps)
FGEMM_TYPED_INSTRUCTION(movsf, movss)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `FgemmKernelCommon`

```

#include "FgemmKernelCommon.h"

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `for`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## I

### `include`

```

#include "FgemmKernelCommon.h"

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `instructions`

```
//
// Define the typed instructions for single precision.
//
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## K

### `kernel`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## L

### `LFgemmElementShift`

```

        .equ    .LFgemmElementShift, 2
        .equ    .LFgemmElementSize, 1 << .LFgemmElementShift
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `LFgemmElementSize`

```
        .equ    .LFgemmElementShift, 2
        .equ    .LFgemmElementSize, 1 << .LFgemmElementShift

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `macro`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `macros`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `matrix`

```
    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `module`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `movsf`

```
FGEMM_TYPED_INSTRUCTION(addpf, addps)
FGEMM_TYPED_INSTRUCTION(movsf, movss)
FGEMM_TYPED_INSTRUCTION(movupf, movups)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `movss`

```
FGEMM_TYPED_INSTRUCTION(addpf, addps)
FGEMM_TYPED_INSTRUCTION(movsf, movss)
FGEMM_TYPED_INSTRUCTION(movupf, movups)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `movupf`

```
FGEMM_TYPED_INSTRUCTION(movsf, movss)
FGEMM_TYPED_INSTRUCTION(movupf, movups)

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `movups`

```
FGEMM_TYPED_INSTRUCTION(movsf, movss)
FGEMM_TYPED_INSTRUCTION(movupf, movups)

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `multiply`

```
    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## O

### `operation`

```
    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## P

### `parameters`

```
//
// Define the single precision parameters.
//
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `precision`

```
    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## R

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## S

### `SGEMM`

```
    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `SgemmKernelCommon`

```

    SgemmKernelCommon.h

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `SrcReg`

```

        .macro vfmadd231pf_bcst DestReg, SrcReg, Address

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `single`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `structures`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## T

### `This`

```

    This module contains common kernel macros and structures for the single
    precision matrix/matrix multiply operation (SGEMM).
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `typed`

```
//
// Define the typed instructions for single precision.
//
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


## V

### `vaddpf`

```

FGEMM_TYPED_INSTRUCTION(vaddpf, vaddps)
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastss)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vaddps`

```

FGEMM_TYPED_INSTRUCTION(vaddpf, vaddps)
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastss)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vbroadcastsf`

```
FGEMM_TYPED_INSTRUCTION(vaddpf, vaddps)
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastss)
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213ps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vbroadcastss`

```
FGEMM_TYPED_INSTRUCTION(vaddpf, vaddps)
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastss)
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213ps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vfmadd213pf`

```
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastss)
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213ps)
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231ps...
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vfmadd213ps`

```
FGEMM_TYPED_INSTRUCTION(vbroadcastsf, vbroadcastss)
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213ps)
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231ps...
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vfmadd231pf`

```
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213ps)
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231ps)
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vfmadd231pf_bcst`

```

        .macro vfmadd231pf_bcst DestReg, SrcReg, Address

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vfmadd231ps`

```
FGEMM_TYPED_INSTRUCTION(vfmadd213pf, vfmadd213ps)
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231ps)
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmaskmovpf`

```
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231ps)
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovps)
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovaps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmaskmovps`

```
FGEMM_TYPED_INSTRUCTION(vfmadd231pf, vfmadd231ps)
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovps)
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovaps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmovapf`

```
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovps)
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovaps)
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovss)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmovaps`

```
FGEMM_TYPED_INSTRUCTION(vmaskmovpf, vmaskmovps)
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovaps)
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovss)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmovsf`

```
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovaps)
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovss)
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovups)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmovss`

```
FGEMM_TYPED_INSTRUCTION(vmovapf, vmovaps)
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovss)
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovups)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmovupf`

```
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovss)
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovups)
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmovups`

```
FGEMM_TYPED_INSTRUCTION(vmovsf, vmovss)
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovups)
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmulpf`

```
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovups)
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulps)
FGEMM_TYPED_INSTRUCTION(vxorpf, vxorps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vmulps`

```
FGEMM_TYPED_INSTRUCTION(vmovupf, vmovups)
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulps)
FGEMM_TYPED_INSTRUCTION(vxorpf, vxorps)
```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vxorpf`

```
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulps)
FGEMM_TYPED_INSTRUCTION(vxorpf, vxorps)

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)

### `vxorps`

```
FGEMM_TYPED_INSTRUCTION(vmulpf, vmulps)
FGEMM_TYPED_INSTRUCTION(vxorpf, vxorps)

```

[↑ Back to docs](SgemmKernelCommon_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
