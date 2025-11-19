# Keywords Index: path_type.h

**Source:** `src/parser/type/geo/path_type.h`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](path_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](path_type_h_docs.md)

### `Already`

```
        if (point_count != 0) {
            ParserError("Already initialized, need to reset before re-initialize");
        }
```

[↑ Back to docs](path_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](path_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](path_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](path_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](path_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](path_type_h_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](path_type_h_docs.md)

### `auto`

```

        auto *this_ptr = (PointType *)(ptr);
        auto *other_ptr = (PointType *)(other.ptr);
```

[↑ Back to docs](path_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](path_type_h_docs.md)

### `before`

```
        if (point_count != 0) {
            ParserError("Already initialized, need to reset before re-initialize");
        }
```

[↑ Back to docs](path_type_h_docs.md)

### `bool`

```

    inline bool operator==(const PathType &other) const {
        if (this == &other)
```

[↑ Back to docs](path_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](path_type_h_docs.md)

### `Closed`

```

    [[nodiscard]] inline bool Closed() const { return closed != 0; }

```

[↑ Back to docs](path_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](path_type_h_docs.md)

### `char`

```
public:
    char *ptr{nullptr};
    uint32_t point_count{0}; // 65535 point are the max point count
```

[↑ Back to docs](path_type_h_docs.md)

### `closed`

```
    uint32_t point_count{0}; // 65535 point are the max point count
    int32_t closed{0};       // Is a closed polygon?

```

[↑ Back to docs](path_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)

### `const`

```

    PathType(const PathType &other);

```

[↑ Back to docs](path_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](path_type_h_docs.md)

### `count`

```
    char *ptr{nullptr};
    uint32_t point_count{0}; // 65535 point are the max point count
    int32_t closed{0};       // Is a closed polygon?
```

[↑ Back to docs](path_type_h_docs.md)

### `cstdint`

```
#include "point_type.h"
#include <cstdint>

```

[↑ Back to docs](path_type_h_docs.md)


## D

### `default`

```
public:
    PathType() = default;

```

[↑ Back to docs](path_type_h_docs.md)

### `delete`

```
        closed = 0;
        delete[] ptr;
        ptr = nullptr;
```

[↑ Back to docs](path_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](path_type_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](path_type_h_docs.md)

### `endif`

```
} // namespace infinity
#endif
```

[↑ Back to docs](path_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)

### `explicit`

```

    explicit inline PathType(uint32_t count, int32_t closed = 0) : point_count(count), closed(closed) {
        if (count == 0)
```

[↑ Back to docs](path_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](path_type_h_docs.md)


## F

### `false`

```
        if (this->point_count != other.point_count || this->closed != other.closed)
            return false;

```

[↑ Back to docs](path_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](path_type_h_docs.md)


## G

### `GetPoint`

```

    inline PointType GetPoint(uint32_t index) {
        if (ptr == nullptr)
```

[↑ Back to docs](path_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](path_type_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](path_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](path_type_h_docs.md)

### `Index`

```
        if (index >= point_count)
            ParserError("Index is larger than point count");
        ((PointType *)(ptr))[index] = point;
```

[↑ Back to docs](path_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](path_type_h_docs.md)

### `Initialize`

```

    inline void Initialize(uint32_t count, int32_t is_closed = 0) {
        if (point_count != 0) {
```

[↑ Back to docs](path_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](path_type_h_docs.md)

### `include`

```

#include "point_type.h"
#include <cstdint>
```

[↑ Back to docs](path_type_h_docs.md)

### `index`

```

    inline void SetPoint(uint32_t index, PointType point) {
        if (ptr == nullptr)
```

[↑ Back to docs](path_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](path_type_h_docs.md)

### `initialize`

```
        if (ptr == nullptr)
            ParserError("Not initialized.");
        if (index >= point_count)
```

[↑ Back to docs](path_type_h_docs.md)

### `initialized`

```
        if (ptr == nullptr)
            ParserError("Not initialized.");
        if (index >= point_count)
```

[↑ Back to docs](path_type_h_docs.md)

### `inline`

```

    inline ~PathType() { Reset(); }

```

[↑ Back to docs](path_type_h_docs.md)

### `int32_t`

```
    char *ptr{nullptr};
    uint32_t point_count{0}; // 65535 point are the max point count
    int32_t closed{0};       // Is a closed polygon?
```

[↑ Back to docs](path_type_h_docs.md)

### `is_closed`

```

    inline void Initialize(uint32_t count, int32_t is_closed = 0) {
        if (point_count != 0) {
```

[↑ Back to docs](path_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](path_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](path_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](path_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](path_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](path_type_h_docs.md)

### `larger`

```
        if (index >= point_count)
            ParserError("Index is larger than point count");
        ((PointType *)(ptr))[index] = point;
```

[↑ Back to docs](path_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](path_type_h_docs.md)

### `length`

```

// Path type is a variable length type
struct PathType {
```

[↑ Back to docs](path_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](path_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](path_type_h_docs.md)


## M

### `max`

```
    char *ptr{nullptr};
    uint32_t point_count{0}; // 65535 point are the max point count
    int32_t closed{0};       // Is a closed polygon?
```

[↑ Back to docs](path_type_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)


## N

### `Not`

```
        if (ptr == nullptr)
            ParserError("Not initialized.");
        if (index >= point_count)
```

[↑ Back to docs](path_type_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](path_type_h_docs.md)

### `need`

```
        if (point_count != 0) {
            ParserError("Already initialized, need to reset before re-initialize");
        }
```

[↑ Back to docs](path_type_h_docs.md)

### `new`

```

        ptr = new char[point_count * sizeof(PointType)]{0};
    }
```

[↑ Back to docs](path_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline uint32_t PointCount() const { return point_count; }

```

[↑ Back to docs](path_type_h_docs.md)

### `noexcept`

```

    PathType(PathType &&other) noexcept;

```

[↑ Back to docs](path_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)

### `nullptr`

```
public:
    char *ptr{nullptr};
    uint32_t point_count{0}; // 65535 point are the max point count
```

[↑ Back to docs](path_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](path_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](path_type_h_docs.md)

### `operator`

```

    PathType &operator=(const PathType &other);

```

[↑ Back to docs](path_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](path_type_h_docs.md)

### `other`

```

    PathType(const PathType &other);

```

[↑ Back to docs](path_type_h_docs.md)

### `other_ptr`

```
        auto *this_ptr = (PointType *)(ptr);
        auto *other_ptr = (PointType *)(other.ptr);
        for (uint32_t i = 0; i < this->point_count; +...
```

[↑ Back to docs](path_type_h_docs.md)


## P

### `ParserError`

```
        if (ptr == nullptr)
            ParserError("Not initialized.");
        if (index >= point_count)
```

[↑ Back to docs](path_type_h_docs.md)

### `Path`

```

// Path type is a variable length type
struct PathType {
```

[↑ Back to docs](path_type_h_docs.md)

### `PathType`

```
// Path type is a variable length type
struct PathType {
public:
```

[↑ Back to docs](path_type_h_docs.md)

### `PointCount`

```

    [[nodiscard]] inline uint32_t PointCount() const { return point_count; }

```

[↑ Back to docs](path_type_h_docs.md)

### `PointType`

```

        ptr = new char[point_count * sizeof(PointType)]{0};
    }
```

[↑ Back to docs](path_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](path_type_h_docs.md)

### `point`

```

#include "point_type.h"
#include <cstdint>
```

[↑ Back to docs](path_type_h_docs.md)

### `point_count`

```
    char *ptr{nullptr};
    uint32_t point_count{0}; // 65535 point are the max point count
    int32_t closed{0};       // Is a closed polygon?
```

[↑ Back to docs](path_type_h_docs.md)

### `point_type`

```

#include "point_type.h"
#include <cstdint>
```

[↑ Back to docs](path_type_h_docs.md)

### `points`

```
        std::string result = closed ? "[" : "(";
        PointType *points = reinterpret_cast<PointType *>(ptr);
        for (uint64_t i = 0; i < poin...
```

[↑ Back to docs](path_type_h_docs.md)

### `polygon`

```
    uint32_t point_count{0}; // 65535 point are the max point count
    int32_t closed{0};       // Is a closed polygon?

```

[↑ Back to docs](path_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](path_type_h_docs.md)

### `ptr`

```
public:
    char *ptr{nullptr};
    uint32_t point_count{0}; // 65535 point are the max point count
```

[↑ Back to docs](path_type_h_docs.md)

### `public`

```
struct PathType {
public:
    char *ptr{nullptr};
```

[↑ Back to docs](path_type_h_docs.md)


## R

### `Reset`

```

    inline ~PathType() { Reset(); }

```

[↑ Back to docs](path_type_h_docs.md)

### `reinterpret_cast`

```
        std::string result = closed ? "[" : "(";
        PointType *points = reinterpret_cast<PointType *>(ptr);
        for (uint64_t i = 0; i < poin...
```

[↑ Back to docs](path_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](path_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](path_type_h_docs.md)

### `reset`

```
        if (point_count != 0) {
            ParserError("Already initialized, need to reset before re-initialize");
        }
```

[↑ Back to docs](path_type_h_docs.md)

### `result`

```

        std::string result = closed ? "[" : "(";
        PointType *points = reinterpret_cast<PointType *>(ptr);
```

[↑ Back to docs](path_type_h_docs.md)

### `return`

```
        if (count == 0)
            return;

```

[↑ Back to docs](path_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](path_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](path_type_h_docs.md)

### `SetPoint`

```

    inline void SetPoint(uint32_t index, PointType point) {
        if (ptr == nullptr)
```

[↑ Back to docs](path_type_h_docs.md)

### `sizeof`

```

        ptr = new char[point_count * sizeof(PointType)]{0};
    }
```

[↑ Back to docs](path_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](path_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](path_type_h_docs.md)

### `std`

```
#include "point_type.h"
#include <cstdint>

```

[↑ Back to docs](path_type_h_docs.md)

### `string`

```

    [[nodiscard]] inline std::string ToString() const {
        if (point_count == 0 || ptr == nullptr) {
```

[↑ Back to docs](path_type_h_docs.md)

### `struct`

```
// Path type is a variable length type
struct PathType {
public:
```

[↑ Back to docs](path_type_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const {
        if (point_count == 0 || ptr == nullptr) {
```

[↑ Back to docs](path_type_h_docs.md)

### `than`

```
        if (index >= point_count)
            ParserError("Index is larger than point count");
        ((PointType *)(ptr))[index] = point;
```

[↑ Back to docs](path_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](path_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)

### `this_ptr`

```

        auto *this_ptr = (PointType *)(ptr);
        auto *other_ptr = (PointType *)(other.ptr);
```

[↑ Back to docs](path_type_h_docs.md)

### `true`

```
        if (this == &other)
            return true;
        if (this->point_count != other.point_count || this->closed != other.closed)
```

[↑ Back to docs](path_type_h_docs.md)

### `type`

```

#include "point_type.h"
#include <cstdint>
```

[↑ Back to docs](path_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](path_type_h_docs.md)

### `uint32_t`

```
    char *ptr{nullptr};
    uint32_t point_count{0}; // 65535 point are the max point count
    int32_t closed{0};       // Is a closed polygon?
```

[↑ Back to docs](path_type_h_docs.md)

### `uint64_t`

```
        PointType *points = reinterpret_cast<PointType *>(ptr);
        for (uint64_t i = 0; i < point_count; ++i) {
            if (i > 0) {
```

[↑ Back to docs](path_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](path_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](path_type_h_docs.md)

### `variable`

```

// Path type is a variable length type
struct PathType {
```

[↑ Back to docs](path_type_h_docs.md)

### `void`

```

    inline void SetPoint(uint32_t index, PointType point) {
        if (ptr == nullptr)
```

[↑ Back to docs](path_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](path_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](path_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](path_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](path_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](path_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](path_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
