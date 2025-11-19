# Keywords Index: mlasi.inc

**Source:** `third_party/mlas/lib/amd64/mlasi.inc`
**Total Keywords:** 99

---


## A

### `AND`

```

IF (Count1 GE Value1) AND (Count2 GE Value2)
        Statement
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Abstract`

```
;
; Abstract:
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `All`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Arguments`

```
;
; Arguments:
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `access`

```
;   This macro emits the statement for each register listed in the register
;   list. The statement can use RegItem to access the current register.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `add`

```
;
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed ...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `add_immed`

```

add_immed MACRO Register, Immediate

```

[↑ Back to docs](mlasi_inc_docs.md)

### `added`

```
;
;   Register - Supplies the register to be added to.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `algebra`

```
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `and`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)


## B

### `bit`

```
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](mlasi_inc_docs.md)


## C

### `Copyright`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Corporation`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Count`

```
;
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Count1`

```
;
;   This macro conditionally emits the statement if Count1 is greater than or
;   equal to Value1 and Count2 is greater than or equal to Value2.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Count2`

```
;   This macro conditionally emits the statement if Count1 is greater than or
;   equal to Value1 and Count2 is greater than or equal to Value2.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `can`

```
;
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed ...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `code`

```
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `common`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `comparison`

```
;
;   Count - Supplies the variable used in the comparison.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `conditionally`

```
;
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `contains`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `current`

```
;   This macro emits the statement for each register listed in the register
;   list. The statement can use RegItem to access the current register.
;
```

[↑ Back to docs](mlasi_inc_docs.md)


## D

### `Description`

```
;
; Macro Description:
;
```

[↑ Back to docs](mlasi_inc_docs.md)


## E

### `ELSE`

```
        add     Register,Immediate
ELSE
        sub     Register,-Immediate         ; smaller encoding
```

[↑ Back to docs](mlasi_inc_docs.md)

### `ENDIF`

```
        sub     Register,-Immediate         ; smaller encoding
ENDIF

```

[↑ Back to docs](mlasi_inc_docs.md)

### `ENDM`

```

        ENDM

```

[↑ Back to docs](mlasi_inc_docs.md)

### `EmitForEachRegister`

```

EmitForEachRegister MACRO RegList, Statement

```

[↑ Back to docs](mlasi_inc_docs.md)

### `EmitIfCount2GE`

```

EmitIfCount2GE MACRO Count1, Value1, Count2, Value2, Statement

```

[↑ Back to docs](mlasi_inc_docs.md)

### `EmitIfCountGE`

```

EmitIfCountGE MACRO Count, Value, Statement

```

[↑ Back to docs](mlasi_inc_docs.md)

### `each`

```
;
;   This macro emits the statement for each register listed in the register
;   list. The statement can use RegItem to access the current register.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `emit`

```
;
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `emits`

```
;
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `encoded`

```
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `encoding`

```
ELSE
        sub     Register,-Immediate         ; smaller encoding
ENDIF
```

[↑ Back to docs](mlasi_inc_docs.md)

### `equal`

```
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
;
```

[↑ Back to docs](mlasi_inc_docs.md)


## F

### `for`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)


## G

### `generates`

```
;
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed ...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `greater`

```
;
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
```

[↑ Back to docs](mlasi_inc_docs.md)


## I

### `INCLUDE`

```
        .xlist
INCLUDE macamd64.inc
        .list
```

[↑ Back to docs](mlasi_inc_docs.md)

### `IRP`

```

IRP     RegItem, <RegList>
        Statement
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Immediate`

```
;
;   Immediate - Supplies the immediate to add to the register.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `immediate`

```
;
;   Immediate - Supplies the immediate to add to the register.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `inc`

```
;
;   mlasi.inc
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `instead`

```
;
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed ...
```

[↑ Back to docs](mlasi_inc_docs.md)


## K

### `kernel`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)


## L

### `Learning`

```
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `License`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Licensed`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `library`

```
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `list`

```

        .xlist
INCLUDE macamd64.inc
```

[↑ Back to docs](mlasi_inc_docs.md)

### `listed`

```
;
;   This macro emits the statement for each register listed in the register
;   list. The statement can use RegItem to access the current register.
```

[↑ Back to docs](mlasi_inc_docs.md)


## M

### `MACRO`

```

add_immed MACRO Register, Immediate

```

[↑ Back to docs](mlasi_inc_docs.md)

### `MIT`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Machine`

```
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Macro`

```
;
; Macro Description:
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Microsoft`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Module`

```
;
; Module Name:
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `macamd64`

```
        .xlist
INCLUDE macamd64.inc
        .list
```

[↑ Back to docs](mlasi_inc_docs.md)

### `macro`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `macros`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `mlasi`

```
;
;   mlasi.inc
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `module`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)


## N

### `Name`

```
;
; Module Name:
;
```

[↑ Back to docs](mlasi_inc_docs.md)


## O

### `optimization`

```
;
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed ...
```

[↑ Back to docs](mlasi_inc_docs.md)


## R

### `RegItem`

```
;   This macro emits the statement for each register listed in the register
;   list. The statement can use RegItem to access the current register.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `RegList`

```
;
;   RegList - Supplies the list of registers.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Register`

```
;
;   Register - Supplies the register to be added to.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `reduce`

```
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `reg`

```
;
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed ...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `register`

```
;
;   Register - Supplies the register to be added to.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `registers`

```
;
;   RegList - Supplies the list of registers.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `reserved`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `rights`

```
;
; Copyright (c) Microsoft Corporation. All rights reserved.
;
```

[↑ Back to docs](mlasi_inc_docs.md)


## S

### `Statement`

```
;
;   Statement - Supplies the statement to conditionally emit.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Supplies`

```
;
;   Register - Supplies the register to be added to.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `signed`

```
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `size`

```
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](mlasi_inc_docs.md)

### `smaller`

```
ELSE
        sub     Register,-Immediate         ; smaller encoding
ENDIF
```

[↑ Back to docs](mlasi_inc_docs.md)

### `statement`

```
;
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `static`

```
;
;   Value - Supplies the static used in the comparison.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `structures`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `sub`

```
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `subprogram`

```
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
;
```

[↑ Back to docs](mlasi_inc_docs.md)


## T

### `The`

```
;   This macro emits the statement for each register listed in the register
;   list. The statement can use RegItem to access the current register.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `This`

```
;
;   This module contains common kernel macros and structures for the Microsoft
;   Machine Learning algebra subprogram library.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `than`

```
;
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
```

[↑ Back to docs](mlasi_inc_docs.md)

### `the`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](mlasi_inc_docs.md)


## U

### `under`

```
;
; Licensed under the MIT License.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `use`

```
;
;   Count - Supplies the variable used in the comparison.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `used`

```
;
;   Count - Supplies the variable used in the comparison.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `using`

```
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed 8-...
```

[↑ Back to docs](mlasi_inc_docs.md)


## V

### `Value`

```
;   This macro conditionally emits the statement if Count is greater than or
;   equal to Value.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Value1`

```
;   This macro conditionally emits the statement if Count1 is greater than or
;   equal to Value1 and Count2 is greater than or equal to Value2.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `Value2`

```
;   This macro conditionally emits the statement if Count1 is greater than or
;   equal to Value1 and Count2 is greater than or equal to Value2.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `value`

```
;   be encoded as "sub reg,-128" to reduce code size by using a signed 8-bit
;   value.
;
```

[↑ Back to docs](mlasi_inc_docs.md)

### `variable`

```
;
;   Count - Supplies the variable used in the comparison.
;
```

[↑ Back to docs](mlasi_inc_docs.md)


## W

### `which`

```
;
;   This macro generates an optimization for "add reg,128" which can instead
;   be encoded as "sub reg,-128" to reduce code size by using a signed ...
```

[↑ Back to docs](mlasi_inc_docs.md)


## X

### `xlist`

```

        .xlist
INCLUDE macamd64.inc
```

[↑ Back to docs](mlasi_inc_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
