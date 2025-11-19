# Keywords Index: huge_int.h

**Source:** `src/parser/type/number/huge_int.h`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](huge_int_h_docs.md)

### `Add`

```

        // Add digit to result
        result = char('0' + remainder) + result;
```

[↑ Back to docs](huge_int_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](huge_int_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](huge_int_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](huge_int_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](huge_int_h_docs.md)

### `assumed`

```

    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
```

[↑ Back to docs](huge_int_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](huge_int_h_docs.md)

### `base`

```

    // Convert to string using base 10
    std::string result;
```

[↑ Back to docs](huge_int_h_docs.md)

### `bit`

```

    // Handle the case where we have a 128-bit number
    while (work_upper != 0 || work_lower != 0) {
```

[↑ Back to docs](huge_int_h_docs.md)

### `bool`

```

    inline bool operator==(const HugeInt &other) const {
        if (this == &other)
```

[↑ Back to docs](huge_int_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](huge_int_h_docs.md)

### `Combine`

```

        // Combine remainder with lower part and divide
        // This handles the carry from upper to lower
```

[↑ Back to docs](huge_int_h_docs.md)

### `Convert`

```

    // Convert to string using base 10
    std::string result;
```

[↑ Back to docs](huge_int_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `can`

```

    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
```

[↑ Back to docs](huge_int_h_docs.md)

### `carry`

```
        // Combine remainder with lower part and divide
        // This handles the carry from upper to lower
        uint64_t temp = (remainder << 32...
```

[↑ Back to docs](huge_int_h_docs.md)

### `case`

```
std::string HugeInt::ToString() const {
    // Handle special case of zero
    if (upper == 0 && lower == 0) {
```

[↑ Back to docs](huge_int_h_docs.md)

### `char`

```
        // Add digit to result
        result = char('0' + remainder) + result;
    }
```

[↑ Back to docs](huge_int_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)

### `const`

```

    explicit constexpr HugeInt(int64_t upper, int64_t lower) : upper(upper), lower(lower) {}

```

[↑ Back to docs](huge_int_h_docs.md)

### `constexpr`

```

    explicit constexpr HugeInt(int64_t upper, int64_t lower) : upper(upper), lower(lower) {}

```

[↑ Back to docs](huge_int_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](huge_int_h_docs.md)


## D

### `Divide`

```
    while (work_upper != 0 || work_lower != 0) {
        // Divide the 128-bit number by 10
        uint64_t remainder = 0;
```

[↑ Back to docs](huge_int_h_docs.md)

### `default`

```
public:
    HugeInt() = default;

```

[↑ Back to docs](huge_int_h_docs.md)

### `digit`

```

        // Add digit to result
        result = char('0' + remainder) + result;
```

[↑ Back to docs](huge_int_h_docs.md)

### `directly`

```

    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
```

[↑ Back to docs](huge_int_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](huge_int_h_docs.md)

### `divide`

```

        // Combine remainder with lower part and divide
        // This handles the carry from upper to lower
```

[↑ Back to docs](huge_int_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](huge_int_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)

### `explicit`

```

    explicit constexpr HugeInt(int64_t upper, int64_t lower) : upper(upper), lower(lower) {}

```

[↑ Back to docs](huge_int_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](huge_int_h_docs.md)


## F

### `false`

```
            return true;
        return false;
    }
```

[↑ Back to docs](huge_int_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](huge_int_h_docs.md)

### `from`

```
        // Combine remainder with lower part and divide
        // This handles the carry from upper to lower
        uint64_t temp = (remainder << 32...
```

[↑ Back to docs](huge_int_h_docs.md)


## G

### `GetHash`

```

    [[nodiscard]] uint64_t GetHash() const { return std::hash<int64_t>{}(upper) ^ std::hash<int64_t>{}(lower); }

```

[↑ Back to docs](huge_int_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](huge_int_h_docs.md)


## H

### `Handle`

```
std::string HugeInt::ToString() const {
    // Handle special case of zero
    if (upper == 0 && lower == 0) {
```

[↑ Back to docs](huge_int_h_docs.md)

### `HugeInt`

```

struct HugeInt {
public:
```

[↑ Back to docs](huge_int_h_docs.md)

### `handles`

```
        // Combine remainder with lower part and divide
        // This handles the carry from upper to lower
        uint64_t temp = (remainder << 32...
```

[↑ Back to docs](huge_int_h_docs.md)

### `hash`

```

    [[nodiscard]] uint64_t GetHash() const { return std::hash<int64_t>{}(upper) ^ std::hash<int64_t>{}(lower); }

```

[↑ Back to docs](huge_int_h_docs.md)

### `have`

```

    // Handle the case where we have a 128-bit number
    while (work_upper != 0 || work_lower != 0) {
```

[↑ Back to docs](huge_int_h_docs.md)

### `high_remainder`

```
        uint64_t temp = (remainder << 32) | (work_lower >> 32);
        uint64_t high_remainder = temp % 10;
        work_lower = ((temp / 10) << 32) ...
```

[↑ Back to docs](huge_int_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](huge_int_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](huge_int_h_docs.md)

### `include`

```

#include "parser_assert.h"

```

[↑ Back to docs](huge_int_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](huge_int_h_docs.md)

### `inline`

```

    inline bool operator==(const HugeInt &other) const {
        if (this == &other)
```

[↑ Back to docs](huge_int_h_docs.md)

### `int64_t`

```

    explicit constexpr HugeInt(int64_t upper, int64_t lower) : upper(upper), lower(lower) {}

```

[↑ Back to docs](huge_int_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](huge_int_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](huge_int_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](huge_int_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](huge_int_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](huge_int_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](huge_int_h_docs.md)

### `lower`

```

    explicit constexpr HugeInt(int64_t upper, int64_t lower) : upper(upper), lower(lower) {}

```

[↑ Back to docs](huge_int_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](huge_int_h_docs.md)

### `negative`

```

    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
```

[↑ Back to docs](huge_int_h_docs.md)

### `nodiscard`

```
public:
    [[nodiscard]] inline std::string ToString() const;

```

[↑ Back to docs](huge_int_h_docs.md)

### `non`

```

    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
```

[↑ Back to docs](huge_int_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)

### `number`

```

    // Handle the case where we have a 128-bit number
    while (work_upper != 0 || work_lower != 0) {
```

[↑ Back to docs](huge_int_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](huge_int_h_docs.md)

### `operator`

```

    inline bool operator==(const HugeInt &other) const {
        if (this == &other)
```

[↑ Back to docs](huge_int_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `other`

```

    inline bool operator==(const HugeInt &other) const {
        if (this == &other)
```

[↑ Back to docs](huge_int_h_docs.md)


## P

### `parser_assert`

```

#include "parser_assert.h"

```

[↑ Back to docs](huge_int_h_docs.md)

### `part`

```

        // Divide upper part
        if (work_upper != 0) {
```

[↑ Back to docs](huge_int_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](huge_int_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](huge_int_h_docs.md)

### `public`

```
struct HugeInt {
public:
    HugeInt() = default;
```

[↑ Back to docs](huge_int_h_docs.md)


## R

### `Reset`

```

    inline void Reset() {
        upper = 0;
```

[↑ Back to docs](huge_int_h_docs.md)

### `remainder`

```
        // Divide the 128-bit number by 10
        uint64_t remainder = 0;

```

[↑ Back to docs](huge_int_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](huge_int_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `result`

```
    // Convert to string using base 10
    std::string result;

```

[↑ Back to docs](huge_int_h_docs.md)

### `return`

```
        if (this == &other)
            return true;
        return other.upper == upper && other.lower == lower;
```

[↑ Back to docs](huge_int_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](huge_int_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](huge_int_h_docs.md)

### `Since`

```

    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
```

[↑ Back to docs](huge_int_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](huge_int_h_docs.md)

### `special`

```
std::string HugeInt::ToString() const {
    // Handle special case of zero
    if (upper == 0 && lower == 0) {
```

[↑ Back to docs](huge_int_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](huge_int_h_docs.md)

### `static_cast`

```
    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
    u...
```

[↑ Back to docs](huge_int_h_docs.md)

### `std`

```
public:
    [[nodiscard]] inline std::string ToString() const;

```

[↑ Back to docs](huge_int_h_docs.md)

### `string`

```
public:
    [[nodiscard]] inline std::string ToString() const;

```

[↑ Back to docs](huge_int_h_docs.md)

### `struct`

```

struct HugeInt {
public:
```

[↑ Back to docs](huge_int_h_docs.md)


## T

### `This`

```
        // Combine remainder with lower part and divide
        // This handles the carry from upper to lower
        uint64_t temp = (remainder << 32...
```

[↑ Back to docs](huge_int_h_docs.md)

### `ToString`

```
public:
    [[nodiscard]] inline std::string ToString() const;

```

[↑ Back to docs](huge_int_h_docs.md)

### `temp`

```
        // This handles the carry from upper to lower
        uint64_t temp = (remainder << 32) | (work_lower >> 32);
        uint64_t high_remainder ...
```

[↑ Back to docs](huge_int_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](huge_int_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)

### `true`

```
        if (this == &other)
            return true;
        return other.upper == upper && other.lower == lower;
```

[↑ Back to docs](huge_int_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](huge_int_h_docs.md)

### `uint64_t`

```

    [[nodiscard]] uint64_t GetHash() const { return std::hash<int64_t>{}(upper) ^ std::hash<int64_t>{}(lower); }

```

[↑ Back to docs](huge_int_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](huge_int_h_docs.md)

### `upper`

```

    explicit constexpr HugeInt(int64_t upper, int64_t lower) : upper(upper), lower(lower) {}

```

[↑ Back to docs](huge_int_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)

### `using`

```

    // Convert to string using base 10
    std::string result;
```

[↑ Back to docs](huge_int_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](huge_int_h_docs.md)

### `values`

```

    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
```

[↑ Back to docs](huge_int_h_docs.md)

### `void`

```

    inline void Reset() {
        upper = 0;
```

[↑ Back to docs](huge_int_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](huge_int_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](huge_int_h_docs.md)

### `where`

```

    // Handle the case where we have a 128-bit number
    while (work_upper != 0 || work_lower != 0) {
```

[↑ Back to docs](huge_int_h_docs.md)

### `while`

```
    // Handle the case where we have a 128-bit number
    while (work_upper != 0 || work_lower != 0) {
        // Divide the 128-bit number by 10
```

[↑ Back to docs](huge_int_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)

### `work`

```

    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
```

[↑ Back to docs](huge_int_h_docs.md)

### `work_lower`

```
    uint64_t work_upper = static_cast<uint64_t>(upper);
    uint64_t work_lower = static_cast<uint64_t>(lower);

```

[↑ Back to docs](huge_int_h_docs.md)

### `work_upper`

```
    // Since HugeInt is assumed to be non-negative, we can work directly with the values
    uint64_t work_upper = static_cast<uint64_t>(upper);
    u...
```

[↑ Back to docs](huge_int_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](huge_int_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](huge_int_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](huge_int_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](huge_int_h_docs.md)


## Z

### `zero`

```
std::string HugeInt::ToString() const {
    // Handle special case of zero
    if (upper == 0 && lower == 0) {
```

[↑ Back to docs](huge_int_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
