# Keywords Index: q4common.h

**Source:** `third_party/mlas/lib/q4common.h`
**Total Keywords:** 111

---


## A

### `Abstract`

```

Abstract:

```

[↑ Back to docs](q4common_h_docs.md)

### `All`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4common_h_docs.md)

### `algorithm`

```
#include <math.h>
#include <algorithm>

```

[↑ Back to docs](q4common_h_docs.md)

### `and`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)


## B

### `BlkLen`

```
/**
 * @brief Every block quantization type, its block size (BlkLen)
 *        Must be multiple of 32!
```

[↑ Back to docs](q4common_h_docs.md)

### `BlkPtr`

```
float&
MlasQ4BlkScale(uint8_t* BlkPtr)
{
```

[↑ Back to docs](q4common_h_docs.md)

### `BlobSize`

```
    static constexpr size_t BlkLen = MLAS_QUANT4_BLK_UNIT;
    static constexpr size_t BlobSize = BlkLen / 2 + sizeof(float);
};
```

[↑ Back to docs](q4common_h_docs.md)

### `Block`

```
 *
 * Block size 32, use 32 fp32 numbers to find quantization parameter:
 * scale (fp 32) and no zero point, then quantize the numbers
```

[↑ Back to docs](q4common_h_docs.md)

### `blob`

```
    point values, calculates their quantization parameters, and saves
    the parameters and the quantized data in a blob.
--*/
```

[↑ Back to docs](q4common_h_docs.md)

### `block`

```

    Define int4 block quantization types.

```

[↑ Back to docs](q4common_h_docs.md)

### `brief`

```
/**
 * @brief Every block quantization type, its block size (BlkLen)
 *        Must be multiple of 32!
```

[↑ Back to docs](q4common_h_docs.md)

### `bytes`

```
 * scale (fp 32) and no zero point, then quantize the numbers
 * into int4. The resulting blob takes 16 + 4 = 20 bytes.
 */
```

[↑ Back to docs](q4common_h_docs.md)


## C

### `Copyright`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4common_h_docs.md)

### `Corporation`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4common_h_docs.md)

### `calculates`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)

### `compress`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4common_h_docs.md)

### `consider`

```
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `const`

```
float
MlasQ4BlkScale(const uint8_t* BlkPtr)
{
```

[↑ Back to docs](q4common_h_docs.md)

### `constexpr`

```
 */
constexpr size_t MLAS_QUANT4_BLK_UNIT = 32;

```

[↑ Back to docs](q4common_h_docs.md)


## D

### `Define`

```

    Define int4 block quantization types.

```

[↑ Back to docs](q4common_h_docs.md)

### `data`

```
    point values, calculates their quantization parameters, and saves
    the parameters and the quantized data in a blob.
--*/
```

[↑ Back to docs](q4common_h_docs.md)


## E

### `Every`

```
/**
 * @brief Every block quantization type, its block size (BlkLen)
 *        Must be multiple of 32!
```

[↑ Back to docs](q4common_h_docs.md)


## F

### `Functions`

```
//
// Functions for locating data from a quantized blob
//
```

[↑ Back to docs](q4common_h_docs.md)

### `far`

```
 * 
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
```

[↑ Back to docs](q4common_h_docs.md)

### `find`

```
 *
 * Block size 32, use 32 fp32 numbers to find quantization parameter:
 * scale (fp 32) and no zero point, then quantize the numbers
```

[↑ Back to docs](q4common_h_docs.md)

### `float`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4common_h_docs.md)

### `floating`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4common_h_docs.md)

### `for`

```
//
// Functions for locating data from a quantized blob
//
```

[↑ Back to docs](q4common_h_docs.md)

### `fp32`

```
 *
 * Block size 32, use 32 fp32 numbers to find quantization parameter:
 * scale (fp 32) and no zero point, then quantize the numbers
```

[↑ Back to docs](q4common_h_docs.md)

### `from`

```
//
// Functions for locating data from a quantized blob
//
```

[↑ Back to docs](q4common_h_docs.md)


## I

### `Int4`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4common_h_docs.md)

### `include`

```

#include "mlas_q4.h"
#include "mlasi.h"
```

[↑ Back to docs](q4common_h_docs.md)

### `includes`

```
 * 
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
```

[↑ Back to docs](q4common_h_docs.md)

### `inline`

```
template<>
inline uint8_t&
MlasQ4BlkZeroPoint<MLAS_Q4TYPE_BLK1>(uint8_t* BlkPtr)
```

[↑ Back to docs](q4common_h_docs.md)

### `int4`

```

    Define int4 block quantization types.

```

[↑ Back to docs](q4common_h_docs.md)

### `int8`

```
float&
MlasQ4BlkScale(uint8_t* BlkPtr)
{
```

[↑ Back to docs](q4common_h_docs.md)

### `into`

```
 * scale (fp 32) and no zero point, then quantize the numbers
 * into int4. The resulting blob takes 16 + 4 = 20 bytes.
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `its`

```
/**
 * @brief Every block quantization type, its block size (BlkLen)
 *        Must be multiple of 32!
```

[↑ Back to docs](q4common_h_docs.md)


## L

### `License`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4common_h_docs.md)

### `Licensed`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4common_h_docs.md)

### `language`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4common_h_docs.md)

### `large`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4common_h_docs.md)

### `locating`

```
//
// Functions for locating data from a quantized blob
//
```

[↑ Back to docs](q4common_h_docs.md)


## M

### `MIT`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4common_h_docs.md)

### `MLAS_FORCEINLINE`

```
template<typename T> 
MLAS_FORCEINLINE
float&
```

[↑ Back to docs](q4common_h_docs.md)

### `MLAS_Q4TYPE_BLK0`

```
 */
struct MLAS_Q4TYPE_BLK0 {
    static constexpr size_t BlkLen = MLAS_QUANT4_BLK_UNIT;
```

[↑ Back to docs](q4common_h_docs.md)

### `MLAS_Q4TYPE_BLK1`

```
 */
struct MLAS_Q4TYPE_BLK1 {
    static constexpr size_t BlkLen = MLAS_QUANT4_BLK_UNIT;
```

[↑ Back to docs](q4common_h_docs.md)

### `MLAS_Q4TYPE_BLK2`

```
 */
struct MLAS_Q4TYPE_BLK2 {
    static constexpr size_t BlkLen = MLAS_QUANT4_BLK_UNIT * 2;
```

[↑ Back to docs](q4common_h_docs.md)

### `MLAS_Q4TYPE_BLK4`

```
 */
struct MLAS_Q4TYPE_BLK4 {
    static constexpr size_t BlkLen = MLAS_QUANT4_BLK_UNIT * 4;
```

[↑ Back to docs](q4common_h_docs.md)

### `MLAS_QUANT4_BLK_UNIT`

```
 */
constexpr size_t MLAS_QUANT4_BLK_UNIT = 32;

```

[↑ Back to docs](q4common_h_docs.md)

### `Maybe`

```
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `Microsoft`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4common_h_docs.md)

### `MlasQ4BlkData`

```
uint8_t*
MlasQ4BlkData(uint8_t* BlkPtr)
{
```

[↑ Back to docs](q4common_h_docs.md)

### `MlasQ4BlkScale`

```
float&
MlasQ4BlkScale(uint8_t* BlkPtr)
{
```

[↑ Back to docs](q4common_h_docs.md)

### `MlasQ4BlkZeroPoint`

```
uint8_t&
MlasQ4BlkZeroPoint(uint8_t* BlkPtr);

```

[↑ Back to docs](q4common_h_docs.md)

### `Module`

```

Module Name:

```

[↑ Back to docs](q4common_h_docs.md)

### `Must`

```
 * @brief Every block quantization type, its block size (BlkLen)
 *        Must be multiple of 32!
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `math`

```

#include <math.h>
#include <algorithm>
```

[↑ Back to docs](q4common_h_docs.md)

### `mlas_q4`

```

#include "mlas_q4.h"
#include "mlasi.h"
```

[↑ Back to docs](q4common_h_docs.md)

### `mlasi`

```
#include "mlas_q4.h"
#include "mlasi.h"

```

[↑ Back to docs](q4common_h_docs.md)

### `models`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4common_h_docs.md)

### `multiple`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4common_h_docs.md)

### `must`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4common_h_docs.md)


## N

### `Name`

```

Module Name:

```

[↑ Back to docs](q4common_h_docs.md)

### `number`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4common_h_docs.md)

### `numbers`

```
 *
 * Block size 32, use 32 fp32 numbers to find quantization parameter:
 * scale (fp 32) and no zero point, then quantize the numbers
```

[↑ Back to docs](q4common_h_docs.md)


## O

### `only`

```
 * 
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
```

[↑ Back to docs](q4common_h_docs.md)


## P

### `parameter`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)

### `parameters`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)

### `point`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)


## Q

### `q4common`

```

    q4common.h

```

[↑ Back to docs](q4common_h_docs.md)

### `quant`

```

    Define int4 block quantization types.

```

[↑ Back to docs](q4common_h_docs.md)

### `quantization`

```

    Define int4 block quantization types.

```

[↑ Back to docs](q4common_h_docs.md)

### `quantize`

```
    point values, calculates their quantization parameters, and saves
    the parameters and the quantized data in a blob.
--*/
```

[↑ Back to docs](q4common_h_docs.md)

### `quantized`

```
    point values, calculates their quantization parameters, and saves
    the parameters and the quantized data in a blob.
--*/
```

[↑ Back to docs](q4common_h_docs.md)


## R

### `Representing`

```
/**
 * @brief Representing int4 quantize type, block quant type 0:
 *
```

[↑ Back to docs](q4common_h_docs.md)

### `reinterpret_cast`

```
{
    return *reinterpret_cast<float*>(BlkPtr);
}
```

[↑ Back to docs](q4common_h_docs.md)

### `reserved`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4common_h_docs.md)

### `resulting`

```
 * scale (fp 32) and no zero point, then quantize the numbers
 * into int4. The resulting blob takes 16 + 4 = 20 bytes.
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `return`

```
{
    return *reinterpret_cast<float*>(BlkPtr);
}
```

[↑ Back to docs](q4common_h_docs.md)

### `rights`

```

Copyright (c) Microsoft Corporation. All rights reserved.

```

[↑ Back to docs](q4common_h_docs.md)


## S

### `saves`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)

### `scale`

```
 * Block size 32, use 32 fp32 numbers to find quantization parameter:
 * scale (fp 32) and no zero point, then quantize the numbers
 * into int4. The ...
```

[↑ Back to docs](q4common_h_docs.md)

### `seperatedly`

```
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `should`

```
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `size`

```
{
    return BlkPtr + sizeof(float);
}
```

[↑ Back to docs](q4common_h_docs.md)

### `size_t`

```
 */
constexpr size_t MLAS_QUANT4_BLK_UNIT = 32;

```

[↑ Back to docs](q4common_h_docs.md)

### `sizeof`

```
{
    return BlkPtr + sizeof(float);
}
```

[↑ Back to docs](q4common_h_docs.md)

### `static`

```
struct MLAS_Q4TYPE_BLK0 {
    static constexpr size_t BlkLen = MLAS_QUANT4_BLK_UNIT;
    static constexpr size_t BlobSize = BlkLen / 2 + sizeof(float)...
```

[↑ Back to docs](q4common_h_docs.md)

### `store`

```
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `struct`

```
 */
struct MLAS_Q4TYPE_BLK0 {
    static constexpr size_t BlkLen = MLAS_QUANT4_BLK_UNIT;
```

[↑ Back to docs](q4common_h_docs.md)


## T

### `The`

```
 * scale (fp 32) and no zero point, then quantize the numbers
 * into int4. The resulting blob takes 16 + 4 = 20 bytes.
 */
```

[↑ Back to docs](q4common_h_docs.md)

### `takes`

```
    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
  ...
```

[↑ Back to docs](q4common_h_docs.md)

### `template`

```
//
template<typename T> 
MLAS_FORCEINLINE
```

[↑ Back to docs](q4common_h_docs.md)

### `tensors`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4common_h_docs.md)

### `that`

```
 * 
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
```

[↑ Back to docs](q4common_h_docs.md)

### `the`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4common_h_docs.md)

### `their`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)

### `then`

```
 * Block size 32, use 32 fp32 numbers to find quantization parameter:
 * scale (fp 32) and no zero point, then quantize the numbers
 * into int4. The ...
```

[↑ Back to docs](q4common_h_docs.md)

### `this`

```
 * 
 * So far this is the only type that includes a zero-point value.
 * Maybe we should consider store the quantization parameters seperatedly.
```

[↑ Back to docs](q4common_h_docs.md)

### `type`

```

    Define int4 block quantization types.

```

[↑ Back to docs](q4common_h_docs.md)

### `typename`

```
//
template<typename T> 
MLAS_FORCEINLINE
```

[↑ Back to docs](q4common_h_docs.md)

### `types`

```

    Define int4 block quantization types.

```

[↑ Back to docs](q4common_h_docs.md)


## U

### `uint8_t`

```
float&
MlasQ4BlkScale(uint8_t* BlkPtr)
{
```

[↑ Back to docs](q4common_h_docs.md)

### `under`

```

Licensed under the MIT License.

```

[↑ Back to docs](q4common_h_docs.md)

### `use`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4common_h_docs.md)

### `used`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4common_h_docs.md)


## V

### `value`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)

### `values`

```
    language models. It takes a number (must be multiple of 32) of floating
    point values, calculates their quantization parameters, and saves
    ...
```

[↑ Back to docs](q4common_h_docs.md)


## W

### `weight`

```

    Int4 block quantization is used to compress weight tensors of large
    language models. It takes a number (must be multiple of 32) of floating
```

[↑ Back to docs](q4common_h_docs.md)


## Z

### `zero`

```
 * Block size 32, use 32 fp32 numbers to find quantization parameter:
 * scale (fp 32) and no zero point, then quantize the numbers
 * into int4. The ...
```

[↑ Back to docs](q4common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
