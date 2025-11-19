# Keywords Index: AssembleAvxVnni.inc

**Source:** `third_party/mlas/lib/amd64/AssembleAvxVnni.inc`
**Total Keywords:** 120

---


## A

### `AND`

```
        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((YmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
        ...
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `AVXVNNI`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `All`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `AssembleAvxVnni`

```
;
;   AssembleAvxVnni.inc
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## B

### `build`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `builds`

```
;
;   This macro builds a VNNI instruction of the form:
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `contains`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## D

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `DestReg`

```
;
;   DestReg - Specifies the destination register.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `destination`

```
;
;   DestReg - Specifies the destination register.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## E

### `ENDM`

```

        ENDM

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `EQU`

```

YmmIndex_ymm0   EQU     0
YmmIndex_ymm1   EQU     1
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `encoded`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `extension`

```
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## F

### `first`

```
;
;   Src1Reg - Specifies the first source register.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `for`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `form`

```
;
;   This macro builds a VNNI instruction of the form:
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `friendly`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## I

### `Intel`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `inc`

```
;
;   AssembleAvxVnni.inc
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `index`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `instr`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `instruction`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `instructions`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## L

### `LOCAL`

```

        LOCAL   Payload0, Payload1, ModRMByte

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## M

### `MACRO`

```

VnniYmmYmmYmm MACRO Opcode, DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Map`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `ModRMByte`

```

        LOCAL   Payload0, Payload1, ModRMByte

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `macro`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `macros`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `module`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `names`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `natively`

```
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `newer`

```
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `not`

```
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## O

### `Opcode`

```
;
;   Opcode - Specifies the opcode for the VNNI instruction.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `opcode`

```
;
;   Opcode - Specifies the opcode for the VNNI instruction.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## P

### `Payload0`

```

        LOCAL   Payload0, Payload1, ModRMByte

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Payload1`

```

        LOCAL   Payload0, Payload1, ModRMByte

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `prefix`

```

        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((YmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## R

### `register`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `reserved`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `rights`

```
;
; Copyright (c) 2020 Intel Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## S

### `SHL`

```
        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((YmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
        ...
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `SHR`

```
        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((YmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
        ...
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Specifies`

```
;
;   Opcode - Specifies the opcode for the VNNI instruction.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Src1Reg`

```
;
;   Src1Reg - Specifies the first source register.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `Src2Reg`

```
;
;   Src2Reg - Specifies the second source register.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `second`

```
;
;   Src2Reg - Specifies the second source register.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `set`

```
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `source`

```
;
;   Src1Reg - Specifies the first source register.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `support`

```
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## T

### `This`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `that`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `this`

```
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `toolchains`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## V

### `VNNI`

```
;
;   This module contains macros to build AVXVNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VnniXmmXmmXmm`

```

VnniXmmXmmXmm MACRO Opcode, DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VnniYmmYmmYmm`

```

VnniYmmYmmYmm MACRO Opcode, DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VpdpbusdXmmXmmXmm`

```

VpdpbusdXmmXmmXmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VpdpbusdYmmYmmYmm`

```

VpdpbusdYmmYmmYmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VpdpbusdsXmmXmmXmm`

```

VpdpbusdsXmmXmmXmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VpdpbusdsYmmYmmYmm`

```

VpdpbusdsYmmYmmYmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VpdpwssdXmmXmmXmm`

```

VpdpwssdXmmXmmXmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VpdpwssdYmmYmmYmm`

```

VpdpwssdYmmYmmYmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VpdpwssdsXmmXmmXmm`

```

VpdpwssdsXmmXmmXmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `VpdpwssdsYmmYmmYmm`

```

VpdpwssdsYmmYmmYmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## X

### `XOR`

```
        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((YmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
        ...
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_`

```

XmmIndex_xmm0   EQU     0
XmmIndex_xmm1   EQU     1
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm0`

```

XmmIndex_xmm0   EQU     0
XmmIndex_xmm1   EQU     1
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm1`

```
XmmIndex_xmm0   EQU     0
XmmIndex_xmm1   EQU     1
XmmIndex_xmm2   EQU     2
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm10`

```
XmmIndex_xmm9   EQU     9
XmmIndex_xmm10  EQU     10
XmmIndex_xmm11  EQU     11
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm11`

```
XmmIndex_xmm10  EQU     10
XmmIndex_xmm11  EQU     11
XmmIndex_xmm12  EQU     12
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm12`

```
XmmIndex_xmm11  EQU     11
XmmIndex_xmm12  EQU     12
XmmIndex_xmm13  EQU     13
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm13`

```
XmmIndex_xmm12  EQU     12
XmmIndex_xmm13  EQU     13
XmmIndex_xmm14  EQU     14
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm14`

```
XmmIndex_xmm13  EQU     13
XmmIndex_xmm14  EQU     14
XmmIndex_xmm15  EQU     15
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm15`

```
XmmIndex_xmm14  EQU     14
XmmIndex_xmm15  EQU     15

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm2`

```
XmmIndex_xmm1   EQU     1
XmmIndex_xmm2   EQU     2
XmmIndex_xmm3   EQU     3
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm3`

```
XmmIndex_xmm2   EQU     2
XmmIndex_xmm3   EQU     3
XmmIndex_xmm4   EQU     4
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm4`

```
XmmIndex_xmm3   EQU     3
XmmIndex_xmm4   EQU     4
XmmIndex_xmm5   EQU     5
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm5`

```
XmmIndex_xmm4   EQU     4
XmmIndex_xmm5   EQU     5
XmmIndex_xmm6   EQU     6
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm6`

```
XmmIndex_xmm5   EQU     5
XmmIndex_xmm6   EQU     6
XmmIndex_xmm7   EQU     7
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm7`

```
XmmIndex_xmm6   EQU     6
XmmIndex_xmm7   EQU     7
XmmIndex_xmm8   EQU     8
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm8`

```
XmmIndex_xmm7   EQU     7
XmmIndex_xmm8   EQU     8
XmmIndex_xmm9   EQU     9
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `XmmIndex_xmm9`

```
XmmIndex_xmm8   EQU     8
XmmIndex_xmm9   EQU     9
XmmIndex_xmm10  EQU     10
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `xmm1`

```
XmmIndex_xmm0   EQU     0
XmmIndex_xmm1   EQU     1
XmmIndex_xmm2   EQU     2
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `xmm2`

```
XmmIndex_xmm1   EQU     1
XmmIndex_xmm2   EQU     2
XmmIndex_xmm3   EQU     3
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `xmm3`

```
XmmIndex_xmm2   EQU     2
XmmIndex_xmm3   EQU     3
XmmIndex_xmm4   EQU     4
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


## Y

### `YmmIndex_`

```

YmmIndex_ymm0   EQU     0
YmmIndex_ymm1   EQU     1
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm0`

```

YmmIndex_ymm0   EQU     0
YmmIndex_ymm1   EQU     1
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm1`

```
YmmIndex_ymm0   EQU     0
YmmIndex_ymm1   EQU     1
YmmIndex_ymm2   EQU     2
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm10`

```
YmmIndex_ymm9   EQU     9
YmmIndex_ymm10  EQU     10
YmmIndex_ymm11  EQU     11
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm11`

```
YmmIndex_ymm10  EQU     10
YmmIndex_ymm11  EQU     11
YmmIndex_ymm12  EQU     12
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm12`

```
YmmIndex_ymm11  EQU     11
YmmIndex_ymm12  EQU     12
YmmIndex_ymm13  EQU     13
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm13`

```
YmmIndex_ymm12  EQU     12
YmmIndex_ymm13  EQU     13
YmmIndex_ymm14  EQU     14
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm14`

```
YmmIndex_ymm13  EQU     13
YmmIndex_ymm14  EQU     14
YmmIndex_ymm15  EQU     15
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm15`

```
YmmIndex_ymm14  EQU     14
YmmIndex_ymm15  EQU     15

```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm2`

```
YmmIndex_ymm1   EQU     1
YmmIndex_ymm2   EQU     2
YmmIndex_ymm3   EQU     3
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm3`

```
YmmIndex_ymm2   EQU     2
YmmIndex_ymm3   EQU     3
YmmIndex_ymm4   EQU     4
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm4`

```
YmmIndex_ymm3   EQU     3
YmmIndex_ymm4   EQU     4
YmmIndex_ymm5   EQU     5
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm5`

```
YmmIndex_ymm4   EQU     4
YmmIndex_ymm5   EQU     5
YmmIndex_ymm6   EQU     6
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm6`

```
YmmIndex_ymm5   EQU     5
YmmIndex_ymm6   EQU     6
YmmIndex_ymm7   EQU     7
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm7`

```
YmmIndex_ymm6   EQU     6
YmmIndex_ymm7   EQU     7
YmmIndex_ymm8   EQU     8
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm8`

```
YmmIndex_ymm7   EQU     7
YmmIndex_ymm8   EQU     8
YmmIndex_ymm9   EQU     9
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `YmmIndex_ymm9`

```
YmmIndex_ymm8   EQU     8
YmmIndex_ymm9   EQU     9
YmmIndex_ymm10  EQU     10
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `ymm1`

```
YmmIndex_ymm0   EQU     0
YmmIndex_ymm1   EQU     1
YmmIndex_ymm2   EQU     2
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `ymm2`

```
YmmIndex_ymm1   EQU     1
YmmIndex_ymm2   EQU     2
YmmIndex_ymm3   EQU     3
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)

### `ymm3`

```
YmmIndex_ymm2   EQU     2
YmmIndex_ymm3   EQU     3
YmmIndex_ymm4   EQU     4
```

[↑ Back to docs](AssembleAvxVnni_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
