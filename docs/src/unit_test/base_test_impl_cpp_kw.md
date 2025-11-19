# Keywords Index: base_test_impl.cpp

**Source:** `src/unit_test/base_test_impl.cpp`
**Total Keywords:** 143

---


## A

### `ADD_FAILURE`

```
            if (!std::filesystem::path(file_path).is_absolute()) {
                ADD_FAILURE() << "File path is not absolute: " << file_path;
      ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `AppendValue`

```
        for (u32 i = 0; i < row_cnt; ++i) {
            col1->AppendValue(v1);
        }
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `abc_`

```
        for (u32 i = 0; i < row_cnt; ++i) {
            col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
        }
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `abcdefghijklmnopqrstuvwxyz_`

```
        for (u32 i = 0; i < row_cnt; ++i) {
            col2->AppendValue(Value::MakeVarchar(fmt::format("abcdefghijklmnopqrstuvwxyz_{}", i)));
      ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `absolute`

```
        for (const auto &file_path : delete_file_paths) {
            if (!std::filesystem::path(file_path).is_absolute()) {
                ADD_FAILU...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `auto`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `BaseTestWithParam`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `base_test`

```

module infinity_core:ut.base_test.impl;

```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `CheckFilePaths`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `ColumnDef`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `ColumnVector`

```
    {
        auto col1 = ColumnVector::Make(column_def1->type());
        col1->Initialize();
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `ConstraintType`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `class`

```

template class BaseTestWithParam<std::string>;
template class BaseTestWithParam<void>;
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `clear`

```
    }
    delete_file_paths.clear();
    exist_file_paths.clear();
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `col1`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `col2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import data_type;
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `column_def1`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `column_def2`

```
    auto column_def1 = std::make_shared<ColumnDef>(0, std::make_shared<DataType>(LogicalType::kInteger), "col1", std::set<ConstraintType>());
    auto...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `const`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## D

### `DataBlock`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `DataType`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `data_dir`

```
    if (pm == nullptr) {
        std::filesystem::path data_dir = this->GetFullDataDir();
        for (auto &file_path : delete_file_paths) {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `data_type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `delete_file_paths`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## E

### `EXPECT_FALSE`

```
            }
            EXPECT_FALSE(std::filesystem::exists(file_path));

```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `EXPECT_TRUE`

```
            auto path = static_cast<std::filesystem::path>(file_path).parent_path();
            EXPECT_TRUE(!std::filesystem::exists(path) || std::fi...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `else`

```
        }
    } else {
        auto local_path_map = pm->GetAllFiles();
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `end`

```
        for (u32 i = 0; i < row_cnt; ++i) {
            col1->AppendValue(v1);
        }
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `exist_file_paths`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `exists`

```
            }
            EXPECT_FALSE(std::filesystem::exists(file_path));

```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## F

### `File`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `Finalize`

```
    }
    input_block->Finalize();
    return input_block;
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `file_path`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `filesystem`

```
    if (pm == nullptr) {
        std::filesystem::path data_dir = this->GetFullDataDir();
        for (auto &file_path : delete_file_paths) {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `find`

```
        for (const auto &file_path : delete_file_paths) {
            auto persist_read_result = local_path_map.find(file_path);
            EXPECT_TR...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `fmt`

```
        for (u32 i = 0; i < row_cnt; ++i) {
            col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
        }
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `format`

```
        for (u32 i = 0; i < row_cnt; ++i) {
            col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
        }
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## G

### `GetAllFiles`

```
    } else {
        auto local_path_map = pm->GetAllFiles();
        for (const auto &file_path : delete_file_paths) {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `GetFullDataDir`

```
    if (pm == nullptr) {
        std::filesystem::path data_dir = this->GetFullDataDir();
        for (auto &file_path : delete_file_paths) {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `gtest_expand`

```

#include "gtest_expand.h"

```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `InfinityContext`

```
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_paths) {
    auto *pm = in...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `Initialize`

```
        auto col1 = ColumnVector::Make(column_def1->type());
        col1->Initialize();
        for (u32 i = 0; i < row_cnt; ++i) {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `InsertVector`

```
        }
        input_block->InsertVector(col1, 0);
    }
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `import`

```

import :ut.base_test;

```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `include`

```

#include "gtest_expand.h"

```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.base_test.impl;

```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `infinity_context`

```

import :infinity_context;
import :infinity_exception;
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.base_test.impl;

```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `infinity_exception`

```
import :infinity_context;
import :infinity_exception;

```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `input_block`

```

    auto input_block = std::make_shared<DataBlock>();
    {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `instance`

```
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_paths) {
    auto *pm = in...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `is_absolute`

```
        for (const auto &file_path : delete_file_paths) {
            if (!std::filesystem::path(file_path).is_absolute()) {
                ADD_FAILU...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `is_directory`

```
            auto path = static_cast<std::filesystem::path>(file_path).parent_path();
            EXPECT_TRUE(!std::filesystem::exists(path) || std::fi...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `is_empty`

```
            auto path = static_cast<std::filesystem::path>(file_path).parent_path();
            EXPECT_TRUE(!std::filesystem::exists(path) || std::fi...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `LogicalType`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.
module;
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `local_path_map`

```
    } else {
        auto local_path_map = pm->GetAllFiles();
        for (const auto &file_path : delete_file_paths) {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `logical_type`

```
import data_type;
import logical_type;

```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## M

### `Make`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `MakeInputBlock`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `MakeInputBlock1`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock1(size_t row_cnt) {
    auto column_def1 = std::make_shared<Colum...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `MakeInputBlock2`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock2(size_t row_cnt) {
    auto column_def1 = std::make_shared<Colum...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `MakeInt`

```
        for (u32 i = 0; i < row_cnt; ++i) {
            col1->AppendValue(Value::MakeInt(i));
        }
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `MakeVarchar`

```
        for (u32 i = 0; i < row_cnt; ++i) {
            col2->AppendValue(Value::MakeVarchar(fmt::format("abc_{}", i)));
        }
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `make_shared`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `module`

```
// limitations under the License.
module;

```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `nullptr`

```
    auto *pm = infinity::InfinityContext::instance().persistence_manager();
    if (pm == nullptr) {
        std::filesystem::path data_dir = this->Ge...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## P

### `parent_path`

```

            auto path = static_cast<std::filesystem::path>(file_path).parent_path();
            EXPECT_TRUE(!std::filesystem::exists(path) || std::f...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `path`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `persist_read_result`

```
        for (const auto &file_path : delete_file_paths) {
            auto persist_read_result = local_path_map.find(file_path);
            EXPECT_TR...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `persistence_manager`

```
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_paths) {
    auto *pm = in...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `return`

```
    input_block->Finalize();
    return input_block;
};
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `row_cnt`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `set`

```
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto column_def1 = std::make_s...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `shared_ptr`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `size_t`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `static_cast`

```

            auto path = static_cast<std::filesystem::path>(file_path).parent_path();
            EXPECT_TRUE(!std::filesystem::exists(path) || std::f...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `std`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `string`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## T

### `template`

```

template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `type`

```
import column_def;
import data_type;
import logical_type;
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `typename`

```

template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `u32`

```
        col1->Initialize();
        for (u32 i = 0; i < row_cnt; ++i) {
            col1->AppendValue(v1);
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## V

### `Value`

```
template <typename T>
std::shared_ptr<DataBlock> BaseTestWithParam<T>::MakeInputBlock(const Value &v1, const Value &v2, size_t row_cnt) {
    auto col...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `vector`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `void`

```
template <typename T>
void BaseTestWithParam<T>::CheckFilePaths(std::vector<std::string> &delete_file_paths, std::vector<std::string> &exist_file_path...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](base_test_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](base_test_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
