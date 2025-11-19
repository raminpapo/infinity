# Keywords Index: QuantizePowerVSX.cpp

**Source:** `third_party/mlas/lib/power/QuantizePowerVSX.cpp`
**Total Keywords:** 73

---


## A

### `altivec`

```
#include "mlasi.h"
#include <altivec.h>

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `auto`

```

    auto ScaleVector = vec_splats(Scale);
    auto MinimumValueVector = vec_splats(float(MinimumValue));
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## B

### `bad`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `but`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## C

### `CharVector`

```
        auto ShortVector1 = vec_pack(IntegerVector2, IntegerVector3);
        auto CharVector = vec_pack(ShortVector0, ShortVector1);
        vec_xst(...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `const`

```
MlasQuantizeLinearVSX(
    const float* Input,
    OutputType* Output,
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `const_cast`

```
    if (N > 0) {
        auto FloatVector = vec_xl_len( const_cast<float*>(Input), 4*N);

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `constexpr`

```

    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::ma...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## F

### `FloatVector`

```
    while (N >= 16) {
        auto FloatVector0 = vec_xl(0, Input);
        auto FloatVector1 = vec_xl(0, Input + 4);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `FloatVector0`

```
    while (N >= 16) {
        auto FloatVector0 = vec_xl(0, Input);
        auto FloatVector1 = vec_xl(0, Input + 4);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `FloatVector1`

```
        auto FloatVector0 = vec_xl(0, Input);
        auto FloatVector1 = vec_xl(0, Input + 4);
        auto FloatVector2 = vec_xl(0, Input + 8);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `FloatVector2`

```
        auto FloatVector1 = vec_xl(0, Input + 4);
        auto FloatVector2 = vec_xl(0, Input + 8);
        auto FloatVector3 = vec_xl(0, Input + 12);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `FloatVector3`

```
        auto FloatVector2 = vec_xl(0, Input + 8);
        auto FloatVector3 = vec_xl(0, Input + 12);

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `float`

```
MlasQuantizeLinearVSX(
    const float* Input,
    OutputType* Output,
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `for`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## G

### `GCC`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## I

### `Input`

```
MlasQuantizeLinearVSX(
    const float* Input,
    OutputType* Output,
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `IntegerVector`

```

        auto IntegerVector0 = vec_signed(FloatVector0);
        auto IntegerVector1 = vec_signed(FloatVector1);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `IntegerVector0`

```

        auto IntegerVector0 = vec_signed(FloatVector0);
        auto IntegerVector1 = vec_signed(FloatVector1);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `IntegerVector1`

```
        auto IntegerVector0 = vec_signed(FloatVector0);
        auto IntegerVector1 = vec_signed(FloatVector1);
        auto IntegerVector2 = vec_sign...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `IntegerVector2`

```
        auto IntegerVector1 = vec_signed(FloatVector1);
        auto IntegerVector2 = vec_signed(FloatVector2);
        auto IntegerVector3 = vec_sign...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `IntegerVector3`

```
        auto IntegerVector2 = vec_signed(FloatVector2);
        auto IntegerVector3 = vec_signed(FloatVector3);

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `include`

```
#include "mlasi.h"
#include <altivec.h>
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `int16_t`

```
        auto ShortVector = vec_pack(IntegerVector, vec_splats((int32_t) 0));
        auto CharVector = vec_pack(ShortVector, vec_splats((int16_t) 0));...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `int32_t`

```

    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::ma...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `int8_t`

```
        auto CharVector = vec_pack(ShortVector0, ShortVector1);
        vec_xst(CharVector, 0, (int8_t *) Output);

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## M

### `MLASCALL`

```
void
MLASCALL
MlasQuantizeLinearVSX(
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `MLAS_UNREFERENCED_PARAMETER`

```
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `MaximumValue`

```
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::max...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `MaximumValueVector`

```
    auto MinimumValueVector = vec_splats(float(MinimumValue));
    auto MaximumValueVector = vec_splats(float(MaximumValue));
    auto ZeroPointVector...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `MinimumValue`

```

    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::ma...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `MinimumValueVector`

```
    auto ScaleVector = vec_splats(Scale);
    auto MinimumValueVector = vec_splats(float(MinimumValue));
    auto MaximumValueVector = vec_splats(floa...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `MlasQuantizeLinearS8KernelVSX`

```
MLASCALL
MlasQuantizeLinearS8KernelVSX(
    const float* Input,
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `MlasQuantizeLinearU8KernelVSX`

```
MLASCALL
MlasQuantizeLinearU8KernelVSX(
    const float* Input,
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `MlasQuantizeLinearVSX`

```
MLASCALL
MlasQuantizeLinearVSX(
    const float* Input,
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `max`

```
    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::max...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `min`

```

    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::ma...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `mlasi`

```
#include "mlasi.h"
#include <altivec.h>
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## N

### `not`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `numeric_limits`

```

    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::ma...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## O

### `Output`

```

template <typename OutputType>
void
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `OutputType`

```

template <typename OutputType>
void
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## S

### `Scale`

```
    size_t N,
    float Scale,
    OutputType ZeroPoint
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `ScaleVector`

```

    auto ScaleVector = vec_splats(Scale);
    auto MinimumValueVector = vec_splats(float(MinimumValue));
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `ShortVector`

```

        auto ShortVector0 = vec_pack(IntegerVector0, IntegerVector1);
        auto ShortVector1 = vec_pack(IntegerVector2, IntegerVector3);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `ShortVector0`

```

        auto ShortVector0 = vec_pack(IntegerVector0, IntegerVector1);
        auto ShortVector1 = vec_pack(IntegerVector2, IntegerVector3);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `ShortVector1`

```
        auto ShortVector0 = vec_pack(IntegerVector0, IntegerVector1);
        auto ShortVector1 = vec_pack(IntegerVector2, IntegerVector3);
        au...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `set`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `size_t`

```
    OutputType* Output,
    size_t N,
    float Scale,
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `std`

```

    constexpr int32_t MinimumValue = std::numeric_limits<OutputType>::min();
    constexpr int32_t MaximumValue = std::numeric_limits<OutputType>::ma...
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## T

### `template`

```

template <typename OutputType>
void
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `that`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `typename`

```

template <typename OutputType>
void
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## U

### `uint8_t`

```
    const float* Input,
    uint8_t* Output,
    size_t N,
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `used`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## V

### `vec_add`

```

        FloatVector0 = vec_add(FloatVector0, ZeroPointVector);
        FloatVector1 = vec_add(FloatVector1, ZeroPointVector);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_div`

```

        FloatVector0 = vec_div(FloatVector0, ScaleVector);
        FloatVector1 = vec_div(FloatVector1, ScaleVector);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_max`

```

        FloatVector0 = vec_max(FloatVector0, MinimumValueVector);
        FloatVector1 = vec_max(FloatVector1, MinimumValueVector);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_min`

```

        FloatVector0 = vec_min(FloatVector0, MaximumValueVector);
        FloatVector1 = vec_min(FloatVector1, MaximumValueVector);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_pack`

```

        auto ShortVector0 = vec_pack(IntegerVector0, IntegerVector1);
        auto ShortVector1 = vec_pack(IntegerVector2, IntegerVector3);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_round`

```

        FloatVector0 = vec_round(FloatVector0);
        FloatVector1 = vec_round(FloatVector1);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_signed`

```

        auto IntegerVector0 = vec_signed(FloatVector0);
        auto IntegerVector1 = vec_signed(FloatVector1);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_splats`

```

    auto ScaleVector = vec_splats(Scale);
    auto MinimumValueVector = vec_splats(float(MinimumValue));
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_xl`

```
    while (N >= 16) {
        auto FloatVector0 = vec_xl(0, Input);
        auto FloatVector1 = vec_xl(0, Input + 4);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_xl_len`

```
    if (N > 0) {
        auto FloatVector = vec_xl_len( const_cast<float*>(Input), 4*N);

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_xst`

```
        auto CharVector = vec_pack(ShortVector0, ShortVector1);
        vec_xst(CharVector, 0, (int8_t *) Output);

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `vec_xst_len`

```
        auto CharVector = vec_pack(ShortVector, vec_splats((int16_t) 0));
        vec_xst_len(CharVector, (int8_t *) Output, N);

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `void`

```
template <typename OutputType>
void
MLASCALL
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## W

### `Workaround`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `warning`

```
{
    // Workaround for bad GCC warning that Scale is set but not used.
    MLAS_UNREFERENCED_PARAMETER(Scale);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `while`

```

    while (N >= 16) {
        auto FloatVector0 = vec_xl(0, Input);
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


## Z

### `ZeroPoint`

```
    float Scale,
    OutputType ZeroPoint
    )
```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)

### `ZeroPointVector`

```
    auto MaximumValueVector = vec_splats(float(MaximumValue));
    auto ZeroPointVector = vec_splats(float(ZeroPoint));

```

[↑ Back to docs](QuantizePowerVSX_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
