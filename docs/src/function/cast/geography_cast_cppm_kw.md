# Keywords Index: geography_cast.cppm

**Source:** `src/function/cast/geography_cast.cppm`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `BindGeographyCast`

```
export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
    if (source.type() == target....
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `BoundCastFunc`

```
export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
    if (source.type() == target....
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `BoxT`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const BoxT &, VarcharT &, ColumnVector *) {
    UnrecoverableError("Not implement: GeographyTryC...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &, ColumnVector *) {
        Unrecov...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `bound_cast_func`

```
import :vector_buffer;
import :bound_cast_func;
import :column_vector_cast;
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `Can`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `CircleT`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const CircleT &, VarcharT &, ColumnVector *) {
    UnrecoverableError("Not implement: GeographyT...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `ColumnVector`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, GeographyT...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `ColumnVectorCast`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, GeographyT...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `case`

```
    switch (target.type()) {
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<Sou...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:geography_cast;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `class`

```

export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `column_vector`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `column_vector_cast`

```
import :bound_cast_func;
import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `const`

```
export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
    if (source.type() == target....
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## D

### `DataType`

```
export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
    if (source.type() == target....
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `data_type`

```
import logical_type;
import data_type;
import internal_types;
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError(fmt::format("Can't cast from geography type to {}", target.ToString()));
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `endif`

```
}
#endif
template <>
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `export`

```

export module infinity_core:geography_cast;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## F

### `false`

```
            fmt::format("Not support to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<TargetType>()));
        ret...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from geography type to {}", target.ToString()));
        }
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from geography type to {}", target.ToString()));
        }
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `from`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## G

### `GeographyTryCastToVarlen`

```

export struct GeographyTryCastToVarlen;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `geography`

```

export module infinity_core:geography_cast;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `geography_cast`

```

export module infinity_core:geography_cast;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `implement`

```
inline bool GeographyTryCastToVarlen::Run(const PointT &, VarcharT &, ColumnVector *) {
    UnrecoverableError("Not implement: GeographyTryCastToVarle...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `import`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:geography_cast;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:geography_cast;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `infinity_exception`

```
import :column_vector_cast;
import :infinity_exception;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `inline`

```
export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
    if (source.type() == target....
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `internal_types`

```
import data_type;
import internal_types;

```

[↑ Back to docs](geography_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `LineSegT`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const LineSegT &, VarcharT &, ColumnVector *) {
    UnrecoverableError("Not implement: Geography...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `LineT`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const LineT &, VarcharT &, ColumnVector *) {
    UnrecoverableError("Not implement: GeographyTry...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `LogicalType`

```
    switch (target.type()) {
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<Sou...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `logical_type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `module`

```

export module infinity_core:geography_cast;

```

[↑ Back to docs](geography_cast_cppm_docs.md)


## N

### `Not`

```
        UnrecoverableError(
            fmt::format("Not support to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `nullptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## P

### `PathT`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const PathT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
    Un...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `PointT`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const PointT &, VarcharT &, ColumnVector *) {
    UnrecoverableError("Not implement: GeographyTr...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `PolygonT`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const PolygonT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
   ...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## R

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &, ColumnVector *) {
        Unrecov...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `return`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, GeographyT...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `SourceType`

```

export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `same`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `shared_ptr`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const PathT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
    Un...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `source`

```
export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
    if (source.type() == target....
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &, ColumnVector *) {
        Unrecov...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `std`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const PathT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
    Un...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `struct`

```

export struct GeographyTryCastToVarlen;

```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `support`

```
        UnrecoverableError(
            fmt::format("Not support to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `switch`

```
    }
    switch (target.type()) {
        case LogicalType::kVarchar: {
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## T

### `TargetType`

```
struct GeographyTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &,...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `ToString`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from geography type to {}", target.ToString()));
        }
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `TryCastColumnVectorToVarlen`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, GeographyT...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `TypeToString`

```
        UnrecoverableError(
            fmt::format("Not support to cast from {} to {}", DataType::TypeToString<SourceType>(), DataType::TypeToString<...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `target`

```
export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
    if (source.type() == target....
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `template`

```

export template <class SourceType>
inline BoundCastFunc BindGeographyCast(const DataType &source, DataType &target) {
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `type`

```

import logical_type;
import data_type;
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `typename`

```
struct GeographyTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &, TargetType &,...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `UnrecoverableError`

```
    if (source.type() == target.type()) {
        UnrecoverableError("Can't cast from the same type");
    }
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## V

### `VarcharT`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<SourceType, VarcharT, GeographyT...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :bound_cast_func;
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `vector_ptr`

```
template <>
inline bool GeographyTryCastToVarlen::Run(const PathT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
    Un...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](geography_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](geography_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
