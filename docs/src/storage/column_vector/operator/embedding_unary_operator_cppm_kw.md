# Keywords Index: embedding_unary_operator.cppm

**Source:** `src/storage/column_vector/operator/embedding_unary_operator.cppm`
**Total Keywords:** 149

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Attempting`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `auto`

```
                               bool nullable) {
        const auto *input_ptr = (const InputElemType *)(input->data());
        const std::shared_ptr<...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Bit`

```
        const auto *input_ptr = (const InputElemType *)(input->data());
        const std::shared_ptr<Bitmask> &input_null = input->nulls_ptr_;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Bitmask`

```
        const auto *input_ptr = (const InputElemType *)(input->data());
        const std::shared_ptr<Bitmask> &input_null = input->nulls_ptr_;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `bool`

```
                               void *state_ptr,
                               bool nullable) {
        const auto *input_ptr = (const InputElemType *...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `break`

```
                UnrecoverableError("Invalid column vector type.");
                break;
            }
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `ColumnVector`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `ColumnVectorType`

```
        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
                UnrecoverableError("Invalid column vector type....
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Compact`

```
            }
            case ColumnVectorType::kCompactBit: {
                UnrecoverableError("Compact Bit embedding is not implemented yet.");
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `case`

```
        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
                UnrecoverableError("Invalid column vector type....
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `class`

```

export class EmbeddingUnaryOperator {
public:
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `column`

```
import :roaring_bitmap;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `column_vector`

```
import :roaring_bitmap;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `const`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `constant`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `count`

```
                               std::shared_ptr<ColumnVector> &result,
                               size_t count,
                               void...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## D

### `Dimension`

```
        auto embedding_info = static_cast<EmbeddingInfo *>(input->data_type()->type_info().get());
        size_t dim = embedding_info->Dimension();

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `data`

```
                               bool nullable) {
        const auto *input_ptr = (const InputElemType *)(input->data());
        const std::shared_ptr<...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `data_type`

```

        auto embedding_info = static_cast<EmbeddingInfo *>(input->data_type()->type_info().get());
        size_t dim = embedding_info->Dimension();
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `dim`

```
        auto embedding_info = static_cast<EmbeddingInfo *>(input->data_type()->type_info().get());
        size_t dim = embedding_info->Dimension();

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## E

### `EmbeddingInfo`

```

        auto embedding_info = static_cast<EmbeddingInfo *>(input->data_type()->type_info().get());
        size_t dim = embedding_info->Dimension();
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `EmbeddingUnaryOperator`

```

export class EmbeddingUnaryOperator {
public:
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Execute`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `ExecuteFlat`

```
                if (nullable) {
                    ExecuteFlatWithNull<InputElemType, OutputElemType, Operator>(input_ptr,
                          ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `ExecuteFlatWithNull`

```
                if (nullable) {
                    ExecuteFlatWithNull<InputElemType, OutputElemType, Operator>(input_ptr,
                          ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `ExecuteHeterogeneous`

```
                UnrecoverableError("Heterogeneous embedding is not implemented yet.");
                // return ExecuteHeterogeneous<InputElemType, O...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `else`

```
                                                                                 state_ptr);
                } else {
                    ExecuteFlat<...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `embedding`

```

export module infinity_core:embedding_unary_operator;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `embedding_info`

```

import embedding_info;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `embedding_unary_operator`

```

export module infinity_core:embedding_unary_operator;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `execute`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `export`

```

export module infinity_core:embedding_unary_operator;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## F

### `Finalize`

```
                // Result tail_index need to update.
                result->Finalize(count);
                return;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `false`

```
            if (row_index >= count) {
                return false;
            }
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `flat`

```
                if (result->vector_type() != ColumnVectorType::kFlat) {
                    UnrecoverableError("Target vector type isn't flat.");
    ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## G

### `get`

```

        auto embedding_info = static_cast<EmbeddingInfo *>(input->data_type()->type_info().get());
        size_t dim = embedding_info->Dimension();
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## H

### `Heterogeneous`

```
            }
            case ColumnVectorType::kHeterogeneous: {
                UnrecoverableError("Heterogeneous embedding is not implemented yet....
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `InputElemType`

```
public:
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnV...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Invalid`

```
        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
                UnrecoverableError("Invalid column vector type....
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `implemented`

```
            case ColumnVectorType::kHeterogeneous: {
                UnrecoverableError("Heterogeneous embedding is not implemented yet.");
          ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `import`

```

import :roaring_bitmap;
import :column_vector;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `infinity`

```

export module infinity_core:embedding_unary_operator;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:embedding_unary_operator;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `infinity_exception`

```
import :column_vector;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `inline`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `input`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `input_null`

```
        const auto *input_ptr = (const InputElemType *)(input->data());
        const std::shared_ptr<Bitmask> &input_null = input->nulls_ptr_;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `input_ptr`

```
                               bool nullable) {
        const auto *input_ptr = (const InputElemType *)(input->data());
        const std::shared_ptr<...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `isn`

```
                if (result->vector_type() != ColumnVectorType::kFlat) {
                    UnrecoverableError("Target vector type isn't flat.");
    ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `module`

```

export module infinity_core:embedding_unary_operator;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `more`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `need`

```
                }
                // Result tail_index need to update.
                result->Finalize(count);
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `nullable`

```
                               void *state_ptr,
                               bool nullable) {
        const auto *input_ptr = (const InputElemType *...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `nulls_ptr_`

```
        const auto *input_ptr = (const InputElemType *)(input->data());
        const std::shared_ptr<Bitmask> &input_null = input->nulls_ptr_;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## O

### `Operator`

```

export class EmbeddingUnaryOperator {
public:
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `OutputElemType`

```
public:
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnV...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `one`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `private`

```

private:
    template <typename InputElemType, typename OutputElemType, typename Operator>
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `public`

```
export class EmbeddingUnaryOperator {
public:
    template <typename InputElemType, typename OutputElemType, typename Operator>
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## R

### `Result`

```
                }
                // Result tail_index need to update.
                result->Finalize(count);
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `ResultElemType`

```

    template <typename InputElemType, typename ResultElemType, typename Operator>
    static void inline ExecuteFlatWithNull(const InputElemType *inp...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `RoaringBitmapApplyFunc`

```
        *result_null = *input_null;
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) {
            if (row_index >= count) {
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `result`

```
    static void inline Execute(const std::shared_ptr<ColumnVector> &input,
                               std::shared_ptr<ColumnVector> &result,
     ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `result_null`

```
        auto *result_ptr = (OutputElemType *)(result->data());
        std::shared_ptr<Bitmask> &result_null = result->nulls_ptr_;

```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `result_ptr`

```

        auto *result_ptr = (OutputElemType *)(result->data());
        std::shared_ptr<Bitmask> &result_null = result->nulls_ptr_;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `return`

```
                result->Finalize(count);
                return;
            }
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `roaring_bitmap`

```

import :roaring_bitmap;
import :column_vector;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `row`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `row_index`

```
        *result_null = *input_null;
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) {
            if (row_index >= count) {
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `SetAllTrue`

```
                if (nullable) {
                    result_null->SetAllTrue();
                    Operator::template Execute<InputElemType, OutputEle...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `SetFalse`

```
                } else {
                    result_null->SetFalse(0);
                }
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `shared_ptr`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `size_t`

```
                               std::shared_ptr<ColumnVector> &result,
                               size_t count,
                               void...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `state_ptr`

```
                               size_t count,
                               void *state_ptr,
                               bool nullable) {
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `static`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `static_cast`

```

        auto embedding_info = static_cast<EmbeddingInfo *>(input->data_type()->type_info().get());
        size_t dim = embedding_info->Dimension();
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `std`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `switch`

```

        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## T

### `Target`

```
                if (result->vector_type() != ColumnVectorType::kFlat) {
                    UnrecoverableError("Target vector type isn't flat.");
    ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `tail_index`

```
                }
                // Result tail_index need to update.
                result->Finalize(count);
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `template`

```
public:
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnV...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `than`

```
                if (count != 1) {
                    UnrecoverableError("Attempting to execute more than one row of the constant column vector.");
  ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `type`

```
public:
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnV...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `type_info`

```

        auto embedding_info = static_cast<EmbeddingInfo *>(input->data_type()->type_info().get());
        size_t dim = embedding_info->Dimension();
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `typename`

```
public:
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnV...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `UnrecoverableError`

```
            case ColumnVectorType::kInvalid: {
                UnrecoverableError("Invalid column vector type.");
                break;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `u32`

```
        *result_null = *input_null;
        result_null->RoaringBitmapApplyFunc([&](u32 row_index) {
            if (row_index >= count) {
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `update`

```
                }
                // Result tail_index need to update.
                result->Finalize(count);
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `vector`

```
import :roaring_bitmap;
import :column_vector;
import :infinity_exception;
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `vector_type`

```

        switch (input->vector_type()) {
            case ColumnVectorType::kInvalid: {
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `void`

```
    template <typename InputElemType, typename OutputElemType, typename Operator>
    static void inline Execute(const std::shared_ptr<ColumnVector> &...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `yet`

```
            case ColumnVectorType::kHeterogeneous: {
                UnrecoverableError("Heterogeneous embedding is not implemented yet.");
          ...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_unary_operator_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
