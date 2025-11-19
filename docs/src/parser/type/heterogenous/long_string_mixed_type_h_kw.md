# Keywords Index: long_string_mixed_type.h

**Source:** `src/parser/type/heterogenous/long_string_mixed_type.h`
**Total Keywords:** 103

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `BaseMixedType`

```

struct __attribute__((packed)) LongStrMixedType : public BaseMixedType {
public:
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `base_mixed_type`

```

#include "base_mixed_type.h"
#include <cstdint>
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `bool`

```
public:
    bool Equal(const std::string &input);

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `bytes`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `char`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `computation`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `const`

```

    LongStrMixedType(const LongStrMixedType &from) = delete;

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `cstdint`

```
#include "base_mixed_type.h"
#include <cstdint>

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## D

### `delete`

```

    LongStrMixedType(const LongStrMixedType &from) = delete;

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## E

### `Equal`

```
public:
    bool Equal(const std::string &input);

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## F

### `false`

```

    inline void Reset(bool in_constructor = false) {
        if (in_constructor) {
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `from`

```

    LongStrMixedType(const LongStrMixedType &from) = delete;

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## H

### `header`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `in_constructor`

```

    inline void Reset(bool in_constructor = false) {
        if (in_constructor) {
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `include`

```

#include "base_mixed_type.h"
#include <cstdint>
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `inline`

```

    inline void Reset(bool in_constructor = false) {
        if (in_constructor) {
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `input`

```
public:
    bool Equal(const std::string &input);

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `LOG_TRACE`

```
        if (ptr != nullptr) {
            //            LOG_TRACE("Release the long str ptr");
            delete[] ptr;
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `LONG_STR_HEADER`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `LongStrMixedType`

```

struct __attribute__((packed)) LongStrMixedType : public BaseMixedType {
public:
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `length`

```
            ptr = nullptr;
            length = 0;
            return;
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `long`

```
        if (ptr != nullptr) {
            //            LOG_TRACE("Release the long str ptr");
            delete[] ptr;
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## M

### `Max`

```
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint16_t len...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `MixedValueType`

```
public:
    LongStrMixedType() : BaseMixedType(MixedValueType::kLongStr) {}

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `nullptr`

```
        if (in_constructor) {
            ptr = nullptr;
            length = 0;
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `operator`

```

    LongStrMixedType &operator=(const LongStrMixedType &from) = delete;

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## P

### `packed`

```

struct __attribute__((packed)) LongStrMixedType : public BaseMixedType {
public:
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `ptr`

```
        if (in_constructor) {
            ptr = nullptr;
            length = 0;
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `public`

```

struct __attribute__((packed)) LongStrMixedType : public BaseMixedType {
public:
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## R

### `Release`

```
        if (ptr != nullptr) {
            //            LOG_TRACE("Release the long str ptr");
            delete[] ptr;
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `Reset`

```

    inline void Reset(bool in_constructor = false) {
        if (in_constructor) {
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `return`

```
            length = 0;
            return;
        }
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `shortcut`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `some`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `std`

```
#include "base_mixed_type.h"
#include <cstdint>

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `store`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `string`

```
public:
    bool Equal(const std::string &input);

```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `struct`

```

struct __attribute__((packed)) LongStrMixedType : public BaseMixedType {
public:
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `uint16_t`

```
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint16_t len...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `used`

```
public:
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `void`

```

    inline void Reset(bool in_constructor = false) {
        if (in_constructor) {
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `will`

```
    char header[BaseMixedType::LONG_STR_HEADER]{}; // 5 bytes is used to store the header of the string to shortcut some computation.
    uint16_t len...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


## _

### `__attribute__`

```

struct __attribute__((packed)) LongStrMixedType : public BaseMixedType {
public:
```

[↑ Back to docs](long_string_mixed_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
