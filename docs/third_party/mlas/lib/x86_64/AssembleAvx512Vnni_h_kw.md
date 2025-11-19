# Keywords Index: AssembleAvx512Vnni.h

**Source:** `third_party/mlas/lib/x86_64/AssembleAvx512Vnni.h`
**Total Keywords:** 156

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `AssembleAvx512Vnni`

```

    AssembleAvx512Vnni.h

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `aligned`

```

    ByteOffset - Specifies the DWORD aligned byte offset for the broadcast
        operand.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## B

### `BaseReg`

```

         instr zmm1,zmm2,DWORD PTR [BaseReg+IndexReg*Scale+ByteOffset]{1to16}

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `ByteOffset`

```

         instr zmm1,zmm2,DWORD PTR [BaseReg+IndexReg*Scale+ByteOffset]{1to16}

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `base`

```

    BaseReg - Specifies the base register of the broadcast operand.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `bit`

```

        .set    Payload2, 0x40              # 512-bit vector length
        .set    Payload2, Payload2 + ((((.LZmmIndex_\Src1Reg\() >> 4) & 1) ^ 1) <...
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `broadcast`

```

    BaseReg - Specifies the base register of the broadcast operand.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `build`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `builds`

```

    This macro builds a VNNI instruction of the form:

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `byte`

```

        .byte   0x62, Payload0, Payload1, Payload2, \Opcode\(), ModRMByte

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `contains`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## D

### `DWORD`

```

         instr zmm1,zmm2,DWORD PTR [BaseReg+IndexReg*Scale+ByteOffset]{1to16}

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Description`

```

Macro Description:

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `DestReg`

```

    DestReg - Specifies the destination register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `destination`

```

    DestReg - Specifies the destination register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `disp8`

```
.if \ByteOffset\() != 0
        .set    ModRMByte, ModRMByte + 0x40 # indicate disp8 byte offset
.endif
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## E

### `else`

```
        .set    Payload0, Payload0 + ((((.LGprIndex_\IndexReg\() >> 3) & 1) ^ 1) << 6)
.else
        .set    Payload0, Payload0 + 0x40   # zero logica...
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `encoded`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `endif`

```
        .set    Payload0, Payload0 + 0x40   # zero logical index register
.endif
        .set    Payload0, Payload0 + ((((.LGprIndex_\BaseReg\() >> 3)...
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `equ`

```

        .equ    .LZmmIndex_zmm0, 0
        .equ    .LZmmIndex_zmm1, 1
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `err`

```
.ifnes "\Scale\()", "1"
        .err
.endif
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `extension`

```
    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## F

### `factor`

```

    Scale - Specifies the scaling factor of the optional index register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `first`

```

    Src1Reg - Specifies the first source register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `for`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `form`

```

    This macro builds a VNNI instruction of the form:

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `friendly`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## I

### `IndexReg`

```

         instr zmm1,zmm2,DWORD PTR [BaseReg+IndexReg*Scale+ByteOffset]{1to16}

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `ifeqs`

```
        .set    SibByte, 0
.ifeqs "\Scale\()", "2"
        .set    SibByte, SibByte + (1 << 6)
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `ifnes`

```
        .set    Payload0, Payload0 + ((((.LZmmIndex_\DestReg\() >> 3) & 1) ^ 1) << 7)
.ifnes "\IndexReg\()", ""
        .set    Payload0, Payload0 + (...
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `index`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `indicate`

```
.ifnes "\IndexReg\()", ""
        .set    ModRMByte, ModRMByte + 0x04 # indicate SIB byte needed
.else
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `instr`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `instruction`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `instructions`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## L

### `LGprIndex_`

```

        .equ    .LGprIndex_rax, 0
        .equ    .LGprIndex_rcx, 1
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_r10`

```
        .equ    .LGprIndex_r9, 9
        .equ    .LGprIndex_r10, 10
        .equ    .LGprIndex_r11, 11
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_r11`

```
        .equ    .LGprIndex_r10, 10
        .equ    .LGprIndex_r11, 11
        .equ    .LGprIndex_r12, 12
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_r12`

```
        .equ    .LGprIndex_r11, 11
        .equ    .LGprIndex_r12, 12
        .equ    .LGprIndex_r13, 13
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_r13`

```
        .equ    .LGprIndex_r12, 12
        .equ    .LGprIndex_r13, 13
        .equ    .LGprIndex_r14, 14
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_r14`

```
        .equ    .LGprIndex_r13, 13
        .equ    .LGprIndex_r14, 14
        .equ    .LGprIndex_r15, 15
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_r15`

```
        .equ    .LGprIndex_r14, 14
        .equ    .LGprIndex_r15, 15

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_r8`

```
        .equ    .LGprIndex_rdi, 7
        .equ    .LGprIndex_r8, 8
        .equ    .LGprIndex_r9, 9
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_r9`

```
        .equ    .LGprIndex_r8, 8
        .equ    .LGprIndex_r9, 9
        .equ    .LGprIndex_r10, 10
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_rax`

```

        .equ    .LGprIndex_rax, 0
        .equ    .LGprIndex_rcx, 1
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_rbp`

```
        .equ    .LGprIndex_rbx, 3
        .equ    .LGprIndex_rbp, 5
        .equ    .LGprIndex_rsi, 6
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_rbx`

```
        .equ    .LGprIndex_rdx, 2
        .equ    .LGprIndex_rbx, 3
        .equ    .LGprIndex_rbp, 5
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_rcx`

```
        .equ    .LGprIndex_rax, 0
        .equ    .LGprIndex_rcx, 1
        .equ    .LGprIndex_rdx, 2
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_rdi`

```
        .equ    .LGprIndex_rsi, 6
        .equ    .LGprIndex_rdi, 7
        .equ    .LGprIndex_r8, 8
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_rdx`

```
        .equ    .LGprIndex_rcx, 1
        .equ    .LGprIndex_rdx, 2
        .equ    .LGprIndex_rbx, 3
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LGprIndex_rsi`

```
        .equ    .LGprIndex_rbp, 5
        .equ    .LGprIndex_rsi, 6
        .equ    .LGprIndex_rdi, 7
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_`

```

        .equ    .LZmmIndex_zmm0, 0
        .equ    .LZmmIndex_zmm1, 1
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm0`

```

        .equ    .LZmmIndex_zmm0, 0
        .equ    .LZmmIndex_zmm1, 1
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm1`

```
        .equ    .LZmmIndex_zmm0, 0
        .equ    .LZmmIndex_zmm1, 1
        .equ    .LZmmIndex_zmm2, 2
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm10`

```
        .equ    .LZmmIndex_zmm9, 9
        .equ    .LZmmIndex_zmm10, 10
        .equ    .LZmmIndex_zmm11, 11
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm11`

```
        .equ    .LZmmIndex_zmm10, 10
        .equ    .LZmmIndex_zmm11, 11
        .equ    .LZmmIndex_zmm12, 12
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm12`

```
        .equ    .LZmmIndex_zmm11, 11
        .equ    .LZmmIndex_zmm12, 12
        .equ    .LZmmIndex_zmm13, 13
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm13`

```
        .equ    .LZmmIndex_zmm12, 12
        .equ    .LZmmIndex_zmm13, 13
        .equ    .LZmmIndex_zmm14, 14
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm14`

```
        .equ    .LZmmIndex_zmm13, 13
        .equ    .LZmmIndex_zmm14, 14
        .equ    .LZmmIndex_zmm15, 15
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm15`

```
        .equ    .LZmmIndex_zmm14, 14
        .equ    .LZmmIndex_zmm15, 15
        .equ    .LZmmIndex_zmm16, 16
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm16`

```
        .equ    .LZmmIndex_zmm15, 15
        .equ    .LZmmIndex_zmm16, 16
        .equ    .LZmmIndex_zmm17, 17
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm17`

```
        .equ    .LZmmIndex_zmm16, 16
        .equ    .LZmmIndex_zmm17, 17
        .equ    .LZmmIndex_zmm18, 18
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm18`

```
        .equ    .LZmmIndex_zmm17, 17
        .equ    .LZmmIndex_zmm18, 18
        .equ    .LZmmIndex_zmm19, 19
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm19`

```
        .equ    .LZmmIndex_zmm18, 18
        .equ    .LZmmIndex_zmm19, 19
        .equ    .LZmmIndex_zmm20, 20
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm2`

```
        .equ    .LZmmIndex_zmm1, 1
        .equ    .LZmmIndex_zmm2, 2
        .equ    .LZmmIndex_zmm3, 3
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm20`

```
        .equ    .LZmmIndex_zmm19, 19
        .equ    .LZmmIndex_zmm20, 20
        .equ    .LZmmIndex_zmm21, 21
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm21`

```
        .equ    .LZmmIndex_zmm20, 20
        .equ    .LZmmIndex_zmm21, 21
        .equ    .LZmmIndex_zmm22, 22
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm22`

```
        .equ    .LZmmIndex_zmm21, 21
        .equ    .LZmmIndex_zmm22, 22
        .equ    .LZmmIndex_zmm23, 23
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm23`

```
        .equ    .LZmmIndex_zmm22, 22
        .equ    .LZmmIndex_zmm23, 23
        .equ    .LZmmIndex_zmm24, 24
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm24`

```
        .equ    .LZmmIndex_zmm23, 23
        .equ    .LZmmIndex_zmm24, 24
        .equ    .LZmmIndex_zmm25, 25
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm25`

```
        .equ    .LZmmIndex_zmm24, 24
        .equ    .LZmmIndex_zmm25, 25
        .equ    .LZmmIndex_zmm26, 26
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm26`

```
        .equ    .LZmmIndex_zmm25, 25
        .equ    .LZmmIndex_zmm26, 26
        .equ    .LZmmIndex_zmm27, 27
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm27`

```
        .equ    .LZmmIndex_zmm26, 26
        .equ    .LZmmIndex_zmm27, 27
        .equ    .LZmmIndex_zmm28, 28
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm28`

```
        .equ    .LZmmIndex_zmm27, 27
        .equ    .LZmmIndex_zmm28, 28
        .equ    .LZmmIndex_zmm29, 29
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm29`

```
        .equ    .LZmmIndex_zmm28, 28
        .equ    .LZmmIndex_zmm29, 29
        .equ    .LZmmIndex_zmm30, 30
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm3`

```
        .equ    .LZmmIndex_zmm2, 2
        .equ    .LZmmIndex_zmm3, 3
        .equ    .LZmmIndex_zmm4, 4
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm30`

```
        .equ    .LZmmIndex_zmm29, 29
        .equ    .LZmmIndex_zmm30, 30
        .equ    .LZmmIndex_zmm31, 31
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm31`

```
        .equ    .LZmmIndex_zmm30, 30
        .equ    .LZmmIndex_zmm31, 31

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm4`

```
        .equ    .LZmmIndex_zmm3, 3
        .equ    .LZmmIndex_zmm4, 4
        .equ    .LZmmIndex_zmm5, 5
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm5`

```
        .equ    .LZmmIndex_zmm4, 4
        .equ    .LZmmIndex_zmm5, 5
        .equ    .LZmmIndex_zmm6, 6
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm6`

```
        .equ    .LZmmIndex_zmm5, 5
        .equ    .LZmmIndex_zmm6, 6
        .equ    .LZmmIndex_zmm7, 7
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm7`

```
        .equ    .LZmmIndex_zmm6, 6
        .equ    .LZmmIndex_zmm7, 7
        .equ    .LZmmIndex_zmm8, 8
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm8`

```
        .equ    .LZmmIndex_zmm7, 7
        .equ    .LZmmIndex_zmm8, 8
        .equ    .LZmmIndex_zmm9, 9
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `LZmmIndex_zmm9`

```
        .equ    .LZmmIndex_zmm8, 8
        .equ    .LZmmIndex_zmm9, 9
        .equ    .LZmmIndex_zmm10, 10
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `length`

```

        .set    Payload2, 0x40              # 512-bit vector length
        .set    Payload2, Payload2 + ((((.LZmmIndex_\Src1Reg\() >> 4) & 1) ^ 1) <...
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `logical`

```
.else
        .set    Payload0, Payload0 + 0x40   # zero logical index register
.endif
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Map`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `ModRMByte`

```

        .set    ModRMByte, 0xC0             # register form
        .set    ModRMByte, ModRMByte + ((.LZmmIndex_\DestReg\() & 7) << 3)
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `macro`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `macros`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `memory`

```

        .set    ModRMByte, 0x00             # memory form
        .set    ModRMByte, ModRMByte + ((.LZmmIndex_\DestReg\() & 7) << 3)
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `module`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `names`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `natively`

```
    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `needed`

```
.ifnes "\IndexReg\()", ""
        .set    ModRMByte, ModRMByte + 0x04 # indicate SIB byte needed
.else
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `newer`

```
    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `not`

```
    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## O

### `Opcode`

```

    Opcode - Specifies the opcode for the VNNI instruction.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `offset`

```

    ByteOffset - Specifies the DWORD aligned byte offset for the broadcast
        operand.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `opcode`

```

    Opcode - Specifies the opcode for the VNNI instruction.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `operand`

```

    BaseReg - Specifies the base register of the broadcast operand.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `optional`

```

    IndexReg - Specifies the optional index register of the broadcast operand.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## P

### `PTR`

```

         instr zmm1,zmm2,DWORD PTR [BaseReg+IndexReg*Scale+ByteOffset]{1to16}

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Payload0`

```

        .set    Payload0, 0x02              # "0F 38" prefix
        .set    Payload0, Payload0 + ((((.LZmmIndex_\DestReg\() >> 3) & 1) ^ 1) << 7)
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Payload1`

```

        .set    Payload1, 0x05              # "66" prefix
        .set    Payload1, Payload1 + (((.LZmmIndex_\Src1Reg\() & 15) ^ 15) << 3)
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Payload2`

```

        .set    Payload2, 0x40              # 512-bit vector length
        .set    Payload2, Payload2 + ((((.LZmmIndex_\Src1Reg\() >> 4) & 1) ^ 1) <...
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `prefix`

```

        .set    Payload0, 0x02              # "0F 38" prefix
        .set    Payload0, Payload0 + ((((.LZmmIndex_\DestReg\() >> 3) & 1) ^ 1) << 7)
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## R

### `register`

```
//
// Map friendly register names to the encoded register index.
//
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## S

### `SIB`

```
.ifnes "\IndexReg\()", ""
        .set    ModRMByte, ModRMByte + 0x04 # indicate SIB byte needed
.else
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Scale`

```

         instr zmm1,zmm2,DWORD PTR [BaseReg+IndexReg*Scale+ByteOffset]{1to16}

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `SibByte`

```
.ifnes "\IndexReg\()", ""
        .set    SibByte, 0
.ifeqs "\Scale\()", "2"
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Specifies`

```

    Opcode - Specifies the opcode for the VNNI instruction.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Src1Reg`

```

    Src1Reg - Specifies the first source register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `Src2Reg`

```

    Src2Reg - Specifies the second source register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `scaling`

```

    Scale - Specifies the scaling factor of the optional index register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `second`

```

    Src2Reg - Specifies the second source register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `set`

```
    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `source`

```

    Src1Reg - Specifies the first source register.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `support`

```
    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## T

### `This`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `that`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `this`

```
    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `toolchains`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## V

### `VNNI`

```

    This module contains macros to build VNNI instructions for toolchains that
    do not natively support this newer instruction set extension.
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VnniZmmZmmBroadcast`

```

        .macro VnniZmmZmmBroadcast Opcode, DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VnniZmmZmmZmm`

```

        .macro VnniZmmZmmZmm Opcode, DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VpdpbusdZmmZmmBroadcast`

```

        .macro VpdpbusdZmmZmmBroadcast DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VpdpbusdZmmZmmZmm`

```

        .macro VpdpbusdZmmZmmZmm DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VpdpbusdsZmmZmmBroadcast`

```

        .macro VpdpbusdsZmmZmmBroadcast DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VpdpbusdsZmmZmmZmm`

```

        .macro VpdpbusdsZmmZmmZmm DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VpdpwssdZmmZmmBroadcast`

```

        .macro VpdpwssdZmmZmmBroadcast DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VpdpwssdZmmZmmZmm`

```

        .macro VpdpwssdZmmZmmZmm DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VpdpwssdsZmmZmmBroadcast`

```

        .macro VpdpwssdsZmmZmmBroadcast DestReg, Src1Reg, BaseReg, ByteOffset, IndexReg, Scale

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `VpdpwssdsZmmZmmZmm`

```

        .macro VpdpwssdsZmmZmmZmm DestReg, Src1Reg, Src2Reg

```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `vector`

```

        .set    Payload2, 0x40              # 512-bit vector length
        .set    Payload2, Payload2 + ((((.LZmmIndex_\Src1Reg\() >> 4) & 1) ^ 1) <...
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


## Z

### `zero`

```
.else
        .set    Payload0, Payload0 + 0x40   # zero logical index register
.endif
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `zmm1`

```
        .equ    .LZmmIndex_zmm0, 0
        .equ    .LZmmIndex_zmm1, 1
        .equ    .LZmmIndex_zmm2, 2
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `zmm2`

```
        .equ    .LZmmIndex_zmm1, 1
        .equ    .LZmmIndex_zmm2, 2
        .equ    .LZmmIndex_zmm3, 3
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)

### `zmm3`

```
        .equ    .LZmmIndex_zmm2, 2
        .equ    .LZmmIndex_zmm3, 3
        .equ    .LZmmIndex_zmm4, 4
```

[↑ Back to docs](AssembleAvx512Vnni_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
