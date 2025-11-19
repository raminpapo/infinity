# Keywords Index: asmmacro.h

**Source:** `third_party/mlas/lib/loongarch64/asmmacro.h`
**Total Keywords:** 110

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](asmmacro_h_docs.md)

### `All`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](asmmacro_h_docs.md)

### `access`

```
    This macro emits the statement for each register listed in the register
    list. The statement can use RegItem to access the current register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `add`

```

    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `add_immed`

```

        .macro add_immed Register, Immediate

```

[↑ Back to docs](asmmacro_h_docs.md)

### `added`

```

    Register - Supplies the register to be added to.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `addi`

```
.if (\Immediate\() != 128)
        addi.d     \Register\(),\Register\(),\Immediate\()
.else
```

[↑ Back to docs](asmmacro_h_docs.md)

### `align`

```
        .macro FUNCTION_ENTRY FunctionName
        .align 2
        .globl  \FunctionName\()
```

[↑ Back to docs](asmmacro_h_docs.md)

### `and`

```
.macro vmove dst src
    vand.v  \dst, \src, \src
.endm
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


## B

### `bit`

```
    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](asmmacro_h_docs.md)


## C

### `C_UNDERSCORE`

```

#define C_UNDERSCORE(symbol) symbol

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Copyright`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Corporation`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Count`

```

    This macro conditionally emits the statement if Count is greater than or
    equal to Value.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `Count1`

```

        .macro EmitIfCountGE Count1, Value1, Statement

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Count2`

```
    This macro conditionally emits the statement if Count1 is greater than or
    equal to Value1 and Count2 is greater than or equal to Value2.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `can`

```

    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `code`

```
    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `common`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `comparison`

```

    Count - Supplies the variable used in the comparison.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `conditionally`

```

    This macro conditionally emits the statement if Count is greater than or
    equal to Value.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `current`

```
    This macro emits the statement for each register listed in the register
    list. The statement can use RegItem to access the current register.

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

#define C_UNDERSCORE(symbol) symbol

```

[↑ Back to docs](asmmacro_h_docs.md)

### `directives`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `dst`

```

.macro vmove dst src
    vand.v  \dst, \src, \src
```

[↑ Back to docs](asmmacro_h_docs.md)


## E

### `EmitForEachRegister`

```

        .macro EmitForEachRegister RegList, Statement

```

[↑ Back to docs](asmmacro_h_docs.md)

### `EmitIfCount2GE`

```

        .macro EmitIfCount2GE Count1, Value1, Count2, Value2, Statement

```

[↑ Back to docs](asmmacro_h_docs.md)

### `EmitIfCountGE`

```

        .macro EmitIfCountGE Count1, Value1, Statement

```

[↑ Back to docs](asmmacro_h_docs.md)

### `each`

```

    This macro emits the statement for each register listed in the register
    list. The statement can use RegItem to access the current register.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `else`

```
        addi.d     \Register\(),\Register\(),\Immediate\()
.else
        addi.d     \Register\(),\Register\(),\Immediate\() # smaller encoding
```

[↑ Back to docs](asmmacro_h_docs.md)

### `emit`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `emits`

```

    This macro emits the assembler directives to annotate a new function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `encoded`

```
    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `encoding`

```
.else
        addi.d     \Register\(),\Register\(),\Immediate\() # smaller encoding
.endif
```

[↑ Back to docs](asmmacro_h_docs.md)

### `endif`

```
        addi.d     \Register\(),\Register\(),\Immediate\() # smaller encoding
.endif

```

[↑ Back to docs](asmmacro_h_docs.md)

### `endm`

```
    vand.v  \dst, \src, \src
.endm

```

[↑ Back to docs](asmmacro_h_docs.md)

### `endr`

```
        \Statement\()
        .endr

```

[↑ Back to docs](asmmacro_h_docs.md)

### `equal`

```
    This macro conditionally emits the statement if Count is greater than or
    equal to Value.

```

[↑ Back to docs](asmmacro_h_docs.md)


## F

### `FUNCTION_ENTRY`

```

        .macro FUNCTION_ENTRY FunctionName
        .align 2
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

### `generates`

```

    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `globl`

```
        .align 2
        .globl  \FunctionName\()
        .type   \FunctionName\(),@function
```

[↑ Back to docs](asmmacro_h_docs.md)

### `greater`

```

    This macro conditionally emits the statement if Count is greater than or
    equal to Value.
```

[↑ Back to docs](asmmacro_h_docs.md)


## I

### `Immediate`

```

    Immediate - Supplies the immediate to add to the register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `immediate`

```

    Immediate - Supplies the immediate to add to the register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `implements`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `instead`

```

    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `irp`

```

        .irp    RegItem, \RegList\()
        \Statement\()
```

[↑ Back to docs](asmmacro_h_docs.md)


## L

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

### `Limited`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Loongson`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `list`

```

    This macro emits the statement for each register listed in the register
    list. The statement can use RegItem to access the current register.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `listed`

```

    This macro emits the statement for each register listed in the register
    list. The statement can use RegItem to access the current register.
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


## O

### `optimization`

```

    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8...
```

[↑ Back to docs](asmmacro_h_docs.md)


## R

### `RegItem`

```
    This macro emits the statement for each register listed in the register
    list. The statement can use RegItem to access the current register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `RegList`

```

    RegList - Supplies the list of registers.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Register`

```

    Register - Supplies the register to be added to.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `reduce`

```
    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `reg`

```

    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `register`

```

    Register - Supplies the register to be added to.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `registers`

```

    RegList - Supplies the list of registers.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `reserved`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `rights`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)


## S

### `Statement`

```

    Statement - Supplies the statement to conditionally emit.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Supplies`

```

    FunctionName - Supplies the name of the function.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `signed`

```
    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `size`

```
    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `smaller`

```
.else
        addi.d     \Register\(),\Register\(),\Immediate\() # smaller encoding
.endif
```

[↑ Back to docs](asmmacro_h_docs.md)

### `src`

```

.macro vmove dst src
    vand.v  \dst, \src, \src
```

[↑ Back to docs](asmmacro_h_docs.md)

### `statement`

```

    This macro conditionally emits the statement if Count is greater than or
    equal to Value.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `static`

```

    Value - Supplies the static used in the comparison.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `sub`

```
    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](asmmacro_h_docs.md)

### `symbol`

```

#define C_UNDERSCORE(symbol) symbol

```

[↑ Back to docs](asmmacro_h_docs.md)


## T

### `Technology`

```

Copyright (C) 2023 Loongson Technology Corporation Limited. All rights reserved.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `The`

```
    This macro emits the statement for each register listed in the register
    list. The statement can use RegItem to access the current register.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `This`

```

    This module implements common macros for the assembly modules.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `than`

```

    This macro conditionally emits the statement if Count is greater than or
    equal to Value.
```

[↑ Back to docs](asmmacro_h_docs.md)

### `the`

```

Licensed under the MIT License.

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

### `use`

```

    Count - Supplies the variable used in the comparison.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `used`

```

    Count - Supplies the variable used in the comparison.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `using`

```
    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](asmmacro_h_docs.md)


## V

### `Value`

```
    This macro conditionally emits the statement if Count is greater than or
    equal to Value.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Value1`

```

        .macro EmitIfCountGE Count1, Value1, Statement

```

[↑ Back to docs](asmmacro_h_docs.md)

### `Value2`

```
    This macro conditionally emits the statement if Count1 is greater than or
    equal to Value1 and Count2 is greater than or equal to Value2.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `value`

```
    be encoded as "sub reg,-128" to reduce code size by using a signed 8-bit
    value.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `vand`

```
.macro vmove dst src
    vand.v  \dst, \src, \src
.endm
```

[↑ Back to docs](asmmacro_h_docs.md)

### `variable`

```

    Count - Supplies the variable used in the comparison.

```

[↑ Back to docs](asmmacro_h_docs.md)

### `vmove`

```

.macro vmove dst src
    vand.v  \dst, \src, \src
```

[↑ Back to docs](asmmacro_h_docs.md)


## W

### `which`

```

    This macro generates an optimization for "add reg,128" which can instead
    be encoded as "sub reg,-128" to reduce code size by using a signed 8...
```

[↑ Back to docs](asmmacro_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
