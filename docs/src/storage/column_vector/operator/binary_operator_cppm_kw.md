# Keywords Index: binary_operator.cppm

**Source:** `src/storage/column_vector/operator/binary_operator.cppm`
**Total Keywords:** 228

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `AllBooleanExecuteWithNull`

```
            } else {
                AllBooleanExecuteWithNull(left, right, result, count, state_ptr);
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `accessed`

```

    // case for type which can be accessed by type_ptr[i]
    template <PODValueType LeftType, PODValueType RightType, PODValueType ResultType, typen...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `all`

```
        } else {
            // Set all result all null, and return directly
            result_null->SetAllFalse();
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ans`

```
            if (!nullable || (left_null->IsAllTrue() && right_null->IsAllTrue())) {
                bool answer;
                Operator::Execute(lef...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `answer`

```
            if (!nullable || (left_null->IsAllTrue() && right_null->IsAllTrue())) {
                bool answer;
                Operator::Execute(lef...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `auto`

```

        auto left_vector_type = left->vector_type();
        auto right_vector_type = right->vector_type();
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `BinaryGenerateBoolean`

```
    // case for BinaryOperator which returns BooleanT result
    template <BinaryGenerateBoolean LeftType, BinaryGenerateBoolean RightType, std::same_...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `BinaryOperator`

```
    requires std::same_as<LeftType, RightType> // if they are not same, we need to implement a new function
class BooleanResultBinaryOperator {
public...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Bitmask`

```
    static void inline ExecuteFlatFlatWithNull(const LeftType *__restrict left_ptr,
                                               const std::shared_p...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Boolean`

```
    requires std::same_as<LeftType, RightType> // if they are not same, we need to implement a new function
class BooleanResultBinaryOperator {
public...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `BooleanColumnWriter`

```
                auto right_ptr = ColumnValueReader<RightType>(right);
                BooleanColumnWriter result_ptr(result);
                Operator...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `BooleanResultBinaryOperator`

```
    requires std::same_as<LeftType, RightType> // if they are not same, we need to implement a new function
class BooleanResultBinaryOperator {
public...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `BooleanT`

```
template <typename Operator>
class BooleanResultBinaryOperator<BooleanT, BooleanT, Operator> {
public:
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `binary_operator`

```

export module infinity_core:binary_operator;

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `bool`

```
                               void *state_ptr,
                               bool nullable) {

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `boolean`

```
        } else {
            UnrecoverableError("Wrong boolean operation.");
        }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `branch`

```
            case ColumnVectorType::kCompactBit: {
                UnrecoverableError("kCompactBit should not be in this branch.");
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `break`

```
                UnrecoverableError("Invalid column vector type.");
                break;
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `buffer_`

```
                bool answer;
                Operator::Execute(left->buffer_->GetCompactBit(0),
                                  right->buffer_->GetC...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ColumnValueReader`

```
            if (!nullable || (left_null->IsAllTrue() && right_null->IsAllTrue())) {
                auto left_ptr = ColumnValueReader<LeftType>(left);...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ColumnVector`

```
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
                               const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ColumnVectorType`

```
        auto right_vector_type = right->vector_type();
        auto check_vector_type_valid = [](ColumnVectorType vector_type) {
            // only s...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `CompactBit`

```
        auto right_vector_type = right->vector_type();
        // now only support ColumnVectorType::kConstant and ColumnVectorType::kCompactBit for B...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `can`

```

    // case for type which can be accessed by type_ptr[i]
    template <PODValueType LeftType, PODValueType RightType, PODValueType ResultType, typen...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `case`

```

    // case for BinaryOperator which returns BooleanT result
    template <BinaryGenerateBoolean LeftType, BinaryGenerateBoolean RightType, std::same...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `check`

```
        auto right_vector_type = right->vector_type();
        auto check_vector_type_valid = [](ColumnVectorType vector_type) {
            // only s...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `check_vector_type_valid`

```
        auto right_vector_type = right->vector_type();
        auto check_vector_type_valid = [](ColumnVectorType vector_type) {
            // only s...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `class`

```
    requires std::same_as<LeftType, RightType> // if they are not same, we need to implement a new function
class BooleanResultBinaryOperator {
public...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `column`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `column_vector`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `const`

```
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
                               const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `constants`

```
        auto &result_null = result->nulls_ptr_;
        // check constants
        auto left_vector_type = left->vector_type();
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `count`

```
                               std::shared_ptr<ColumnVector> &result,
                               size_t count,
                               void...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `count_bytes`

```
                result_null->SetAllTrue();
                size_t count_bytes = count / 8;
                size_t count_tail = count % 8;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `count_tail`

```
                size_t count_bytes = count / 8;
                size_t count_tail = count % 8;
                auto left_u8 = reinterpret_cast<const u...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## D

### `data`

```
                size_t count_tail = count % 8;
                auto left_u8 = reinterpret_cast<const u8 *>(left->data());
                auto right_u...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `directly`

```
        } else {
            // Set all result all null, and return directly
            result_null->SetAllFalse();
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## E

### `Execute`

```
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
                               const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteConstant`

```
            case ColumnVectorType::kConstant: {
                return ExecuteConstant<LeftType, RightType, ResultType, Operator>(left,
              ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteConstantConstant`

```
            case ColumnVectorType::kConstant: {
                return ExecuteConstantConstant<LeftType, RightType, ResultType, Operator>(left,
      ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteConstantFlat`

```
            case ColumnVectorType::kFlat: {
                return ExecuteConstantFlat<LeftType, RightType, ResultType, Operator>(left,
              ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteConstantFlatWithNull`

```
        if (nullable) {
            ExecuteConstantFlatWithNull<LeftType, RightType, ResultType, Operator>(left_ptr,
                                 ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteConstantHeterogeneous`

```
            case ColumnVectorType::kHeterogeneous: {
                return ExecuteConstantHeterogeneous<LeftType, RightType, ResultType, Operator>(le...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteFlat`

```
            case ColumnVectorType::kFlat: {
                return ExecuteFlat<LeftType, RightType, ResultType, Operator>(left,
                      ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteFlatConstant`

```
            case ColumnVectorType::kConstant: {
                return ExecuteFlatConstant<LeftType, RightType, ResultType, Operator>(left,
          ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteFlatConstantWithNull`

```
        if (nullable) {
            ExecuteFlatConstantWithNull<LeftType, RightType, ResultType, Operator>(left_ptr,
                                 ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteFlatFlat`

```
            case ColumnVectorType::kFlat: {
                return ExecuteFlatFlat<LeftType, RightType, ResultType, Operator>(left,
                  ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteFlatFlatWithNull`

```
        if (nullable) {
            ExecuteFlatFlatWithNull<LeftType, RightType, ResultType, Operator>(left_ptr,
                                     ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteFlatHeterogeneous`

```
            case ColumnVectorType::kHeterogeneous: {
                return ExecuteFlatHeterogeneous<LeftType, RightType, ResultType, Operator>(left,
...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteHeterogeneous`

```
            case ColumnVectorType::kHeterogeneous: {
                return ExecuteHeterogeneous<LeftType, RightType, ResultType, Operator>(left,
    ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteHeterogeneousConstant`

```
            case ColumnVectorType::kConstant: {
                return ExecuteHeterogeneousConstant<LeftType, RightType, ResultType, Operator>(left,
 ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteHeterogeneousFlat`

```
            case ColumnVectorType::kFlat: {
                return ExecuteHeterogeneousFlat<LeftType, RightType, ResultType, Operator>(left,
         ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ExecuteHeterogeneousHeterogeneous`

```
            case ColumnVectorType::kHeterogeneous: {
                return ExecuteHeterogeneousHeterogeneous<LeftType, RightType, ResultType, Operato...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `else`

```
                result_null->SetAllTrue();
            } else {
                result_null->SetAllFalse();
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `export`

```

export module infinity_core:binary_operator;

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## F

### `Finalize`

```
            }
            result->Finalize(1);
        } else if (left_vector_type == ColumnVectorType::kFlat && right_vector_type == ColumnVectorType...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `false`

```
            if (row_index >= count) {
                return false;
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `function`

```
template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need to...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `functions`

```
private:
    // Level-1 switch case functions
    template <typename LeftType, typename RightType, typename ResultType, typename Operator>
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## G

### `GetCompactBit`

```
                bool answer;
                Operator::Execute(left->buffer_->GetCompactBit(0),
                                  right->buffer_->GetC...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `get`

```
                BooleanColumnWriter result_ptr(result);
                Operator::Execute(left_ptr[0], right_ptr[0], result_ptr[0], result_null.get(),...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## H

### `handled`

```
public:
    // TODO: MixedType is not handled now.
    template <typename LeftType, typename RightType, typename ResultType, typename Operator>
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Invalid`

```
        if (!check_vector_type_valid(left_vector_type) || !check_vector_type_valid(right_vector_type)) {
            UnrecoverableError("Invalid input...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `IsAllTrue`

```
        if (left_vector_type == ColumnVectorType::kConstant && right_vector_type == ColumnVectorType::kConstant) {
            if (!nullable || (left_...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `IsAnyOf`

```
    template <typename LeftType, typename RightType, typename ResultType, typename Operator>
        requires IsAnyOf<MixedT, LeftType, RightType, Res...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `implement`

```
template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need to...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `implemented`

```
            case ColumnVectorType::kCompactBit: {
                UnrecoverableError("CompactBit isn't implemented.");
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `import`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `infinity`

```

export module infinity_core:binary_operator;

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:binary_operator;

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `infinity_exception`

```
import :vector_buffer;
import :infinity_exception;
import :roaring_bitmap;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `inline`

```
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
                               const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `input`

```
        if (!check_vector_type_valid(left_vector_type) || !check_vector_type_valid(right_vector_type)) {
            UnrecoverableError("Invalid input...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `internal_types`

```
import third_party;
import internal_types;

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `isn`

```
            case ColumnVectorType::kCompactBit: {
                UnrecoverableError("CompactBit isn't implemented.");
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `keep_mask`

```
                    Operator::Execute(left_u8[count_bytes], right_u8[count_bytes], ans, result_null.get(), 0, nullptr, nullptr, state_ptr);
          ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `LeftType`

```

template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need t...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Level`

```
private:
    // Level-1 switch case functions
    template <typename LeftType, typename RightType, typename ResultType, typename Operator>
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left`

```
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
                               const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left_boolean`

```
        *result_null = *right_null;
        const BooleanT left_boolean = left_u8 & static_cast<u8>(1);
        result_null->RoaringBitmapApplyFunc([&...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left_c`

```
        } else if (left_vector_type == ColumnVectorType::kConstant && right_vector_type == ColumnVectorType::kFlat) {
            auto left_c = Column...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left_constant`

```

    static inline void ResultBooleanExecuteWithNull(auto left_constant,
                                                    const std::shared_ptr<Col...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left_null`

```
        }
        const auto &left_null = left->nulls_ptr_;
        const auto &right_null = right->nulls_ptr_;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left_ptr`

```
            if (!nullable || (left_null->IsAllTrue() && right_null->IsAllTrue())) {
                auto left_ptr = ColumnValueReader<LeftType>(left);...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left_u8`

```
                size_t count_tail = count % 8;
                auto left_u8 = reinterpret_cast<const u8 *>(left->data());
                auto right_u...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left_value`

```
        } else if (left_vector_type == ColumnVectorType::kConstant && right_vector_type == ColumnVectorType::kCompactBit) {
            bool left_valu...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `left_vector_type`

```

        auto left_vector_type = left->vector_type();
        auto right_vector_type = right->vector_type();
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `logger`

```
import :status;
import :logger;

```

[↑ Back to docs](binary_operator_cppm_docs.md)


## M

### `MergeAnd`

```
        *result_null = *left_null;
        result_null->MergeAnd(*right_null);
        ColumnValueReader<LeftType> left_ptr(left);
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `MixedT`

```
public:
    // TODO: MixedType is not handled now.
    template <typename LeftType, typename RightType, typename ResultType, typename Operator>
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `MixedType`

```
public:
    // TODO: MixedType is not handled now.
    template <typename LeftType, typename RightType, typename ResultType, typename Operator>
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](binary_operator_cppm_docs.md)


## N

### `Not`

```
                                                bool) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `NotSupport`

```
                                                bool) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `need`

```
template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need to...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `needs`

```
                               bool nullable) {
        UnrecoverableError("MixedType needs to be specialized.");
    }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `new`

```
template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need to...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `now`

```
        auto right_vector_type = right->vector_type();
        // now only support ColumnVectorType::kConstant and ColumnVectorType::kCompactBit for B...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `null`

```
                               void *state_ptr,
                               bool nullable) {

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `nullable`

```
                               void *state_ptr,
                               bool nullable) {

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `nullptr`

```
                BooleanColumnWriter result_ptr(result);
                Operator::Execute(left_ptr[0], right_ptr[0], result_ptr[0], result_null.get(),...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `nulls_ptr_`

```
        }
        const auto &left_null = left->nulls_ptr_;
        const auto &right_null = right->nulls_ptr_;
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## O

### `Operator`

```

template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need t...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `only`

```
        auto check_vector_type_valid = [](ColumnVectorType vector_type) {
            // only support kFlat and kConstant
            return vector_ty...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `operation`

```
        } else {
            UnrecoverableError("Wrong boolean operation.");
        }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## P

### `PODValueType`

```
    // case for type which can be accessed by type_ptr[i]
    template <PODValueType LeftType, PODValueType RightType, PODValueType ResultType, typena...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `private`

```

private:
    static inline void ResultBooleanExecuteWithNull(const std::shared_ptr<ColumnVector> &left,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `public`

```
class BooleanResultBinaryOperator {
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status);
    }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ResultBooleanExecuteWithNull`

```
            } else {
                ResultBooleanExecuteWithNull(left, right, result, count, state_ptr);
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `ResultType`

```
    // TODO: MixedType is not handled now.
    template <typename LeftType, typename RightType, typename ResultType, typename Operator>
        requir...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `RightType`

```

template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need t...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `RoaringBitmapApplyFunc`

```
        BooleanColumnWriter result_ptr(result);
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) -> bool {
            if (row_index >= ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `reinterpret_cast`

```
                size_t count_tail = count % 8;
                auto left_u8 = reinterpret_cast<const u8 *>(left->data());
                auto right_u...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `requires`

```
template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need to...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `result`

```
                               const std::shared_ptr<ColumnVector> &right,
                               std::shared_ptr<ColumnVector> &result,
     ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `result_null`

```
        const auto &right_null = right->nulls_ptr_;
        auto &result_null = result->nulls_ptr_;
        if (left_vector_type == ColumnVectorType::...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `result_ptr`

```
                auto right_ptr = ColumnValueReader<RightType>(right);
                BooleanColumnWriter result_ptr(result);
                Operator...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `result_u8`

```
                auto right_u8 = reinterpret_cast<const u8 *>(right->data());
                auto result_u8 = reinterpret_cast<u8 *>(result->data());
...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `return`

```
            // only support kFlat and kConstant
            return vector_type == ColumnVectorType::kFlat || vector_type == ColumnVectorType::kConstan...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `returns`

```

    // case for BinaryOperator which returns BooleanT result
    template <BinaryGenerateBoolean LeftType, BinaryGenerateBoolean RightType, std::same...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right_boolean`

```
        *result_null = *left_null;
        const BooleanT right_boolean = right_u8 & static_cast<u8>(1);
        result_null->RoaringBitmapApplyFunc([...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right_c`

```
        } else if (left_vector_type == ColumnVectorType::kFlat && right_vector_type == ColumnVectorType::kConstant) {
            auto right_c = Colum...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right_constant`

```
    static inline void ResultBooleanExecuteWithNull(const std::shared_ptr<ColumnVector> &left,
                                                    aut...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right_null`

```
        const auto &left_null = left->nulls_ptr_;
        const auto &right_null = right->nulls_ptr_;
        auto &result_null = result->nulls_ptr_;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right_ptr`

```
                auto left_ptr = ColumnValueReader<LeftType>(left);
                auto right_ptr = ColumnValueReader<RightType>(right);
             ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right_u8`

```
                auto left_u8 = reinterpret_cast<const u8 *>(left->data());
                auto right_u8 = reinterpret_cast<const u8 *>(right->data())...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right_value`

```
        } else if (left_vector_type == ColumnVectorType::kCompactBit && right_vector_type == ColumnVectorType::kConstant) {
            bool right_val...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `right_vector_type`

```
        auto left_vector_type = left->vector_type();
        auto right_vector_type = right->vector_type();
        auto check_vector_type_valid = [](...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `roaring_bitmap`

```
import :infinity_exception;
import :roaring_bitmap;
import :status;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `row_index`

```
        BooleanColumnWriter result_ptr(result);
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) -> bool {
            if (row_index >= ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Set`

```
                Operator::Execute(left_ptr[0], right_ptr[0], result_ptr[0], result_null.get(), 0, nullptr, nullptr, state_ptr);
                result...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `SetAllFalse`

```
            } else {
                result_null->SetAllFalse();
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `SetAllTrue`

```
                Operator::Execute(left_ptr[0], right_ptr[0], result_ptr[0], result_null.get(), 0, nullptr, nullptr, state_ptr);
                result...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `SetCompactBit`

```
                                  state_ptr);
                result->buffer_->SetCompactBit(0, answer);
                result_null->SetAllTrue();
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Status`

```
                                                bool) {
        Status status = Status::NotSupport("Not implemented");
        RecoverableError(status...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Support`

```
        if (!check_vector_type_valid(left_vector_type) || !check_vector_type_valid(right_vector_type)) {
            UnrecoverableError("Invalid input...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `same`

```
template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need to...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `same_as`

```
template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need to...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `shared_ptr`

```
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
                               const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `should`

```
            case ColumnVectorType::kCompactBit: {
                UnrecoverableError("kCompactBit should not be in this branch.");
            }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `size_t`

```
                               std::shared_ptr<ColumnVector> &result,
                               size_t count,
                               void...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `specialized`

```
                               bool nullable) {
        UnrecoverableError("MixedType needs to be specialized.");
    }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `state_ptr`

```
                               size_t count,
                               void *state_ptr,
                               bool nullable) {
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `state_ptr_left`

```
                               size_t count,
                               void *state_ptr_left,
                               void *state_ptr_right...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `state_ptr_right`

```
                               void *state_ptr_left,
                               void *state_ptr_right,
                               void *state_...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `static`

```
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
                               const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `static_cast`

```
            bool left_value = left->buffer_->GetCompactBit(0);
            u8 left_u8 = left_value ? static_cast<u8>(0xff) : static_cast<u8>(0x00);
  ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `status`

```
import :roaring_bitmap;
import :status;
import :logger;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `support`

```
        auto check_vector_type_valid = [](ColumnVectorType vector_type) {
            // only support kFlat and kConstant
            return vector_ty...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `switch`

```
                               bool nullable) {
        switch (left->vector_type()) {
            case ColumnVectorType::kInvalid: {
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## T

### `TODO`

```
public:
    // TODO: MixedType is not handled now.
    template <typename LeftType, typename RightType, typename ResultType, typename Operator>
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `tail_u8`

```
                if (count_tail > 0) {
                    u8 &tail_u8 = result_u8[count_bytes];
                    u8 ans;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `template`

```

template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need t...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `they`

```
template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need to...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `third_party`

```

import third_party;
import internal_types;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `type`

```
import third_party;
import internal_types;

```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `type_ptr`

```

    // case for type which can be accessed by type_ptr[i]
    template <PODValueType LeftType, PODValueType RightType, PODValueType ResultType, typen...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `typename`

```

template <typename LeftType, typename RightType, typename Operator>
    requires std::same_as<LeftType, RightType> // if they are not same, we need t...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `UnrecoverableError`

```
        if (!check_vector_type_valid(left_vector_type) || !check_vector_type_valid(right_vector_type)) {
            UnrecoverableError("Invalid input...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `u32`

```
        BooleanColumnWriter result_ptr(result);
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) -> bool {
            if (row_index >= ...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `u8`

```
                size_t count_tail = count % 8;
                auto left_u8 = reinterpret_cast<const u8 *>(left->data());
                auto right_u...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `vector`

```

import :column_vector;
import :vector_buffer;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `vector_buffer`

```
import :column_vector;
import :vector_buffer;
import :infinity_exception;
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `vector_type`

```

        auto left_vector_type = left->vector_type();
        auto right_vector_type = right->vector_type();
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `void`

```
public:
    static void inline Execute(const std::shared_ptr<ColumnVector> &left,
                               const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `Wrong`

```
        } else {
            UnrecoverableError("Wrong boolean operation.");
        }
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `which`

```

    // case for BinaryOperator which returns BooleanT result
    template <BinaryGenerateBoolean LeftType, BinaryGenerateBoolean RightType, std::same...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](binary_operator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](binary_operator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
