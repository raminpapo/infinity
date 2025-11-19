# Keywords Index: QuantizePower.cpp

**Source:** `third_party/mlas/lib/power/QuantizePower.cpp`
**Total Keywords:** 135

---


## A

### `Arguments`

```

Arguments:

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `all`

```
// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with all...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `altivec`

```
#include "mlasi.h"
#include <altivec.h>

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `auto`

```

    auto ScaleVector = vec_splats(Scale);
    auto MinimumValueVector = vec_splats(float(MinimumValue));
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## B

### `bit`

```

    Output - Supplies the output buffer. Contains packed 4-bit elements.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `bool`

```

template<bool Signed>
void
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `buffer`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `build`

```
// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with all...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## C

### `CharVector`

```
        if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
            auto CharVector = vec_pack(ShortVector0...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Contains`

```

    Output - Supplies the output buffer. Contains packed 4-bit elements.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `casting`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `commands`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `compiler`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `const`

```
MlasQuantizeLinearKernel(
    const float* Input,
    OutputType* Output,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `constexpr`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## D

### `Description`

```

Routine Description:

```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## E

### `elements`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `else`

```
            vec_xst(CharVector, 0, (int8_t *)Output);
        } else {
            static_assert(std::is_same_v<OutputType, uint16_t> || std::is_same_...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## F

### `FloatValue`

```

        float FloatValue = std::nearbyintf(Input[n] / Scale) + float(ZeroPoint);
        FloatValue = std::max(FloatValue, float(MinimumValue));
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `FloatVector0`

```
    while (N >= 16) {
        auto FloatVector0 = vec_xl(0, Input);
        auto FloatVector1 = vec_xl(0, Input + 4);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `FloatVector1`

```
        auto FloatVector0 = vec_xl(0, Input);
        auto FloatVector1 = vec_xl(0, Input + 4);
        auto FloatVector2 = vec_xl(0, Input + 8);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `FloatVector2`

```
        auto FloatVector1 = vec_xl(0, Input + 4);
        auto FloatVector2 = vec_xl(0, Input + 8);
        auto FloatVector3 = vec_xl(0, Input + 12);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `FloatVector3`

```
        auto FloatVector2 = vec_xl(0, Input + 8);
        auto FloatVector3 = vec_xl(0, Input + 12);

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `false`

```
{
    MlasQuantizeLinearInt4Kernel<false>(Input, Output, N, Scale, ZeroPoint);
}
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `float`

```
MlasQuantizeLinearKernel(
    const float* Input,
    OutputType* Output,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `for`

```

    for (size_t n = 0; n < N; n++) {

```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## H

### `Holds`

```

    // Holds 16 quantized 8-bit values that will be packed into the output as packed 4-bit values.
    UnpackedType TmpOutput[16] = {};
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## I

### `Input`

```
MlasQuantizeLinearKernel(
    const float* Input,
    OutputType* Output,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Int4Traits`

```
{
    constexpr int32_t MinimumValue = Int4Traits<Signed>::Min;
    constexpr int32_t MaximumValue = Int4Traits<Signed>::Max;
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `IntValue`

```
        FloatValue = std::min(FloatValue, static_cast<float>(MaximumValue));
        UnpackedType IntValue = static_cast<UnpackedType>(FloatValue);

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `IntegerVector0`

```

        auto IntegerVector0 = vec_signed(FloatVector0);
        auto IntegerVector1 = vec_signed(FloatVector1);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `IntegerVector1`

```
        auto IntegerVector0 = vec_signed(FloatVector0);
        auto IntegerVector1 = vec_signed(FloatVector1);
        auto IntegerVector2 = vec_sign...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `IntegerVector2`

```
        auto IntegerVector1 = vec_signed(FloatVector1);
        auto IntegerVector2 = vec_signed(FloatVector2);
        auto IntegerVector3 = vec_sign...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `IntegerVector3`

```
        auto IntegerVector2 = vec_signed(FloatVector2);
        auto IntegerVector3 = vec_signed(FloatVector3);

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `include`

```
#include <type_traits>
#include "mlasi.h"
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `input`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `int16_t`

```
        } else {
            static_assert(std::is_same_v<OutputType, uint16_t> || std::is_same_v<OutputType, int16_t>);
            vec_xst(ShortVect...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `int32_t`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `int4`

```

    This routine quantizes the input buffer as int4 using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `int8_t`

```

        if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
            auto CharVector = vec_pack(ShortVector...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `into`

```

    // Holds 16 quantized 8-bit values that will be packed into the output as packed 4-bit values.
    UnpackedType TmpOutput[16] = {};
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `is_same_v`

```

        if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
            auto CharVector = vec_pack(ShortVector...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## L

### `lowest`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## M

### `MLASCALL`

```
void
MLASCALL
MlasQuantizeLinearKernel(
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Max`

```
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MaximumValue`

```
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MaximumValueVector`

```
    auto MinimumValueVector = vec_splats(float(MinimumValue));
    auto MaximumValueVector = vec_splats(float(MaximumValue));
    auto ZeroPointVector...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Min`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MinimumValue`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MinimumValueVector`

```
    auto ScaleVector = vec_splats(Scale);
    auto MinimumValueVector = vec_splats(float(MinimumValue));
    auto MaximumValueVector = vec_splats(floa...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasPackInt4Elements`

```

        MlasPackInt4Elements(Output++, TmpOutput[0], TmpOutput[1]);
        MlasPackInt4Elements(Output++, TmpOutput[2], TmpOutput[3]);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasQuantizeLinearInt4Kernel`

```
MLASCALL
MlasQuantizeLinearInt4Kernel(
    const float* Input,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasQuantizeLinearKernel`

```
MLASCALL
MlasQuantizeLinearKernel(
    const float* Input,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasQuantizeLinearS16Kernel`

```
MLASCALL
MlasQuantizeLinearS16Kernel(
    const float* Input,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasQuantizeLinearS4Kernel`

```
MLASCALL
MlasQuantizeLinearS4Kernel(
    const float* Input,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasQuantizeLinearS8Kernel`

```
MLASCALL
MlasQuantizeLinearS8Kernel(
    const float* Input,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasQuantizeLinearU16Kernel`

```
MLASCALL
MlasQuantizeLinearU16Kernel(
    const float* Input,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasQuantizeLinearU4Kernel`

```
MLASCALL
MlasQuantizeLinearU4Kernel(
    const float* Input,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasQuantizeLinearU8Kernel`

```
MLASCALL
MlasQuantizeLinearU8Kernel(
    const float* Input,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `MlasSetInt4Element`

```

        MlasSetInt4Element<UnpackedType>(Output, n, IntValue);
    }
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `max`

```
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `min`

```

        FloatVector0 = vec_min(FloatVector0, MaximumValueVector);
        FloatVector1 = vec_min(FloatVector1, MaximumValueVector);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `mlasi`

```
#include <type_traits>
#include "mlasi.h"
#include <altivec.h>
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## N

### `NOTE`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `None`

```

    None.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `nearbyintf`

```

        float FloatValue = std::nearbyintf(Input[n] / Scale) + float(ZeroPoint);
        FloatValue = std::max(FloatValue, float(MinimumValue));
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `need`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `not`

```
// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with all...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `number`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `numeric_limits`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## O

### `ONNX`

```
// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with all...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Output`

```

template<typename OutputType>
void
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `OutputType`

```

template<typename OutputType>
void
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `output`

```

    Output - Supplies the output buffer.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## P

### `packed`

```

    Output - Supplies the output buffer. Contains packed 4-bit elements.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `parameters`

```
    This routine quantizes the input buffer using the supplied quantization
    parameters.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `pipelines`

```
// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with all...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `point`

```

    ZeroPoint - Supplies the quantization zero point value.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `process`

```

    N - Supplies the number of elements to process.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## Q

### `quantization`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `quantized`

```

    // Holds 16 quantized 8-bit values that will be packed into the output as packed 4-bit values.
    UnpackedType TmpOutput[16] = {};
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `quantizes`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## R

### `Return`

```

Return Value:

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Routine`

```

Routine Description:

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Runtime`

```
// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with all...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `routine`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## S

### `Scale`

```
    size_t N,
    float Scale,
    OutputType ZeroPoint
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `ScaleVector`

```

    auto ScaleVector = vec_splats(Scale);
    auto MinimumValueVector = vec_splats(float(MinimumValue));
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `ShortVector0`

```

        auto ShortVector0 = vec_pack(IntegerVector0, IntegerVector1);
        auto ShortVector1 = vec_pack(IntegerVector2, IntegerVector3);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `ShortVector1`

```
        auto ShortVector0 = vec_pack(IntegerVector0, IntegerVector1);
        auto ShortVector1 = vec_pack(IntegerVector2, IntegerVector3);

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Signed`

```

template<bool Signed>
void
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Supplies`

```

    Input - Supplies the input buffer.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `scale`

```

    Scale - Supplies the quantization scale.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `size_t`

```
    OutputType* Output,
    size_t N,
    float Scale,
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `static_assert`

```
        } else {
            static_assert(std::is_same_v<OutputType, uint16_t> || std::is_same_v<OutputType, int16_t>);
            vec_xst(ShortVect...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `static_cast`

```

        float FloatValue = std::nearbyintf(Input[n] / Scale) + static_cast<float>(ZeroPoint);
        FloatValue = std::max(FloatValue, static_cast<f...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `std`

```
{
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::lowest();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `style`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `supplied`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `support`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## T

### `This`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `TmpOutput`

```
    // Holds 16 quantized 8-bit values that will be packed into the output as packed 4-bit values.
    UnpackedType TmpOutput[16] = {};

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `template`

```

template<typename OutputType>
void
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `that`

```

    // Holds 16 quantized 8-bit values that will be packed into the output as packed 4-bit values.
    UnpackedType TmpOutput[16] = {};
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `the`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `true`

```
{
    MlasQuantizeLinearInt4Kernel<true>(Input, Output, N, Scale, ZeroPoint);
}
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `type_traits`

```
#include <type_traits>
#include "mlasi.h"
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `typename`

```

template<typename OutputType>
void
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## U

### `UnpackedType`

```
    constexpr int32_t MaximumValue = Int4Traits<Signed>::Max;
    using UnpackedType = typename Int4Traits<Signed>::UnpackedType;

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `uint16_t`

```
        } else {
            static_assert(std::is_same_v<OutputType, uint16_t> || std::is_same_v<OutputType, int16_t>);
            vec_xst(ShortVect...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `uint8_t`

```

        if constexpr (std::is_same_v<OutputType, uint8_t> || std::is_same_v<OutputType, int8_t>) {
            auto CharVector = vec_pack(ShortVector...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `using`

```

    This routine quantizes the input buffer using the supplied quantization
    parameters.
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## V

### `Value`

```

Return Value:

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `Vector`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `value`

```

    ZeroPoint - Supplies the quantization zero point value.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `values`

```

    // Holds 16 quantized 8-bit values that will be packed into the output as packed 4-bit values.
    UnpackedType TmpOutput[16] = {};
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `various`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_add`

```

        FloatVector0 = vec_add(FloatVector0, ZeroPointVector);
        FloatVector1 = vec_add(FloatVector1, ZeroPointVector);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_div`

```

        FloatVector0 = vec_div(FloatVector0, ScaleVector);
        FloatVector1 = vec_div(FloatVector1, ScaleVector);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_max`

```

        FloatVector0 = vec_max(FloatVector0, MinimumValueVector);
        FloatVector1 = vec_max(FloatVector1, MinimumValueVector);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_min`

```

        FloatVector0 = vec_min(FloatVector0, MaximumValueVector);
        FloatVector1 = vec_min(FloatVector1, MaximumValueVector);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_pack`

```

        auto ShortVector0 = vec_pack(IntegerVector0, IntegerVector1);
        auto ShortVector1 = vec_pack(IntegerVector2, IntegerVector3);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_round`

```

        FloatVector0 = vec_round(FloatVector0);
        FloatVector1 = vec_round(FloatVector1);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_signed`

```

        auto IntegerVector0 = vec_signed(FloatVector0);
        auto IntegerVector1 = vec_signed(FloatVector1);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_splats`

```

    auto ScaleVector = vec_splats(Scale);
    auto MinimumValueVector = vec_splats(float(MinimumValue));
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_xl`

```
    while (N >= 16) {
        auto FloatVector0 = vec_xl(0, Input);
        auto FloatVector1 = vec_xl(0, Input + 4);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `vec_xst`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `versions`

```

// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with al...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `void`

```
template<typename OutputType>
void
MLASCALL
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## W

### `while`

```

    while (N >= 16) {
        auto FloatVector0 = vec_xl(0, Input);
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `will`

```

    // Holds 16 quantized 8-bit values that will be packed into the output as packed 4-bit values.
    UnpackedType TmpOutput[16] = {};
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `with`

```
// NOTE: Vector commands (e.g., vec_xst) need C-style casting to support various compiler versions.
// ONNX Runtime CI pipelines do not build with all...
```

[↑ Back to docs](QuantizePower_cpp_docs.md)


## Z

### `ZeroPoint`

```
    float Scale,
    OutputType ZeroPoint
    )
```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `ZeroPointVector`

```
    auto MaximumValueVector = vec_splats(float(MaximumValue));
    auto ZeroPointVector = vec_splats(float(ZeroPoint));

```

[↑ Back to docs](QuantizePower_cpp_docs.md)

### `zero`

```

    ZeroPoint - Supplies the quantization zero point value.

```

[↑ Back to docs](QuantizePower_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
