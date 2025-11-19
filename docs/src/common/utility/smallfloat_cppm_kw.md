# Keywords Index: smallfloat.cppm

**Source:** `src/common/utility/smallfloat.cppm`
**Total Keywords:** 136

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Adjustment`

```
    static u16 FloatToUInt16(float f, int num_mantissa_bits, int zero_exp) {
        // Adjustment from a float zero exponent to our zero exponent,
  ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `between`

```
    // Values are truncated (rounded down) to the nearest 16-bit value.
    // Values between zero and the smallest representable value are rounded up...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `bit`

```

    static float IntBitsToFloat(i32 bits) {
        ifvalue u;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `bits`

```

    static float IntBitsToFloat(i32 bits) {
        ifvalue u;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `both`

```
        if (smallfloat < fzero) {
            return (bits <= 0) ? 0  // negative numbers and zero both map to 0
                               : 1; /...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Converts`

```

    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `class`

```

export class SmallFloat {
public:
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `down`

```
    // Values less than zero are mapped to zero.
    // Values are truncated (rounded down) to the nearest 16-bit value.
    // Values between zero an...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `else`

```
                               : 1; // underflow is mapped to smallest non-zero number.
        } else if (smallfloat >= fzero + 0x10000) {
          ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `epsilon`

```
    // largest value = 7.5161928E9
    // epsilon = 0.125
    static u16 Float1015ToUInt16(float f) {
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `exponent`

```
    // num_mantissa_bits the number of mantissa bits to use in the u16
    // zero_exp the zero-point in the range of exponent values
    static u16 F...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `export`

```

export module infinity_core:smallfloat;

```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## F

### `Float1015ToUInt16`

```
    // epsilon = 0.125
    static u16 Float1015ToUInt16(float f) {
        int bits = FloatToIntBits(f);
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Float122ToUInt16`

```
    // epsilon = 0.03125
    static u16 Float122ToUInt16(float f) {
        int bits = FloatToIntBits(f);
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `FloatToIntBits`

```
public:
    static i32 FloatToIntBits(float value) {
        ifvalue u;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `FloatToUInt16`

```
    // zero_exp the zero-point in the range of exponent values
    static u16 FloatToUInt16(float f, int num_mantissa_bits, int zero_exp) {
        //...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `float`

```

export module infinity_core:smallfloat;

```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `follow`

```
    //
    // Specializations of the generic functions follow.
    //
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `from`

```
    static u16 FloatToUInt16(float f, int num_mantissa_bits, int zero_exp) {
        // Adjustment from a float zero exponent to our zero exponent,
  ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `functions`

```
    //
    // Specializations of the generic functions follow.
    //
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `fzero`

```
        // shifted over to our exponent position.
        int fzero = (127 - zero_exp) << num_mantissa_bits;
        int bits = FloatToIntBits(f);
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## G

### `generic`

```
    //
    // Specializations of the generic functions follow.
    //
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `IntBitsToFloat`

```

    static float IntBitsToFloat(i32 bits) {
        ifvalue u;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `i32`

```
    union ifvalue {
        i32 i;
        float f;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `ifvalue`

```
private:
    union ifvalue {
        i32 i;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `infinity`

```

export module infinity_core:smallfloat;

```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:smallfloat;

```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `int`

```

    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `integer`

```

    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `largest`

```
        } else if (smallfloat >= fzero + 0x10000) {
            return 0xFFFF; // overflow maps to largest number
        } else {
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](smallfloat_cppm_docs.md)


## M

### `mantissa`

```
    // Values between zero and the smallest representable value are rounded up.
    // num_mantissa_bits the number of mantissa bits to use in the u16...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `mantissa_bits`

```
    // Values between zero and the smallest representable value are rounded up.
    // num_mantissa_bits the number of mantissa bits to use in the u16...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `map`

```
    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
    // Values are truncated (round...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `mapped`

```
    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
    // Values are truncated (round...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `maps`

```
        } else if (smallfloat >= fzero + 0x10000) {
            return 0xFFFF; // overflow maps to largest number
        } else {
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `module`

```

export module infinity_core:smallfloat;

```

[↑ Back to docs](smallfloat_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `nearest`

```
    // Values less than zero are mapped to zero.
    // Values are truncated (rounded down) to the nearest 16-bit value.
    // Values between zero an...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `negative`

```
        if (smallfloat < fzero) {
            return (bits <= 0) ? 0  // negative numbers and zero both map to 0
                               : 1; /...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `non`

```
            return (bits <= 0) ? 0  // negative numbers and zero both map to 0
                               : 1; // underflow is mapped to smallest ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `nonzero`

```
    // FloatToUInt16(f, mantissa_bits=12, zero_exponent=2)
    // smallest nonzero value = 0.033203125
    // largest value = 1984.0
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `num_mantissa_bits`

```
    // Values between zero and the smallest representable value are rounded up.
    // num_mantissa_bits the number of mantissa bits to use in the u16...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `number`

```
    // Values between zero and the smallest representable value are rounded up.
    // num_mantissa_bits the number of mantissa bits to use in the u16...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `numbers`

```
        if (smallfloat < fzero) {
            return (bits <= 0) ? 0  // negative numbers and zero both map to 0
                               : 1; /...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `our`

```
    static u16 FloatToUInt16(float f, int num_mantissa_bits, int zero_exp) {
        // Adjustment from a float zero exponent to our zero exponent,
  ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `over`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `overflow`

```
        } else if (smallfloat >= fzero + 0x10000) {
            return 0xFFFF; // overflow maps to largest number
        } else {
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `point`

```
    // num_mantissa_bits the number of mantissa bits to use in the u16
    // zero_exp the zero-point in the range of exponent values
    static u16 F...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `position`

```
        // Adjustment from a float zero exponent to our zero exponent,
        // shifted over to our exponent position.
        int fzero = (127 - ze...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `private`

```

private:
    union ifvalue {
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `public`

```
export class SmallFloat {
public:
    SmallFloat() {}
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## R

### `range`

```
    // num_mantissa_bits the number of mantissa bits to use in the u16
    // zero_exp the zero-point in the range of exponent values
    static u16 F...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `representable`

```
    // Values are truncated (rounded down) to the nearest 16-bit value.
    // Values between zero and the smallest representable value are rounded up...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `return`

```
        u.f = value;
        return u.i;
    }
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `rounded`

```
    // Values less than zero are mapped to zero.
    // Values are truncated (rounded down) to the nearest 16-bit value.
    // Values between zero an...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `SmallFloat`

```

export class SmallFloat {
public:
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Specializations`

```
    //
    // Specializations of the generic functions follow.
    //
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `shifted`

```
        // Adjustment from a float zero exponent to our zero exponent,
        // shifted over to our exponent position.
        int fzero = (127 - ze...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `smallest`

```
    // Values are truncated (rounded down) to the nearest 16-bit value.
    // Values between zero and the smallest representable value are rounded up...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `smallfloat`

```

export module infinity_core:smallfloat;

```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `static`

```
public:
    static i32 FloatToIntBits(float value) {
        ifvalue u;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `static_cast`

```
        } else {
            return static_cast<u16>(smallfloat - fzero);
        }
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## T

### `than`

```
    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
    // Values are truncated (round...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `truncated`

```
    // Values less than zero are mapped to zero.
    // Values are truncated (rounded down) to the nearest 16-bit value.
    // Values between zero an...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## U

### `UInt16ToFloat`

```

    static float UInt16ToFloat(u16 b, int num_mantissa_bits, int zero_exp) {
        if (b == 0)
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `UInt16ToFloat1015`

```
    // UInt16ToFloat(b, mantissa_bits=10, zero_exponent=15)
    static float UInt16ToFloat1015(u16 b) {
        if (b == 0)
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `UInt16ToFloat122`

```
    // UInt16ToFloat(b, mantissa_bits=12, zero_exponent=2)
    static float UInt16ToFloat122(u16 b) {
        if (b == 0)
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `u16`

```

    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `underflow`

```
            return (bits <= 0) ? 0  // negative numbers and zero both map to 0
                               : 1; // underflow is mapped to smallest ...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `union`

```
private:
    union ifvalue {
        i32 i;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `unsigned`

```

    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## V

### `Values`

```
    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
    // Values are truncated (round...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `value`

```
private:
    union ifvalue {
        i32 i;
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `values`

```
    // num_mantissa_bits the number of mantissa bits to use in the u16
    // zero_exp the zero-point in the range of exponent values
    static u16 F...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](smallfloat_cppm_docs.md)


## Z

### `zero`

```
    // Converts a 32-bit float to a 16-bit unsigned integer (u16).
    // Values less than zero are mapped to zero.
    // Values are truncated (round...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `zero_exp`

```
    // num_mantissa_bits the number of mantissa bits to use in the u16
    // zero_exp the zero-point in the range of exponent values
    static u16 F...
```

[↑ Back to docs](smallfloat_cppm_docs.md)

### `zero_exponent`

```

    // FloatToUInt16(f, mantissa_bits=10, zero_exponent=15)
    // smallest non-zero value = 5.820766E-10
```

[↑ Back to docs](smallfloat_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
