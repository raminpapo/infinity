# Keywords Index: row_id.h

**Source:** `src/parser/type/complex/row_id.h`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](row_id_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](row_id_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](row_id_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](row_id_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](row_id_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](row_id_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](row_id_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](row_id_h_docs.md)

### `bool`

```

    inline bool operator<(const RowID &other) const { return value_ < other.value_; };

```

[↑ Back to docs](row_id_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](row_id_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](row_id_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](row_id_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)

### `const`

```

constexpr uint32_t INVALID_SEGMENT = std::numeric_limits<uint32_t>::max();
constexpr uint32_t INVALID_SEGMENT_OFFSET = std::numeric_limits<uint32_t>:...
```

[↑ Back to docs](row_id_h_docs.md)

### `constexpr`

```

constexpr uint32_t INVALID_SEGMENT = std::numeric_limits<uint32_t>::max();
constexpr uint32_t INVALID_SEGMENT_OFFSET = std::numeric_limits<uint32_t>:...
```

[↑ Back to docs](row_id_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](row_id_h_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](row_id_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](row_id_h_docs.md)

### `docid`

```

    inline RowID operator+(const uint32_t &docid) const { return RowID(value_ + docid); }

```

[↑ Back to docs](row_id_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](row_id_h_docs.md)

### `else`

```
            uint32_t segment_offset_;
#else
            uint32_t segment_offset_;
```

[↑ Back to docs](row_id_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](row_id_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)

### `explicit`

```

    inline explicit RowID(uint32_t segment_id, uint32_t segment_offset) : segment_offset_(segment_offset), segment_id_(segment_id) {}

```

[↑ Back to docs](row_id_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](row_id_h_docs.md)


## F

### `FromUint64`

```

    static inline RowID FromUint64(uint64_t row_id) { return RowID(row_id); }
};
```

[↑ Back to docs](row_id_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](row_id_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](row_id_h_docs.md)


## H

### `hash`

```
template <>
struct std::hash<infinity::RowID> {
    std::size_t operator()(const infinity::RowID &row_id) const noexcept { return std::hash<uint64_t>{...
```

[↑ Back to docs](row_id_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](row_id_h_docs.md)


## I

### `INVALID_SEGMENT`

```

constexpr uint32_t INVALID_SEGMENT = std::numeric_limits<uint32_t>::max();
constexpr uint32_t INVALID_SEGMENT_OFFSET = std::numeric_limits<uint32_t>:...
```

[↑ Back to docs](row_id_h_docs.md)

### `INVALID_SEGMENT_OFFSET`

```
constexpr uint32_t INVALID_SEGMENT = std::numeric_limits<uint32_t>::max();
constexpr uint32_t INVALID_SEGMENT_OFFSET = std::numeric_limits<uint32_t>::...
```

[↑ Back to docs](row_id_h_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](row_id_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](row_id_h_docs.md)

### `ifdef`

```
        struct {
#ifdef __BIG_ENDIAN__
            uint32_t segment_id_;
```

[↑ Back to docs](row_id_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](row_id_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](row_id_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](row_id_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](row_id_h_docs.md)

### `inline`

```

    inline explicit RowID(uint32_t segment_id, uint32_t segment_offset) : segment_offset_(segment_offset), segment_id_(segment_id) {}

```

[↑ Back to docs](row_id_h_docs.md)

### `int`

```

constexpr uint32_t INVALID_SEGMENT = std::numeric_limits<uint32_t>::max();
constexpr uint32_t INVALID_SEGMENT_OFFSET = std::numeric_limits<uint32_t>:...
```

[↑ Back to docs](row_id_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](row_id_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](row_id_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](row_id_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](row_id_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](row_id_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](row_id_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](row_id_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](row_id_h_docs.md)


## M

### `max`

```

constexpr uint32_t INVALID_SEGMENT = std::numeric_limits<uint32_t>::max();
constexpr uint32_t INVALID_SEGMENT_OFFSET = std::numeric_limits<uint32_t>:...
```

[↑ Back to docs](row_id_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](row_id_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](row_id_h_docs.md)

### `noexcept`

```
struct std::hash<infinity::RowID> {
    std::size_t operator()(const infinity::RowID &row_id) const noexcept { return std::hash<uint64_t>{}(row_id.ToU...
```

[↑ Back to docs](row_id_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)

### `numeric_limits`

```

constexpr uint32_t INVALID_SEGMENT = std::numeric_limits<uint32_t>::max();
constexpr uint32_t INVALID_SEGMENT_OFFSET = std::numeric_limits<uint32_t>:...
```

[↑ Back to docs](row_id_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](row_id_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](row_id_h_docs.md)

### `operator`

```

    inline bool operator<(const RowID &other) const { return value_ < other.value_; };

```

[↑ Back to docs](row_id_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](row_id_h_docs.md)

### `other`

```

    inline bool operator<(const RowID &other) const { return value_ < other.value_; };

```

[↑ Back to docs](row_id_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](row_id_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](row_id_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](row_id_h_docs.md)


## R

### `RowID`

```

struct RowID {
    RowID() : segment_offset_(INVALID_SEGMENT_OFFSET), segment_id_(INVALID_SEGMENT) {}
```

[↑ Back to docs](row_id_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](row_id_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](row_id_h_docs.md)

### `return`

```

    inline uint64_t ToUint64() const { return value_; }

```

[↑ Back to docs](row_id_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](row_id_h_docs.md)

### `row_id`

```

    inline constexpr RowID(uint64_t row_id) : value_(row_id) {}

```

[↑ Back to docs](row_id_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](row_id_h_docs.md)

### `segment_id`

```
struct RowID {
    RowID() : segment_offset_(INVALID_SEGMENT_OFFSET), segment_id_(INVALID_SEGMENT) {}

```

[↑ Back to docs](row_id_h_docs.md)

### `segment_id_`

```
struct RowID {
    RowID() : segment_offset_(INVALID_SEGMENT_OFFSET), segment_id_(INVALID_SEGMENT) {}

```

[↑ Back to docs](row_id_h_docs.md)

### `segment_offset`

```
struct RowID {
    RowID() : segment_offset_(INVALID_SEGMENT_OFFSET), segment_id_(INVALID_SEGMENT) {}

```

[↑ Back to docs](row_id_h_docs.md)

### `segment_offset_`

```
struct RowID {
    RowID() : segment_offset_(INVALID_SEGMENT_OFFSET), segment_id_(INVALID_SEGMENT) {}

```

[↑ Back to docs](row_id_h_docs.md)

### `size_t`

```
struct std::hash<infinity::RowID> {
    std::size_t operator()(const infinity::RowID &row_id) const noexcept { return std::hash<uint64_t>{}(row_id.ToU...
```

[↑ Back to docs](row_id_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](row_id_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](row_id_h_docs.md)

### `static`

```

    static inline RowID FromUint64(uint64_t row_id) { return RowID(row_id); }
};
```

[↑ Back to docs](row_id_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](row_id_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](row_id_h_docs.md)

### `struct`

```

struct RowID {
    RowID() : segment_offset_(INVALID_SEGMENT_OFFSET), segment_id_(INVALID_SEGMENT) {}
```

[↑ Back to docs](row_id_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString() const;

```

[↑ Back to docs](row_id_h_docs.md)

### `ToUint64`

```

    inline uint64_t ToUint64() const { return value_; }

```

[↑ Back to docs](row_id_h_docs.md)

### `temp`

```
    inline RowID operator++(int) {
        RowID temp = *this;
        ++value_;
```

[↑ Back to docs](row_id_h_docs.md)

### `template`

```

template <>
struct std::hash<infinity::RowID> {
```

[↑ Back to docs](row_id_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](row_id_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](row_id_h_docs.md)

### `uint32_t`

```

constexpr uint32_t INVALID_SEGMENT = std::numeric_limits<uint32_t>::max();
constexpr uint32_t INVALID_SEGMENT_OFFSET = std::numeric_limits<uint32_t>:...
```

[↑ Back to docs](row_id_h_docs.md)

### `uint64_t`

```

    inline constexpr RowID(uint64_t row_id) : value_(row_id) {}

```

[↑ Back to docs](row_id_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](row_id_h_docs.md)

### `union`

```

    union {
        struct {
```

[↑ Back to docs](row_id_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](row_id_h_docs.md)

### `value`

```

    inline constexpr RowID(uint64_t row_id) : value_(row_id) {}

```

[↑ Back to docs](row_id_h_docs.md)

### `value_`

```

    inline constexpr RowID(uint64_t row_id) : value_(row_id) {}

```

[↑ Back to docs](row_id_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](row_id_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](row_id_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](row_id_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](row_id_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](row_id_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](row_id_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
