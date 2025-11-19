# Keywords Index: bitmap_type.cpp

**Source:** `src/parser/type/complex/bitmap_type.cpp`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `allowed`

```
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initialize it.");
    ParserAssert(bit_count > 0, "Empty b...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `already`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `BitmapType`

```

BitmapType::BitmapType(const BitmapType &other) : count(other.count) {
    uint64_t unit_count = UnitCount(count);
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `been`

```
bool BitmapType::GetBit(uint64_t row_index) const {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been i...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `before`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `bit_count`

```

void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initial...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `bitmap`

```
#if 0
#include "bitmap_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `bitmap_type`

```
#if 0
#include "bitmap_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `bool`

```

bool BitmapType::operator==(const BitmapType &other) const {
    if (this == &other)
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Check`

```
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = Unit...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Copy`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `capacity`

```
bool BitmapType::GetBit(uint64_t row_index) const {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been i...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `char`

```
    ptr = new uint64_t[unit_count]{0};
    memcpy((char *)ptr, (char *)(other.ptr), unit_count * UNIT_BYTES);
}
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `const`

```

BitmapType::BitmapType(const BitmapType &other) : count(other.count) {
    uint64_t unit_count = UnitCount(count);
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `count`

```

BitmapType::BitmapType(const BitmapType &other) : count(other.count) {
    uint64_t unit_count = UnitCount(count);
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `cstring`

```

#include <cstring>

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `current`

```
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = Unit...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `current_unit_count`

```
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = UnitCount(this->count);
  ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## E

### `Empty`

```
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initialize it.");
    ParserAssert(bit_count > 0, "Empty b...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `else`

```
        ptr[unit_index] |= ((uint64_t(1)) << index_in_u64);
    } else {
        // Set false
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `endif`

```
} // namespace infinity
#endif
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `exceeds`

```
bool BitmapType::GetBit(uint64_t row_index) const {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been i...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## F

### `false`

```
    if (this->count != other.count)
        return false;

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## G

### `GetBit`

```

bool BitmapType::GetBit(uint64_t row_index) const {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## H

### `hasn`

```
bool BitmapType::GetBit(uint64_t row_index) const {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been i...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Initialize`

```

void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initial...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `include`

```
#if 0
#include "bitmap_type.h"
#include "parser_assert.h"
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `index`

```

bool BitmapType::GetBit(uint64_t row_index) const {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `index_in_u64`

```
    uint64_t unit_index = row_index / UNIT_BITS;
    size_t index_in_u64 = row_index - unit_index * UNIT_BITS;
    return ptr[unit_index] & ((uint64_t...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `initialize`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `initialized`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `isn`

```
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initialize it.");
    ParserAssert(bit_count > 0, "Empty b...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
#if 0
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `memcpy`

```
    ptr = new uint64_t[unit_count]{0};
    memcpy((char *)ptr, (char *)(other.ptr), unit_count * UNIT_BYTES);
}
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `memory`

```
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = Unit...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## N

### `Need`

```
    if (count > 0) {
        // Need to release current ptr.
        Reset();
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `new`

```

    ptr = new uint64_t[unit_count]{0};
    memcpy((char *)ptr, (char *)(other.ptr), unit_count * UNIT_BYTES);
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `noexcept`

```

BitmapType::BitmapType(BitmapType &&other) noexcept : ptr(other.ptr), count(other.count) {
    other.ptr = nullptr;
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `nullptr`

```
BitmapType::BitmapType(BitmapType &&other) noexcept : ptr(other.ptr), count(other.count) {
    other.ptr = nullptr;
    other.count = 0;
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `one`

```
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = Unit...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `operator`

```

BitmapType &BitmapType::operator=(const BitmapType &other) {
    if (this == &other)
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `other`

```

BitmapType::BitmapType(const BitmapType &other) : count(other.count) {
    uint64_t unit_count = UnitCount(count);
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## P

### `ParserAssert`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Please`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `parser_assert`

```
#include "bitmap_type.h"
#include "parser_assert.h"

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `ptr`

```

    ptr = new uint64_t[unit_count]{0};
    memcpy((char *)ptr, (char *)(other.ptr), unit_count * UNIT_BYTES);
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## R

### `Reset`

```
    if (this->count > 0) {
        Reset();
    }
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Row`

```
bool BitmapType::GetBit(uint64_t row_index) const {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been i...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `release`

```
    if (count > 0) {
        // Need to release current ptr.
        Reset();
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `reset`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `return`

```
    if (this == &other)
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `reuse`

```
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = Unit...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `row_index`

```

bool BitmapType::GetBit(uint64_t row_index) const {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Set`

```

void BitmapType::SetBit(uint64_t row_index, bool value) {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `SetBit`

```

void BitmapType::SetBit(uint64_t row_index, bool value) {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `same`

```
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = Unit...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `size`

```
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = Unit...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `size_t`

```
    uint64_t unit_index = row_index / UNIT_BITS;
    size_t index_in_u64 = row_index - unit_index * UNIT_BITS;
    return ptr[unit_index] & ((uint64_t...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## T

### `The`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `target_unit_count`

```
    uint64_t current_unit_count = UnitCount(this->count);
    uint64_t target_unit_count = UnitCount(other.count);
    if (current_unit_count == targe...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `then`

```
        return *this;
    // Check if other memory size is same as current one, then reuse current memory space
    uint64_t current_unit_count = Unit...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `true`

```
    if (this == &other)
        return true;
    if (this->count != other.count)
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## U

### `UNIT_BITS`

```
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been initialized.");
    uint64_t unit_index = row_index /...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `UNIT_BYTES`

```
    ptr = new uint64_t[unit_count]{0};
    memcpy((char *)ptr, (char *)(other.ptr), unit_count * UNIT_BYTES);
}
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `UnitCount`

```
BitmapType::BitmapType(const BitmapType &other) : count(other.count) {
    uint64_t unit_count = UnitCount(count);

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `uint64_t`

```
BitmapType::BitmapType(const BitmapType &other) : count(other.count) {
    uint64_t unit_count = UnitCount(count);

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `unit_count`

```
BitmapType::BitmapType(const BitmapType &other) : count(other.count) {
    uint64_t unit_count = UnitCount(count);

```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `unit_index`

```
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't been initialized.");
    uint64_t unit_index = row_index /...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `value`

```

void BitmapType::SetBit(uint64_t row_index, bool value) {
    ParserAssert(row_index < count, "Row index exceeds the bitmap capacity or bitmap hasn't...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `void`

```

void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initial...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `was`

```
void BitmapType::Initialize(uint64_t bit_count) {
    ParserAssert(count == 0, "The bitmap was already initialized. Please reset it before re-initiali...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_type_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_type_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
