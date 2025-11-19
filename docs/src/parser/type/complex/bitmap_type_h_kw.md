# Keywords Index: bitmap_type.h

**Source:** `src/parser/type/complex/bitmap_type.h`
**Total Keywords:** 107

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `also`

```

    // The bitmap_ptr will also be freed by BitmapType's destructor.
    inline BitmapType(uint64_t *bitmap_ptr, uint64_t bit_count) : ptr(bitmap_ptr...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `BitmapType`

```

struct BitmapType {
public:
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `bit`

```

    static inline uint64_t UnitCount(uint64_t bit_count) { return (bit_count + (UNIT_BITS - 1)) / UNIT_BITS; }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `bit_count`

```

    static inline uint64_t UnitCount(uint64_t bit_count) { return (bit_count + (UNIT_BITS - 1)) / UNIT_BITS; }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `bitmap`

```
    uint64_t *ptr{nullptr};
    uint64_t count{0}; // bit count of the bitmap

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `bitmap_ptr`

```

    // The bitmap_ptr will also be freed by BitmapType's destructor.
    inline BitmapType(uint64_t *bitmap_ptr, uint64_t bit_count) : ptr(bitmap_ptr...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `bool`

```

    bool operator==(const BitmapType &other) const;

```

[↑ Back to docs](bitmap_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `const`

```
public:
    static constexpr int8_t UNIT_BITS = 64;
    static constexpr int8_t UNIT_BYTES = 8;
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `constexpr`

```
public:
    static constexpr int8_t UNIT_BITS = 64;
    static constexpr int8_t UNIT_BYTES = 8;
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `count`

```

    static inline uint64_t UnitCount(uint64_t bit_count) { return (bit_count + (UNIT_BITS - 1)) / UNIT_BITS; }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `cstdint`

```
#include "parser_assert.h"
#include <cstdint>
#include <string>
```

[↑ Back to docs](bitmap_type_h_docs.md)


## D

### `default`

```
public:
    BitmapType() = default;

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `delete`

```
        if (count != 0) {
            delete[] ptr;
            ptr = nullptr;
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `destructor`

```

    // The bitmap_ptr will also be freed by BitmapType's destructor.
    inline BitmapType(uint64_t *bitmap_ptr, uint64_t bit_count) : ptr(bitmap_ptr...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bitmap_type_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `explicit`

```

    explicit inline BitmapType(uint64_t bit_count) { Initialize(bit_count); }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `freed`

```

    // The bitmap_ptr will also be freed by BitmapType's destructor.
    inline BitmapType(uint64_t *bitmap_ptr, uint64_t bit_count) : ptr(bitmap_ptr...
```

[↑ Back to docs](bitmap_type_h_docs.md)


## G

### `GetBit`

```

    bool GetBit(uint64_t row_index) const;

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `Initialize`

```

    explicit inline BitmapType(uint64_t bit_count) { Initialize(bit_count); }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `include`

```

#include "parser_assert.h"
#include <cstdint>
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `inline`

```

    static inline uint64_t UnitCount(uint64_t bit_count) { return (bit_count + (UNIT_BITS - 1)) / UNIT_BITS; }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `int8_t`

```
public:
    static constexpr int8_t UNIT_BITS = 64;
    static constexpr int8_t UNIT_BYTES = 8;
```

[↑ Back to docs](bitmap_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bitmap_type_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string ToString() const {
        if (ptr == nullptr || count == 0) {
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `noexcept`

```

    BitmapType(BitmapType &&other) noexcept;

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `nullptr`

```
public:
    uint64_t *ptr{nullptr};
    uint64_t count{0}; // bit count of the bitmap
```

[↑ Back to docs](bitmap_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `operator`

```

    BitmapType &operator=(const BitmapType &other);

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `other`

```

    BitmapType(const BitmapType &other);

```

[↑ Back to docs](bitmap_type_h_docs.md)


## P

### `parser_assert`

```

#include "parser_assert.h"
#include <cstdint>
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `ptr`

```
public:
    uint64_t *ptr{nullptr};
    uint64_t count{0}; // bit count of the bitmap
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `public`

```
struct BitmapType {
public:
    static constexpr int8_t UNIT_BITS = 64;
```

[↑ Back to docs](bitmap_type_h_docs.md)


## R

### `Reset`

```

    inline ~BitmapType() { Reset(); }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `result`

```

        std::string result = "[";
        for (uint64_t i = 0; i < count; ++i) {
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `return`

```

    static inline uint64_t UnitCount(uint64_t bit_count) { return (bit_count + (UNIT_BITS - 1)) / UNIT_BITS; }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `row_index`

```

    bool GetBit(uint64_t row_index) const;

```

[↑ Back to docs](bitmap_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `SetBit`

```

    void SetBit(uint64_t row_index, bool value);

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `static`

```
public:
    static constexpr int8_t UNIT_BITS = 64;
    static constexpr int8_t UNIT_BYTES = 8;
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `std`

```
#include "parser_assert.h"
#include <cstdint>
#include <string>
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `string`

```
#include <cstdint>
#include <string>

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `struct`

```

struct BitmapType {
public:
```

[↑ Back to docs](bitmap_type_h_docs.md)


## T

### `The`

```

    // The bitmap_ptr will also be freed by BitmapType's destructor.
    inline BitmapType(uint64_t *bitmap_ptr, uint64_t bit_count) : ptr(bitmap_ptr...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const {
        if (ptr == nullptr || count == 0) {
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)


## U

### `UNIT_BITS`

```
public:
    static constexpr int8_t UNIT_BITS = 64;
    static constexpr int8_t UNIT_BYTES = 8;
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `UNIT_BYTES`

```
    static constexpr int8_t UNIT_BITS = 64;
    static constexpr int8_t UNIT_BYTES = 8;

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `UnitCount`

```

    static inline uint64_t UnitCount(uint64_t bit_count) { return (bit_count + (UNIT_BITS - 1)) / UNIT_BITS; }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `uint64_t`

```

    static inline uint64_t UnitCount(uint64_t bit_count) { return (bit_count + (UNIT_BITS - 1)) / UNIT_BITS; }

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `value`

```

    void SetBit(uint64_t row_index, bool value);

```

[↑ Back to docs](bitmap_type_h_docs.md)

### `void`

```

    void Initialize(uint64_t bit_count);

```

[↑ Back to docs](bitmap_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `will`

```

    // The bitmap_ptr will also be freed by BitmapType's destructor.
    inline BitmapType(uint64_t *bitmap_ptr, uint64_t bit_count) : ptr(bitmap_ptr...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
