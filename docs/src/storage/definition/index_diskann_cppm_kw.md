# Keywords Index: index_diskann.cppm

**Source:** `src/storage/definition/index_diskann.cppm`
**Total Keywords:** 137

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `BaseTableRef`

```
public:
    static void ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name);

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `BuildOtherParamsString`

```

    virtual std::string BuildOtherParamsString() const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `base_table_ref`

```
import :index_base;
import :base_table_ref;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `blocks`

```
    const size_t L_{};             // length of the candidates list
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `bool`

```

    bool operator==(const IndexDiskAnn &other) const;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `building`

```
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t num_parts_{};     // Number of dataset slices when building the Vama...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `candidates`

```
    const size_t R_{};             // degree of the graph
    const size_t L_{};             // length of the candidates list
    const size_t num_pq_...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `char`

```

    virtual void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `class`

```

export enum class DiskAnnEncodeType {
    kPlain,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `column_name`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `column_names`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `const`

```

export DiskAnnEncodeType StringToDiskAnnEncodeType(const std::string &str);

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `create_index_info`

```

import create_index_info;
import statement_common;
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `cut`

```
    const size_t L_{};             // length of the candidates list
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## D

### `DiskAnnEncodeType`

```

export enum class DiskAnnEncodeType {
    kPlain,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `DiskAnnEncodeTypeToString`

```

export std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type);

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `dataset`

```
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t num_parts_{};     // Number of dataset slices when building the Vama...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `default`

```

    ~IndexDiskAnn() final = default;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `degree`

```
    DiskAnnEncodeType encode_type_{DiskAnnEncodeType::kInvalid};
    const size_t R_{};             // degree of the graph
    const size_t L_{};     ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `dimension`

```
    const size_t L_{};             // length of the candidates list
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `encode_type`

```

export std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type);

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `encode_type_`

```
        : IndexBase(IndexType::kDiskAnn, index_name, index_comment, file_name, std::move(column_names)), metric_type_(metric_type),
          encode_t...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `enum`

```

export enum class DiskAnnEncodeType {
    kPlain,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `export`

```

export module infinity_core:index_diskann;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `file_name`

```
                                           std::shared_ptr<std::string> index_comment,
                                           const std::string &f...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `final`

```

export class IndexDiskAnn final : public IndexBase {
public:
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## G

### `GetSizeInBytes`

```
public:
    virtual i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `graph`

```
    DiskAnnEncodeType encode_type_{DiskAnnEncodeType::kInvalid};
    const size_t R_{};             // degree of the graph
    const size_t L_{};     ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `IndexBase`

```

export class IndexDiskAnn final : public IndexBase {
public:
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `IndexDiskAnn`

```

export class IndexDiskAnn final : public IndexBase {
public:
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `IndexType`

```
                 size_t num_parts)
        : IndexBase(IndexType::kDiskAnn, index_name, index_comment, file_name, std::move(column_names)), metric_typ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `InitParameter`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `i32`

```
public:
    virtual i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `import`

```

import :index_base;
import :index_base;
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `index`

```

export module infinity_core:index_diskann;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `index_base`

```

import :index_base;
import :index_base;
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `index_comment`

```
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr<std::st...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `index_diskann`

```

export module infinity_core:index_diskann;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `index_name`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `index_param_list`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `infinity`

```

export module infinity_core:index_diskann;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:index_diskann;

```

[↑ Back to docs](index_diskann_cppm_docs.md)


## J

### `json`

```

    virtual nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `length`

```
    const size_t R_{};             // degree of the graph
    const size_t L_{};             // length of the candidates list
    const size_t num_pq_...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `list`

```
                                           std::vector<std::string> column_names,
                                           const std::vector<InitPar...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## M

### `Make`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `MetricType`

```
                 std::vector<std::string> column_names,
                 MetricType metric_type,
                 DiskAnnEncodeType encode_type,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `metric_type`

```
                 std::vector<std::string> column_names,
                 MetricType metric_type,
                 DiskAnnEncodeType encode_type,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `metric_type_`

```
                 size_t num_parts)
        : IndexBase(IndexType::kDiskAnn, index_name, index_comment, file_name, std::move(column_names)), metric_typ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `module`

```

export module infinity_core:index_diskann;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `move`

```
                 size_t num_parts)
        : IndexBase(IndexType::kDiskAnn, index_name, index_comment, file_name, std::move(column_names)), metric_typ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## N

### `Number`

```
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t num_parts_{};     // Number of dataset slices when building the Vama...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `nlohmann`

```

    virtual nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `num_parts`

```
                 size_t num_pq_chunks,
                 size_t num_parts)
        : IndexBase(IndexType::kDiskAnn, index_name, index_comment, file_nam...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `num_parts_`

```
        : IndexBase(IndexType::kDiskAnn, index_name, index_comment, file_name, std::move(column_names)), metric_type_(metric_type),
          encode_t...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `num_pq_chunks`

```
                 size_t L,
                 size_t num_pq_chunks,
                 size_t num_parts)
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `num_pq_chunks_`

```
        : IndexBase(IndexType::kDiskAnn, index_name, index_comment, file_name, std::move(column_names)), metric_type_(metric_type),
          encode_t...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `operator`

```

    bool operator==(const IndexDiskAnn &other) const;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `other`

```

    bool operator==(const IndexDiskAnn &other) const;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `override`

```
public:
    virtual i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `ptr`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `public`

```

export class IndexDiskAnn final : public IndexBase {
public:
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `Serialize`

```

    virtual nlohmann::json Serialize() const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `StringToDiskAnnEncodeType`

```

export DiskAnnEncodeType StringToDiskAnnEncodeType(const std::string &str);

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `shared_ptr`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `size_t`

```
                 DiskAnnEncodeType encode_type,
                 size_t R,
                 size_t L,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `slices`

```
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t num_parts_{};     // Number of dataset slices when building the Vama...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `statement_common`

```
import create_index_info;
import statement_common;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `static`

```
public:
    static std::shared_ptr<IndexBase> Make(std::shared_ptr<std::string> index_name,
                                           std::shared_ptr...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `std`

```

export std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type);

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `string`

```

export std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type);

```

[↑ Back to docs](index_diskann_cppm_docs.md)


## T

### `ToString`

```

export std::string DiskAnnEncodeTypeToString(DiskAnnEncodeType encode_type);

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## V

### `ValidateColumnDataType`

```
public:
    static void ValidateColumnDataType(const std::shared_ptr<BaseTableRef> &base_table_ref, const std::string &column_name);

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `Vamana`

```
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t num_parts_{};     // Number of dataset slices when building the Vama...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `vector`

```
                                           const std::string &file_name,
                                           std::vector<std::string> column_na...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `virtual`

```
public:
    virtual i32 GetSizeInBytes() const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `void`

```

    virtual void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `WriteAdv`

```

    virtual void WriteAdv(char *&ptr) const override;

```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `when`

```
    const size_t num_pq_chunks_{}; // dimension cut blocks by pq
    const size_t num_parts_{};     // Number of dataset slices when building the Vama...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_diskann_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_diskann_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
