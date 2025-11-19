# Keywords Index: knn_expr.h

**Source:** `src/parser/expr/knn_expr.h`
**Total Keywords:** 130

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `bool`

```
public:
    explicit KnnExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kKnn), own_memory_(own_memory) {}

```

[↑ Back to docs](knn_expr_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `ConstantExpr`

```

    bool InitEmbedding(const char *data_type, const ConstantExpr *query_vec);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `char`

```

    bool InitDistanceType(const char *distance_type);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `class`

```

enum class KnnDistanceType {
    kInvalid,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `column_expr_`

```

    ParsedExpr *column_expr_{};
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `complex`

```
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"

```

[↑ Back to docs](knn_expr_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `const`

```

#include "expr/constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](knn_expr_h_docs.md)

### `constant_expr`

```

#include "expr/constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](knn_expr_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expr_h_docs.md)


## D

### `DEFAULT_MATCH_VECTOR_TOP_N`

```
    KnnDistanceType distance_type_{KnnDistanceType::kInvalid};
    int64_t topn_{DEFAULT_MATCH_VECTOR_TOP_N};
    std::vector<InitParameter *> *opt_pa...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `data`

```

    bool InitEmbedding(const char *data_type, const ConstantExpr *query_vec);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `data_type`

```

    bool InitEmbedding(const char *data_type, const ConstantExpr *query_vec);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `dimension_`

```
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we use void* here
    int64_t dimen...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `distance`

```
    kInvalid,
    kL2, // Euclidean distance
    kCosine,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `distance_type`

```

    bool InitDistanceType(const char *distance_type);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `distance_type_`

```
    EmbeddingDataType embedding_data_type_{EmbeddingDataType::kElemInvalid};
    KnnDistanceType distance_type_{KnnDistanceType::kInvalid};
    int64_...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_expr_h_docs.md)


## E

### `EmbeddingDataType`

```
    int64_t dimension_{};
    EmbeddingDataType embedding_data_type_{EmbeddingDataType::kElemInvalid};
    KnnDistanceType distance_type_{KnnDistanceT...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `Euclidean`

```
    kInvalid,
    kL2, // Euclidean distance
    kCosine,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `embedding`

```
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"

```

[↑ Back to docs](knn_expr_h_docs.md)

### `embedding_data_ptr_`

```
    ParsedExpr *column_expr_{};
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `embedding_data_type_`

```
    int64_t dimension_{};
    EmbeddingDataType embedding_data_type_{EmbeddingDataType::kElemInvalid};
    KnnDistanceType distance_type_{KnnDistanceT...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `embedding_data_type_str_`

```
    std::unique_ptr<ParsedExpr> query_embedding_expr_;
    std::string embedding_data_type_str_;
};
```

[↑ Back to docs](knn_expr_h_docs.md)

### `embedding_type`

```
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"

```

[↑ Back to docs](knn_expr_h_docs.md)

### `embeddings`

```

    // Support for function expressions as query embeddings (e.g., FDE function)
    std::unique_ptr<ParsedExpr> query_embedding_expr_;
```

[↑ Back to docs](knn_expr_h_docs.md)

### `enum`

```

enum class KnnDistanceType {
    kInvalid,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `explicit`

```
public:
    explicit KnnExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kKnn), own_memory_(own_memory) {}

```

[↑ Back to docs](knn_expr_h_docs.md)

### `expr`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `expressions`

```

    // Support for function expressions as query embeddings (e.g., FDE function)
    std::unique_ptr<ParsedExpr> query_embedding_expr_;
```

[↑ Back to docs](knn_expr_h_docs.md)


## F

### `FDE`

```

    // Support for function expressions as query embeddings (e.g., FDE function)
    std::unique_ptr<ParsedExpr> query_embedding_expr_;
```

[↑ Back to docs](knn_expr_h_docs.md)

### `false`

```

    bool ignore_index_{false};
    std::string index_name_;
```

[↑ Back to docs](knn_expr_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `filter_expr_`

```

    std::unique_ptr<ParsedExpr> filter_expr_;

```

[↑ Back to docs](knn_expr_h_docs.md)

### `float`

```
    ParsedExpr *column_expr_{};
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `function`

```

    // Support for function expressions as query embeddings (e.g., FDE function)
    std::unique_ptr<ParsedExpr> query_embedding_expr_;
```

[↑ Back to docs](knn_expr_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_h_docs.md)


## H

### `here`

```
    ParsedExpr *column_expr_{};
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `InitDistanceType`

```

    bool InitDistanceType(const char *distance_type);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `InitEmbedding`

```

    bool InitEmbedding(const char *data_type, const ConstantExpr *query_vec);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `InitParameter`

```
    int64_t topn_{DEFAULT_MATCH_VECTOR_TOP_N};
    std::vector<InitParameter *> *opt_params_{};

```

[↑ Back to docs](knn_expr_h_docs.md)

### `ignore_index_`

```

    bool ignore_index_{false};
    std::string index_name_;
```

[↑ Back to docs](knn_expr_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `include`

```

#include "expr/constant_expr.h"
#include "parsed_expr.h"
```

[↑ Back to docs](knn_expr_h_docs.md)

### `index_name_`

```
    bool ignore_index_{false};
    std::string index_name_;

```

[↑ Back to docs](knn_expr_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](knn_expr_h_docs.md)

### `int`

```
    ParsedExpr *column_expr_{};
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `int64_t`

```
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we use void* here
    int64_t dimen...
```

[↑ Back to docs](knn_expr_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `KnnDistanceType`

```

enum class KnnDistanceType {
    kInvalid,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `KnnDistanceType2Str`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType knn_distance_type);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `KnnExpr`

```

class KnnExpr : public ParsedExpr {
public:
```

[↑ Back to docs](knn_expr_h_docs.md)

### `knn_distance_type`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType knn_distance_type);

```

[↑ Back to docs](knn_expr_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_expr_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](knn_expr_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](knn_expr_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](knn_expr_h_docs.md)

### `opt_params_`

```
    int64_t topn_{DEFAULT_MATCH_VECTOR_TOP_N};
    std::vector<InitParameter *> *opt_params_{};

```

[↑ Back to docs](knn_expr_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `override`

```

    ~KnnExpr() override;

```

[↑ Back to docs](knn_expr_h_docs.md)

### `own_memory`

```
public:
    explicit KnnExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kKnn), own_memory_(own_memory) {}

```

[↑ Back to docs](knn_expr_h_docs.md)

### `own_memory_`

```
public:
    explicit KnnExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kKnn), own_memory_(own_memory) {}

```

[↑ Back to docs](knn_expr_h_docs.md)


## P

### `ParsedExpr`

```

class KnnExpr : public ParsedExpr {
public:
```

[↑ Back to docs](knn_expr_h_docs.md)

### `ParsedExprType`

```
public:
    explicit KnnExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kKnn), own_memory_(own_memory) {}

```

[↑ Back to docs](knn_expr_h_docs.md)

### `Pointer`

```
    ParsedExpr *column_expr_{};
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `parsed_expr`

```
#include "expr/constant_expr.h"
#include "parsed_expr.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](knn_expr_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](knn_expr_h_docs.md)

### `public`

```

class KnnExpr : public ParsedExpr {
public:
```

[↑ Back to docs](knn_expr_h_docs.md)


## Q

### `query`

```

    bool InitEmbedding(const char *data_type, const ConstantExpr *query_vec);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `query_embedding_expr_`

```
    // Support for function expressions as query embeddings (e.g., FDE function)
    std::unique_ptr<ParsedExpr> query_embedding_expr_;
    std::strin...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `query_vec`

```

    bool InitEmbedding(const char *data_type, const ConstantExpr *query_vec);

```

[↑ Back to docs](knn_expr_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_expr_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `Support`

```

    // Support for function expressions as query embeddings (e.g., FDE function)
    std::unique_ptr<ParsedExpr> query_embedding_expr_;
```

[↑ Back to docs](knn_expr_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `statement`

```
#include "parsed_expr.h"
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"
```

[↑ Back to docs](knn_expr_h_docs.md)

### `statement_common`

```
#include "parsed_expr.h"
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"
```

[↑ Back to docs](knn_expr_h_docs.md)

### `static`

```
public:
    static std::string KnnDistanceType2Str(KnnDistanceType knn_distance_type);

```

[↑ Back to docs](knn_expr_h_docs.md)

### `std`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](knn_expr_h_docs.md)

### `string`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](knn_expr_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] std::string ToString() const override;

```

[↑ Back to docs](knn_expr_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `topn_`

```
    KnnDistanceType distance_type_{KnnDistanceType::kInvalid};
    int64_t topn_{DEFAULT_MATCH_VECTOR_TOP_N};
    std::vector<InitParameter *> *opt_pa...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `true`

```
public:
    explicit KnnExpr(bool own_memory = true) : ParsedExpr(ParsedExprType::kKnn), own_memory_(own_memory) {}

```

[↑ Back to docs](knn_expr_h_docs.md)

### `type`

```
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"

```

[↑ Back to docs](knn_expr_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_h_docs.md)

### `unique_ptr`

```

    std::unique_ptr<ParsedExpr> filter_expr_;

```

[↑ Back to docs](knn_expr_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_expr_h_docs.md)

### `vector`

```
    int64_t topn_{DEFAULT_MATCH_VECTOR_TOP_N};
    std::vector<InitParameter *> *opt_params_{};

```

[↑ Back to docs](knn_expr_h_docs.md)

### `void`

```
    ParsedExpr *column_expr_{};
    void *embedding_data_ptr_{}; // Pointer to the embedding data ,the data type include float, int ,char ...., so we ...
```

[↑ Back to docs](knn_expr_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_expr_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_expr_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_expr_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_expr_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
