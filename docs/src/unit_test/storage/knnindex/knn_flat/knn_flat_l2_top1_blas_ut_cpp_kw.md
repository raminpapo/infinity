# Keywords Index: knn_flat_l2_top1_blas_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_flat/knn_flat_l2_top1_blas_ut.cpp`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `auto`

```
        KnnFlatL2Top1Blas<f32> knn_distance_m(query_embedding.get(), 1, dimension, EmbeddingDataType::kElemFloat);
        auto p_bitmask = Bitmask::M...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `BaseTest`

```

class KnnFlatL2Top1BlasTest : public BaseTest {};

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `Begin`

```

    knn_distance.Begin();
    knn_distance.Search(base_embedding.get(), base_embedding_count, 0, 0);
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `Bitmask`

```
        KnnFlatL2Top1Blas<f32> knn_distance_m(query_embedding.get(), 1, dimension, EmbeddingDataType::kElemFloat);
        auto p_bitmask = Bitmask::M...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `base_embedding`

```
    i64 dimension = 4;
    i64 base_embedding_count = 4;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension *...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `base_embedding_count`

```
    i64 dimension = 4;
    i64 base_embedding_count = 4;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension *...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `class`

```

class KnnFlatL2Top1BlasTest : public BaseTest {};

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## D

### `deprecated_knn_flat_l2_top1_blas`

```
import :logger;
import :deprecated_knn_flat_l2_top1_blas;
import :infinity_context;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `dimension`

```

    i64 dimension = 4;
    i64 base_embedding_count = 4;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `distance_array`

```

    f32 *distance_array = knn_distance.GetDistanceByIdx(0);
    RowID *id_array = knn_distance.GetIDByIdx(0);
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `distance_array_m`

```
            knn_distance_m.End();
            f32 *distance_array_m = knn_distance_m.GetDistanceByIdx(0);
            RowID *id_array_m = knn_distance...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## E

### `EXPECT_FLOAT_EQ`

```
    RowID *id_array = knn_distance.GetIDByIdx(0);
    EXPECT_FLOAT_EQ(distance_array[0], 0);
    EXPECT_FLOAT_EQ(id_array[0].segment_id_, 0);
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `EmbeddingDataType`

```

    KnnFlatL2Top1Blas<f32> knn_distance(query_embedding.get(), 1, dimension, EmbeddingDataType::kElemFloat);

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `End`

```
    knn_distance.Search(base_embedding.get(), base_embedding_count, 0, 0);
    knn_distance.End();

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## F

### `f32`

```
    i64 base_embedding_count = 4;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## G

### `GetDistanceByIdx`

```

    f32 *distance_array = knn_distance.GetDistanceByIdx(0);
    RowID *id_array = knn_distance.GetIDByIdx(0);
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `GetIDByIdx`

```
    f32 *distance_array = knn_distance.GetDistanceByIdx(0);
    RowID *id_array = knn_distance.GetIDByIdx(0);
    EXPECT_FLOAT_EQ(distance_array[0], 0...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `get`

```

    KnnFlatL2Top1Blas<f32> knn_distance(query_embedding.get(), 1, dimension, EmbeddingDataType::kElemFloat);

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `global_resource_usage`

```

import global_resource_usage;
import knn_expr;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `i64`

```

    i64 dimension = 4;
    i64 base_embedding_count = 4;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `id_array`

```
    f32 *distance_array = knn_distance.GetDistanceByIdx(0);
    RowID *id_array = knn_distance.GetIDByIdx(0);
    EXPECT_FLOAT_EQ(distance_array[0], 0...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `id_array_m`

```
            f32 *distance_array_m = knn_distance_m.GetDistanceByIdx(0);
            RowID *id_array_m = knn_distance_m.GetIDByIdx(0);
            EXPE...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.knn_flat_l2_top1_blas;

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `infinity_context`

```
import :deprecated_knn_flat_l2_top1_blas;
import :infinity_context;
import :roaring_bitmap;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.knn_flat_l2_top1_blas;

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import third_party;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `internal_types`

```
import knn_expr;
import internal_types;

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `KnnFlatL2Top1Blas`

```

class KnnFlatL2Top1BlasTest : public BaseTest {};

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `KnnFlatL2Top1BlasTest`

```

class KnnFlatL2Top1BlasTest : public BaseTest {};

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `knn_distance`

```

    KnnFlatL2Top1Blas<f32> knn_distance(query_embedding.get(), 1, dimension, EmbeddingDataType::kElemFloat);

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `knn_distance_m`

```
    {
        KnnFlatL2Top1Blas<f32> knn_distance_m(query_embedding.get(), 1, dimension, EmbeddingDataType::kElemFloat);
        auto p_bitmask = Bitm...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `knn_expr`

```
import global_resource_usage;
import knn_expr;
import internal_types;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `knn_flat_l2_top1_blas`

```

module infinity_core:ut.knn_flat_l2_top1_blas;

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `logger`

```
import third_party;
import :logger;
import :deprecated_knn_flat_l2_top1_blas;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## M

### `MakeSharedAllTrue`

```
        KnnFlatL2Top1Blas<f32> knn_distance_m(query_embedding.get(), 1, dimension, EmbeddingDataType::kElemFloat);
        auto p_bitmask = Bitmask::M...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `make_unique`

```
    i64 base_embedding_count = 4;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## P

### `p_bitmask`

```
        KnnFlatL2Top1Blas<f32> knn_distance_m(query_embedding.get(), 1, dimension, EmbeddingDataType::kElemFloat);
        auto p_bitmask = Bitmask::M...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `public`

```

class KnnFlatL2Top1BlasTest : public BaseTest {};

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## Q

### `query_embedding`

```
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);
    std::unique_ptr<f32[]> query_...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## R

### `RowID`

```
    f32 *distance_array = knn_distance.GetDistanceByIdx(0);
    RowID *id_array = knn_distance.GetIDByIdx(0);
    EXPECT_FLOAT_EQ(distance_array[0], 0...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `roaring_bitmap`

```
import :infinity_context;
import :roaring_bitmap;

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## S

### `Search`

```
    knn_distance.Begin();
    knn_distance.Search(base_embedding.get(), base_embedding_count, 0, 0);
    knn_distance.End();
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `SetFalse`

```
        auto p_bitmask = Bitmask::MakeSharedAllTrue(base_embedding_count);
        p_bitmask->SetFalse(0);
        {
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `segment_id_`

```
    EXPECT_FLOAT_EQ(distance_array[0], 0);
    EXPECT_FLOAT_EQ(id_array[0].segment_id_, 0);
    EXPECT_FLOAT_EQ(id_array[0].segment_offset_, 0);
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `segment_offset_`

```
    EXPECT_FLOAT_EQ(id_array[0].segment_id_, 0);
    EXPECT_FLOAT_EQ(id_array[0].segment_offset_, 0);

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `sizeof`

```
    i64 base_embedding_count = 4;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `std`

```
    i64 base_embedding_count = 4;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(KnnFlatL2Top1BlasTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `test1`

```

TEST_F(KnnFlatL2Top1BlasTest, test1) {
    using namespace infinity;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `third_party`

```
import :infinity_exception;
import third_party;
import :logger;
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `unique_ptr`

```
    i64 base_embedding_count = 4;
    std::unique_ptr<f32[]> base_embedding = std::make_unique<f32[]>(sizeof(f32) * dimension * base_embedding_count);...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](knn_flat_l2_top1_blas_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
