# Keywords Index: sparse_info.h

**Source:** `src/parser/type/info/sparse_info.h`
**Total Keywords:** 142

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `arrow`

```

namespace arrow {
class StructType;
```

[↑ Back to docs](sparse_info_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `bool`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](sparse_info_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `class`

```
namespace arrow {
class StructType;
}
```

[↑ Back to docs](sparse_info_h_docs.md)

### `complex`

```
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"
#include "type/complex/sparse_type.h"
```

[↑ Back to docs](sparse_info_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `const`

```
public:
    static SparseStoreType ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `constexpr`

```
    static size_t DataSize(size_t nnz) {
        if constexpr (std::is_same_v<DataT, bool>) {
            return 0;
```

[↑ Back to docs](sparse_info_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_info_h_docs.md)


## D

### `DataSize`

```

    inline size_t SparseSize(size_t nnz) const { return IndiceSize(nnz) + DataSize(nnz); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `DataT`

```

    static EmbeddingDataType GetIndexType(size_t dimension);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `DataType`

```

    static EmbeddingDataType GetIndexType(size_t dimension);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `Deserialize`

```

    static std::unique_ptr<SparseInfo> Deserialize(std::string_view json_str);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `Dimension`

```

    inline size_t Dimension() const noexcept { return dimension_; }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `data_type`

```

    static std::shared_ptr<SparseInfo> Make(EmbeddingDataType data_type, size_t dimension, SparseStoreType store_type);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `data_type_`

```
    explicit SparseInfo(EmbeddingDataType data_type, EmbeddingDataType index_type, size_t dim, SparseStoreType store_type)
        : TypeInfo(TypeInfo...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `dim`

```

    static EmbeddingDataType GetIndexType(size_t dimension);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `dimension`

```

    static EmbeddingDataType GetIndexType(size_t dimension);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `dimension_`

```
    explicit SparseInfo(EmbeddingDataType data_type, EmbeddingDataType index_type, size_t dim, SparseStoreType store_type)
        : TypeInfo(TypeInfo...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](sparse_info_h_docs.md)


## E

### `EmbeddingDataType`

```

    static EmbeddingDataType GetIndexType(size_t dimension);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `EmbeddingDataTypeToString`

```
    [[nodiscard]] inline std::string ToString() const override {
        return EmbeddingInfo::EmbeddingDataTypeToString(data_type_) + "," + Embedding...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `EmbeddingInfo`

```
    [[nodiscard]] inline std::string ToString() const override {
        return EmbeddingInfo::EmbeddingDataTypeToString(data_type_) + "," + Embedding...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `EmbeddingSize`

```

    inline size_t IndiceSize(size_t nnz) const { return EmbeddingType::EmbeddingSize(index_type_, nnz); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `EmbeddingType`

```

    inline size_t IndiceSize(size_t nnz) const { return EmbeddingType::EmbeddingSize(index_type_, nnz); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `embedding_info`

```

#include "embedding_info.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](sparse_info_h_docs.md)

### `embedding_type`

```
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"
#include "type/complex/sparse_type.h"
```

[↑ Back to docs](sparse_info_h_docs.md)

### `enum`

```

enum class SparseStoreType : int8_t {
    kSort,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `explicit`

```
public:
    explicit SparseInfo(EmbeddingDataType data_type, EmbeddingDataType index_type, size_t dim, SparseStoreType store_type)
        : TypeInfo(...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_h_docs.md)


## G

### `GetIndexType`

```

    static EmbeddingDataType GetIndexType(size_t dimension);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_h_docs.md)


## I

### `IdxT`

```

    template <typename DataT, typename IdxT>
    static size_t SparseSize(size_t nnz) {
```

[↑ Back to docs](sparse_info_h_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `IndexType`

```

    static EmbeddingDataType GetIndexType(size_t dimension);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `IndiceSize`

```

    inline size_t SparseSize(size_t nnz) const { return IndiceSize(nnz) + DataSize(nnz); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `InitParameter`

```
public:
    static SparseStoreType ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `idx_type`

```

    static std::shared_ptr<SparseInfo> Make(EmbeddingDataType data_type, EmbeddingDataType idx_type, size_t dimension, SparseStoreType store_type) {
...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `include`

```

#include "embedding_info.h"
#include "statement/statement_common.h"
```

[↑ Back to docs](sparse_info_h_docs.md)

### `index_type`

```
public:
    explicit SparseInfo(EmbeddingDataType data_type, EmbeddingDataType index_type, size_t dim, SparseStoreType store_type)
        : TypeInfo(...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `index_type_`

```
    explicit SparseInfo(EmbeddingDataType data_type, EmbeddingDataType index_type, size_t dim, SparseStoreType store_type)
        : TypeInfo(TypeInfo...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](sparse_info_h_docs.md)

### `inline`

```

    [[nodiscard]] inline size_t Size() const override { return sizeof(SparseType); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `int8_t`

```

enum class SparseStoreType : int8_t {
    kSort,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `is_same_v`

```
    static size_t DataSize(size_t nnz) {
        if constexpr (std::is_same_v<DataT, bool>) {
            return 0;
```

[↑ Back to docs](sparse_info_h_docs.md)


## J

### `json`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](sparse_info_h_docs.md)

### `json_str`

```

    static std::unique_ptr<SparseInfo> Deserialize(std::string_view json_str);

```

[↑ Back to docs](sparse_info_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](sparse_info_h_docs.md)


## M

### `Make`

```

    static std::shared_ptr<SparseInfo> Make(EmbeddingDataType data_type, size_t dimension, SparseStoreType store_type);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `make_shared`

```
    static std::shared_ptr<SparseInfo> Make(EmbeddingDataType data_type, EmbeddingDataType idx_type, size_t dimension, SparseStoreType store_type) {
 ...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)


## N

### `namespace`

```

namespace arrow {
class StructType;
```

[↑ Back to docs](sparse_info_h_docs.md)

### `nlohmann`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](sparse_info_h_docs.md)

### `nnz`

```

    inline size_t SparseSize(size_t nnz) const { return IndiceSize(nnz) + DataSize(nnz); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline size_t Size() const override { return sizeof(SparseType); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `noexcept`

```

    inline EmbeddingDataType DataType() const noexcept { return data_type_; }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](sparse_info_h_docs.md)

### `operator`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](sparse_info_h_docs.md)

### `options`

```
public:
    static SparseStoreType ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `other`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](sparse_info_h_docs.md)

### `override`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](sparse_info_h_docs.md)


## P

### `ParseStoreType`

```
public:
    static SparseStoreType ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](sparse_info_h_docs.md)

### `private`

```

private:
    EmbeddingDataType data_type_{EmbeddingDataType::kElemInvalid};
```

[↑ Back to docs](sparse_info_h_docs.md)

### `public`

```

class SparseInfo : public TypeInfo {
public:
```

[↑ Back to docs](sparse_info_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `return`

```
    static std::shared_ptr<SparseInfo> Make(EmbeddingDataType data_type, EmbeddingDataType idx_type, size_t dimension, SparseStoreType store_type) {
 ...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](sparse_info_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `Serialize`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](sparse_info_h_docs.md)

### `Size`

```

    [[nodiscard]] inline size_t Size() const override { return sizeof(SparseType); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `SparseInfo`

```

class SparseInfo : public TypeInfo {
public:
```

[↑ Back to docs](sparse_info_h_docs.md)

### `SparseSize`

```

    inline size_t SparseSize(size_t nnz) const { return IndiceSize(nnz) + DataSize(nnz); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `SparseStoreType`

```

enum class SparseStoreType : int8_t {
    kSort,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `SparseType`

```

    [[nodiscard]] inline size_t Size() const override { return sizeof(SparseType); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `StoreType`

```

enum class SparseStoreType : int8_t {
    kSort,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `StructType`

```
namespace arrow {
class StructType;
}
```

[↑ Back to docs](sparse_info_h_docs.md)

### `shared_ptr`

```

    static std::shared_ptr<SparseInfo> Make(EmbeddingDataType data_type, size_t dimension, SparseStoreType store_type);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `size_t`

```

    static EmbeddingDataType GetIndexType(size_t dimension);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `sizeof`

```

    [[nodiscard]] inline size_t Size() const override { return sizeof(SparseType); }

```

[↑ Back to docs](sparse_info_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `sparse_type`

```
#include "type/complex/embedding_type.h"
#include "type/complex/sparse_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](sparse_info_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `statement`

```
#include "embedding_info.h"
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"
```

[↑ Back to docs](sparse_info_h_docs.md)

### `statement_common`

```
#include "embedding_info.h"
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"
```

[↑ Back to docs](sparse_info_h_docs.md)

### `static`

```
public:
    static SparseStoreType ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `std`

```
public:
    static SparseStoreType ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `store_type`

```

    static std::shared_ptr<SparseInfo> Make(EmbeddingDataType data_type, size_t dimension, SparseStoreType store_type);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `store_type_`

```
    explicit SparseInfo(EmbeddingDataType data_type, EmbeddingDataType index_type, size_t dim, SparseStoreType store_type)
        : TypeInfo(TypeInfo...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `string`

```

    [[nodiscard]] inline std::string ToString() const override {
        return EmbeddingInfo::EmbeddingDataTypeToString(data_type_) + "," + Embeddin...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `string_view`

```

    static std::unique_ptr<SparseInfo> Deserialize(std::string_view json_str);

```

[↑ Back to docs](sparse_info_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const override {
        return EmbeddingInfo::EmbeddingDataTypeToString(data_type_) + "," + Embeddin...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `TypeInfo`

```

class SparseInfo : public TypeInfo {
public:
```

[↑ Back to docs](sparse_info_h_docs.md)

### `TypeInfoType`

```
    explicit SparseInfo(EmbeddingDataType data_type, EmbeddingDataType index_type, size_t dim, SparseStoreType store_type)
        : TypeInfo(TypeInfo...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `template`

```

    template <typename DataT, typename IdxT>
    static size_t SparseSize(size_t nnz) {
```

[↑ Back to docs](sparse_info_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `to_string`

```
        return EmbeddingInfo::EmbeddingDataTypeToString(data_type_) + "," + EmbeddingInfo::EmbeddingDataTypeToString(index_type_) + "," +
            ...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `type`

```
#include "statement/statement_common.h"
#include "type/complex/embedding_type.h"
#include "type/complex/sparse_type.h"
```

[↑ Back to docs](sparse_info_h_docs.md)

### `type_info`

```
#include "type/complex/sparse_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](sparse_info_h_docs.md)

### `typename`

```

    template <typename DataT, typename IdxT>
    static size_t SparseSize(size_t nnz) {
```

[↑ Back to docs](sparse_info_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_h_docs.md)

### `unique_ptr`

```
public:
    static SparseStoreType ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options);

```

[↑ Back to docs](sparse_info_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](sparse_info_h_docs.md)

### `vector`

```
public:
    static SparseStoreType ParseStoreType(const std::vector<std::unique_ptr<InitParameter>> &options);

```

[↑ Back to docs](sparse_info_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](sparse_info_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](sparse_info_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](sparse_info_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](sparse_info_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
