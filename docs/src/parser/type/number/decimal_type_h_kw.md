# Keywords Index: decimal_type.h

**Source:** `src/parser/type/number/decimal_type.h`
**Total Keywords:** 135

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `Add`

```

        // Add decimal point (assuming scale of 2)
        if (result.length() <= 2) {
```

[↑ Back to docs](decimal_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_type_h_docs.md)

### `abs_lower`

```
        int64_t abs_upper = upper;
        int64_t abs_lower = lower;

```

[↑ Back to docs](decimal_type_h_docs.md)

### `abs_upper`

```
        bool is_negative = false;
        int64_t abs_upper = upper;
        int64_t abs_lower = lower;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_type_h_docs.md)

### `arithmetic`

```
            // For simplicity, just use the lower part if upper is non-zero
            // A full implementation would handle the full 128-bit arithme...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `assumes`

```

        // Convert to string (simplified - assumes scale of 2 for demonstration)
        std::string result;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `assuming`

```

        // Add decimal point (assuming scale of 2)
        if (result.length() <= 2) {
```

[↑ Back to docs](decimal_type_h_docs.md)

### `auto`

```

    [[nodiscard]] auto GetHash() const { return std::hash<int64_t>{}(upper) ^ std::hash<int64_t>{}(lower); }

```

[↑ Back to docs](decimal_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `bit`

```
        // For decimal type, we need to handle the precision and scale
        // This is a simplified implementation that treats it as a 128-bit inte...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `bool`

```

    bool operator==(const DecimalType &other) const {
        if (this == &other)
```

[↑ Back to docs](decimal_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `Convert`

```

        // Convert to string (simplified - assumes scale of 2 for demonstration)
        std::string result;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `complement`

```
            is_negative = true;
            // Two's complement negation
            abs_lower = ~lower + 1;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `const`

```

    bool operator==(const DecimalType &other) const {
        if (this == &other)
```

[↑ Back to docs](decimal_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_type_h_docs.md)


## D

### `DecimalType`

```

struct DecimalType {
public:
```

[↑ Back to docs](decimal_type_h_docs.md)

### `decimal`

```
    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
        // This is a si...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `default`

```
public:
    DecimalType() = default;

```

[↑ Back to docs](decimal_type_h_docs.md)

### `demonstration`

```

        // Convert to string (simplified - assumes scale of 2 for demonstration)
        std::string result;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](decimal_type_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `else`

```
            result = std::to_string(abs_upper) + std::to_string(value);
        } else {
            result = std::to_string(value);
```

[↑ Back to docs](decimal_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_type_h_docs.md)


## F

### `For`

```
    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
        // This is a si...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `false`

```
        // Handle negative numbers
        bool is_negative = false;
        int64_t abs_upper = upper;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `full`

```
            // For simplicity, just use the lower part if upper is non-zero
            // A full implementation would handle the full 128-bit arithme...
```

[↑ Back to docs](decimal_type_h_docs.md)


## G

### `GetHash`

```

    [[nodiscard]] auto GetHash() const { return std::hash<int64_t>{}(upper) ^ std::hash<int64_t>{}(lower); }

```

[↑ Back to docs](decimal_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_type_h_docs.md)


## H

### `Handle`

```

        // Handle negative numbers
        bool is_negative = false;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `handle`

```
    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
        // This is a si...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `hash`

```

    [[nodiscard]] auto GetHash() const { return std::hash<int64_t>{}(upper) ^ std::hash<int64_t>{}(lower); }

```

[↑ Back to docs](decimal_type_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `implementation`

```
        // For decimal type, we need to handle the precision and scale
        // This is a simplified implementation that treats it as a 128-bit inte...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `include`

```

#include "parser_assert.h"
#include "type/logical_type.h"
```

[↑ Back to docs](decimal_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](decimal_type_h_docs.md)

### `information`

```
        // This is a simplified implementation that treats it as a 128-bit integer
        // In a real implementation, you would need precision and s...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `inline`

```

    inline void Reset() {
        upper = 0;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `insert`

```
        } else {
            result.insert(result.length() - 2, ".");
        }
```

[↑ Back to docs](decimal_type_h_docs.md)

### `int64_t`

```

    DecimalType(int64_t val1, int64_t val2) : upper(val1), lower(val2) {}

```

[↑ Back to docs](decimal_type_h_docs.md)

### `integer`

```
        // For decimal type, we need to handle the precision and scale
        // This is a simplified implementation that treats it as a 128-bit inte...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `is_negative`

```
        // Handle negative numbers
        bool is_negative = false;
        int64_t abs_upper = upper;
```

[↑ Back to docs](decimal_type_h_docs.md)


## J

### `just`

```
        if (abs_upper != 0) {
            // For simplicity, just use the lower part if upper is non-zero
            // A full implementation would h...
```

[↑ Back to docs](decimal_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_type_h_docs.md)

### `length`

```
        // Add decimal point (assuming scale of 2)
        if (result.length() <= 2) {
            result = "0." + std::string(2 - result.length(), '0...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](decimal_type_h_docs.md)

### `logical_type`

```
#include "parser_assert.h"
#include "type/logical_type.h"

```

[↑ Back to docs](decimal_type_h_docs.md)

### `lower`

```

    DecimalType(int64_t val1, int64_t val2) : upper(val1), lower(val2) {}

```

[↑ Back to docs](decimal_type_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](decimal_type_h_docs.md)

### `need`

```
    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
        // This is a si...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `negation`

```
            is_negative = true;
            // Two's complement negation
            abs_lower = ~lower + 1;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `negative`

```

        // Handle negative numbers
        bool is_negative = false;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
```

[↑ Back to docs](decimal_type_h_docs.md)

### `non`

```
        if (abs_upper != 0) {
            // For simplicity, just use the lower part if upper is non-zero
            // A full implementation would h...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `numbers`

```

        // Handle negative numbers
        bool is_negative = false;
```

[↑ Back to docs](decimal_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](decimal_type_h_docs.md)

### `operator`

```

    bool operator==(const DecimalType &other) const {
        if (this == &other)
```

[↑ Back to docs](decimal_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `other`

```

    bool operator==(const DecimalType &other) const {
        if (this == &other)
```

[↑ Back to docs](decimal_type_h_docs.md)


## P

### `parser_assert`

```

#include "parser_assert.h"
#include "type/logical_type.h"
```

[↑ Back to docs](decimal_type_h_docs.md)

### `part`

```
        if (abs_upper != 0) {
            // For simplicity, just use the lower part if upper is non-zero
            // A full implementation would h...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `point`

```

        // Add decimal point (assuming scale of 2)
        if (result.length() <= 2) {
```

[↑ Back to docs](decimal_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](decimal_type_h_docs.md)

### `precision`

```
    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
        // This is a si...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `public`

```
struct DecimalType {
public:
    DecimalType() = default;
```

[↑ Back to docs](decimal_type_h_docs.md)


## R

### `Reset`

```

    inline void Reset() {
        upper = 0;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `real`

```
        // This is a simplified implementation that treats it as a 128-bit integer
        // In a real implementation, you would need precision and s...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `result`

```
        // Convert to string (simplified - assumes scale of 2 for demonstration)
        std::string result;
        uint64_t value = static_cast<uint...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `return`

```
        if (this == &other)
            return true;
        return other.upper == upper && other.lower == lower;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](decimal_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `scale`

```
    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
        // This is a si...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `simplicity`

```
        if (abs_upper != 0) {
            // For simplicity, just use the lower part if upper is non-zero
            // A full implementation would h...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `simplified`

```
        // For decimal type, we need to handle the precision and scale
        // This is a simplified implementation that treats it as a 128-bit inte...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `static_cast`

```
        std::string result;
        uint64_t value = static_cast<uint64_t>(abs_lower);
        if (abs_upper != 0) {
```

[↑ Back to docs](decimal_type_h_docs.md)

### `std`

```

    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
```

[↑ Back to docs](decimal_type_h_docs.md)

### `string`

```

    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
```

[↑ Back to docs](decimal_type_h_docs.md)

### `struct`

```

struct DecimalType {
public:
```

[↑ Back to docs](decimal_type_h_docs.md)


## T

### `This`

```
        // For decimal type, we need to handle the precision and scale
        // This is a simplified implementation that treats it as a 128-bit inte...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const {
        // For decimal type, we need to handle the precision and scale
```

[↑ Back to docs](decimal_type_h_docs.md)

### `Two`

```
            is_negative = true;
            // Two's complement negation
            abs_lower = ~lower + 1;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `that`

```
        // For decimal type, we need to handle the precision and scale
        // This is a simplified implementation that treats it as a 128-bit inte...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `to_string`

```
            // A full implementation would handle the full 128-bit arithmetic
            result = std::to_string(abs_upper) + std::to_string(value);
...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `treats`

```
        // For decimal type, we need to handle the precision and scale
        // This is a simplified implementation that treats it as a 128-bit inte...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `true`

```
        if (this == &other)
            return true;
        return other.upper == upper && other.lower == lower;
```

[↑ Back to docs](decimal_type_h_docs.md)

### `type`

```
#include "parser_assert.h"
#include "type/logical_type.h"

```

[↑ Back to docs](decimal_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_type_h_docs.md)

### `uint64_t`

```
        std::string result;
        uint64_t value = static_cast<uint64_t>(abs_lower);
        if (abs_upper != 0) {
```

[↑ Back to docs](decimal_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_type_h_docs.md)

### `upper`

```

    DecimalType(int64_t val1, int64_t val2) : upper(val1), lower(val2) {}

```

[↑ Back to docs](decimal_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](decimal_type_h_docs.md)

### `val1`

```

    DecimalType(int64_t val1, int64_t val2) : upper(val1), lower(val2) {}

```

[↑ Back to docs](decimal_type_h_docs.md)

### `val2`

```

    DecimalType(int64_t val1, int64_t val2) : upper(val1), lower(val2) {}

```

[↑ Back to docs](decimal_type_h_docs.md)

### `value`

```
        std::string result;
        uint64_t value = static_cast<uint64_t>(abs_lower);
        if (abs_upper != 0) {
```

[↑ Back to docs](decimal_type_h_docs.md)

### `void`

```

    inline void Reset() {
        upper = 0;
```

[↑ Back to docs](decimal_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `would`

```
        // This is a simplified implementation that treats it as a 128-bit integer
        // In a real implementation, you would need precision and s...
```

[↑ Back to docs](decimal_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](decimal_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](decimal_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](decimal_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](decimal_type_h_docs.md)


## Z

### `zero`

```
        if (abs_upper != 0) {
            // For simplicity, just use the lower part if upper is non-zero
            // A full implementation would h...
```

[↑ Back to docs](decimal_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
