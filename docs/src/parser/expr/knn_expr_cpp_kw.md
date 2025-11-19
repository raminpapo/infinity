# Keywords Index: knn_expr.cpp

**Source:** `src/parser/expr/knn_expr.cpp`
**Total Keywords:** 181

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `alias_`

```

    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `array`

```
    } else {
        // Traditional array case
        auto embedding_data_ptr = static_cast<char *>(embedding_data_ptr_);
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `auto`

```
    if (opt_params_ != nullptr) {
        for (auto *param_ptr : *opt_params_) {
            delete param_ptr;
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `BFloat16T`

```
            case EmbeddingDataType::kElemBFloat16: {
                auto *data_ptr = reinterpret_cast<BFloat16T *>(embedding_data_ptr_);
            ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `bfloat16`

```
        }
    } else if (strcmp(data_type, "bfloat16") == 0 and distance_type_ != infinity::KnnDistanceType::kHamming) {
        embedding_data_type_ ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `bigint`

```
        }
    } else if (strcmp(data_type, "bigint") == 0 and distance_type_ != infinity::KnnDistanceType::kHamming) {
        dimension_ = query_vec-...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `bit`

```
        memcpy(embedding_data_ptr_, (void *)query_vec->long_array_.data(), dimension_ * sizeof(long));
    } else if (strcmp(data_type, "bit") == 0 an...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `bit_idx`

```
                uint8_t embedding_unit = 0;
                for (long bit_idx = 0; bit_idx < 8; ++bit_idx) {
                    if (query_vec->long_a...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `bool`

```

bool KnnExpr::InitDistanceType(const char *distance_type) {
    if (strcmp(distance_type, "l2") == 0) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `break`

```
                delete[] data_ptr;
                break;
            }
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `ConstantExpr`

```

bool KnnExpr::InitEmbedding(const char *data_type, const ConstantExpr *query_vec) {
    if (strcmp(data_type, "float") == 0 and distance_type_ != inf...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Cosine`

```
    } else if (strcmp(distance_type, "cosine") == 0) {
        distance_type_ = infinity::KnnDistanceType::kCosine;
    } else if (strcmp(distance_typ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `case`

```
        switch (embedding_data_type_) {
            case EmbeddingDataType::kElemDouble: {
                double *data_ptr = reinterpret_cast<double ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `char`

```
        // Traditional array case
        auto embedding_data_ptr = static_cast<char *>(embedding_data_ptr_);
        EmbeddingType tmp_embedding_type...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `char_ptr`

```
            long embedding_size = dimension_ / 8;
            char *char_ptr = new char[embedding_size];
            uint8_t *data_ptr = reinterpret_c...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `column_expr_`

```
KnnExpr::~KnnExpr() {
    if (column_expr_ != nullptr) {
        delete column_expr_;
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `const`

```

std::string KnnExpr::ToString() const {

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `cos`

```
        distance_type_ = infinity::KnnDistanceType::kInnerProduct;
    } else if (strcmp(distance_type, "cosine") == 0) {
        distance_type_ = inf...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `cosine`

```
        distance_type_ = infinity::KnnDistanceType::kInnerProduct;
    } else if (strcmp(distance_type, "cosine") == 0) {
        distance_type_ = inf...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## D

### `data`

```
    }
    if (embedding_data_ptr_ != nullptr) {
        switch (embedding_data_type_) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `data_ptr`

```
    }
    if (embedding_data_ptr_ != nullptr) {
        switch (embedding_data_type_) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `data_type`

```
    if (embedding_data_ptr_ != nullptr) {
        switch (embedding_data_type_) {
            case EmbeddingDataType::kElemDouble: {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `data_type_str`

```
    std::string query_embedding_str;
    std::string data_type_str;

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `delete`

```
    if (column_expr_ != nullptr) {
        delete column_expr_;
        column_expr_ = nullptr;
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `dimension_`

```
        EmbeddingType tmp_embedding_type(std::move(embedding_data_ptr), false);
        query_embedding_str = EmbeddingType::Embedding2String(tmp_embe...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `distance`

```
                                       data_type_str,
                                       KnnDistanceType2Str(distance_type_),
                    ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `distance_type`

```
                                       data_type_str,
                                       KnnDistanceType2Str(distance_type_),
                    ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `distance_type_`

```
                                       data_type_str,
                                       KnnDistanceType2Str(distance_type_),
                    ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `double`

```
            case EmbeddingDataType::kElemDouble: {
                double *data_ptr = reinterpret_cast<double *>(embedding_data_ptr_);
               ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `double_array_`

```
        embedding_data_type_ = infinity::EmbeddingDataType::kElemFloat;
        if (!(query_vec->double_array_.empty())) {
            dimension_ = qu...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## E

### `Embedding2String`

```
        EmbeddingType tmp_embedding_type(std::move(embedding_data_ptr), false);
        query_embedding_str = EmbeddingType::Embedding2String(tmp_embe...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `EmbeddingDataType`

```
        switch (embedding_data_type_) {
            case EmbeddingDataType::kElemDouble: {
                double *data_ptr = reinterpret_cast<double ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `EmbeddingDataType2String`

```
        query_embedding_str = EmbeddingType::Embedding2String(tmp_embedding_type, embedding_data_type_, dimension_);
        data_type_str = Embedding...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `EmbeddingType`

```
        auto embedding_data_ptr = static_cast<char *>(embedding_data_ptr_);
        EmbeddingType tmp_embedding_type(std::move(embedding_data_ptr), fa...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `else`

```
        data_type_str = embedding_data_type_str_.empty() ? "embedding" : embedding_data_type_str_;
    } else {
        // Traditional array case
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `embedding`

```
    }
    if (embedding_data_ptr_ != nullptr) {
        switch (embedding_data_type_) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `embedding_data_ptr`

```
    }
    if (embedding_data_ptr_ != nullptr) {
        switch (embedding_data_type_) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `embedding_data_ptr_`

```
    }
    if (embedding_data_ptr_ != nullptr) {
        switch (embedding_data_type_) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `embedding_data_type_`

```
    if (embedding_data_ptr_ != nullptr) {
        switch (embedding_data_type_) {
            case EmbeddingDataType::kElemDouble: {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `embedding_data_type_str_`

```
        query_embedding_str = query_embedding_expr_->ToString();
        data_type_str = embedding_data_type_str_.empty() ? "embedding" : embedding_da...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `embedding_size`

```
            embedding_data_type_ = infinity::EmbeddingDataType::kElemBit;
            long embedding_size = dimension_ / 8;
            char *char_ptr...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `embedding_unit`

```
            for (long i = 0; i < embedding_size; ++i) {
                uint8_t embedding_unit = 0;
                for (long bit_idx = 0; bit_idx < 8...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `empty`

```

    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `endif`

```
import third_party;
#endif

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `expr_str`

```

    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       column_expr_->ToString(),
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `expression`

```
    if (query_embedding_expr_) {
        // Function expression case (e.g., FDE function)
        query_embedding_str = query_embedding_expr_->ToStrin...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## F

### `FDE`

```
    if (query_embedding_expr_) {
        // Function expression case (e.g., FDE function)
        query_embedding_str = query_embedding_expr_->ToStrin...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Float16T`

```
            case EmbeddingDataType::kElemFloat16: {
                auto *data_ptr = reinterpret_cast<Float16T *>(embedding_data_ptr_);
              ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Function`

```
    if (query_embedding_expr_) {
        // Function expression case (e.g., FDE function)
        query_embedding_str = query_embedding_expr_->ToStrin...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `false`

```
        auto embedding_data_ptr = static_cast<char *>(embedding_data_ptr_);
        EmbeddingType tmp_embedding_type(std::move(embedding_data_ptr), fa...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `filter_expr_`

```
    }
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `filter_str`

```
    }
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `float`

```
            case EmbeddingDataType::kElemFloat: {
                float *data_ptr = reinterpret_cast<float *>(embedding_data_ptr_);
                de...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `float16`

```
        }
    } else if (strcmp(data_type, "float16") == 0 and distance_type_ != infinity::KnnDistanceType::kHamming) {
        embedding_data_type_ =...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `fmt`

```
    }
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `format`

```
    }
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `function`

```
    if (query_embedding_expr_) {
        // Function expression case (e.g., FDE function)
        query_embedding_str = query_embedding_expr_->ToStrin...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## H

### `Hamming`

```
    } else if (strcmp(distance_type, "hamming") == 0) {
        distance_type_ = infinity::KnnDistanceType::kHamming;
    } else {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `hamming`

```
        distance_type_ = infinity::KnnDistanceType::kCosine;
    } else if (strcmp(distance_type, "hamming") == 0) {
        distance_type_ = infinity...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `InitDistanceType`

```

bool KnnExpr::InitDistanceType(const char *distance_type) {
    if (strcmp(distance_type, "l2") == 0) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `InitEmbedding`

```

bool KnnExpr::InitEmbedding(const char *data_type, const ConstantExpr *query_vec) {
    if (strcmp(data_type, "float") == 0 and distance_type_ != inf...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `InnerProduct`

```
    } else if (strcmp(distance_type, "ip") == 0) {
        distance_type_ = infinity::KnnDistanceType::kInnerProduct;
    } else if (strcmp(distance_t...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Invalid`

```
            }
            case EmbeddingDataType::kElemInvalid: {
                //                LOG_CRITICAL("Unexpected embedding data type")
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `import`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `include`

```

#include "knn_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `int`

```
#include "knn_expr.h"
#include "type/internal_types.h"

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `int16_t`

```
            case EmbeddingDataType::kElemInt16: {
                int16_t *data_ptr = reinterpret_cast<int16_t *>(embedding_data_ptr_);
              ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `int32_t`

```
            case EmbeddingDataType::kElemInt32: {
                int32_t *data_ptr = reinterpret_cast<int32_t *>(embedding_data_ptr_);
              ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `int64_t`

```
            case EmbeddingDataType::kElemInt64: {
                int64_t *data_ptr = reinterpret_cast<int64_t *>(embedding_data_ptr_);
              ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `int8_t`

```
            case EmbeddingDataType::kElemInt8: {
                int8_t *data_ptr = reinterpret_cast<int8_t *>(embedding_data_ptr_);
                d...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `integer`

```
        }
    } else if (strcmp(data_type, "integer") == 0 and distance_type_ != infinity::KnnDistanceType::kHamming) {
        dimension_ = query_vec...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `internal_types`

```
#include "knn_expr.h"
#include "type/internal_types.h"

```

[↑ Back to docs](knn_expr_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `KnnDistanceType`

```
                                       data_type_str,
                                       KnnDistanceType2Str(distance_type_),
                    ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `KnnDistanceType2Str`

```
                                       data_type_str,
                                       KnnDistanceType2Str(distance_type_),
                    ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `KnnExpr`

```

KnnExpr::~KnnExpr() {
    if (column_expr_ != nullptr) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `knn`

```

#include "knn_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `knn_distance_type`

```

std::string KnnExpr::KnnDistanceType2Str(KnnDistanceType knn_distance_type) {
    switch (knn_distance_type) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `knn_expr`

```

#include "knn_expr.h"
#include "type/internal_types.h"
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `LOG_CRITICAL`

```
            case EmbeddingDataType::kElemInvalid: {
                //                LOG_CRITICAL("Unexpected embedding data type")
                i...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `long`

```
            embedding_data_ptr_ = new float[dimension_];
            for (long i = 0; i < dimension_; ++i) {
                ((float *)(embedding_data...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `long_array_`

```
        }
        if (!(query_vec->long_array_.empty())) {
            dimension_ = query_vec->long_array_.size();
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## M

### `MATCH`

```

    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       column_expr_->ToString(),
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `memcpy`

```

        memcpy(embedding_data_ptr_, (void *)query_vec->long_array_.data(), dimension_ * sizeof(long));
    } else if (strcmp(data_type, "bit") == 0 a...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `move`

```
        auto embedding_data_ptr = static_cast<char *>(embedding_data_ptr_);
        EmbeddingType tmp_embedding_type(std::move(embedding_data_ptr), fa...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `new`

```
            dimension_ = query_vec->double_array_.size();
            embedding_data_ptr_ = new float[dimension_];
            for (long i = 0; i < di...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `nullptr`

```
KnnExpr::~KnnExpr() {
    if (column_expr_ != nullptr) {
        delete column_expr_;
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `opt_params_`

```

    if (opt_params_ != nullptr) {
        for (auto *param_ptr : *opt_params_) {
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `own_memory_`

```

    if (!own_memory_) {
        return;
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## P

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `ParserError`

```
        case KnnDistanceType::kInvalid: {
            ParserError("Invalid knn distance type");
            break;
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `param_name_`

```
        for (size_t i = 0; i < opt_params_->size(); ++i) {
            expr_str += fmt::format("{}={}", (*opt_params_)[i]->param_name_, (*opt_params_)...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `param_ptr`

```
    if (opt_params_ != nullptr) {
        for (auto *param_ptr : *opt_params_) {
            delete param_ptr;
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `param_value_`

```
        for (size_t i = 0; i < opt_params_->size(); ++i) {
            expr_str += fmt::format("{}={}", (*opt_params_)[i]->param_name_, (*opt_params_)...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## Q

### `query_embedding_expr_`

```

    if (query_embedding_expr_) {
        // Function expression case (e.g., FDE function)
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `query_embedding_str`

```

    std::string query_embedding_str;
    std::string data_type_str;
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `query_vec`

```

bool KnnExpr::InitEmbedding(const char *data_type, const ConstantExpr *query_vec) {
    if (strcmp(data_type, "float") == 0 and distance_type_ != inf...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## R

### `reinterpret_cast`

```
            case EmbeddingDataType::kElemDouble: {
                double *data_ptr = reinterpret_cast<double *>(embedding_data_ptr_);
               ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `return`

```
    if (!own_memory_) {
        return;
    }
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `short`

```
        embedding_data_type_ = infinity::EmbeddingDataType::kElemInt16;
        embedding_data_ptr_ = new short int[dimension_];

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `size`

```
        expr_str += '(';
        for (size_t i = 0; i < opt_params_->size(); ++i) {
            expr_str += fmt::format("{}={}", (*opt_params_)[i]->pa...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `size_t`

```
        expr_str += '(';
        for (size_t i = 0; i < opt_params_->size(); ++i) {
            expr_str += fmt::format("{}={}", (*opt_params_)[i]->pa...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `sizeof`

```

        memcpy(embedding_data_ptr_, (void *)query_vec->long_array_.data(), dimension_ * sizeof(long));
    } else if (strcmp(data_type, "bit") == 0 a...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `smallint`

```
        }
    } else if (strcmp(data_type, "smallint") == 0 and distance_type_ != infinity::KnnDistanceType::kHamming) {
        dimension_ = query_ve...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `static_cast`

```
        // Traditional array case
        auto embedding_data_ptr = static_cast<char *>(embedding_data_ptr_);
        EmbeddingType tmp_embedding_type...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `std`

```

std::string KnnExpr::ToString() const {

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `strcmp`

```
bool KnnExpr::InitDistanceType(const char *distance_type) {
    if (strcmp(distance_type, "l2") == 0) {
        distance_type_ = infinity::KnnDistance...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `string`

```

std::string KnnExpr::ToString() const {

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `switch`

```
    if (embedding_data_ptr_ != nullptr) {
        switch (embedding_data_type_) {
            case EmbeddingDataType::kElemDouble: {
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## T

### `ToString`

```

std::string KnnExpr::ToString() const {

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Traditional`

```
    } else {
        // Traditional array case
        auto embedding_data_ptr = static_cast<char *>(embedding_data_ptr_);
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `tinyint`

```
        }
    } else if (strcmp(data_type, "tinyint") == 0 and distance_type_ != infinity::KnnDistanceType::kHamming) {
        dimension_ = query_vec...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `tmp_embedding_type`

```
        auto embedding_data_ptr = static_cast<char *>(embedding_data_ptr_);
        EmbeddingType tmp_embedding_type(std::move(embedding_data_ptr), fa...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `topn_`

```
                                       KnnDistanceType2Str(distance_type_),
                                       topn_,
                            ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `type`

```
#include "knn_expr.h"
#include "type/internal_types.h"

```

[↑ Back to docs](knn_expr_cpp_docs.md)


## U

### `Unexpected`

```
            case EmbeddingDataType::kElemInvalid: {
                //                LOG_CRITICAL("Unexpected embedding data type")
                i...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `uint8_t`

```
            case EmbeddingDataType::kElemUInt8: {
                uint8_t *data_ptr = reinterpret_cast<uint8_t *>(embedding_data_ptr_);
              ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `unsigned`

```
        }
    } else if (strcmp(data_type, "unsigned tinyint") == 0 and distance_type_ != infinity::KnnDistanceType::kHamming) {
        dimension_ = ...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## V

### `VECTOR`

```

    std::string expr_str = fmt::format("MATCH VECTOR ({}, {}, {}, {}, {}{})",
                                       column_expr_->ToString(),
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `void`

```

        memcpy(embedding_data_ptr_, (void *)query_vec->long_array_.data(), dimension_ * sizeof(long));
    } else if (strcmp(data_type, "bit") == 0 a...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `WHERE`

```
    }
    const auto filter_str = filter_expr_ ? fmt::format(", WHERE {}", filter_expr_->ToString()) : "";

```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expr_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
