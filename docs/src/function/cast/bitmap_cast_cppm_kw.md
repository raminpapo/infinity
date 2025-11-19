# Keywords Index: bitmap_cast.cppm

**Source:** `src/function/cast/bitmap_cast.cppm`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `BindBitmapCast`

```

export inline BoundCastFunc BindBitmapCast(DataType &target) {
    switch (target.type()) {
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `BitmapT`

```

export struct BitmapTryCastToVarlen;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `BitmapTryCastToVarlen`

```

export struct BitmapTryCastToVarlen;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `BoundCastFunc`

```

export inline BoundCastFunc BindBitmapCast(DataType &target) {
    switch (target.type()) {
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `bitmap_cast`

```

export module infinity_core:bitmap_cast;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `bool`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `bound_cast_func`

```
import :infinity_exception;
import :bound_cast_func;
import :column_vector;
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `Can`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from Time type to {}", target.ToString()));
        }
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `ColumnVector`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<BitmapT, VarcharT, BitmapTryCast...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `ColumnVectorCast`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<BitmapT, VarcharT, BitmapTryCast...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `case`

```
    switch (target.type()) {
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<Bit...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `cast`

```

export module infinity_core:bitmap_cast;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `column_vector`

```

import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `column_vector_cast`

```

import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `const`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## D

### `DataType`

```

export inline BoundCastFunc BindBitmapCast(DataType &target) {
    switch (target.type()) {
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError(fmt::format("Can't cast from Time type to {}", target.ToString()));
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `endif`

```
} // namespace infinity
#endif
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `export`

```

export module infinity_core:bitmap_cast;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## F

### `false`

```
        UnrecoverableError("Not support to cast from " + DataType::TypeToString<SourceType>() + " to " + DataType::TypeToString<TargetType>());
      ...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `fmt`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from Time type to {}", target.ToString()));
        }
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `format`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from Time type to {}", target.ToString()));
        }
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `from`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from Time type to {}", target.ToString()));
        }
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `implemented`

```
inline bool BitmapTryCastToVarlen::Run(const BitmapT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
    RecoverableErro...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `import`

```

import :column_vector_cast;
import :infinity_exception;
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `infinity`

```

export module infinity_core:bitmap_cast;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:bitmap_cast;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `infinity_exception`

```
import :column_vector_cast;
import :infinity_exception;
import :bound_cast_func;
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `inline`

```

export inline BoundCastFunc BindBitmapCast(DataType &target) {
    switch (target.type()) {
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `LogicalType`

```
    switch (target.type()) {
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<Bit...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `module`

```

export module infinity_core:bitmap_cast;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## N

### `Not`

```
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
        UnrecoverableError...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `NotSupport`

```
inline bool BitmapTryCastToVarlen::Run(const BitmapT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
    RecoverableErro...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `namespace`

```
#if 0
namespace infinity {

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `nullptr`

```
    }
    return BoundCastFunc(nullptr);
}
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## R

### `RecoverableError`

```
inline bool BitmapTryCastToVarlen::Run(const BitmapT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
    RecoverableErro...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `Run`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `return`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<BitmapT, VarcharT, BitmapTryCast...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `SourceType`

```
struct BitmapTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `Status`

```
inline bool BitmapTryCastToVarlen::Run(const BitmapT &source, VarcharT &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
    RecoverableErro...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `shared_ptr`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `source`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `static`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `std`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `struct`

```

export struct BitmapTryCastToVarlen;

```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `support`

```
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
        UnrecoverableError...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `switch`

```
export inline BoundCastFunc BindBitmapCast(DataType &target) {
    switch (target.type()) {
        case LogicalType::kVarchar: {
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## T

### `TargetType`

```
struct BitmapTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `Time`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from Time type to {}", target.ToString()));
        }
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `ToString`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from Time type to {}", target.ToString()));
        }
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `TryCastColumnVectorToVarlen`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<BitmapT, VarcharT, BitmapTryCast...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `TypeToString`

```
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr<ColumnVector> &vector_ptr) {
        UnrecoverableError...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `target`

```

export inline BoundCastFunc BindBitmapCast(DataType &target) {
    switch (target.type()) {
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `template`

```
struct BitmapTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `type`

```
export inline BoundCastFunc BindBitmapCast(DataType &target) {
    switch (target.type()) {
        case LogicalType::kVarchar: {
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `typename`

```
struct BitmapTryCastToVarlen {
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `UnrecoverableError`

```
        default: {
            UnrecoverableError(fmt::format("Can't cast from Time type to {}", target.ToString()));
        }
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## V

### `VarcharT`

```
        case LogicalType::kVarchar: {
            return BoundCastFunc(&ColumnVectorCast::TryCastColumnVectorToVarlen<BitmapT, VarcharT, BitmapTryCast...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `vector_ptr`

```
    template <typename SourceType, typename TargetType>
    static inline bool Run(const SourceType &source, TargetType &target, const std::shared_ptr...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](bitmap_cast_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
