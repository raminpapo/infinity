# Keywords Index: SgemmKernelM1TransposeBAvx.S

**Source:** `third_party/mlas/lib/x86_64/SgemmKernelM1TransposeBAvx.S`
**Total Keywords:** 184

---


## A

### `AVX`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Abstract`

```

Abstract:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Arguments`

```

Arguments:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `accumulate`

```
//
// Compute the results mask for zeroing or accumulate mode.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `accumulators`

```
.LProcessRowLoop4:
        vxorps  xmm2,xmm2,xmm2              # clear row accumulators
        vxorps  xmm3,xmm3,xmm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `add`

```

    A (rdi) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `address`

```

    A (rdi) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `advance`

```
        mov     rax,rcx                     # reload CountK
        lea     r11,[rsi+r9*4]              # advance matrix B by 4 rows
        sub     r...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `and`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `are`

```

    The elements in matrix B are transposed.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `asmmacro`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## B

### `Beta`

```

    Beta (xmm0) - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `beta`

```

    Beta (xmm0) - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `bytes`

```
        push    rbx
        shl     r9,2                        # convert ldb to bytes
        mov     r10,rdi
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## C

### `C_UNDERSCORE`

```
        vshufps xmm7,xmm7,xmm7,0
        vpcmpgtd xmm6,xmm7,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip+16]
        vpcmpgtd xmm7,xmm7,XMMWORD PTR C...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Compute`

```
//
// Compute the results mask for zeroing or accumulate mode.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `CountK`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of columns from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `CountN`

```

    CountN (r8) - Supplies the number of rows from matrix B and the number of
        columns from matrix C to iterate over.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `case`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `clear`

```
.LProcessRowLoop4:
        vxorps  xmm2,xmm2,xmm2              # clear row accumulators
        vxorps  xmm3,xmm3,xmm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `columns`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of columns from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `compute`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `conditional`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `convert`

```
        push    rbx
        shl     r9,2                        # convert ldb to bytes
        mov     r10,rdi
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## D

### `DWORD`

```
        vaddss  xmm2,xmm2,xmm4
        vmovss  xmm3,DWORD PTR [rdx]
        vandnps xmm3,xmm0,xmm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Description`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `definition`

```

    Beta (xmm0) - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `dimension`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## E

### `eax`

```

        mov     eax,ecx
        and     eax,7
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ecx`

```

        mov     eax,ecx
        and     eax,7
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `elements`

```

    The elements in matrix B are transposed.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `end`

```

        .end

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## F

### `FUNCTION_ENTRY`

```

        FUNCTION_ENTRY MlasSgemmKernelM1TransposeBAvx

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `first`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `for`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `from`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of columns from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## H

### `handles`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## I

### `implementation`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `implements`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `include`

```

#include "asmmacro.h"

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `inner`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `instructions`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `intel_syntax`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `iterate`

```
    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of columns from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## J

### `jae`

```
        sub     rax,8
        jae     .LProcessColumnLoop4

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `jmp`

```
        vmovss  DWORD PTR [rdx],xmm2
        jmp     .LExitKernel

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `jnz`

```
        test    r8d,2
        jnz     .LProcessRowLoop2
        test    r8d,1
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## K

### `kernel`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `kernels`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## L

### `LExitKernel`

```

.LExitKernel:
        vzeroupper
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LOutput1x1Block`

```
        test    al,7                        # test for unaligned columns
        jz      .LOutput1x1Block
        vmaskmovps ymm1,ymm7,YMMWORD PTR [rd...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LOutput2x1Block`

```
        test    al,7                        # test for unaligned columns
        jz      .LOutput2x1Block
        vmaskmovps ymm1,ymm7,YMMWORD PTR [rd...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LOutput4x1Block`

```
        test    al,7                        # test for unaligned columns
        jz      .LOutput4x1Block
        lea     rbx,[rsi+r9*2]              ...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessColumnLoop1`

```

.LProcessColumnLoop1:
        vmovups ymm1,YMMWORD PTR [rdi]
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessColumnLoop2`

```

.LProcessColumnLoop2:
        vmovups ymm1,YMMWORD PTR [rdi]
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessColumnLoop4`

```

.LProcessColumnLoop4:
        lea     rbx,[rsi+r9*2]              # compute matrix B plus 2 rows
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessRemainingCountK1`

```
        sub     rax,8
        jb      .LProcessRemainingCountK1

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessRemainingCountK2`

```
        sub     rax,8
        jb      .LProcessRemainingCountK2

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessRemainingCountK4`

```
        sub     rax,8
        jb      .LProcessRemainingCountK4

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessRemainingCountN`

```
        sub     r8,4
        jb      .LProcessRemainingCountN

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessRowLoop1`

```
        test    r8d,1
        jnz     .LProcessRowLoop1

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessRowLoop2`

```
        test    r8d,2
        jnz     .LProcessRowLoop2
        test    r8d,1
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `LProcessRowLoop4`

```

.LProcessRowLoop4:
        vxorps  xmm2,xmm2,xmm2              # clear row accumulators
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ldb`

```

    ldb (r9) - Supplies the first dimension of matrix B.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `lea`

```
.LProcessRowLoop4:
        vxorps  xmm2,xmm2,xmm2              # clear row accumulators
        vxorps  xmm3,xmm3,xmm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `load`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `loop`

```
//
// Process 4 rows of the matrices in a loop.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `MlasMaskMoveAvx`

```
        vshufps xmm7,xmm7,xmm7,0
        vpcmpgtd xmm6,xmm7,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip+16]
        vpcmpgtd xmm7,xmm7,XMMWORD PTR C...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `MlasSgemmKernelM1TransposeBAvx`

```

        FUNCTION_ENTRY MlasSgemmKernelM1TransposeBAvx

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `mask`

```
//
// Compute the results mask for zeroing or accumulate mode.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `matrices`

```
//
// Process 4 rows of the matrices in a loop.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `matrix`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `mode`

```
//
// Compute the results mask for zeroing or accumulate mode.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `module`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `mov`

```
        shl     r9,2                        # convert ldb to bytes
        mov     r10,rdi
        mov     r11,rsi
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `multiplication`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `multiplier`

```

    Beta (xmm0) - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `multiply`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `noprefix`

```

        .intel_syntax noprefix

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `number`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of columns from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## O

### `operation`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `output`

```
//
// Reduce and output the row accumulators.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `over`

```
    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of columns from matrix B to iterate over.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## P

### `PTR`

```
        vshufps xmm7,xmm7,xmm7,0
        vpcmpgtd xmm6,xmm7,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip+16]
        vpcmpgtd xmm7,xmm7,XMMWORD PTR C...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Process`

```
//
// Process 4 rows of the matrices in a loop.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `plus`

```
.LProcessColumnLoop4:
        lea     rbx,[rsi+r9*2]              # compute matrix B plus 2 rows
        vmovups ymm1,YMMWORD PTR [rdi]
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `pop`

```
        vzeroupper
        pop     rbx
        ret
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `precision`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `push`

```

        push    rbx
        shl     r9,2                        # convert ldb to bytes
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## Q

### `QWORD`

```
        vaddps  xmm2,xmm2,xmm4
        vmovsd  xmm3,QWORD PTR [rdx]
        vandnps xmm3,xmm0,xmm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## R

### `Reduce`

```
//
// Reduce and output the row accumulators.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Return`

```

Return Value:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `r10`

```
        shl     r9,2                        # convert ldb to bytes
        mov     r10,rdi
        mov     r11,rsi
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `r11`

```
        mov     r10,rdi
        mov     r11,rsi

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `r8d`

```
.LProcessRemainingCountN:
        test    r8d,2
        jnz     .LProcessRowLoop2
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rax`

```
        mov     rsi,r11                     # reload matrix B
        mov     rax,rcx                     # reload CountK
        lea     r11,[rsi+r9*...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rbx`

```

        push    rbx
        shl     r9,2                        # convert ldb to bytes
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rcx`

```

    CountK (rcx) - Supplies the number of columns from matrix A and the number
        of columns from matrix B to iterate over.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rdi`

```

    A (rdi) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rdx`

```

    C (rdx) - Supplies the address of matrix C.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `reduce`

```
.LOutput2x1Block:
        vunpcklps ymm4,ymm2,ymm3            # reduce row accumulators
        vunpckhps ymm2,ymm2,ymm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `reload`

```
        vxorps  xmm5,xmm5,xmm5
        mov     rdi,r10                     # reload matrix A
        mov     rsi,r11                     # reload matr...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `results`

```
//
// Compute the results mask for zeroing or accumulate mode.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ret`

```
        pop     rbx
        ret

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rip`

```

Routine Description:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `routine`

```

    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `row`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rows`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `rsi`

```

    B (rsi) - Supplies the address of matrix B. The elements are transposed.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## S

### `SGEMM`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `SgemmKernelM1TransposeBAvx`

```

    SgemmKernelM1TransposeBAvx.s

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `Supplies`

```

    A (rdi) - Supplies the address of matrix A.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `scalar`

```

    Beta (xmm0) - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `see`

```

    Beta (xmm0) - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `set`

```
    This routine is an inner kernel to compute matrix multiplication for a
    set of rows. This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `shl`

```
        push    rbx
        shl     r9,2                        # convert ldb to bytes
        mov     r10,rdi
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `single`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `special`

```
    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `store`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `sub`

```

        sub     r8,4
        jb      .LProcessRemainingCountN
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## T

### `The`

```

    The elements in matrix B are transposed.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `This`

```

    This module implements the kernels for the single precision matrix/matrix
    multiply operation (SGEMM). This handles the special case of M=1.
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `test`

```
.LProcessRemainingCountK4:
        test    al,7                        # test for unaligned columns
        jz      .LOutput4x1Block
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `text`

```

        .text

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `transpose`

```

    The elements in matrix B are transposed.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `transposed`

```

    The elements in matrix B are transposed.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## U

### `unaligned`

```
//
// Compute the conditional load/store mask for an unaligned CountK.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `uses`

```

    This implementation uses AVX instructions.

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vaddps`

```
        vmulps  ymm6,ymm1,YMMWORD PTR [rsi]
        vaddps  ymm2,ymm2,ymm6
        vmulps  ymm6,ymm1,YMMWORD PTR [rsi+r9]
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vaddss`

```
        vextractf128 xmm4,ymm2,1
        vaddss  xmm2,xmm2,xmm4
        vmovss  xmm3,DWORD PTR [rdx]
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vandnps`

```
        vaddps  xmm4,xmm4,xmm5
        vandnps xmm6,xmm0,XMMWORD PTR [rdx]
        vaddps  xmm4,xmm4,xmm6
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vcmpeqss`

```
        vxorps  xmm1,xmm1,xmm1
        vcmpeqss xmm0,xmm1,xmm0
        vshufps xmm0,xmm0,xmm0,0
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vextractf128`

```
        vaddps  ymm4,ymm4,ymm2
        vextractf128 xmm5,ymm4,1
        vaddps  xmm4,xmm4,xmm5
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vhaddps`

```
.LOutput1x1Block:
        vhaddps ymm2,ymm2,ymm2              # reduce row accumulators
        vhaddps ymm2,ymm2,ymm2
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vinsertf128`

```
        vpcmpgtd xmm7,xmm7,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip]
        vinsertf128 ymm7,ymm7,xmm6,1

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vmaskmovps`

```
        lea     rbx,[rsi+r9*2]              # compute matrix B plus 2 rows
        vmaskmovps ymm1,ymm7,YMMWORD PTR [rdi]
        vmaskmovps ymm6,ymm7...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vmovd`

```
        and     eax,7
        vmovd   xmm7,eax
        vshufps xmm7,xmm7,xmm7,0
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vmovhlps`

```
        vaddps  xmm2,xmm2,xmm4
        vmovhlps xmm4,xmm2,xmm2
        vaddps  xmm2,xmm2,xmm4
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vmovsd`

```
        vaddps  xmm2,xmm2,xmm4
        vmovsd  xmm3,QWORD PTR [rdx]
        vandnps xmm3,xmm0,xmm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vmovss`

```
        vaddss  xmm2,xmm2,xmm4
        vmovss  xmm3,DWORD PTR [rdx]
        vandnps xmm3,xmm0,xmm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vmovups`

```
        lea     rbx,[rsi+r9*2]              # compute matrix B plus 2 rows
        vmovups ymm1,YMMWORD PTR [rdi]
        vmulps  ymm6,ymm1,YMMWORD PT...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vmulps`

```
        vmovups ymm1,YMMWORD PTR [rdi]
        vmulps  ymm6,ymm1,YMMWORD PTR [rsi]
        vaddps  ymm2,ymm2,ymm6
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vpcmpgtd`

```
        vshufps xmm7,xmm7,xmm7,0
        vpcmpgtd xmm6,xmm7,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip+16]
        vpcmpgtd xmm7,xmm7,XMMWORD PTR C...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vshufps`

```
        vcmpeqss xmm0,xmm1,xmm0
        vshufps xmm0,xmm0,xmm0,0

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vunpckhpd`

```
        vunpcklpd ymm4,ymm6,ymm2
        vunpckhpd ymm5,ymm6,ymm2
        vaddps  ymm4,ymm4,ymm5
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vunpckhps`

```
        vunpcklps ymm6,ymm2,ymm3            # transpose row accumulators
        vunpckhps ymm1,ymm2,ymm3
        vunpcklps ymm2,ymm4,ymm5
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vunpcklpd`

```
        vunpckhps ymm3,ymm4,ymm5
        vunpcklpd ymm4,ymm6,ymm2
        vunpckhpd ymm5,ymm6,ymm2
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vunpcklps`

```
.LOutput4x1Block:
        vunpcklps ymm6,ymm2,ymm3            # transpose row accumulators
        vunpckhps ymm1,ymm2,ymm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vxorps`

```

        vxorps  xmm1,xmm1,xmm1
        vcmpeqss xmm0,xmm1,xmm0
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `vzeroupper`

```
.LExitKernel:
        vzeroupper
        pop     rbx
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## X

### `XMMWORD`

```
        vshufps xmm7,xmm7,xmm7,0
        vpcmpgtd xmm6,xmm7,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip+16]
        vpcmpgtd xmm7,xmm7,XMMWORD PTR C...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `xmm0`

```

    Beta (xmm0) - Supplies the scalar beta multiplier (see SGEMM definition).

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `xmm1`

```

        vxorps  xmm1,xmm1,xmm1
        vcmpeqss xmm0,xmm1,xmm0
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `xmm2`

```
.LProcessRowLoop4:
        vxorps  xmm2,xmm2,xmm2              # clear row accumulators
        vxorps  xmm3,xmm3,xmm3
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `xmm3`

```
        vxorps  xmm2,xmm2,xmm2              # clear row accumulators
        vxorps  xmm3,xmm3,xmm3
        vxorps  xmm4,xmm4,xmm4
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `xmm4`

```
        vxorps  xmm3,xmm3,xmm3
        vxorps  xmm4,xmm4,xmm4
        vxorps  xmm5,xmm5,xmm5
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `xmm5`

```
        vxorps  xmm4,xmm4,xmm4
        vxorps  xmm5,xmm5,xmm5
        mov     rdi,r10                     # reload matrix A
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `xmm6`

```
        vshufps xmm7,xmm7,xmm7,0
        vpcmpgtd xmm6,xmm7,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip+16]
        vpcmpgtd xmm7,xmm7,XMMWORD PTR C...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `xmm7`

```
        and     eax,7
        vmovd   xmm7,eax
        vshufps xmm7,xmm7,xmm7,0
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## Y

### `YMMWORD`

```
        lea     rbx,[rsi+r9*2]              # compute matrix B plus 2 rows
        vmovups ymm1,YMMWORD PTR [rdi]
        vmulps  ymm6,ymm1,YMMWORD PT...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ymm1`

```
        lea     rbx,[rsi+r9*2]              # compute matrix B plus 2 rows
        vmovups ymm1,YMMWORD PTR [rdi]
        vmulps  ymm6,ymm1,YMMWORD PT...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ymm2`

```
        vmulps  ymm6,ymm1,YMMWORD PTR [rsi]
        vaddps  ymm2,ymm2,ymm6
        vmulps  ymm6,ymm1,YMMWORD PTR [rsi+r9]
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ymm3`

```
        vmulps  ymm6,ymm1,YMMWORD PTR [rsi+r9]
        vaddps  ymm3,ymm3,ymm6
        vmulps  ymm6,ymm1,YMMWORD PTR [rbx]
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ymm4`

```
        vmulps  ymm6,ymm1,YMMWORD PTR [rbx]
        vaddps  ymm4,ymm4,ymm6
        vmulps  ymm6,ymm1,YMMWORD PTR [rbx+r9]
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ymm5`

```
        vmulps  ymm6,ymm1,YMMWORD PTR [rbx+r9]
        vaddps  ymm5,ymm5,ymm6
        add     rdi,8*4                     # advance matrix A by 8 colu...
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ymm6`

```
        vmovups ymm1,YMMWORD PTR [rdi]
        vmulps  ymm6,ymm1,YMMWORD PTR [rsi]
        vaddps  ymm2,ymm2,ymm6
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)

### `ymm7`

```
        vpcmpgtd xmm7,xmm7,XMMWORD PTR C_UNDERSCORE(MlasMaskMoveAvx)[rip]
        vinsertf128 ymm7,ymm7,xmm6,1

```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


## Z

### `zeroing`

```
//
// Compute the results mask for zeroing or accumulate mode.
//
```

[↑ Back to docs](SgemmKernelM1TransposeBAvx_S_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
