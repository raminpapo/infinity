# Keywords Index: AssembleAvx512Vnni.inc

**Source:** `third_party/mlas/lib/amd64/AssembleAvx512Vnni.inc`
**Total Keywords:** 165

---


## A

### `AND`

```
        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((ZmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
        ...
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `AssembleAvx512Vnni`

```
;
;   AssembleAvx512Vnni.inc
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `aligned`

```
;
;   ByteOffset - Specifies the DWORD aligned byte offset for the broadcast
;       operand.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## B

### `BCST`

```
;
;        instr zmm1,zmm2,DWORD BCST [BaseReg+IndexReg*Scale+ByteOffset]
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `BaseReg`

```
;
;        instr zmm1,zmm2,DWORD BCST [BaseReg+IndexReg*Scale+ByteOffset]
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ByteOffset`

```
;
;        instr zmm1,zmm2,DWORD BCST [BaseReg+IndexReg*Scale+ByteOffset]
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `base`

```
;
;   BaseReg - Specifies the base register of the broadcast operand.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `bit`

```

        Payload2 = 040h                     ; 512-bit vector length
        Payload2 = Payload2 + ((((ZmmIndex_&Src1Reg& SHR 4) AND 1) XOR 1) SHL 3)
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `broadcast`

```
;
;   BaseReg - Specifies the base register of the broadcast operand.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `build`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `builds`

```
;
;   This macro builds a VNNI instruction of the form:
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `byte`

```
;
;   ByteOffset - Specifies the DWORD aligned byte offset for the broadcast
;       operand.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `contains`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## D

### `DWORD`

```
;
;        instr zmm1,zmm2,DWORD BCST [BaseReg+IndexReg*Scale+ByteOffset]
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `DestReg`

```
;
;   DestReg - Specifies the destination register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `destination`

```
;
;   DestReg - Specifies the destination register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `disp8`

```
IF ByteOffset NE 0
        ModRMByte = ModRMByte + 040h        ; indicate disp8 byte offset
ENDIF
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## E

### `ELSE`

```
        Payload0 = Payload0 + ((((GprIndex_&IndexReg& SHR 3) AND 1) XOR 1) SHL 6)
ELSE
        Payload0 = Payload0 + 040h          ; zero logical inde...
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ELSEIF`

```
        SibByte = SibByte + (1 SHL 6)
ELSEIF Scale EQ 4
        SibByte = SibByte + (2 SHL 6)
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ENDIF`

```
        Payload0 = Payload0 + 040h          ; zero logical index register
ENDIF
        Payload0 = Payload0 + ((((GprIndex_&BaseReg& SHR 3) AND 1) XOR...
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `EQU`

```

ZmmIndex_zmm0   EQU     0
ZmmIndex_zmm1   EQU     1
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `encoded`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `err`

```

.errnz (ByteOffset AND 3)

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `errnz`

```

.errnz (ByteOffset AND 3)

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `extension`

```
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## F

### `factor`

```
;
;   Scale - Specifies the scaling factor of the optional index register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `first`

```
;
;   Src1Reg - Specifies the first source register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `for`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `form`

```
;
;   This macro builds a VNNI instruction of the form:
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `friendly`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## G

### `GprIndex_`

```

GprIndex_rax    EQU     0
GprIndex_rcx    EQU     1
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_r10`

```
GprIndex_r9     EQU     9
GprIndex_r10    EQU     10
GprIndex_r11    EQU     11
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_r11`

```
GprIndex_r10    EQU     10
GprIndex_r11    EQU     11
GprIndex_r12    EQU     12
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_r12`

```
GprIndex_r11    EQU     11
GprIndex_r12    EQU     12
GprIndex_r13    EQU     13
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_r13`

```
GprIndex_r12    EQU     12
GprIndex_r13    EQU     13
GprIndex_r14    EQU     14
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_r14`

```
GprIndex_r13    EQU     13
GprIndex_r14    EQU     14
GprIndex_r15    EQU     15
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_r15`

```
GprIndex_r14    EQU     14
GprIndex_r15    EQU     15

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_r8`

```
GprIndex_rdi    EQU     7
GprIndex_r8     EQU     8
GprIndex_r9     EQU     9
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_r9`

```
GprIndex_r8     EQU     8
GprIndex_r9     EQU     9
GprIndex_r10    EQU     10
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_rax`

```

GprIndex_rax    EQU     0
GprIndex_rcx    EQU     1
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_rbp`

```
GprIndex_rbx    EQU     3
GprIndex_rbp    EQU     5
GprIndex_rsi    EQU     6
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_rbx`

```
GprIndex_rdx    EQU     2
GprIndex_rbx    EQU     3
GprIndex_rbp    EQU     5
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_rcx`

```
GprIndex_rax    EQU     0
GprIndex_rcx    EQU     1
GprIndex_rdx    EQU     2
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_rdi`

```
GprIndex_rsi    EQU     6
GprIndex_rdi    EQU     7
GprIndex_r8     EQU     8
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_rdx`

```
GprIndex_rcx    EQU     1
GprIndex_rdx    EQU     2
GprIndex_rbx    EQU     3
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `GprIndex_rsi`

```
GprIndex_rbp    EQU     5
GprIndex_rsi    EQU     6
GprIndex_rdi    EQU     7
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## I

### `IFNB`

```
        Payload0 = Payload0 + ((((ZmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
IFNB <IndexReg>
        Payload0 = Payload0 + ((((GprIndex_&IndexReg&...
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `IndexReg`

```
;
;        instr zmm1,zmm2,DWORD BCST [BaseReg+IndexReg*Scale+ByteOffset]
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `inc`

```
;
;   AssembleAvx512Vnni.inc
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `index`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `indicate`

```
IFNB <IndexReg>
        ModRMByte = ModRMByte + 004h        ; indicate SIB byte needed
ELSE
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `instr`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `instruction`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `instructions`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `invalid`

```
ELSEIF Scale NE 1
        .err <invalid index factor>
ENDIF
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## L

### `LOCAL`

```

        LOCAL   Payload0, Payload1, Payload2, ModRMByte

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `length`

```

        Payload2 = 040h                     ; 512-bit vector length
        Payload2 = Payload2 + ((((ZmmIndex_&Src1Reg& SHR 4) AND 1) XOR 1) SHL 3)
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `logical`

```
ELSE
        Payload0 = Payload0 + 040h          ; zero logical index register
ENDIF
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## M

### `MACRO`

```

VnniZmmZmmZmm MACRO Opcode, DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Map`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ModRMByte`

```

        LOCAL   Payload0, Payload1, Payload2, ModRMByte

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `macro`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `macros`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `memory`

```

        ModRMByte = 000h                    ; memory form
        ModRMByte = ModRMByte + ((ZmmIndex_&DestReg& AND 7) SHL 3)
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `module`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `names`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `natively`

```
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `needed`

```
IFNB <IndexReg>
        ModRMByte = ModRMByte + 004h        ; indicate SIB byte needed
ELSE
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `newer`

```
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `not`

```
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## O

### `Opcode`

```
;
;   Opcode - Specifies the opcode for the VNNI instruction.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `offset`

```
;
;   ByteOffset - Specifies the DWORD aligned byte offset for the broadcast
;       operand.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `opcode`

```
;
;   Opcode - Specifies the opcode for the VNNI instruction.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `operand`

```
;
;   BaseReg - Specifies the base register of the broadcast operand.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `optional`

```
;
;   IndexReg - Specifies the optional index register of the broadcast operand.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## P

### `Payload0`

```

        LOCAL   Payload0, Payload1, Payload2, ModRMByte

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Payload1`

```

        LOCAL   Payload0, Payload1, Payload2, ModRMByte

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Payload2`

```

        LOCAL   Payload0, Payload1, Payload2, ModRMByte

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `prefix`

```

        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((ZmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## R

### `register`

```
;
; Map friendly register names to the encoded register index.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## S

### `SHL`

```
        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((ZmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
        ...
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `SHR`

```
        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((ZmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
        ...
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `SIB`

```
IFNB <IndexReg>
        ModRMByte = ModRMByte + 004h        ; indicate SIB byte needed
ELSE
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Scale`

```
;
;        instr zmm1,zmm2,DWORD BCST [BaseReg+IndexReg*Scale+ByteOffset]
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `SibByte`

```

        LOCAL   Payload0, Payload1, Payload2, ModRMByte, SibByte

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Specifies`

```
;
;   Opcode - Specifies the opcode for the VNNI instruction.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Src1Reg`

```
;
;   Src1Reg - Specifies the first source register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `Src2Reg`

```
;
;   Src2Reg - Specifies the second source register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `scaling`

```
;
;   Scale - Specifies the scaling factor of the optional index register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `second`

```
;
;   Src2Reg - Specifies the second source register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `set`

```
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `source`

```
;
;   Src1Reg - Specifies the first source register.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `support`

```
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## T

### `This`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `that`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `this`

```
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `toolchains`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## V

### `VNNI`

```
;
;   This module contains macros to build VNNI instructions for toolchains that
;   do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VnniZmmZmmBroadcast`

```

VnniZmmZmmBroadcast MACRO Opcode, DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VnniZmmZmmZmm`

```

VnniZmmZmmZmm MACRO Opcode, DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VpdpbusdZmmZmmBroadcast`

```

VpdpbusdZmmZmmBroadcast MACRO DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VpdpbusdZmmZmmZmm`

```

VpdpbusdZmmZmmZmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VpdpbusdsZmmZmmBroadcast`

```

VpdpbusdsZmmZmmBroadcast MACRO DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VpdpbusdsZmmZmmZmm`

```

VpdpbusdsZmmZmmZmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VpdpwssdZmmZmmBroadcast`

```

VpdpwssdZmmZmmBroadcast MACRO DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VpdpwssdZmmZmmZmm`

```

VpdpwssdZmmZmmZmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VpdpwssdsZmmZmmBroadcast`

```

VpdpwssdsZmmZmmBroadcast MACRO DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `VpdpwssdsZmmZmmZmm`

```

VpdpwssdsZmmZmmZmm MACRO DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `vector`

```

        Payload2 = 040h                     ; 512-bit vector length
        Payload2 = Payload2 + ((((ZmmIndex_&Src1Reg& SHR 4) AND 1) XOR 1) SHL 3)
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## X

### `XOR`

```
        Payload0 = 002h                     ; "0F 38" prefix
        Payload0 = Payload0 + ((((ZmmIndex_&DestReg& SHR 3) AND 1) XOR 1) SHL 7)
        ...
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


## Z

### `ZmmIndex_`

```

ZmmIndex_zmm0   EQU     0
ZmmIndex_zmm1   EQU     1
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm0`

```

ZmmIndex_zmm0   EQU     0
ZmmIndex_zmm1   EQU     1
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm1`

```
ZmmIndex_zmm0   EQU     0
ZmmIndex_zmm1   EQU     1
ZmmIndex_zmm2   EQU     2
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm10`

```
ZmmIndex_zmm9   EQU     9
ZmmIndex_zmm10  EQU     10
ZmmIndex_zmm11  EQU     11
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm11`

```
ZmmIndex_zmm10  EQU     10
ZmmIndex_zmm11  EQU     11
ZmmIndex_zmm12  EQU     12
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm12`

```
ZmmIndex_zmm11  EQU     11
ZmmIndex_zmm12  EQU     12
ZmmIndex_zmm13  EQU     13
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm13`

```
ZmmIndex_zmm12  EQU     12
ZmmIndex_zmm13  EQU     13
ZmmIndex_zmm14  EQU     14
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm14`

```
ZmmIndex_zmm13  EQU     13
ZmmIndex_zmm14  EQU     14
ZmmIndex_zmm15  EQU     15
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm15`

```
ZmmIndex_zmm14  EQU     14
ZmmIndex_zmm15  EQU     15
ZmmIndex_zmm16  EQU     16
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm16`

```
ZmmIndex_zmm15  EQU     15
ZmmIndex_zmm16  EQU     16
ZmmIndex_zmm17  EQU     17
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm17`

```
ZmmIndex_zmm16  EQU     16
ZmmIndex_zmm17  EQU     17
ZmmIndex_zmm18  EQU     18
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm18`

```
ZmmIndex_zmm17  EQU     17
ZmmIndex_zmm18  EQU     18
ZmmIndex_zmm19  EQU     19
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm19`

```
ZmmIndex_zmm18  EQU     18
ZmmIndex_zmm19  EQU     19
ZmmIndex_zmm20  EQU     20
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm2`

```
ZmmIndex_zmm1   EQU     1
ZmmIndex_zmm2   EQU     2
ZmmIndex_zmm3   EQU     3
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm20`

```
ZmmIndex_zmm19  EQU     19
ZmmIndex_zmm20  EQU     20
ZmmIndex_zmm21  EQU     21
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm21`

```
ZmmIndex_zmm20  EQU     20
ZmmIndex_zmm21  EQU     21
ZmmIndex_zmm22  EQU     22
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm22`

```
ZmmIndex_zmm21  EQU     21
ZmmIndex_zmm22  EQU     22
ZmmIndex_zmm23  EQU     23
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm23`

```
ZmmIndex_zmm22  EQU     22
ZmmIndex_zmm23  EQU     23
ZmmIndex_zmm24  EQU     24
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm24`

```
ZmmIndex_zmm23  EQU     23
ZmmIndex_zmm24  EQU     24
ZmmIndex_zmm25  EQU     25
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm25`

```
ZmmIndex_zmm24  EQU     24
ZmmIndex_zmm25  EQU     25
ZmmIndex_zmm26  EQU     26
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm26`

```
ZmmIndex_zmm25  EQU     25
ZmmIndex_zmm26  EQU     26
ZmmIndex_zmm27  EQU     27
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm27`

```
ZmmIndex_zmm26  EQU     26
ZmmIndex_zmm27  EQU     27
ZmmIndex_zmm28  EQU     28
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm28`

```
ZmmIndex_zmm27  EQU     27
ZmmIndex_zmm28  EQU     28
ZmmIndex_zmm29  EQU     29
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm29`

```
ZmmIndex_zmm28  EQU     28
ZmmIndex_zmm29  EQU     29
ZmmIndex_zmm30  EQU     30
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm3`

```
ZmmIndex_zmm2   EQU     2
ZmmIndex_zmm3   EQU     3
ZmmIndex_zmm4   EQU     4
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm30`

```
ZmmIndex_zmm29  EQU     29
ZmmIndex_zmm30  EQU     30
ZmmIndex_zmm31  EQU     31
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm31`

```
ZmmIndex_zmm30  EQU     30
ZmmIndex_zmm31  EQU     31

```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm4`

```
ZmmIndex_zmm3   EQU     3
ZmmIndex_zmm4   EQU     4
ZmmIndex_zmm5   EQU     5
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm5`

```
ZmmIndex_zmm4   EQU     4
ZmmIndex_zmm5   EQU     5
ZmmIndex_zmm6   EQU     6
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm6`

```
ZmmIndex_zmm5   EQU     5
ZmmIndex_zmm6   EQU     6
ZmmIndex_zmm7   EQU     7
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm7`

```
ZmmIndex_zmm6   EQU     6
ZmmIndex_zmm7   EQU     7
ZmmIndex_zmm8   EQU     8
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm8`

```
ZmmIndex_zmm7   EQU     7
ZmmIndex_zmm8   EQU     8
ZmmIndex_zmm9   EQU     9
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `ZmmIndex_zmm9`

```
ZmmIndex_zmm8   EQU     8
ZmmIndex_zmm9   EQU     9
ZmmIndex_zmm10  EQU     10
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `zero`

```
ELSE
        Payload0 = Payload0 + 040h          ; zero logical index register
ENDIF
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `zmm1`

```
ZmmIndex_zmm0   EQU     0
ZmmIndex_zmm1   EQU     1
ZmmIndex_zmm2   EQU     2
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `zmm2`

```
ZmmIndex_zmm1   EQU     1
ZmmIndex_zmm2   EQU     2
ZmmIndex_zmm3   EQU     3
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)

### `zmm3`

```
ZmmIndex_zmm2   EQU     2
ZmmIndex_zmm3   EQU     3
ZmmIndex_zmm4   EQU     4
```

[↑ Back to docs](AssembleAvx512Vnni_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
