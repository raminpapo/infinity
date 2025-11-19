# Keywords Index: ternary_operator.cppm

**Source:** `src/storage/column_vector/operator/ternary_operator.cppm`
**Total Keywords:** 138

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `all`

```
            if (nullable) {
                // Check if all input is true
                if (first_null->IsAllTrue() && second_null->IsAllTrue() && t...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `auto`

```

        const auto *first_ptr = (const FirstType *)(first->data());
        const std::shared_ptr<Bitmask> &first_null = first->nulls_ptr_;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `Bitmask`

```
        const auto *first_ptr = (const FirstType *)(first->data());
        const std::shared_ptr<Bitmask> &first_null = first->nulls_ptr_;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `bool`

```
                               void *state_ptr,
                               bool nullable) {

```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `Check`

```
            if (nullable) {
                // Check if all input is true
                if (first_null->IsAllTrue() && second_null->IsAllTrue() && t...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `ColumnVector`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `ColumnVectorType`

```
        // 1. Flat Flat Flat
        if (first->vector_type() == ColumnVectorType::kFlat && second->vector_type() == ColumnVectorType::kFlat &&
      ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `Constant`

```
        // Flat Flat Flat
        // Flat Flat Constant
        // Flat Constant Flat
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `cases`

```

        // 8 cases for first/second/third
        // Flat Flat Flat
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `check`

```
            } else {
                // Not check nullable
                Operator::template Execute<FirstType, SecondType, ThirdType, ResultType>(fi...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `class`

```

export class TernaryOperator {
public:
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `column_vector`

```

import :column_vector;
import :logger;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `const`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `constant`

```
            third->vector_type() == ColumnVectorType::kConstant) {
            // All input are constant

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `count`

```
                               std::shared_ptr<ColumnVector> &result,
                               size_t count,
                               void...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## D

### `data`

```

        const auto *first_ptr = (const FirstType *)(first->data());
        const std::shared_ptr<Bitmask> &first_null = first->nulls_ptr_;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## E

### `Execute`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `ExecuteFCC`

```
            if (nullable) {
                ExecuteFCCWithNull<FirstType, SecondType, ThirdType, ResultType, Operator>(first_ptr,
                    ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `ExecuteFCCWithNull`

```
            if (nullable) {
                ExecuteFCCWithNull<FirstType, SecondType, ThirdType, ResultType, Operator>(first_ptr,
                    ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `ExecuteFFF`

```
            if (nullable) {
                ExecuteFFFWithNull<FirstType, SecondType, ThirdType, ResultType, Operator>(first_ptr,
                    ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `ExecuteFFFWithNull`

```
            if (nullable) {
                ExecuteFFFWithNull<FirstType, SecondType, ThirdType, ResultType, Operator>(first_ptr,
                    ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `else`

```
                                                                                           state_ptr);
            } else {
                ExecuteFFF...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `export`

```

export module infinity_core:ternary_operator;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## F

### `Finalize`

```
            }
            result->Finalize(count);
        }
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `FirstType`

```
public:
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Exec...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `Flat`

```
        // 8 cases for first/second/third
        // Flat Flat Flat
        // Flat Flat Constant
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `false`

```
            if (i >= count) {
                return false;
            }
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `first`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `first_null`

```
        const auto *first_ptr = (const FirstType *)(first->data());
        const std::shared_ptr<Bitmask> &first_null = first->nulls_ptr_;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `first_ptr`

```

        const auto *first_ptr = (const FirstType *)(first->data());
        const std::shared_ptr<Bitmask> &first_null = first->nulls_ptr_;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## G

### `get`

```
                                                                                             result_ptr[0],
                                          ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `IsAllTrue`

```
                // Check if all input is true
                if (first_null->IsAllTrue() && second_null->IsAllTrue() && third_null->IsAllTrue()) {
  ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `import`

```

import :column_vector;
import :logger;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `infinity`

```

export module infinity_core:ternary_operator;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ternary_operator;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :roaring_bitmap;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `inline`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `input`

```
            third->vector_type() == ColumnVectorType::kConstant) {
            // All input are constant

```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `logger`

```
import :column_vector;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## M

### `MergeAnd`

```
        *result_null = *first_null;
        result_null->MergeAnd(*second_null);
        result_null->MergeAnd(*third_null);
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `module`

```

export module infinity_core:ternary_operator;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## N

### `Not`

```
            third->vector_type() == ColumnVectorType::kConstant) {
            UnrecoverableError("Not support");
        }
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `nullable`

```
                               void *state_ptr,
                               bool nullable) {

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `nulls_ptr_`

```
        const auto *first_ptr = (const FirstType *)(first->data());
        const std::shared_ptr<Bitmask> &first_null = first->nulls_ptr_;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## O

### `Operator`

```

export class TernaryOperator {
public:
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `private`

```

private:
    // 1. Flat Flat Flat
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `public`

```
export class TernaryOperator {
public:
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operat...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## R

### `ResultType`

```
public:
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Exec...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `RoaringBitmapApplyFunc`

```
        result_null->MergeAnd(*third_null);
        result_null->RoaringBitmapApplyFunc([&](u32 i) -> bool {
            if (i >= count) {
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `result`

```
                               const std::shared_ptr<ColumnVector> &third,
                               std::shared_ptr<ColumnVector> &result,
     ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `result_null`

```
        auto *result_ptr = (ResultType *)(result->data());
        std::shared_ptr<Bitmask> &result_null = result->nulls_ptr_;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `result_ptr`

```

        auto *result_ptr = (ResultType *)(result->data());
        std::shared_ptr<Bitmask> &result_null = result->nulls_ptr_;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `return`

```
            result->Finalize(1);
            return;
        }
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `roaring_bitmap`

```
import :infinity_exception;
import :roaring_bitmap;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## S

### `SecondType`

```
public:
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Exec...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `SetAllFalse`

```
        if (!(second_null->IsAllTrue() && third_null->IsAllTrue())) {
            result_null->SetAllFalse();
        }
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `SetAllTrue`

```
                if (first_null->IsAllTrue() && second_null->IsAllTrue() && third_null->IsAllTrue()) {
                    result_null->SetAllTrue();
 ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `SetFalse`

```
                } else {
                    result->nulls_ptr_->SetFalse(0);
                }
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `second`

```
    static void inline Execute(const std::shared_ptr<ColumnVector> &first,
                               const std::shared_ptr<ColumnVector> &second,...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `second_null`

```
        const auto *second_ptr = (const SecondType *)(second->data());
        const std::shared_ptr<Bitmask> &second_null = second->nulls_ptr_;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `second_ptr`

```

        const auto *second_ptr = (const SecondType *)(second->data());
        const std::shared_ptr<Bitmask> &second_null = second->nulls_ptr_;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `shared_ptr`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `size_t`

```
                               std::shared_ptr<ColumnVector> &result,
                               size_t count,
                               void...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `state_ptr`

```
                               size_t count,
                               void *state_ptr_first,
                               void *state_ptr,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `state_ptr_first`

```
                               size_t count,
                               void *state_ptr_first,
                               void *state_ptr,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `static`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `std`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `support`

```
            third->vector_type() == ColumnVectorType::kConstant) {
            UnrecoverableError("Not support");
        }
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## T

### `TernaryOperator`

```

export class TernaryOperator {
public:
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `ThirdType`

```
public:
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Exec...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `template`

```
public:
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Exec...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `ternary_operator`

```

export module infinity_core:ternary_operator;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `third`

```
                               const std::shared_ptr<ColumnVector> &second,
                               const std::shared_ptr<ColumnVector> &third,...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `third_null`

```
        const auto *third_ptr = (const ThirdType *)(third->data());
        const std::shared_ptr<Bitmask> &third_null = second->nulls_ptr_;

```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `third_ptr`

```

        const auto *third_ptr = (const ThirdType *)(third->data());
        const std::shared_ptr<Bitmask> &third_null = second->nulls_ptr_;
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `true`

```
            if (nullable) {
                // Check if all input is true
                if (first_null->IsAllTrue() && second_null->IsAllTrue() && t...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `typename`

```
public:
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Exec...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `UnrecoverableError`

```
            third->vector_type() == ColumnVectorType::kConstant) {
            UnrecoverableError("Not support");
        }
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `u32`

```
        result_null->MergeAnd(*third_null);
        result_null->RoaringBitmapApplyFunc([&](u32 i) -> bool {
            if (i >= count) {
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `vector_type`

```
        // 1. Flat Flat Flat
        if (first->vector_type() == ColumnVectorType::kFlat && second->vector_type() == ColumnVectorType::kFlat &&
      ...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `void`

```
    template <typename FirstType, typename SecondType, typename ThirdType, typename ResultType, typename Operator>
    static void inline Execute(cons...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](ternary_operator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](ternary_operator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
