# Keywords Index: asmmacro.h

**Source:** `third_party/mlas/lib/x86/asmmacro.h`
**Total Keywords:** 80

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](asmmacro_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](asmmacro_h_docs.md)

### `add`

```

    This macro emits the code to load the global offset table address into the
    supplied register.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `addl`

```
        calll   __x86.get_pc_thunk.\TargetReg\()
        addl    $_GLOBAL_OFFSET_TABLE_,%e\TargetReg\()

```

[↑ Back to docs](asmmacro_h_docs.md)

### `address`

```

    This macro emits the code to load the global offset table address into the
    supplied register.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `annotate`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `asmmacro`

```

    asmmacro.h

```

[↑ Back to docs](asmmacro_h_docs.md)

### `assembler`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `assembly`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `att_syntax`

```

        .att_syntax

```

[↑ Back to docs](asmmacro_h_docs.md)


## C

### `C_UNDERSCORE`

```
#if defined(__APPLE__)
#define C_UNDERSCORE(symbol) _##symbol
#else
```

[↑ Back to docs](asmmacro_h_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `calll`

```

        calll   __x86.get_pc_thunk.\TargetReg\()
        addl    $_GLOBAL_OFFSET_TABLE_,%e\TargetReg\()
```

[↑ Back to docs](asmmacro_h_docs.md)

### `code`

```

    This macro emits the code to load the global offset table address into the
    supplied register.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `common`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)


## D

### `Description`

```

Macro Description:

```

[↑ Back to docs](asmmacro_h_docs.md)

### `define`

```

#if defined(__APPLE__)
#define C_UNDERSCORE(symbol) _##symbol
```

[↑ Back to docs](asmmacro_h_docs.md)

### `defined`

```

#if defined(__APPLE__)
#define C_UNDERSCORE(symbol) _##symbol
```

[↑ Back to docs](asmmacro_h_docs.md)

### `directives`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `doesn`

```
//
// The LLVM integrated assembler doesn't support the Intel syntax for OFFSET:
//
```

[↑ Back to docs](asmmacro_h_docs.md)


## E

### `ebx`

```
//
//      add     ebx,OFFSET _GLOBAL_OFFSET_TABLE_
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `else`

```
#define C_UNDERSCORE(symbol) _##symbol
#else
#define C_UNDERSCORE(symbol) symbol
```

[↑ Back to docs](asmmacro_h_docs.md)

### `emits`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `endif`

```
#define C_UNDERSCORE(symbol) symbol
#endif

```

[↑ Back to docs](asmmacro_h_docs.md)

### `endm`

```

        .endm

```

[↑ Back to docs](asmmacro_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        .macro FUNCTION_ENTRY FunctionName

```

[↑ Back to docs](asmmacro_h_docs.md)

### `FunctionName`

```

    FunctionName - Supplies the name of the function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `for`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `function`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)


## G

### `get_pc_thunk`

```

        calll   __x86.get_pc_thunk.\TargetReg\()
        addl    $_GLOBAL_OFFSET_TABLE_,%e\TargetReg\()
```

[↑ Back to docs](asmmacro_h_docs.md)

### `global`

```

    This macro emits the code to load the global offset table address into the
    supplied register.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `globl`

```
#if defined(__APPLE__)
        .globl  _\FunctionName\()
_\FunctionName\():
```

[↑ Back to docs](asmmacro_h_docs.md)


## I

### `Intel`

```
//
// The LLVM integrated assembler doesn't support the Intel syntax for OFFSET:
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `implements`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `integrated`

```
//
// The LLVM integrated assembler doesn't support the Intel syntax for OFFSET:
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](asmmacro_h_docs.md)

### `into`

```

    This macro emits the code to load the global offset table address into the
    supplied register.
```

[↑ Back to docs](asmmacro_h_docs.md)


## L

### `LLVM`

```
//
// The LLVM integrated assembler doesn't support the Intel syntax for OFFSET:
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `LoadGlobalOffsetTable`

```

        .macro  LoadGlobalOffsetTable, TargetReg

```

[↑ Back to docs](asmmacro_h_docs.md)

### `load`

```

    This macro emits the code to load the global offset table address into the
    supplied register.
```

[↑ Back to docs](asmmacro_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Macro`

```

Macro Description:

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](asmmacro_h_docs.md)

### `macro`

```

    asmmacro.h

```

[↑ Back to docs](asmmacro_h_docs.md)

### `macros`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `module`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `modules`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](asmmacro_h_docs.md)

### `name`

```

    FunctionName - Supplies the name of the function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `new`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](asmmacro_h_docs.md)


## O

### `OFFSET`

```
//
// The LLVM integrated assembler doesn't support the Intel syntax for OFFSET:
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `offset`

```

    This macro emits the code to load the global offset table address into the
    supplied register.
```

[↑ Back to docs](asmmacro_h_docs.md)


## P

### `p2align`

```

        .p2align 4
#if defined(__APPLE__)
```

[↑ Back to docs](asmmacro_h_docs.md)


## R

### `register`

```
    This macro emits the code to load the global offset table address into the
    supplied register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)


## S

### `Specifies`

```

    TargetReg - Specifies the target register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Supplies`

```

    FunctionName - Supplies the name of the function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `supplied`

```
    This macro emits the code to load the global offset table address into the
    supplied register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `support`

```
//
// The LLVM integrated assembler doesn't support the Intel syntax for OFFSET:
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `switching`

```
//
// Workaround this by temporarily switching to AT&T syntax.
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `symbol`

```
#if defined(__APPLE__)
#define C_UNDERSCORE(symbol) _##symbol
#else
```

[↑ Back to docs](asmmacro_h_docs.md)

### `syntax`

```
//
// The LLVM integrated assembler doesn't support the Intel syntax for OFFSET:
//
```

[↑ Back to docs](asmmacro_h_docs.md)


## T

### `TargetReg`

```

    TargetReg - Specifies the target register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `The`

```
//
// The LLVM integrated assembler doesn't support the Intel syntax for OFFSET:
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `This`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `table`

```

    This macro emits the code to load the global offset table address into the
    supplied register.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `target`

```

    TargetReg - Specifies the target register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `temporarily`

```
//
// Workaround this by temporarily switching to AT&T syntax.
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `this`

```
//
// Workaround this by temporarily switching to AT&T syntax.
//
```

[↑ Back to docs](asmmacro_h_docs.md)

### `type`

```
        .globl  \FunctionName\()
        .type   \FunctionName\(),@function
\FunctionName\():
```

[↑ Back to docs](asmmacro_h_docs.md)


## U

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](asmmacro_h_docs.md)


## W

### `Workaround`

```
//
// Workaround this by temporarily switching to AT&T syntax.
//
```

[↑ Back to docs](asmmacro_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
