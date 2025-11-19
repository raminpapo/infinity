# Keywords Index: unary_operator.cppm

**Source:** `src/storage/column_vector/operator/unary_operator.cppm`
**Total Keywords:** 170

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Attempting`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ans`

```
            u8 &tail_u8 = result_u8[count_bytes];
            u8 ans;
            Operator::Execute(input_u8[count_bytes], ans, result_null.get(), 0, ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `answer`

```
            // This row isn't null
            BooleanT answer;
            Operator::Execute(input->buffer_->GetCompactBit(row_index), answer, result...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `auto`

```
                               bool nullable) {
        const auto *input_ptr = (const InputType *)(input->data());
        const std::shared_ptr<Bitm...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Bitmask`

```
        const auto *input_ptr = (const InputType *)(input->data());
        const std::shared_ptr<Bitmask> &input_null = input->nulls_ptr_;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `BooleanT`

```
                }
                if constexpr (!std::is_same_v<std::remove_cv_t<InputType>, BooleanT> || !std::is_same_v<std::remove_cv_t<ResultType>...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `bool`

```
                               void *state_ptr,
                               bool nullable) {
        const auto *input_ptr = (const InputType *)(in...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `buffer_`

```
                        BooleanT result_value;
                        Operator::Execute(input->buffer_->GetCompactBit(0), result_value, result_null.g...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ColumnVector`

```

struct ColumnVectorCastData;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ColumnVectorCastData`

```

struct ColumnVectorCastData;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ColumnVectorType`

```
        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
                UnrecoverableError("Invalid column vector type....
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `case`

```
        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
                UnrecoverableError("Invalid column vector type....
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `class`

```

export class UnaryOperator {
public:
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `column`

```

import :column_vector;
import :logger;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `column_vector`

```

import :column_vector;
import :logger;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `const`

```
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
 ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `constant`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `constexpr`

```
                }
                if constexpr (!std::is_same_v<std::remove_cv_t<InputType>, BooleanT> || !std::is_same_v<std::remove_cv_t<ResultType>...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `count`

```
                               std::shared_ptr<ColumnVector> &result,
                               size_t count,
                               void...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `count_bytes`

```
        result_null->SetAllTrue();
        size_t count_bytes = count / 8;
        size_t count_tail = count % 8;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `count_tail`

```
        size_t count_bytes = count / 8;
        size_t count_tail = count % 8;
        auto input_u8 = reinterpret_cast<const u8 *>(input->data());
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## D

### `data`

```
                               bool nullable) {
        const auto *input_ptr = (const InputType *)(input->data());
        const std::shared_ptr<Bitm...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## E

### `EmbeddingT`

```
                        result->buffer_->SetCompactBit(0, result_value);
                    } else if constexpr (std::is_same_v<InputType, EmbeddingT...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Execute`

```
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
 ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ExecuteBoolean`

```
                if (nullable && !(input_null->IsAllTrue())) {
                    ExecuteBooleanWithNull<Operator>(input, result, count, state_ptr_inp...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ExecuteBooleanWithNull`

```
                if (nullable && !(input_null->IsAllTrue())) {
                    ExecuteBooleanWithNull<Operator>(input, result, count, state_ptr_inp...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ExecuteFlat`

```
                    if (nullable)
                        ExecuteFlatToBooleanWithNull<InputType, ResultType, Operator>(input_ptr, result, count, stat...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ExecuteFlatToBoolean`

```
                    if (nullable)
                        ExecuteFlatToBooleanWithNull<InputType, ResultType, Operator>(input_ptr, result, count, stat...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ExecuteFlatToBooleanWithNull`

```
                    if (nullable)
                        ExecuteFlatToBooleanWithNull<InputType, ResultType, Operator>(input_ptr, result, count, stat...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ExecuteFlatWithNull`

```
                    if (nullable) {
                        ExecuteFlatWithNull<InputType, ResultType, Operator>(input_ptr,
                          ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ExecuteHeterogeneous`

```
            case ColumnVectorType::kHeterogeneous: {
                return ExecuteHeterogeneous<InputType, ResultType, Operator>(input_ptr, result_pt...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `else`

```
                    ExecuteBooleanWithNull<Operator>(input, result, count, state_ptr_input, state_ptr);
                } else {
                    E...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `embedding_input`

```
                    } else if constexpr (std::is_same_v<InputType, EmbeddingT>) {
                        EmbeddingT embedding_input(input->data(), fa...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `error`

```
        }
        UnrecoverableError("Unexpected error.");
    }
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `execute`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `export`

```

export module infinity_core:unary_operator;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## F

### `Finalize`

```
                // Result tail_index need to update.
                result->Finalize(count);
                return;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `false`

```
                    } else if constexpr (std::is_same_v<InputType, EmbeddingT>) {
                        EmbeddingT embedding_input(input->data(), fa...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `flat`

```
                // if (result->vector_type() != ColumnVectorType::kFlat) {
                //     UnrecoverableError("Target vector type isn't flat.")...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## G

### `GetCompactBit`

```
                        BooleanT result_value;
                        Operator::Execute(input->buffer_->GetCompactBit(0), result_value, result_null.g...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `get`

```
                if (result->vector_type() != ColumnVectorType::kCompactBit) {
                    UnrecoverableError("Target vector type isn't kCompac...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `InputType`

```
public:
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Invalid`

```
        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
                UnrecoverableError("Invalid column vector type....
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `IsAllTrue`

```
                }
                if (nullable && !(input_null->IsAllTrue())) {
                    ExecuteBooleanWithNull<Operator>(input, result, co...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `import`

```

import :column_vector;
import :logger;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `infinity`

```

export module infinity_core:unary_operator;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:unary_operator;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :roaring_bitmap;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `inline`

```
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
 ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `input`

```
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
 ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `input_null`

```
        const auto *input_ptr = (const InputType *)(input->data());
        const std::shared_ptr<Bitmask> &input_null = input->nulls_ptr_;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `input_ptr`

```
                               bool nullable) {
        const auto *input_ptr = (const InputType *)(input->data());
        const std::shared_ptr<Bitm...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `input_u8`

```
        size_t count_tail = count % 8;
        auto input_u8 = reinterpret_cast<const u8 *>(input->data());
        auto result_u8 = reinterpret_cast<...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `is_same_v`

```
                }
                if constexpr (!std::is_same_v<std::remove_cv_t<InputType>, BooleanT> || !std::is_same_v<std::remove_cv_t<ResultType>...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `isn`

```
                if (result->vector_type() != ColumnVectorType::kCompactBit) {
                    UnrecoverableError("Target vector type isn't kCompac...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `keep_mask`

```
            Operator::Execute(input_u8[count_bytes], ans, result_null.get(), 0, state_ptr_input, state_ptr);
            u8 keep_mask = u8(0xff) << co...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `logger`

```
import :column_vector;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## M

### `match`

```
                if constexpr (!std::is_same_v<std::remove_cv_t<InputType>, BooleanT> || !std::is_same_v<std::remove_cv_t<ResultType>, BooleanT>) {
   ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `module`

```

export module infinity_core:unary_operator;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `more`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `need`

```
                }
                // Result tail_index need to update.
                result->Finalize(count);
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `null`

```
                               void *state_ptr,
                               bool nullable) {
        const auto *input_ptr = (const InputType *)(in...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `nullable`

```
                               void *state_ptr,
                               bool nullable) {
        const auto *input_ptr = (const InputType *)(in...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `nulls_ptr_`

```
        const auto *input_ptr = (const InputType *)(input->data());
        const std::shared_ptr<Bitmask> &input_null = input->nulls_ptr_;

```

[↑ Back to docs](unary_operator_cppm_docs.md)


## O

### `Operator`

```

export class UnaryOperator {
public:
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `one`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `private`

```

private:
    template <typename InputType, typename ResultType, typename Operator>
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `public`

```
export class UnaryOperator {
public:
    template <typename InputType, typename ResultType, typename Operator>
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## R

### `Reset`

```
                                                                          state_ptr);
                        embedding_input.Reset();
               ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Result`

```
public:
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `ResultType`

```
public:
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `RoaringBitmapApplyFunc`

```
        *result_null = *input_null;
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) -> bool {
            if (row_index >= count) {
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `reinterpret_cast`

```
        size_t count_tail = count % 8;
        auto input_u8 = reinterpret_cast<const u8 *>(input->data());
        auto result_u8 = reinterpret_cast<...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `remove_cv_t`

```
                }
                if constexpr (!std::is_same_v<std::remove_cv_t<InputType>, BooleanT> || !std::is_same_v<std::remove_cv_t<ResultType>...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `result`

```
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
                               std::shared_ptr<ColumnVector> &result,
     ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `result_null`

```
        auto *result_ptr = (ResultType *)(result->data());
        std::shared_ptr<Bitmask> &result_null = result->nulls_ptr_;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `result_ptr`

```

        auto *result_ptr = (ResultType *)(result->data());
        std::shared_ptr<Bitmask> &result_null = result->nulls_ptr_;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `result_u8`

```
        auto input_u8 = reinterpret_cast<const u8 *>(input->data());
        auto result_u8 = reinterpret_cast<u8 *>(result->data());
        for (siz...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `result_value`

```
                    if constexpr (std::is_same_v<InputType, BooleanT> and std::is_same_v<ResultType, BooleanT>) {
                        BooleanT res...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `return`

```
                result->Finalize(count);
                return;
            }
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `roaring_bitmap`

```
import :infinity_exception;
import :roaring_bitmap;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `row`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `row_index`

```
        *result_null = *input_null;
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) -> bool {
            if (row_index >= count) {
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `SetAllTrue`

```
                } else {
                    result_null->SetAllTrue();
                    if constexpr (std::is_same_v<InputType, BooleanT> and std:...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `SetCompactBit`

```
                        Operator::Execute(input->buffer_->GetCompactBit(0), result_value, result_null.get(), 0, state_ptr_input, state_ptr);
         ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `SetFalse`

```
                if (nullable && !(input_null->IsAllTrue())) {
                    result_null->SetFalse(0);
                } else {
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `shared_ptr`

```
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
 ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `should`

```
                if constexpr (!std::is_same_v<std::remove_cv_t<InputType>, BooleanT> || !std::is_same_v<std::remove_cv_t<ResultType>, BooleanT>) {
   ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `size_t`

```
                               std::shared_ptr<ColumnVector> &result,
                               size_t count,
                               void...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `state_ptr`

```
                               size_t count,
                               void *state_ptr_input,
                               void *state_ptr,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `state_ptr_input`

```
                               size_t count,
                               void *state_ptr_input,
                               void *state_ptr,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `static`

```
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
 ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `struct`

```

struct ColumnVectorCastData;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `switch`

```

        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## T

### `Target`

```
                if (result->vector_type() != ColumnVectorType::kCompactBit) {
                    UnrecoverableError("Target vector type isn't kCompac...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `This`

```
            }
            // This row isn't null
            BooleanT answer;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `tail_index`

```
                }
                // Result tail_index need to update.
                result->Finalize(count);
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `tail_u8`

```
        if (count_tail > 0) {
            u8 &tail_u8 = result_u8[count_bytes];
            u8 ans;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `template`

```
public:
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `than`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `type`

```

import internal_types;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `typename`

```
public:
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## U

### `UnaryOperator`

```

export class UnaryOperator {
public:
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Unexpected`

```
        }
        UnrecoverableError("Unexpected error.");
    }
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `UnrecoverableError`

```
            case ColumnVectorType::kInvalid: {
                UnrecoverableError("Invalid column vector type.");
            }
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `u32`

```
        *result_null = *input_null;
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) -> bool {
            if (row_index >= count) {
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `u8`

```
        size_t count_tail = count % 8;
        auto input_u8 = reinterpret_cast<const u8 *>(input->data());
        auto result_u8 = reinterpret_cast<...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `unary_operator`

```

export module infinity_core:unary_operator;

```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `update`

```
                }
                // Result tail_index need to update.
                result->Finalize(count);
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `vector`

```

import :column_vector;
import :logger;
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `vector_type`

```

        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `void`

```
    template <typename InputType, typename ResultType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
 ...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](unary_operator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](unary_operator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
