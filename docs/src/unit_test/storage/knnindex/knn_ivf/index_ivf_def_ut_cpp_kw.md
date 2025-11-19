# Keywords Index: index_ivf_def_ut.cpp

**Source:** `src/unit_test/storage/knnindex/knn_ivf/index_ivf_def_ut.cpp`
**Total Keywords:** 145

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `args_map`

```
    }
    const std::vector<InitParameter *> &build_ipl(const std::map<std::string, std::string> &args_map) {
        clear_ipl();
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `auto`

```

const auto base_table_ref = std::make_shared<BaseTableRef>(
    nullptr,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `BaseTableRef`

```

const auto base_table_ref = std::make_shared<BaseTableRef>(
    nullptr,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `BaseTest`

```

class IndexIVFTest : public BaseTest {};

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `BuildOtherParamsString`

```
        ivf_index->ValidateColumnDataType(base_table_ref, "col_ivf");
        std::cout << "IndexIVF::BuildOtherParamsString(): " << ivf_index->BuildO...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `base_table_ref`

```
import :defer_op;
import :base_table_ref;
import :meta_info;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `base_test`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `bf16`

```
    {
        args_map["plain_storage_data_type"] = "bf16";
        auto ivf_index = IndexIVF::Make(std::make_shared<std::string>("tmp_index_name"),
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `block_index`

```
import :meta_info;
import :block_index;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `build_ipl`

```
    }
    const std::vector<InitParameter *> &build_ipl(const std::map<std::string, std::string> &args_map) {
        clear_ipl();
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `Centroids_num_ratio`

```
        args_map["centroids_num_ratio"] = "0.33";
        args_map["Centroids_num_ratio"] = "0.33";
        EXPECT_THROW_WITHOUT_STACKTRACE(IndexIVF::...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `centroids_num_ratio`

```
    std::map<std::string, std::string> args_map{{"metrIc", "L2"},
                                                {"centroids_num_ratio", "0.33"},
   ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `class`

```

class IndexIVFTest : public BaseTest {};

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `clear`

```
    std::vector<InitParameter *> index_param_list;
    ~InitParameterHelper() { clear_ipl(); }
    void clear_ipl() {
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `clear_ipl`

```
    std::vector<InitParameter *> index_param_list;
    ~InitParameterHelper() { clear_ipl(); }
    void clear_ipl() {
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `col_ivf`

```
    0,
    std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col_ivf"}),
    std::make_shared<std::vector<std::shared_ptr<DataType>...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `comment`

```
        auto ivf_index = IndexIVF::Make(std::make_shared<std::string>("tmp_index_name"),
                                        std::make_shared<std:...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `const`

```

const auto base_table_ref = std::make_shared<BaseTableRef>(
    nullptr,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `cos`

```
    using namespace infinity;
    std::map<std::string, std::string> args_map{{"meTric", "cos"}, {"plain_storage_data_type", "f32"}};
    InitParamete...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `cout`

```
        ivf_index->ValidateColumnDataType(base_table_ref, "col_ivf");
        std::cout << "IndexIVF::BuildOtherParamsString(): " << ivf_index->BuildO...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## D

### `DataType`

```
    std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col_ivf"}),
    std::make_shared<std::vector<std::shared_ptr<DataType>>>(
   ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;
import logical_type;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `defer_op`

```
import :infinity_context;
import :defer_op;
import :base_table_ref;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `delete`

```
        for (auto *ptr : index_param_list) {
            delete ptr;
        }
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## E

### `EXPECT_THROW_WITHOUT_STACKTRACE`

```
                                        h.build_ipl(args_map));
        EXPECT_THROW_WITHOUT_STACKTRACE(ivf_index->ValidateColumnDataType(base_table_r...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `EmbeddingDataType`

```
    std::make_shared<std::vector<std::shared_ptr<DataType>>>(
        std::vector{std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `EmbeddingInfo`

```
    std::make_shared<std::vector<std::shared_ptr<DataType>>>(
        std::vector{std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `embedding_info`

```
import logical_type;
import embedding_info;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `endl`

```
        ivf_index->ValidateColumnDataType(base_table_ref, "col_ivf");
        std::cout << "IndexIVF::BuildOtherParamsString(): " << ivf_index->BuildO...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `erase`

```
    {
        args_map.erase("Metric");
        EXPECT_THROW_WITHOUT_STACKTRACE(IndexIVF::Make(std::make_shared<std::string>("tmp_index_name"),
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## F

### `f32`

```
    using namespace infinity;
    std::map<std::string, std::string> args_map{{"meTric", "cos"}, {"plain_storage_data_type", "f32"}};
    InitParamete...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## G

### `global_resource_usage`

```
import internal_types;
import global_resource_usage;
import statement_common;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `IndexIVF`

```

class IndexIVFTest : public BaseTest {};

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `IndexIVFTest`

```

class IndexIVFTest : public BaseTest {};

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `InitParameter`

```

struct InitParameterHelper {
    std::vector<InitParameter *> index_param_list;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `InitParameterHelper`

```

struct InitParameterHelper {
    std::vector<InitParameter *> index_param_list;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `import`

```

import :ut.base_test;
import :infinity_exception;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `index_ivf`

```

module infinity_core:ut.index_ivf_def;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `index_ivf_def`

```

module infinity_core:ut.index_ivf_def;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `index_param_list`

```
struct InitParameterHelper {
    std::vector<InitParameter *> index_param_list;
    ~InitParameterHelper() { clear_ipl(); }
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.index_ivf_def;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `infinity_context`

```
import :index_ivf;
import :infinity_context;
import :defer_op;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.index_ivf_def;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `infinity_exception`

```
import :ut.base_test;
import :infinity_exception;
import :index_ivf;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `internal_types`

```

import internal_types;
import global_resource_usage;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `ivf_index`

```
    {
        auto ivf_index = IndexIVF::Make(std::make_shared<std::string>("tmp_index_name"),
                                        std::make_share...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `LogicalType`

```
    std::make_shared<std::vector<std::shared_ptr<DataType>>>(
        std::vector{std::make_shared<DataType>(LogicalType::kEmbedding, std::make_shared...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;
import embedding_info;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## M

### `Make`

```
    {
        auto ivf_index = IndexIVF::Make(std::make_shared<std::string>("tmp_index_name"),
                                        std::make_share...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `Metric`

```
    using namespace infinity;
    std::map<std::string, std::string> args_map{{"Metric", "ip"},
                                                {"stor...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `make_shared`

```

const auto base_table_ref = std::make_shared<BaseTableRef>(
    nullptr,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `map`

```
    }
    const std::vector<InitParameter *> &build_ipl(const std::map<std::string, std::string> &args_map) {
        clear_ipl();
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `meta_info`

```
import :base_table_ref;
import :meta_info;
import :block_index;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## N

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `new`

```
        for (const auto &[k, v] : args_map) {
            index_param_list.push_back(new InitParameter(k, v));
        }
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `nullptr`

```
const auto base_table_ref = std::make_shared<BaseTableRef>(
    nullptr,
    std::vector<size_t>{0},
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `plain_storage_data_type`

```
    using namespace infinity;
    std::map<std::string, std::string> args_map{{"meTric", "cos"}, {"plain_storage_data_type", "f32"}};
    InitParamete...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `product_quantization_subspace_num`

```
                                                {"storage_type", "product_quAntization"},
                                                {"product_qu...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `ptr`

```
const auto base_table_ref = std::make_shared<BaseTableRef>(
    nullptr,
    std::vector<size_t>{0},
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `public`

```

class IndexIVFTest : public BaseTest {};

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `push_back`

```
        for (const auto &[k, v] : args_map) {
            index_param_list.push_back(new InitParameter(k, v));
        }
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## R

### `RecoverableException`

```
                                        h.build_ipl(args_map));
        EXPECT_THROW_WITHOUT_STACKTRACE(ivf_index->ValidateColumnDataType(base_table_r...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `return`

```
        }
        return index_param_list;
    }
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## S

### `Scalar_Quantization`

```
                                                {"centroids_num_ratio", "0.33"},
                                                {"storage_type", "Sca...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `scalar_quantization_bits`

```
                                                {"storage_type", "Scalar_Quantization"},
                                                {"scalar_quan...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `shared_ptr`

```
    std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col_ivf"}),
    std::make_shared<std::vector<std::shared_ptr<DataType>>>(
   ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `size_t`

```
    nullptr,
    std::vector<size_t>{0},
    nullptr,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `statement_common`

```
import global_resource_usage;
import statement_common;
import data_type;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `std`

```

const auto base_table_ref = std::make_shared<BaseTableRef>(
    nullptr,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `storage_type`

```
                                                {"centroids_num_ratio", "0.33"},
                                                {"storage_type", "Sca...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `string`

```
    0,
    std::make_shared<std::vector<std::string>>(std::vector<std::string>{"col_ivf"}),
    std::make_shared<std::vector<std::shared_ptr<DataType>...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `struct`

```

struct InitParameterHelper {
    std::vector<InitParameter *> index_param_list;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## T

### `TEST_F`

```

TEST_F(IndexIVFTest, testplain) {
    using namespace infinity;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `ToString`

```
        std::cout << "IndexIVF::BuildOtherParamsString(): " << ivf_index->BuildOtherParamsString() << std::endl;
        std::cout << "IndexIVF::ToStr...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `testplain`

```

TEST_F(IndexIVFTest, testplain) {
    using namespace infinity;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `testpq`

```

TEST_F(IndexIVFTest, testpq) {
    using namespace infinity;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `testsq`

```

TEST_F(IndexIVFTest, testsq) {
    using namespace infinity;
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `tmp_file_name`

```
                                        std::make_shared<std::string>("test comment"),
                                        "tmp_file_name",
      ...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `tmp_index_name`

```
    {
        auto ivf_index = IndexIVF::Make(std::make_shared<std::string>("tmp_index_name"),
                                        std::make_share...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `unused_param`

```
    {
        args_map["unused_param"] = "xxx";
        EXPECT_THROW_WITHOUT_STACKTRACE(IndexIVF::Make(std::make_shared<std::string>("tmp_index_name")...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## V

### `ValidateColumnDataType`

```
                                        h.build_ipl(args_map));
        ivf_index->ValidateColumnDataType(base_table_ref, "col_ivf");
        std::cou...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `vector`

```
    nullptr,
    std::vector<size_t>{0},
    nullptr,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `void`

```
    ~InitParameterHelper() { clear_ipl(); }
    void clear_ipl() {
        for (auto *ptr : index_param_list) {
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## X

### `xxx`

```
    {
        args_map["unused_param"] = "xxx";
        EXPECT_THROW_WITHOUT_STACKTRACE(IndexIVF::Make(std::make_shared<std::string>("tmp_index_name")...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_ivf_def_ut_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
