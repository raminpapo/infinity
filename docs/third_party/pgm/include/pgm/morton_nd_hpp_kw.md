# Keywords Index: morton_nd.hpp

**Source:** `third_party/pgm/include/pgm/morton_nd.hpp`
**Total Keywords:** 500

---


## A

### `ACTION`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `AND`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `ANY`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `ARISING`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `AUTHORS`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `AVX2`

```

#if defined(__BMI2__) || __AVX2__
#define MORTON_ND_BMI2_ENABLED 1
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Args`

```
     */
    template<typename...Args>
    static inline T Encode(T field1, Args... fields)
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `able`

```
 * @param fields the stride of the 1 bits in the mask.
 * @return the selector mask suitable for use by 'pdep' and 'pext'
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `above`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `accommodate`

```
     * The type selected internally for the LUT's value.
     * Will always accommodate Dimensions * LutBits bits.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `add`

```
 * Signed types could be supported with input masking, but this would
 * add extra overhead.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `additionally`

```
 * encodings of any size. Note that user-provided encoding types must define the standard C++
 * integral operators, and additionally must be able to ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `advantage`

```
//       The defaulted 'LUTBits' values attempt to reduce LUT look-up operations
//       while keeping LUT table sizes relatively small to: take adva...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `against`

```
 * For current use cases (i.e. as LutValue), a value 'Bits' > 64
 * will not be requested (it's guarded against by a static assertion).
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `algorithm`

```
 * This class literal (constexpr class) generates a suitable LUT (based on template parameters)
 * along with an efficient (i.e. no func calls, no bra...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `alias`

```
/**
 * Type alias for 2D encodings that fit in a 32-bit result.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `aliases`

```

// Note: The below type aliases define default configurations for common use-cases,
//       including 2D and 3D encodings that fit in 32 and 64 bit ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `all`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `allows`

```
 *   The LUT lookup width (in bits) must be provided as a template parameter. This is perhaps
 *   the most interesting parameter, since it allows the...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `along`

```
 * This class literal (constexpr class) generates a suitable LUT (based on template parameters)
 * along with an efficient (i.e. no func calls, no bra...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `also`

```
 * This implementation supports up to 128-bit encodings using native integer types, but
 * can be also be used with user-provided encoding types (e.g....
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `altogether`

```
 * For most use-cases (i.e. when the encoding result can fit within a 64-bit unsigned integer),
 * it should be sufficient to omit the encoding type a...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `always`

```
     * The type selected internally for the LUT's value.
     * Will always accommodate Dimensions * LutBits bits.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `and`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `any`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `application`

```
 *   the most interesting parameter, since it allows the generated LUT and algorithm to be tuned
 *   for a particular CPU target and application.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `applications`

```
 *     one that does more (smaller LUT) due to CPU caching. Smaller LUT configurations tend to do
 *     better for applications which call 'Encode' w...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `are`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `args`

```
    template <typename ...Args>
    constexpr T LookupField(T field, std::size_t, Args... args) const
    {
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `arguments`

```
    {
        static_assert(sizeof...(Args) == Dimensions - 1, "'Encode' must be called with exactly 'Dimensions' arguments.");
        return EncodeI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `array`

```

#include <array>
#include <cmath>
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `assertion`

```
 * For current use cases (i.e. as LutValue), a value 'Bits' > 64
 * will not be requested (it's guarded against by a static assertion).
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `associated`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `attempt`

```
//
//       The defaulted 'LUTBits' values attempt to reduce LUT look-up operations
//       while keeping LUT table sizes relatively small to: take a...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `auto`

```
public:
    static constexpr auto FieldBits = std::size_t(std::numeric_limits<T>::digits) / Dimensions;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `automatically`

```
 * it should be sufficient to omit the encoding type altogether (a suitable native unsigned
 * integer type will be selected automatically).
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `available`

```
 *
 *   Note: ChunkCount and LutValue are available as static members for debugging.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `avoid`

```
/**
 * Special case to avoid shifting >= width of uint64_t.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## B

### `BMI`

```
//
//  mortonND_BMI2.h
//  morton-nd
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `BMI2`

```
//
//  mortonND_BMI2.h
//  morton-nd
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `BUT`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `BigInteger`

```
 * consider using 'MortonNDLutEncoder' which can support 128-bit results natively, or even
 * larger results using a custom BigInteger-like class.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `BitInteger`

```
 *
 *   For > 128-bit results, a "BitInteger"-like class should work, but must support standard C++ integral
 *   operators. A std::size_t must also b...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Bits`

```
 *
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `BitsRemaining`

```
 *
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `BuildLut`

```
    template<size_t... i>
    static constexpr auto BuildLut(std::index_sequence<i...>) noexcept {
        return std::array<LutValue, sizeof...(i)>{{...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `BuildSelector`

```
 * Example:
 * BuildSelector<6>(3) => 1001001001001001
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `base`

```
/**
 * A fast portable N-dimensional LUT-based Morton encoder.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `based`

```
/**
 * A fast portable N-dimensional LUT-based Morton encoder.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `becomes`

```
 *
 * If no native type can handle the requested width, this becomes type
 * 'void()', which will fail compilation when substituted later.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `below`

```

// Note: The below type aliases define default configurations for common use-cases,
//       including 2D and 3D encodings that fit in 32 and 64 bit ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `benchmarks`

```
 *
 *   For performance critical applications, run benchmarks.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `better`

```
 *     one that does more (smaller LUT) due to CPU caching. Smaller LUT configurations tend to do
 *     better for applications which call 'Encode' w...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `between`

```
 * This is done by taking the binary representation of 'input' and
 * injecting 'fields' - 1 padding bits between each bit.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `big`

```
 *   which can fit the encoding result will be selected automatically), unless the requested config
 *   would result in an encoding too big to fit in...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `bin`

```
 *
 * This is done by taking the binary representation of 'input' and
 * injecting 'fields' - 1 padding bits between each bit.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `binary`

```
 *
 * This is done by taking the binary representation of 'input' and
 * injecting 'fields' - 1 padding bits between each bit.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `bit`

```
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `bits`

```
 *
 * @tparam BitsRemaining the number of 1-bits to include in the mask.
 * @param fields the stride of the 1 bits in the mask.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `branches`

```
 * This class literal (constexpr class) generates a suitable LUT (based on template parameters)
 * along with an efficient (i.e. no func calls, no bra...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `build`

```
//       while keeping LUT table sizes relatively small to: take advantage of caching,
//       keep programs small, and minimize build times.

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `but`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## C

### `CLAIM`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `CONNECTION`

```
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
// OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEAL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `CONTRACT`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `COPYRIGHT`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `CPU`

```
 *   the most interesting parameter, since it allows the generated LUT and algorithm to be tuned
 *   for a particular CPU target and application.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `CWG727`

```

    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Calculates`

```
    /**
     * Calculates the Morton encoding of the specified input fields by interleaving the bits
     * of each. The first bit (LSb) of each field...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Can`

```
     *
     * Can be used in constant expressions.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `ChunkCount`

```
 *   LUT size in memory will be:    2^^LutBits * sizeof(LutValue)
 *   Look-ups per Encode call:      Dimensions * ChunkCount
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `ChunkMask`

```
        // table lookups, though precision loss will not occur (the value will
        // not exceed that of ChunkMask (which has type std::size_t)).
...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `ComputeLutSize`

```

    static constexpr std::size_t ComputeLutSize() {
        return pow(2, LutBits);
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Configuration`

```
 *
 * Configuration:
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Constexpr`

```
    /**
     * Constexpr constructor.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Copyright`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `cache`

```
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
 * lookups).
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `caching`

```
 *   - An 'Encode' function with minimal operations (see above) will not necessarily out-perform
 *     one that does more (smaller LUT) due to CPU ca...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `calculated`

```
     * @param fields the rest. Must be convertible to 'T' without precision loss for a correct result.
     * @return the calculated Morton code.
    ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `call`

```
    {
        static_assert(sizeof...(Args) == Dimensions - 1, "'Encode' must be called with exactly 'Dimensions' arguments.");
        return EncodeI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `called`

```
    {
        static_assert(sizeof...(Args) == Dimensions - 1, "'Encode' must be called with exactly 'Dimensions' arguments.");
        return EncodeI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `calls`

```
 * This class literal (constexpr class) generates a suitable LUT (based on template parameters)
 * along with an efficient (i.e. no func calls, no bra...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `can`

```
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `case`

```
/**
 * Special case to avoid shifting >= width of uint64_t.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `cases`

```
 * Note:
 * For current use cases (i.e. as LutValue), a value 'Bits' > 64
 * will not be requested (it's guarded against by a static assertion).
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `charge`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `chunks`

```
    /**
     * The number of chunks into which each input field is partitioned. This is also
     * the number of LUT lookups performed for each field...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `class`

```
 * consider using 'MortonNDLutEncoder' which can support 128-bit results natively, or even
 * larger results using a custom BigInteger-like class.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `clear`

```
 * @param Dimensions the number of fields (components) to encode.
 * @param FieldBits the number of bits in each input field, starting with the LSb. H...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `cleared`

```
 * @param Dimensions the number of fields (components) to encode.
 * @param FieldBits the number of bits in each input field, starting with the LSb. H...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `close`

```
 *     better for applications which call 'Encode' with random inputs. Larger configurations do
 *     better when encoder inputs are close in value, ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `cmath`

```
#include <array>
#include <cmath>
#include <limits>
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `code`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `com`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `common`

```

// Note: The below type aliases define default configurations for common use-cases,
//       including 2D and 3D encodings that fit in 32 and 64 bit ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `compilation`

```
 * If no native type can handle the requested width, this becomes type
 * 'void()', which will fail compilation when substituted later.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `compile`

```
 *   encoding libraries do not require this information, Morton ND uses it to perform
 *   compile-time optimizations, such as early termination.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `compiler`

```
 *   If you need support for a result width > 64 but <= 128, you may be able to provide '__uint128_t'
 *   if your compiler supports it.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `components`

```
 * T
 *   The type of the components to encode/decode, as well as the result. This must be either 'uint32_t'
 *   or 'uint64_t', since the underlying ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `conditional`

```
using MinInt =
typename std::conditional<(Bits <= 8), uint_least8_t,
                          typename std::conditional<(Bits <= 16), uint_least16_t,
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `conditions`

```
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `config`

```
 *   - An 'Encode' function with minimal operations (see above) will not necessarily out-perform
 *     one that does more (smaller LUT) due to CPU ca...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `configurable`

```
     *
     * The resulting class literal instance holds the generated LUT (configurable via class
     * template parameters) and provides an 'Encode...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `configurations`

```
 *   - An 'Encode' function with minimal operations (see above) will not necessarily out-perform
 *     one that does more (smaller LUT) due to CPU ca...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `consecutive`

```
 *     better for applications which call 'Encode' with random inputs. Larger configurations do
 *     better when encoder inputs are close in value, ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `consider`

```
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can suppo...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `const`

```
template<std::size_t BitsRemaining>
constexpr uint64_t BuildSelector(std::size_t fields) {
    return (BuildSelector<(BitsRemaining - 1)>(fields) << f...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `constant`

```
     *
     * Can be used in constant expressions.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `constexpr`

```
template<std::size_t BitsRemaining>
constexpr uint64_t BuildSelector(std::size_t fields) {
    return (BuildSelector<(BitsRemaining - 1)>(fields) << f...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `construct`

```
 * encodings of any size. Note that user-provided encoding types must define the standard C++
 * integral operators, and additionally must be able to ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `constructible`

```
 *   For > 128-bit results, a "BitInteger"-like class should work, but must support standard C++ integral
 *   operators. A std::size_t must also be c...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `constructor`

```
    /**
     * Constexpr constructor.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `containing`

```
     * @param encoding the Morton code to decode.
     * @return a tuple containing the code's individual components.
     */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `conversion`

```
 *   operators. A std::size_t must also be constructible from this type (e.g. T provides an explicit
 *   conversion operator for std::size_t).
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `convertible`

```
     * @param field0 the first field (will start at offset 0 in the result)
     * @param fields the rest. Must be convertible to 'T' without precisio...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `copies`

```
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `copy`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `copyright`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `correct`

```
     * @param field0 the first field (will start at offset 0 in the result)
     * @param fields the rest. Must be convertible to 'T' without precisio...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `could`

```
 * It's important that this type is not implicitly promotable to a
 * *signed* integer type, which could produce incorrect results.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `critical`

```
 *
 *   For performance critical applications, run benchmarks.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `current`

```
 * Note:
 * For current use cases (i.e. as LutValue), a value 'Bits' > 64
 * will not be requested (it's guarded against by a static assertion).
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `custom`

```
 * consider using 'MortonNDLutEncoder' which can support 128-bit results natively, or even
 * larger results using a custom BigInteger-like class.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `cwg_defects`

```
    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
    static ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## D

### `DAMAGES`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `DEALINGS`

```
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
// OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEAL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Decode`

```
    /**
     * Decodes a Morton code by de-interleaving it into its components.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `DecodeInternal`

```
    {
        return DecodeInternal(encoding, std::make_index_sequence<Dimensions>{});
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Decodes`

```
    /**
     * Decodes a Morton code by de-interleaving it into its components.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Default`

```
 * Resolves to the fastest *non-implicitly-promotable* native unsigned
 * integer type that is at least 'Bits' wide, or 'Default' if no such
 * type e...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Deposit`

```
    {
        return EncodeInternal(fields...) | Deposit<Dimensions - sizeof...(fields) - 1>(field1);
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Dimensions`

```
 *
 * Dimensions
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `deal`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `debugging`

```
 *
 *   Note: ChunkCount and LutValue are available as static members for debugging.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `dec`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `decode`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `decoder`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `default`

```
private:
    MortonNDBmi() = default;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `defaulted`

```
//
//       The defaulted 'LUTBits' values attempt to reduce LUT look-up operations
//       while keeping LUT table sizes relatively small to: take a...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `define`

```
#ifndef MORTON_ND_MORTONND_BMI2_H
#define MORTON_ND_MORTONND_BMI2_H

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `defined`

```

#if defined(__BMI2__) || __AVX2__
#define MORTON_ND_BMI2_ENABLED 1
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `dictates`

```
 *
 *   This value dictates the size of the generated lookup table, as well as the number of lookups
 *   performed by the generated 'Encode' function...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `digits`

```
public:
    static constexpr auto FieldBits = std::size_t(std::numeric_limits<T>::digits) / Dimensions;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `dimensional`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `dimensions`

```
 * Dimensions
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template paramet...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `dirty`

```
     * A mask which can be used to clear the upper bits of encoder inputs prior to
     * a call to 'Encode', if they're expected to be dirty.
     */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `distribute`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `docs`

```
    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
    static ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `documentation`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `does`

```
 *   - An 'Encode' function with minimal operations (see above) will not necessarily out-perform
 *     one that does more (smaller LUT) due to CPU ca...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `done`

```
 *
 * This is done by taking the binary representation of 'input' and
 * injecting 'fields' - 1 padding bits between each bit.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `due`

```
 *   - An 'Encode' function with minimal operations (see above) will not necessarily out-perform
 *     one that does more (smaller LUT) due to CPU ca...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `during`

```
    {
        // Note: an explicit conversion from T to std::size_t will occur during
        // table lookups, though precision loss will not occur (...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## E

### `EVENT`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `EXPRESS`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Each`

```
 * @param FieldBits the number of bits in each input field, starting with the LSb. Higher bits are not cleared.
 * @param LutBits the number of bits f...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Encode`

```
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can suppo...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `EncodeInternal`

```
        static_assert(sizeof...(Args) == Dimensions - 1, "'Encode' must be called with exactly 'Dimensions' arguments.");
        return EncodeInterna...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Example`

```
 *
 * Example:
 * BuildSelector<6>(3) => 1001001001001001
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Extract`

```
    {
        return std::make_tuple(Extract<i>(encoding)...);
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `each`

```
     * Calculates the Morton encoding of the specified input fields by interleaving the bits
     * of each. The first bit (LSb) of each field in the ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `early`

```
 *   encoding libraries do not require this information, Morton ND uses it to perform
 *   compile-time optimizations, such as early termination.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `efficient`

```
 * This class literal (constexpr class) generates a suitable LUT (based on template parameters)
 * along with an efficient (i.e. no func calls, no bra...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `either`

```
 * T
 *   The type of the components to encode/decode, as well as the result. This must be either 'uint32_t'
 *   or 'uint64_t', since the underlying ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `encode`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `encoder`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `encoding`

```
 *
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can su...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `encodings`

```
 *
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can su...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `endif`

```

#endif
#endif
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `ensure`

```
 *
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `even`

```
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can suppo...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `exactly`

```
 *   invocations will require via template parameter. The static 'Encode' function will require
 *   exactly this number of inputs to be provided.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `example`

```
 *   The number of bits (least-significant) in each field must also be provided via template
 *   parameter. For example, if encoding N 10-bit fields,...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `exceed`

```
 *
 *   WARNING: results will be incorrect if encoder input values exceed this width.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `exists`

```
 * integer type that is at least 'Bits' wide, or 'Default' if no such
 * type exists.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `exp`

```
template<std::size_t BitsRemaining>
constexpr uint64_t BuildSelector(std::size_t fields) {
    return (BuildSelector<(BitsRemaining - 1)>(fields) << f...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `expected`

```
     * A mask which can be used to clear the upper bits of encoder inputs prior to
     * a call to 'Encode', if they're expected to be dirty.
     */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `explicit`

```
 *   For > 128-bit results, a "BitInteger"-like class should work, but must support standard C++ integral
 *   operators. A std::size_t must also be c...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `exponentially`

```
 *
 *   - A larger value will result in an exponentially larger LUT and exponentially higher
 *     compilation times. For most use cases, 'LutBits' s...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `expressions`

```
     *
     * Can be used in constant expressions.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `extensions`

```
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `extra`

```
 * Signed types could be supported with input masking, but this would
 * add extra overhead.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## F

### `FITNESS`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `FOR`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `FROM`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `FastInt`

```
template<size_t Bits, typename Default = void()>
using FastInt =
typename std::conditional<(Bits <= 32), uint_fast32_t,
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Field`

```
public:
    static constexpr auto FieldBits = std::size_t(std::numeric_limits<T>::digits) / Dimensions;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `FieldBits`

```
public:
    static constexpr auto FieldBits = std::size_t(std::numeric_limits<T>::digits) / Dimensions;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `FieldIndex`

```

    template<size_t FieldIndex>
    static inline uint32_t Deposit(uint32_t field) {
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `For`

```
 * Note:
 * For current use cases (i.e. as LutValue), a value 'Bits' > 64
 * will not be requested (it's guarded against by a static assertion).
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `fail`

```
 * If no native type can handle the requested width, this becomes type
 * 'void()', which will fail compilation when substituted later.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `fast`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `faster`

```
 *     compilation times. For most use cases, 'LutBits' should not exceed 16.
 *   - A larger value will result in an 'Encode' function with fewer ope...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `fastest`

```
/**
 * Resolves to the fastest *non-implicitly-promotable* native unsigned
 * integer type that is at least 'Bits' wide, or 'Default' if no such
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `fewer`

```
 *     compilation times. For most use cases, 'LutBits' should not exceed 16.
 *   - A larger value will result in an 'Encode' function with fewer ope...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `field`

```
 *
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `field0`

```
     *
     * @param field0 the first field (will start at offset 0 in the result)
     * @param fields the rest. Must be convertible to 'T' without p...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `field1`

```
    template<typename...Args>
    static inline T Encode(T field1, Args... fields)
    {
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `fields`

```
 *
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `files`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `first`

```
     * Calculates the Morton encoding of the specified input fields by interleaving the bits
     * of each. The first bit (LSb) of each field in the ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `fit`

```
/**
 * Type alias for 2D encodings that fit in a 32-bit result.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `following`

```
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `for`

```
 * @param fields the stride of the 1 bits in the mask.
 * @return the selector mask suitable for use by 'pdep' and 'pext'
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `form`

```
 *
 * Maps unsigned integers to their "split" form.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `free`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `from`

```
 *   For > 128-bit results, a "BitInteger"-like class should work, but must support standard C++ integral
 *   operators. A std::size_t must also be c...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `func`

```
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template parameter. The static...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `function`

```
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template parameter. The static...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `furnished`

```
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:

```

[↑ Back to docs](morton_nd_hpp_docs.md)


## G

### `generated`

```
 *   The LUT lookup width (in bits) must be provided as a template parameter. This is perhaps
 *   the most interesting parameter, since it allows the...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `generates`

```
 *
 * This class literal (constexpr class) generates a suitable LUT (based on template parameters)
 * along with an efficient (i.e. no func calls, no ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `generation`

```
/**
 * The mapping function used by lookup table generation.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `github`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `granted`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `guarded`

```
 * For current use cases (i.e. as LutValue), a value 'Bits' > 64
 * will not be requested (it's guarded against by a static assertion).
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## H

### `HOLDERS`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Hartman`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Higher`

```
 * @param Dimensions the number of fields (components) to encode.
 * @param FieldBits the number of bits in each input field, starting with the LSb. H...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `handle`

```
 *
 * If no native type can handle the requested width, this becomes type
 * 'void()', which will fail compilation when substituted later.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `has`

```
        // table lookups, though precision loss will not occur (the value will
        // not exceed that of ChunkMask (which has type std::size_t)).
...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `hereby`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `higher`

```
 *
 *   - A larger value will result in an exponentially larger LUT and exponentially higher
 *     compilation times. For most use cases, 'LutBits' s...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `hits`

```
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
 * lookups).
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `hold`

```
    static_assert(!std::is_integral<T>::value || (std::numeric_limits<T>::digits >= (Dimensions * FieldBits)),
                  "'T' must be able to ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `holds`

```
     *
     * The resulting class literal instance holds the generated LUT (configurable via class
     * template parameters) and provides an 'Encode...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `html`

```
    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
    static ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `http`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `https`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)


## I

### `IMPLIED`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `INCLUDING`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Input`

```
     *
     * WARNING: Inputs must NOT use more than 'FieldBits' least-significant bits.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `InputMask`

```
     */
    constexpr T InputMask() const {
        static_assert(std::is_integral<T>::value, "Input masks are only provided for integral types.");
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Inputs`

```
     *
     * WARNING: Inputs must NOT use more than 'FieldBits' least-significant bits.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `iff`

```
 *   - A larger value will result in an 'Encode' function with fewer operations ("faster"),
 *     iff it reduces ChunkCount (inspect this with the Ch...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `ifndef`

```

#ifndef MORTON_ND_MORTONND_BMI2_H
#define MORTON_ND_MORTONND_BMI2_H
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `immintrin`

```
#include <type_traits>
#include <immintrin.h>

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `implementation`

```
 *
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can su...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `implemented`

```

    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `implicitly`

```
/**
 * Resolves to the fastest *non-implicitly-promotable* native unsigned
 * integer type that is at least 'Bits' wide, or 'Default' if no such
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `imply`

```
    // LUT lookups require conversion from T to std::size_t.
    // Note: this does not imply that T must fit within std::size_t.
    static_assert(st...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `important`

```
 * Note:
 * It's important that this type is not implicitly promotable to a
 * *signed* integer type, which could produce incorrect results.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `improve`

```
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
 * lookups).
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `include`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `included`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `including`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `incorrect`

```
 * It's important that this type is not implicitly promotable to a
 * *signed* integer type, which could produce incorrect results.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `index_sequence`

```
    {
        return DecodeInternal(encoding, std::make_index_sequence<Dimensions>{});
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `individual`

```
     * @param encoding the Morton code to decode.
     * @return a tuple containing the code's individual components.
     */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `information`

```
 *   parameter. For example, if encoding N 10-bit fields, this would be 10. While other Morton
 *   encoding libraries do not require this information...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `injecting`

```
 * This is done by taking the binary representation of 'input' and
 * injecting 'fields' - 1 padding bits between each bit.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `inline`

```
    template<typename...Args>
    static inline T Encode(T field1, Args... fields)
    {
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `input`

```
 * Dimensions
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template paramet...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `inputs`

```
 * Dimensions
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template paramet...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `inspect`

```
 *   - A larger value will result in an 'Encode' function with fewer operations ("faster"),
 *     iff it reduces ChunkCount (inspect this with the Ch...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `instance`

```
 * Dimensions
 *   You must define the number of dimensions (number of inputs) with which this encoder instance
 *   will be used via template paramet...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `instruction`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `instructions`

```
 *   The type of the components to encode/decode, as well as the result. This must be either 'uint32_t'
 *   or 'uint64_t', since the underlying BMI i...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `integer`

```
/**
 * Resolves to the narrowest native unsigned integer type that is at
 * least 'Bits' wide.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `integers`

```
 *
 * Maps unsigned integers to their "split" form.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `integral`

```
 * encodings of any size. Note that user-provided encoding types must define the standard C++
 * integral operators, and additionally must be able to ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `interesting`

```
 *   The LUT lookup width (in bits) must be provided as a template parameter. This is perhaps
 *   the most interesting parameter, since it allows the...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `interface`

```
 *
 * This is used to select the interface type (T) used for encoding
 * inputs as well as the result.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `interleaved`

```
     * Calculates the Morton encoding of the specified input fields by interleaving the bits
     * of each. The first bit (LSb) of each field in the ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `interleaving`

```
    /**
     * Calculates the Morton encoding of the specified input fields by interleaving the bits
     * of each. The first bit (LSb) of each field...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `internally`

```
    /**
     * The type selected internally for the LUT's value.
     * Will always accommodate Dimensions * LutBits bits.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `into`

```
    /**
     * Decodes a Morton code by de-interleaving it into its components.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `intrinsic`

```
/**
 * Returns a selector mask to be used by 'pdep' and 'pext' intrinsic operations.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `invocations`

```
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template parameter. The static...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `is`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `is_constructible`

```
    // Note: this does not imply that T must fit within std::size_t.
    static_assert(std::is_constructible<std::size_t, T>::value, "std::size_t must...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `is_integral`

```

    static_assert(!std::is_integral<T>::value || (std::numeric_limits<T>::digits >= (Dimensions * FieldBits)),
                  "'T' must be able to...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `is_same`

```
    static_assert(Dimensions > 0, "'Dimensions' must be > 0.");
    static_assert(std::is_same<T, uint32_t>::value | std::is_same<T, uint64_t>::value,...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `is_unsigned`

```

    static_assert(!std::is_integral<T>::value || std::is_unsigned<T>::value,
                  "'T' must be unsigned.");
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `its`

```
#include <cmath>
#include <limits>
#include <stdint.h>
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## J

### `jtc1`

```
    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
    static ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## K

### `KIND`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Kevin`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `keep`

```
//       The defaulted 'LUTBits' values attempt to reduce LUT look-up operations
//       while keeping LUT table sizes relatively small to: take adva...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `keeping`

```
//       The defaulted 'LUTBits' values attempt to reduce LUT look-up operations
//       while keeping LUT table sizes relatively small to: take adva...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `kevinhartman`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)


## L

### `LIABILITY`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LIABLE`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LIMITED`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LSb`

```
     * Calculates the Morton encoding of the specified input fields by interleaving the bits
     * of each. The first bit (LSb) of each field in the ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LUT`

```
/**
 * A fast portable N-dimensional LUT-based Morton encoder.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LUTBits`

```
//
//       The defaulted 'LUTBits' values attempt to reduce LUT look-up operations
//       while keeping LUT table sizes relatively small to: take a...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Larger`

```
 *     one that does more (smaller LUT) due to CPU caching. Smaller LUT configurations tend to do
 *     better for applications which call 'Encode' w...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `License`

```
// MIT License

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Look`

```
 *   LUT size in memory will be:    2^^LutBits * sizeof(LutValue)
 *   Look-ups per Encode call:      Dimensions * ChunkCount
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LookupField`

```
    {
        return (EncodeInternal(fields...) << 1U) | LookupField(field1, std::make_index_sequence<ChunkCount>{});
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LookupTable`

```
        return (LookupField(field >> LutBits, args...) << (Dimensions * LutBits))
            | T(LookupTable[std::size_t(field & ChunkMask)]);
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LutBits`

```
 *
 * LutBits
 *   The LUT lookup width (in bits) must be provided as a template parameter. This is perhaps
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LutSize`

```

    static constexpr std::size_t ComputeLutSize() {
        return pow(2, LutBits);
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LutValue`

```
 *
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `LutValueWidth`

```
{
    static constexpr auto LutValueWidth = LutBits * Dimensions;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `larger`

```
 *
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can su...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `later`

```
 * If no native type can handle the requested width, this becomes type
 * 'void()', which will fail compilation when substituted later.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `least`

```
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `left`

```
 *
 * @tparam BitsRemaining the number of least-significant-bits left to process.
 * @param input the integer to distribute over the result.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `level`

```

    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `libraries`

```
 *   parameter. For example, if encoding N 10-bit fields, this would be 10. While other Morton
 *   encoding libraries do not require this information...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `like`

```
 * consider using 'MortonNDLutEncoder' which can support 128-bit results natively, or even
 * larger results using a custom BigInteger-like class.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `limitation`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `limits`

```
#include <cmath>
#include <limits>
#include <stdint.h>
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `list`

```
     * of each. The first bit (LSb) of each field in the interleaved result starts at its offset in
     * the parameter list.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `literal`

```
 *
 * This class literal (constexpr class) generates a suitable LUT (based on template parameters)
 * along with an efficient (i.e. no func calls, no ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `look`

```
 *
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `looked`

```
 * @param FieldBits the number of bits in each input field, starting with the LSb. Higher bits are not cleared.
 * @param LutBits the number of bits f...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `lookup`

```
 *
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `lookups`

```
 * is as small as possible (and to improve cache hits in subsequent
 * lookups).
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `loss`

```
     * @param field0 the first field (will start at offset 0 in the result)
     * @param fields the rest. Must be convertible to 'T' without precisio...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## M

### `MERCHANTABILITY`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MIT`

```
// MIT License

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MORTON_ND_BMI2_ENABLED`

```
#if defined(__BMI2__) || __AVX2__
#define MORTON_ND_BMI2_ENABLED 1

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MORTON_ND_MORTONND_BMI2_H`

```

#ifndef MORTON_ND_MORTONND_BMI2_H
#define MORTON_ND_MORTONND_BMI2_H
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Maps`

```
 *
 * Maps unsigned integers to their "split" form.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MinInt`

```
template<size_t Bits>
using MinInt =
typename std::conditional<(Bits <= 8), uint_least8_t,
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Morton`

```
/**
 * A fast N-dimensional Morton encoder/decoder for targets supporting BMI2/AVX2 instruction
 * set extensions.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDBmi`

```
template<std::size_t Dimensions, typename T>
class MortonNDBmi
{
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDBmi_2D_32`

```
 */
using MortonNDBmi_2D_32 = MortonNDBmi<2, uint32_t>;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDBmi_2D_64`

```
 */
using MortonNDBmi_2D_64 = MortonNDBmi<2, uint64_t>;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDBmi_3D_32`

```
 */
using MortonNDBmi_3D_32 = MortonNDBmi<3, uint32_t>;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDBmi_3D_64`

```
 */
using MortonNDBmi_3D_64 = MortonNDBmi<3, uint64_t>;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDLutEncoder`

```
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can suppo...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDLutEncoder_2D_32`

```
 */
using MortonNDLutEncoder_2D_32 = MortonNDLutEncoder<2, 16, 8>;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDLutEncoder_2D_64`

```
 */
using MortonNDLutEncoder_2D_64 = MortonNDLutEncoder<2, 32, 11>;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDLutEncoder_3D_32`

```
 */
using MortonNDLutEncoder_3D_32 = MortonNDLutEncoder<3, 10, 10>;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `MortonNDLutEncoder_3D_64`

```
 */
using MortonNDLutEncoder_3D_64 = MortonNDLutEncoder<3, 21, 11>;

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Must`

```
 * @tparam T the type of the components to encode/decode, as well as the type of the result.
 *         Must be either uint32_t or uint64_t.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `make_index_sequence`

```
    {
        return DecodeInternal(encoding, std::make_index_sequence<Dimensions>{});
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `make_tuple`

```
    {
        return std::make_tuple(Extract<i>(encoding)...);
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `mapping`

```
/**
 * The mapping function used by lookup table generation.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `mask`

```
/**
 * Returns a selector mask to be used by 'pdep' and 'pext' intrinsic operations.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `masking`

```
 *
 * Signed types could be supported with input masking, but this would
 * add extra overhead.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `masks`

```
    constexpr T InputMask() const {
        static_assert(std::is_integral<T>::value, "Input masks are only provided for integral types.");
        re...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `may`

```
 *
 *   If you need support for a result width > 64 but <= 128, you may be able to provide '__uint128_t'
 *   if your compiler supports it.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `member`

```
 *
 *   Note: ChunkCount and LutValue are available as static members for debugging.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `members`

```
 *
 *   Note: ChunkCount and LutValue are available as static members for debugging.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `memory`

```
 *
 *   LUT size in memory will be:    2^^LutBits * sizeof(LutValue)
 *   Look-ups per Encode call:      Dimensions * ChunkCount
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `merge`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `minimal`

```
 *     iff it reduces ChunkCount (inspect this with the ChunkCount static member).
 *   - An 'Encode' function with minimal operations (see above) wil...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `minimize`

```
//       while keeping LUT table sizes relatively small to: take advantage of caching,
//       keep programs small, and minimize build times.

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `modify`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `more`

```
     *
     * WARNING: Inputs must NOT use more than 'FieldBits' least-significant bits.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `morton`

```

// Copyright (c) 2015 Kevin Hartman https://github.com/kevinhartman/morton-nd

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `mortonnd`

```

namespace mortonnd {

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `most`

```
 *
 * For most use-cases (i.e. when the encoding result can fit within a 64-bit unsigned integer),
 * it should be sufficient to omit the encoding typ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `must`

```
 * Dimensions
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template paramet...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## N

### `NONINFRINGEMENT`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `NOT`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `NOTE`

```

    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Note`

```
 *
 * Note:
 * For current use cases (i.e. as LutValue), a value 'Bits' > 64
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `namespace`

```

namespace mortonnd {

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `narrowest`

```
/**
 * Resolves to the narrowest native unsigned integer type that is at
 * least 'Bits' wide.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `native`

```
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can suppo...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `natively`

```
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can suppo...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `necessarily`

```
 *     iff it reduces ChunkCount (inspect this with the ChunkCount static member).
 *   - An 'Encode' function with minimal operations (see above) wil...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `necessary`

```
     * WARNING: Inputs must NOT use more than 'FieldBits' least-significant bits.
     *          Use static member 'InputMask' to clear upper bits if...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `need`

```
 *
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can su...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `noexcept`

```
    template<size_t... i>
    static constexpr auto BuildLut(std::index_sequence<i...>) noexcept {
        return std::array<LutValue, sizeof...(i)>{{...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `non`

```
/**
 * Resolves to the fastest *non-implicitly-promotable* native unsigned
 * integer type that is at least 'Bits' wide, or 'Default' if no such
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `not`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `notice`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `number`

```
 *
 * @tparam BitsRemaining the number of 1-bits to include in the mask.
 * @param fields the stride of the 1 bits in the mask.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `numeric_limits`

```
public:
    static constexpr auto FieldBits = std::size_t(std::numeric_limits<T>::digits) / Dimensions;

```

[↑ Back to docs](morton_nd_hpp_docs.md)


## O

### `OTHER`

```
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTH...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `OTHERWISE`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `OUT`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `obtaining`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `occur`

```
    {
        // Note: an explicit conversion from T to std::size_t will occur during
        // table lookups, though precision loss will not occur (...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `offset`

```
     * Calculates the Morton encoding of the specified input fields by interleaving the bits
     * of each. The first bit (LSb) of each field in the ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `omit`

```
 * For most use-cases (i.e. when the encoding result can fit within a 64-bit unsigned integer),
 * it should be sufficient to omit the encoding type a...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `one`

```
 * T
 *   The type of the components to encode/decode, as well as the result. This must be either 'uint32_t'
 *   or 'uint64_t', since the underlying ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `only`

```
 *   The type of the components to encode/decode, as well as the result. This must be either 'uint32_t'
 *   or 'uint64_t', since the underlying BMI i...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `open`

```
    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
    static ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `operate`

```
 *   The type of the components to encode/decode, as well as the result. This must be either 'uint32_t'
 *   or 'uint64_t', since the underlying BMI i...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `operations`

```
/**
 * Returns a selector mask to be used by 'pdep' and 'pext' intrinsic operations.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `operator`

```
 * encodings of any size. Note that user-provided encoding types must define the standard C++
 * integral operators, and additionally must be able to ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `operators`

```
 * encodings of any size. Note that user-provided encoding types must define the standard C++
 * integral operators, and additionally must be able to ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `optimizations`

```
 *   encoding libraries do not require this information, Morton ND uses it to perform
 *   compile-time optimizations, such as early termination.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `optimized`

```
     * The resulting class literal instance holds the generated LUT (configurable via class
     * template parameters) and provides an 'Encode' funct...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `optional`

```
 * T
 *   The type of the components to encode, as well as the result. This is optional (the fastest type
 *   which can fit the encoding result will ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `org`

```
    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
    static ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `other`

```
 *   The number of bits (least-significant) in each field must also be provided via template
 *   parameter. For example, if encoding N 10-bit fields,...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `out`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `over`

```
 * Signed types could be supported with input masking, but this would
 * add extra overhead.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `overhead`

```
 * Signed types could be supported with input masking, but this would
 * add extra overhead.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## P

### `PARTICULAR`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `PROVIDED`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `PURPOSE`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Permission`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `padding`

```
 * This is done by taking the binary representation of 'input' and
 * injecting 'fields' - 1 padding bits between each bit.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `param`

```
 *
 * @tparam BitsRemaining the number of 1-bits to include in the mask.
 * @param fields the stride of the 1 bits in the mask.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `parameter`

```
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template parameter. The static...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `parameters`

```
 *
 * This class literal (constexpr class) generates a suitable LUT (based on template parameters)
 * along with an efficient (i.e. no func calls, no ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `particular`

```
 *   the most interesting parameter, since it allows the generated LUT and algorithm to be tuned
 *   for a particular CPU target and application.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `partitioned`

```
    /**
     * The number of chunks into which each input field is partitioned. This is also
     * the number of LUT lookups performed for each field...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `pdep`

```
/**
 * Returns a selector mask to be used by 'pdep' and 'pext' intrinsic operations.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `per`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `perf`

```
 *   parameter. For example, if encoding N 10-bit fields, this would be 10. While other Morton
 *   encoding libraries do not require this information...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `perform`

```
 *   parameter. For example, if encoding N 10-bit fields, this would be 10. While other Morton
 *   encoding libraries do not require this information...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `performance`

```
 *
 *   For performance critical applications, run benchmarks.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `performed`

```
 *   This value dictates the size of the generated lookup table, as well as the number of lookups
 *   performed by the generated 'Encode' function.
 ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `perhaps`

```
 * LutBits
 *   The LUT lookup width (in bits) must be provided as a template parameter. This is perhaps
 *   the most interesting parameter, since it...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `permission`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `permit`

```
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `person`

```

// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `persons`

```
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `pext`

```
/**
 * Returns a selector mask to be used by 'pdep' and 'pext' intrinsic operations.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `portable`

```
/**
 * A fast portable N-dimensional LUT-based Morton encoder.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `portions`

```
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `possible`

```
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
 * lookups).
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `pow`

```

    static constexpr std::size_t pow(std::size_t base, std::size_t exp) {
        return exp == 0 ? 1 : base * pow(base, exp - 1);
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `precision`

```
     * @param field0 the first field (will start at offset 0 in the result)
     * @param fields the rest. Must be convertible to 'T' without precisio...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `prior`

```
    /**
     * A mask which can be used to clear the upper bits of encoder inputs prior to
     * a call to 'Encode', if they're expected to be dirty.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `private`

```

private:
    MortonNDBmi() = default;
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `process`

```
 *
 * @tparam BitsRemaining the number of least-significant-bits left to process.
 * @param input the integer to distribute over the result.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `produce`

```
 * It's important that this type is not implicitly promotable to a
 * *signed* integer type, which could produce incorrect results.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `programs`

```
//       while keeping LUT table sizes relatively small to: take advantage of caching,
//       keep programs small, and minimize build times.

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `promotable`

```
/**
 * Resolves to the fastest *non-implicitly-promotable* native unsigned
 * integer type that is at least 'Bits' wide, or 'Default' if no such
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `properly`

```
 *
 *   To properly tune this value, consider the following:
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `provide`

```
 *   invocations will require via template parameter. The static 'Encode' function will require
 *   exactly this number of inputs to be provided.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `provided`

```
 *   invocations will require via template parameter. The static 'Encode' function will require
 *   exactly this number of inputs to be provided.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `provides`

```
 *   For > 128-bit results, a "BitInteger"-like class should work, but must support standard C++ integral
 *   operators. A std::size_t must also be c...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `public`

```
{
public:
    static constexpr auto FieldBits = std::size_t(std::numeric_limits<T>::digits) / Dimensions;
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `publish`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## R

### `Resolves`

```
/**
 * Resolves to the narrowest native unsigned integer type that is at
 * least 'Bits' wide.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Returns`

```
/**
 * Returns a selector mask to be used by 'pdep' and 'pext' intrinsic operations.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `random`

```
 *     one that does more (smaller LUT) due to CPU caching. Smaller LUT configurations tend to do
 *     better for applications which call 'Encode' w...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `reason`

```

    // Note: there's no technical reason for '32', but a larger value would be unreasonable.
    static_assert(LutBits <= 32, "'LutBits' must be <= 3...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `reduce`

```
 *   - A larger value will result in an 'Encode' function with fewer operations ("faster"),
 *     iff it reduces ChunkCount (inspect this with the Ch...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `reduces`

```
 *   - A larger value will result in an 'Encode' function with fewer operations ("faster"),
 *     iff it reduces ChunkCount (inspect this with the Ch...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `relatively`

```
//       The defaulted 'LUTBits' values attempt to reduce LUT look-up operations
//       while keeping LUT table sizes relatively small to: take adva...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `repeating`

```
 *
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `representation`

```
 *
 * This is done by taking the binary representation of 'input' and
 * injecting 'fields' - 1 padding bits between each bit.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `requested`

```
 *
 * If no native type can handle the requested width, this becomes type
 * 'void()', which will fail compilation when substituted later.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `require`

```
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template parameter. The static...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `rest`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `restriction`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `result`

```
 *
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can su...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `resulting`

```
 *   You must define the number of dimensions (number of inputs) with which this encoder instance
 *   will be used via template parameter. The result...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `results`

```
 *
 * This implementation supports up to 64-bit encodings. If you need support for larger results,
 * consider using 'MortonNDLutEncoder' which can su...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `return`

```
 * @param fields the stride of the 1 bits in the mask.
 * @return the selector mask suitable for use by 'pdep' and 'pext'
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `rights`

```
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `run`

```
 *
 *   For performance critical applications, run benchmarks.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## S

### `SHALL`

```
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `SOFTWARE`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Selector`

```
 * Example:
 * BuildSelector<6>(3) => 1001001001001001
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Signed`

```
 *
 * Signed types could be supported with input masking, but this would
 * add extra overhead.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Smaller`

```
 *   - An 'Encode' function with minimal operations (see above) will not necessarily out-perform
 *     one that does more (smaller LUT) due to CPU ca...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Software`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Special`

```
/**
 * Special case to avoid shifting >= width of uint64_t.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `SplitByN`

```
template<std::size_t BitsRemaining>
constexpr auto SplitByN(std::size_t input, std::size_t fields) {
    return (SplitByN<BitsRemaining - 1>(input >> ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `sc22`

```
    // NOTE: this is implemented at namespace level due to CWG727.
    // http://www.open-std.org/jtc1/sc22/wg21/docs/cwg_defects.html#727
    static ...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `see`

```
 *     iff it reduces ChunkCount (inspect this with the ChunkCount static member).
 *   - An 'Encode' function with minimal operations (see above) wil...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `select`

```
/**
 * Returns a selector mask to be used by 'pdep' and 'pext' intrinsic operations.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `selected`

```
 * it should be sufficient to omit the encoding type altogether (a suitable native unsigned
 * integer type will be selected automatically).
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `selector`

```
/**
 * Returns a selector mask to be used by 'pdep' and 'pext' intrinsic operations.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `sell`

```
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/o...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `separated`

```
 *
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `set`

```
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `shall`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `shifting`

```
/**
 * Special case to avoid shifting >= width of uint64_t.
 */
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `should`

```
 * For most use-cases (i.e. when the encoding result can fit within a 64-bit unsigned integer),
 * it should be sufficient to omit the encoding type a...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `signed`

```
/**
 * Resolves to the narrowest native unsigned integer type that is at
 * least 'Bits' wide.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `significant`

```
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `since`

```
 *   The type of the components to encode/decode, as well as the result. This must be either 'uint32_t'
 *   or 'uint64_t', since the underlying BMI i...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `size`

```
 */
template<std::size_t BitsRemaining>
constexpr uint64_t BuildSelector(std::size_t fields) {
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `size_t`

```
 */
template<std::size_t BitsRemaining>
constexpr uint64_t BuildSelector(std::size_t fields) {
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `sizeof`

```
    {
        static_assert(sizeof...(Args) == Dimensions - 1, "'Encode' must be called with exactly 'Dimensions' arguments.");
        return EncodeI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `sizes`

```
//       The defaulted 'LUTBits' values attempt to reduce LUT look-up operations
//       while keeping LUT table sizes relatively small to: take adva...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `small`

```
 * This is used as the LutValue type to ensure that the lookup table
 * is as small as possible (and to improve cache hits in subsequent
 * lookups).
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `smaller`

```
 *   - An 'Encode' function with minimal operations (see above) will not necessarily out-perform
 *     one that does more (smaller LUT) due to CPU ca...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `software`

```
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `specified`

```
    /**
     * Calculates the Morton encoding of the specified input fields by interleaving the bits
     * of each. The first bit (LSb) of each field...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `split`

```
 *
 * Maps unsigned integers to their "split" form.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `standard`

```
 * can be also be used with user-provided encoding types (e.g. a BigInteger class) to support
 * encodings of any size. Note that user-provided encodi...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `start`

```
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## T

### `T`

```
// MIT License

```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `THE`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `TORT`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `The`

```

// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `This`

```
 *
 * This value is a repeating string of 'BitsRemaining' 1s separated by 'fields' - 1
 * 0s, starting with the least-significant-bit set.
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Type`

```
/**
 * Type alias for 2D encodings that fit in a 32-bit result.
 *
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## U

### `USE`

```
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
// OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEAL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Use`

```
     * WARNING: Inputs must NOT use more than 'FieldBits' least-significant bits.
     *          Use static member 'InputMask' to clear upper bits if...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## W

### `WARNING`

```
     *
     * WARNING: Inputs must NOT use more than 'FieldBits' least-significant bits.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `WARRANTIES`

```
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILI...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `WARRANTY`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `WHETHER`

```
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING F...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `WITH`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `WITHOUT`

```

// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABIL...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `While`

```
 *   The number of bits (least-significant) in each field must also be provided via template
 *   parameter. For example, if encoding N 10-bit fields,...
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `Will`

```
     * The type selected internally for the LUT's value.
     * Will always accommodate Dimensions * LutBits bits.
     *
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## Y

### `You`

```
 * Dimensions
 *   You must define the number of dimensions (number of inputs) that encoder/decoder
 *   invocations will require via template paramet...
```

[↑ Back to docs](morton_nd_hpp_docs.md)


## _

### `_pdep_u32`

```
    static inline uint32_t Deposit(uint32_t field) {
        return _pdep_u32(field, Selector << FieldIndex);
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `_pdep_u64`

```
    static inline uint64_t Deposit(uint64_t field) {
        return _pdep_u64(field, Selector << FieldIndex);
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `_pext_u32`

```
    static inline uint32_t Extract(uint32_t encoding) {
        return _pext_u32(encoding, Selector << FieldIndex);
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)

### `_pext_u64`

```
    static inline uint64_t Extract(uint64_t encoding) {
        return _pext_u64(encoding, Selector << FieldIndex);
    }
```

[↑ Back to docs](morton_nd_hpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
