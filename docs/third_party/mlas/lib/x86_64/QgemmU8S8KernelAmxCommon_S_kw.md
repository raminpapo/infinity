# Keywords Index: QgemmU8S8KernelAmxCommon.S

**Source:** `third_party/mlas/lib/x86_64/QgemmU8S8KernelAmxCommon.S`
**Total Keywords:** 106

---


## A

### `AMX`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `All`

```

Copyright (c) 2023 Intel Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `AssembleAmx`

```

    AssembleAmx.h

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `address`

```

    BaseReg - Specifies the base address of memory location.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## B

### `BaseReg`

```

    BaseReg - Specifies the base address of memory location.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `base`

```

        instr tmm, base, stride

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `build`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `builds`

```

    This macro builds a AMX instruction of the form:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `byte`

```

        .byte   0xC4, Payload0, Payload1, 0x5E, ModRMByte

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## C

### `Copyright`

```

Copyright (c) 2023 Intel Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Corporation`

```

Copyright (c) 2023 Intel Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `configuration`

```

    This macro builds an AMX tile configuration instruction of the form:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `contains`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## D

### `DPTmmTmmTmm`

```

        .macro DPTmmTmmTmm prefix, DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `DestReg`

```

    DestReg - Specifies the destination AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `DstReg`

```

        .macro TileloaddTmmMem DstReg, BaseReg, Stride
        TileLoadMacro 0x7B, \DstReg\(), \BaseReg\(), \Stride\()
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `destination`

```

    DestReg - Specifies the destination AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## E

### `encoded`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `equ`

```

	.equ    .LTmmIndex_tmm0, 0
        .equ    .LTmmIndex_tmm1, 1
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `extension`

```
    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## F

### `factor`

```

        .set 	SibByte, 0x00  # scale factor 1(SS)
        .set 	SibByte, SibByte + ((3 & 7) << 3)
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `first`

```

    Src1Reg - Specifies the first source AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `for`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `form`

```

    This macro builds a AMX instruction of the form:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `friendly`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## I

### `Intel`

```

Copyright (c) 2023 Intel Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `index`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `instr`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `instruction`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `instructions`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## L

### `LTmmIndex_`

```

	.equ    .LTmmIndex_tmm0, 0
        .equ    .LTmmIndex_tmm1, 1
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `LTmmIndex_tmm0`

```

	.equ    .LTmmIndex_tmm0, 0
        .equ    .LTmmIndex_tmm1, 1
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `LTmmIndex_tmm1`

```
	.equ    .LTmmIndex_tmm0, 0
        .equ    .LTmmIndex_tmm1, 1
        .equ    .LTmmIndex_tmm2, 2
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `LTmmIndex_tmm2`

```
        .equ    .LTmmIndex_tmm1, 1
        .equ    .LTmmIndex_tmm2, 2
        .equ    .LTmmIndex_tmm3, 3
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `LTmmIndex_tmm3`

```
        .equ    .LTmmIndex_tmm2, 2
        .equ    .LTmmIndex_tmm3, 3
        .equ    .LTmmIndex_tmm4, 4
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `LTmmIndex_tmm4`

```
        .equ    .LTmmIndex_tmm3, 3
        .equ    .LTmmIndex_tmm4, 4
        .equ    .LTmmIndex_tmm5, 5
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `LTmmIndex_tmm5`

```
        .equ    .LTmmIndex_tmm4, 4
        .equ    .LTmmIndex_tmm5, 5
        .equ    .LTmmIndex_tmm6, 6
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `LTmmIndex_tmm6`

```
        .equ    .LTmmIndex_tmm5, 5
        .equ    .LTmmIndex_tmm6, 6
        .equ    .LTmmIndex_tmm7, 7
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `LTmmIndex_tmm7`

```
        .equ    .LTmmIndex_tmm6, 6
        .equ    .LTmmIndex_tmm7, 7

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `location`

```

    BaseReg - Specifies the base address of memory location.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Map`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `ModRMByte`

```

        .set    ModRMByte, 0xC0             # register form
        .set    ModRMByte, ModRMByte + ((.LTmmIndex_\DestReg\() & 7) << 3)
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `macro`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `macros`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `memory`

```

    This macro builds an AMX memory instruction of the form:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `module`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `names`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `natively`

```
    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `newer`

```
    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `not`

```
    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## O

### `opcode`

```

    prefix - Specifies the opcode for the AMX instruction.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## P

### `Payload0`

```

        .set    Payload0, 0x02              # "0F 38" prefix
        .set    Payload0, Payload0 + ((((.LTmmIndex_\DestReg\() >> 3) & 1) ^ 1) << 7)
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Payload1`

```

        .set    Payload1, \prefix\()
        .set    Payload1, Payload1 + (((.LTmmIndex_\Src2Reg\() & 15) ^ 15) << 3)
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `prefix`

```

    prefix - Specifies the opcode for the AMX instruction.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## R

### `reg`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `register`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `release`

```

    This macro builds a AMX tile release instruction.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `required`

```
        .set 	ModRMByte, 0x00     # memory form
        .set 	ModRMByte, ModRMByte + (1 << 2)   # SibBye required
        .set 	ModRMByte, ModRMByte +...
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `reserved`

```

Copyright (c) 2023 Intel Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `rights`

```

Copyright (c) 2023 Intel Corporation. All rights reserved.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## S

### `SibBye`

```
        .set 	ModRMByte, 0x00     # memory form
        .set 	ModRMByte, ModRMByte + (1 << 2)   # SibBye required
        .set 	ModRMByte, ModRMByte +...
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `SibByte`

```

        .set 	SibByte, 0x00  # scale factor 1(SS)
        .set 	SibByte, SibByte + ((3 & 7) << 3)
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Specifies`

```

    prefix - Specifies the opcode for the AMX instruction.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Src1Reg`

```

    Src1Reg - Specifies the first source AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Src2Reg`

```

    Src2Reg - Specifies the second source AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `SrcReg`

```

    SrcReg - Specifies the source AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `Stride`

```

    Stride - Specifies the stride for the memory instruction

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `scale`

```

        .set 	SibByte, 0x00  # scale factor 1(SS)
        .set 	SibByte, SibByte + ((3 & 7) << 3)
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `second`

```

    Src2Reg - Specifies the second source AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `set`

```
    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `source`

```

    Src1Reg - Specifies the first source AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `stride`

```

        instr tmm, base, stride

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `support`

```
    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## T

### `TdpbssdTmmTmmTmm`

```

        .macro TdpbssdTmmTmmTmm DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TdpbsudTmmTmmTmm`

```

        .macro TdpbsudTmmTmmTmm DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TdpbusdTmmTmmTmm`

```

        .macro TdpbusdTmmTmmTmm DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TdpbuudTmmTmmTmm`

```

        .macro TdpbuudTmmTmmTmm DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `This`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TileLoadMacro`

```

        .macro TileLoadMacro instr, SrcReg, BaseReg, Stride

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TileReleaseMacro`

```

//        .macro TileReleaseMacro

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TileStoredMemTmm`

```

        .macro TileStoredMemTmm SrcReg, BaseReg, Stride
        TileLoadMacro 0x7A, \SrcReg\(), \BaseReg\(), \Stride\()
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TileZeroMacro`

```

        .macro TileZeroMacro SrcReg

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TileloaddT1TmmMem`

```

        .macro TileloaddT1TmmMem DstReg, BaseReg, Stride
        TileLoadMacro 0x79, \DstReg\(), \BaseReg\(), \Stride\()
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `TileloaddTmmMem`

```

        .macro TileloaddTmmMem DstReg, BaseReg, Stride
        TileLoadMacro 0x7B, \DstReg\(), \BaseReg\(), \Stride\()
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `target`

```

    SrcReg - Specifies the target AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `that`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `this`

```
    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `tile`

```

    DestReg - Specifies the destination AMX tile.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `tmm`

```

	.equ    .LTmmIndex_tmm0, 0
        .equ    .LTmmIndex_tmm1, 1
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `tmm1`

```
	.equ    .LTmmIndex_tmm0, 0
        .equ    .LTmmIndex_tmm1, 1
        .equ    .LTmmIndex_tmm2, 2
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `tmm2`

```
        .equ    .LTmmIndex_tmm1, 1
        .equ    .LTmmIndex_tmm2, 2
        .equ    .LTmmIndex_tmm3, 3
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `tmm3`

```
        .equ    .LTmmIndex_tmm2, 2
        .equ    .LTmmIndex_tmm3, 3
        .equ    .LTmmIndex_tmm4, 4
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)

### `toolchains`

```

    This module contains macros to build AMX instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


## Z

### `zero`

```

    This macro builds an AMX tile zero instruction of the form:

```

[↑ Back to docs](QgemmU8S8KernelAmxCommon_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
