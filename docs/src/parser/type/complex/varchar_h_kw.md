# Keywords Index: varchar.h

**Source:** `src/parser/type/complex/varchar.h`
**Total Keywords:** 106

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](varchar_h_docs.md)

### `bit`

```
constexpr uint64_t VARCHAR_INLINE_LENGTH = 13;
constexpr uint64_t VARCHAR_LENGTH_LIMIT = 16UL * 1024UL * 1024UL - 1UL; // 24 bit or 16MB

```

[↑ Back to docs](varchar_h_docs.md)

### `bool`

```

    bool operator==(const Varchar &other) const = delete;

```

[↑ Back to docs](varchar_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_h_docs.md)

### `char`

```

// varchar related constants
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
```

[↑ Back to docs](varchar_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](varchar_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)

### `const`

```

// varchar related constants
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
```

[↑ Back to docs](varchar_h_docs.md)

### `constants`

```

// varchar related constants
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
```

[↑ Back to docs](varchar_h_docs.md)

### `constexpr`

```
// varchar related constants
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
constexpr uint64_t VARCHAR_INLINE_LENGTH = 13;
```

[↑ Back to docs](varchar_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_h_docs.md)


## D

### `data_`

```
struct InlineVarchar {
    char data_[VARCHAR_INLINE_LENGTH]{};
};
```

[↑ Back to docs](varchar_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](varchar_h_docs.md)

### `delete`

```

    bool operator==(const Varchar &other) const = delete;

```

[↑ Back to docs](varchar_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](varchar_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](varchar_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)

### `explicit`

```
struct Varchar {
    explicit Varchar(const uint64_t length = 0) : length_(length) { this->short_ = {}; }

```

[↑ Back to docs](varchar_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)

### `file_offset_`

```
    char prefix_[VARCHAR_PREFIX_LENGTH]{};
    uint64_t file_offset_{0};
};
```

[↑ Back to docs](varchar_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_h_docs.md)

### `InlineVarchar`

```

struct InlineVarchar {
    char data_[VARCHAR_INLINE_LENGTH]{};
```

[↑ Back to docs](varchar_h_docs.md)

### `IsInlined`

```

    [[nodiscard]] inline bool IsInlined() const { return length_ <= VARCHAR_INLINE_LENGTH; }

```

[↑ Back to docs](varchar_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](varchar_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](varchar_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](varchar_h_docs.md)

### `inline`

```

    [[nodiscard]] inline bool IsInlined() const { return length_ <= VARCHAR_INLINE_LENGTH; }

```

[↑ Back to docs](varchar_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_h_docs.md)

### `length`

```
struct Varchar {
    explicit Varchar(const uint64_t length = 0) : length_(length) { this->short_ = {}; }

```

[↑ Back to docs](varchar_h_docs.md)

### `length_`

```
struct Varchar {
    explicit Varchar(const uint64_t length = 0) : length_(length) { this->short_ = {}; }

```

[↑ Back to docs](varchar_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](varchar_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](varchar_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline bool IsInlined() const { return length_ <= VARCHAR_INLINE_LENGTH; }

```

[↑ Back to docs](varchar_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](varchar_h_docs.md)

### `only`

```

    // only for unit test
    [[nodiscard]] std::string ToString() const {
```

[↑ Back to docs](varchar_h_docs.md)

### `operator`

```

    bool operator==(const Varchar &other) const = delete;

```

[↑ Back to docs](varchar_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_h_docs.md)

### `other`

```

    bool operator==(const Varchar &other) const = delete;

```

[↑ Back to docs](varchar_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](varchar_h_docs.md)

### `pack`

```

#pragma pack(1)

```

[↑ Back to docs](varchar_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](varchar_h_docs.md)

### `prefix_`

```
struct VectorVarchar {
    char prefix_[VARCHAR_PREFIX_LENGTH]{};
    uint64_t file_offset_{0};
```

[↑ Back to docs](varchar_h_docs.md)


## R

### `related`

```

// varchar related constants
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
```

[↑ Back to docs](varchar_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_h_docs.md)

### `return`

```

    [[nodiscard]] inline bool IsInlined() const { return length_ <= VARCHAR_INLINE_LENGTH; }

```

[↑ Back to docs](varchar_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](varchar_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_h_docs.md)

### `short_`

```
struct Varchar {
    explicit Varchar(const uint64_t length = 0) : length_(length) { this->short_ = {}; }

```

[↑ Back to docs](varchar_h_docs.md)

### `size_t`

```
        if (IsInlined()) {
            return std::string{short_.data_, static_cast<size_t>(length_)};
        }
```

[↑ Back to docs](varchar_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](varchar_h_docs.md)

### `static_cast`

```
        if (IsInlined()) {
            return std::string{short_.data_, static_cast<size_t>(length_)};
        }
```

[↑ Back to docs](varchar_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](varchar_h_docs.md)

### `string`

```
    // only for unit test
    [[nodiscard]] std::string ToString() const {
        if (IsInlined()) {
```

[↑ Back to docs](varchar_h_docs.md)

### `struct`

```

struct InlineVarchar {
    char data_[VARCHAR_INLINE_LENGTH]{};
```

[↑ Back to docs](varchar_h_docs.md)


## T

### `ToString`

```
    // only for unit test
    [[nodiscard]] std::string ToString() const {
        if (IsInlined()) {
```

[↑ Back to docs](varchar_h_docs.md)

### `test`

```

    // only for unit test
    [[nodiscard]] std::string ToString() const {
```

[↑ Back to docs](varchar_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_h_docs.md)

### `uint64_t`

```
// varchar related constants
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
constexpr uint64_t VARCHAR_INLINE_LENGTH = 13;
```

[↑ Back to docs](varchar_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_h_docs.md)

### `union`

```
    uint64_t length_ : 24 = 0;
    union {
        InlineVarchar short_;
```

[↑ Back to docs](varchar_h_docs.md)

### `unit`

```

    // only for unit test
    [[nodiscard]] std::string ToString() const {
```

[↑ Back to docs](varchar_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)


## V

### `VARCHAR_INLINE_LENGTH`

```
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
constexpr uint64_t VARCHAR_INLINE_LENGTH = 13;
constexpr uint64_t VARCHAR_LENGTH_LIMIT = 16UL * 1024UL *...
```

[↑ Back to docs](varchar_h_docs.md)

### `VARCHAR_LENGTH_LIMIT`

```
constexpr uint64_t VARCHAR_INLINE_LENGTH = 13;
constexpr uint64_t VARCHAR_LENGTH_LIMIT = 16UL * 1024UL * 1024UL - 1UL; // 24 bit or 16MB

```

[↑ Back to docs](varchar_h_docs.md)

### `VARCHAR_PREFIX_LENGTH`

```
// varchar related constants
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
constexpr uint64_t VARCHAR_INLINE_LENGTH = 13;
```

[↑ Back to docs](varchar_h_docs.md)

### `Varchar`

```

struct InlineVarchar {
    char data_[VARCHAR_INLINE_LENGTH]{};
```

[↑ Back to docs](varchar_h_docs.md)

### `VectorVarchar`

```

struct VectorVarchar {
    char prefix_[VARCHAR_PREFIX_LENGTH]{};
```

[↑ Back to docs](varchar_h_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](varchar_h_docs.md)

### `varchar`

```

// varchar related constants
constexpr uint64_t VARCHAR_PREFIX_LENGTH = 5;
```

[↑ Back to docs](varchar_h_docs.md)

### `vector_`

```
        InlineVarchar short_;
        VectorVarchar vector_;
    };
```

[↑ Back to docs](varchar_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](varchar_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](varchar_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](varchar_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](varchar_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](varchar_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
