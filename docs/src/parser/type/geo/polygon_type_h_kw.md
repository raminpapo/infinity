# Keywords Index: polygon_type.h

**Source:** `src/parser/type/geo/polygon_type.h`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `Already`

```
        if (point_count != 0) {
            ParserError("Already initialized, need to reset before re-initialize");
        }
```

[↑ Back to docs](polygon_type_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](polygon_type_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](polygon_type_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](polygon_type_h_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](polygon_type_h_docs.md)

### `auto`

```

        auto *this_ptr = (PointType *)(ptr);
        auto *other_ptr = (PointType *)(other.ptr);
```

[↑ Back to docs](polygon_type_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `BoxType`

```
    uint64_t point_count{0}; // 65535 point are the max point count
    BoxType bounding_box{};

```

[↑ Back to docs](polygon_type_h_docs.md)

### `before`

```
        if (point_count != 0) {
            ParserError("Already initialized, need to reset before re-initialize");
        }
```

[↑ Back to docs](polygon_type_h_docs.md)

### `bool`

```

    inline bool operator==(const PolygonType &other) const {
        if (this == &other)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `bounding_box`

```
    uint64_t point_count{0}; // 65535 point are the max point count
    BoxType bounding_box{};

```

[↑ Back to docs](polygon_type_h_docs.md)

### `box_type`

```

#include "type/geo/box_type.h"
#include <cstdint>
```

[↑ Back to docs](polygon_type_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `char`

```
public:
    char *ptr{};
    uint64_t point_count{0}; // 65535 point are the max point count
```

[↑ Back to docs](polygon_type_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `const`

```

    PolygonType(const PolygonType &other);

```

[↑ Back to docs](polygon_type_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `count`

```
    char *ptr{};
    uint64_t point_count{0}; // 65535 point are the max point count
    BoxType bounding_box{};
```

[↑ Back to docs](polygon_type_h_docs.md)

### `cstdint`

```
#include "type/geo/box_type.h"
#include <cstdint>
#include <string>
```

[↑ Back to docs](polygon_type_h_docs.md)


## D

### `default`

```
public:
    PolygonType() = default;

```

[↑ Back to docs](polygon_type_h_docs.md)

### `delete`

```
            return;
        delete[] ptr;
        point_count = 0;
```

[↑ Back to docs](polygon_type_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `double`

```
    inline void ResetBoundingBox() {
        bounding_box.upper_left.x = std::numeric_limits<double>::max();
        bounding_box.upper_left.y = -std:...
```

[↑ Back to docs](polygon_type_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `endif`

```
} // namespace infinity
#endif
```

[↑ Back to docs](polygon_type_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `explicit`

```

    explicit inline PolygonType(uint64_t count) : point_count(count) {
        if (count == 0)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](polygon_type_h_docs.md)


## F

### `false`

```
        if (this->point_count != other.point_count)
            return false;
        if (bounding_box != other.bounding_box)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](polygon_type_h_docs.md)


## G

### `GetPoint`

```

    inline PointType GetPoint(uint64_t index) {
        if (ptr == nullptr)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `geo`

```

#include "type/geo/box_type.h"
#include <cstdint>
```

[↑ Back to docs](polygon_type_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](polygon_type_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](polygon_type_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `Index`

```
        if (index >= point_count)
            ParserError("Index is larger than point count");
        ((PointType *)(ptr))[index] = point;
```

[↑ Back to docs](polygon_type_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `Initialize`

```

    inline void Initialize(uint64_t count) {
        if (point_count != 0) {
```

[↑ Back to docs](polygon_type_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `include`

```

#include "type/geo/box_type.h"
#include <cstdint>
```

[↑ Back to docs](polygon_type_h_docs.md)

### `index`

```

    inline void SetPoint(uint64_t index, PointType point) {
        if (ptr == nullptr)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](polygon_type_h_docs.md)

### `initialize`

```
        if (ptr == nullptr)
            ParserError("Not initialized.");
        if (index >= point_count)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `initialized`

```
        if (ptr == nullptr)
            ParserError("Not initialized.");
        if (index >= point_count)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `inline`

```

    inline ~PolygonType() { Reset(); }

```

[↑ Back to docs](polygon_type_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](polygon_type_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](polygon_type_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](polygon_type_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `larger`

```
        if (index >= point_count)
            ParserError("Index is larger than point count");
        ((PointType *)(ptr))[index] = point;
```

[↑ Back to docs](polygon_type_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](polygon_type_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](polygon_type_h_docs.md)

### `lower_right`

```
        bounding_box.upper_left.y = std::max(bounding_box.upper_left.y, point.y);
        bounding_box.lower_right.x = std::max(bounding_box.lower_rig...
```

[↑ Back to docs](polygon_type_h_docs.md)


## M

### `max`

```
    char *ptr{};
    uint64_t point_count{0}; // 65535 point are the max point count
    BoxType bounding_box{};
```

[↑ Back to docs](polygon_type_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `min`

```
        ((PointType *)(ptr))[index] = point;
        bounding_box.upper_left.x = std::min(bounding_box.upper_left.x, point.x);
        bounding_box.up...
```

[↑ Back to docs](polygon_type_h_docs.md)


## N

### `Not`

```
        if (ptr == nullptr)
            ParserError("Not initialized.");
        if (index >= point_count)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](polygon_type_h_docs.md)

### `need`

```
        if (point_count != 0) {
            ParserError("Already initialized, need to reset before re-initialize");
        }
```

[↑ Back to docs](polygon_type_h_docs.md)

### `new`

```

        ptr = new char[point_count * sizeof(PointType)]{0};

```

[↑ Back to docs](polygon_type_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline uint64_t PointCount() const { return point_count; }

```

[↑ Back to docs](polygon_type_h_docs.md)

### `noexcept`

```

    PolygonType(PolygonType &&other) noexcept;

```

[↑ Back to docs](polygon_type_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `nullptr`

```
    inline void SetPoint(uint64_t index, PointType point) {
        if (ptr == nullptr)
            ParserError("Not initialized.");
```

[↑ Back to docs](polygon_type_h_docs.md)

### `numeric_limits`

```
    inline void ResetBoundingBox() {
        bounding_box.upper_left.x = std::numeric_limits<double>::max();
        bounding_box.upper_left.y = -std:...
```

[↑ Back to docs](polygon_type_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](polygon_type_h_docs.md)

### `operator`

```

    PolygonType &operator=(const PolygonType &other);

```

[↑ Back to docs](polygon_type_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `other`

```

    PolygonType(const PolygonType &other);

```

[↑ Back to docs](polygon_type_h_docs.md)

### `other_ptr`

```
        auto *this_ptr = (PointType *)(ptr);
        auto *other_ptr = (PointType *)(other.ptr);
        for (uint64_t i = 0; i < this->point_count; +...
```

[↑ Back to docs](polygon_type_h_docs.md)


## P

### `ParserError`

```
        if (ptr == nullptr)
            ParserError("Not initialized.");
        if (index >= point_count)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `PointCount`

```

    [[nodiscard]] inline uint64_t PointCount() const { return point_count; }

```

[↑ Back to docs](polygon_type_h_docs.md)

### `PointType`

```

        ptr = new char[point_count * sizeof(PointType)]{0};

```

[↑ Back to docs](polygon_type_h_docs.md)

### `PolygonType`

```

struct PolygonType {
public:
```

[↑ Back to docs](polygon_type_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `point`

```
    char *ptr{};
    uint64_t point_count{0}; // 65535 point are the max point count
    BoxType bounding_box{};
```

[↑ Back to docs](polygon_type_h_docs.md)

### `point_count`

```
    char *ptr{};
    uint64_t point_count{0}; // 65535 point are the max point count
    BoxType bounding_box{};
```

[↑ Back to docs](polygon_type_h_docs.md)

### `points`

```
        std::string result = "(";
        PointType *points = reinterpret_cast<PointType *>(ptr);
        for (uint64_t i = 0; i < point_count; ++i) {
```

[↑ Back to docs](polygon_type_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](polygon_type_h_docs.md)

### `ptr`

```
public:
    char *ptr{};
    uint64_t point_count{0}; // 65535 point are the max point count
```

[↑ Back to docs](polygon_type_h_docs.md)

### `public`

```
struct PolygonType {
public:
    char *ptr{};
```

[↑ Back to docs](polygon_type_h_docs.md)


## R

### `Reset`

```

    inline ~PolygonType() { Reset(); }

```

[↑ Back to docs](polygon_type_h_docs.md)

### `ResetBoundingBox`

```

        ResetBoundingBox();
    }
```

[↑ Back to docs](polygon_type_h_docs.md)

### `reinterpret_cast`

```
        std::string result = "(";
        PointType *points = reinterpret_cast<PointType *>(ptr);
        for (uint64_t i = 0; i < point_count; ++i) {
```

[↑ Back to docs](polygon_type_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](polygon_type_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `reset`

```
        if (point_count != 0) {
            ParserError("Already initialized, need to reset before re-initialize");
        }
```

[↑ Back to docs](polygon_type_h_docs.md)

### `result`

```

        std::string result = "(";
        PointType *points = reinterpret_cast<PointType *>(ptr);
```

[↑ Back to docs](polygon_type_h_docs.md)

### `return`

```
        if (count == 0)
            return;

```

[↑ Back to docs](polygon_type_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](polygon_type_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `SetPoint`

```

    inline void SetPoint(uint64_t index, PointType point) {
        if (ptr == nullptr)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `sizeof`

```

        ptr = new char[point_count * sizeof(PointType)]{0};

```

[↑ Back to docs](polygon_type_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](polygon_type_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `std`

```
#include "type/geo/box_type.h"
#include <cstdint>
#include <string>
```

[↑ Back to docs](polygon_type_h_docs.md)

### `string`

```
#include <cstdint>
#include <string>

```

[↑ Back to docs](polygon_type_h_docs.md)

### `struct`

```

struct PolygonType {
public:
```

[↑ Back to docs](polygon_type_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const {
        if (point_count == 0 || ptr == nullptr) {
```

[↑ Back to docs](polygon_type_h_docs.md)

### `than`

```
        if (index >= point_count)
            ParserError("Index is larger than point count");
        ((PointType *)(ptr))[index] = point;
```

[↑ Back to docs](polygon_type_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](polygon_type_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `this_ptr`

```

        auto *this_ptr = (PointType *)(ptr);
        auto *other_ptr = (PointType *)(other.ptr);
```

[↑ Back to docs](polygon_type_h_docs.md)

### `true`

```
        if (this == &other)
            return true;
        if (this->point_count != other.point_count)
```

[↑ Back to docs](polygon_type_h_docs.md)

### `type`

```

#include "type/geo/box_type.h"
#include <cstdint>
```

[↑ Back to docs](polygon_type_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](polygon_type_h_docs.md)

### `uint64_t`

```
    char *ptr{};
    uint64_t point_count{0}; // 65535 point are the max point count
    BoxType bounding_box{};
```

[↑ Back to docs](polygon_type_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](polygon_type_h_docs.md)

### `upper_left`

```
        ((PointType *)(ptr))[index] = point;
        bounding_box.upper_left.x = std::min(bounding_box.upper_left.x, point.x);
        bounding_box.up...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](polygon_type_h_docs.md)

### `void`

```

    inline void SetPoint(uint64_t index, PointType point) {
        if (ptr == nullptr)
```

[↑ Back to docs](polygon_type_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](polygon_type_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](polygon_type_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](polygon_type_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](polygon_type_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
