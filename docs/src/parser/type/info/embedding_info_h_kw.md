# Keywords Index: embedding_info.h

**Source:** `src/parser/type/info/embedding_info.h`
**Total Keywords:** 120

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_h_docs.md)

### `arrow`

```

namespace arrow {
class FixedSizeListType;
```

[↑ Back to docs](embedding_info_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `bool`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](embedding_info_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `class`

```
namespace arrow {
class FixedSizeListType;
class ListType;
```

[↑ Back to docs](embedding_info_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_info_h_docs.md)

### `complex`

```
#include "default_value.h"
#include "type/complex/embedding_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](embedding_info_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `const`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](embedding_info_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_h_docs.md)


## D

### `Dimension`

```

    [[nodiscard]] inline size_t Dimension() const noexcept { return dimension_; }

```

[↑ Back to docs](embedding_info_h_docs.md)

### `default`

```

#include "default_value.h"
#include "type/complex/embedding_type.h"
```

[↑ Back to docs](embedding_info_h_docs.md)

### `default_value`

```

#include "default_value.h"
#include "type/complex/embedding_type.h"
```

[↑ Back to docs](embedding_info_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](embedding_info_h_docs.md)

### `dimension`

```
public:
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimensio...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `dimension_`

```
    explicit EmbeddingInfo(EmbeddingDataType type, size_t dimension)
        : TypeInfo(TypeInfoType::kEmbedding), embedding_data_type_(type), dimensi...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](embedding_info_h_docs.md)


## E

### `Embedding`

```

class EmbeddingInfo : public TypeInfo {
public:
```

[↑ Back to docs](embedding_info_h_docs.md)

### `EmbeddingDataType`

```
public:
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimensio...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `EmbeddingDataTypeToString`

```
    [[nodiscard]] inline std::string ToString() const override {
        return EmbeddingDataTypeToString(embedding_data_type_) + "," + std::to_string...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `EmbeddingInfo`

```

class EmbeddingInfo : public TypeInfo {
public:
```

[↑ Back to docs](embedding_info_h_docs.md)

### `EmbeddingSize`

```

    [[nodiscard]] inline size_t Size() const override { return EmbeddingType::EmbeddingSize(embedding_data_type_, dimension_); }

```

[↑ Back to docs](embedding_info_h_docs.md)

### `EmbeddingType`

```

    [[nodiscard]] inline size_t Size() const override { return EmbeddingType::EmbeddingSize(embedding_data_type_, dimension_); }

```

[↑ Back to docs](embedding_info_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `embedding_data_type`

```
public:
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimensio...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `embedding_data_type_`

```
    explicit EmbeddingInfo(EmbeddingDataType type, size_t dimension)
        : TypeInfo(TypeInfoType::kEmbedding), embedding_data_type_(type), dimensi...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `embedding_type`

```
#include "default_value.h"
#include "type/complex/embedding_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](embedding_info_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](embedding_info_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `explicit`

```

    explicit EmbeddingInfo(EmbeddingDataType type, size_t dimension)
        : TypeInfo(TypeInfoType::kEmbedding), embedding_data_type_(type), dimens...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_h_docs.md)


## F

### `FixedSizeListType`

```
namespace arrow {
class FixedSizeListType;
class ListType;
```

[↑ Back to docs](embedding_info_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](embedding_info_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_info_h_docs.md)

### `include`

```

#include "default_value.h"
#include "type/complex/embedding_type.h"
```

[↑ Back to docs](embedding_info_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](embedding_info_h_docs.md)

### `inline`

```
public:
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimensio...
```

[↑ Back to docs](embedding_info_h_docs.md)


## J

### `json`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](embedding_info_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_h_docs.md)

### `ListType`

```
namespace arrow {
class FixedSizeListType;
class ListType;
```

[↑ Back to docs](embedding_info_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_h_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](embedding_info_h_docs.md)


## M

### `Make`

```
public:
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimensio...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `make_shared`

```
                     "Embedding dimension should less than " + std::to_string(PARSER_EMBEDDING_LIMIT_INTERNAL));
        return std::make_shared<Embed...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)


## N

### `namespace`

```

namespace arrow {
class FixedSizeListType;
```

[↑ Back to docs](embedding_info_h_docs.md)

### `nlohmann`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](embedding_info_h_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline size_t Size() const override { return EmbeddingType::EmbeddingSize(embedding_data_type_, dimension_); }

```

[↑ Back to docs](embedding_info_h_docs.md)

### `noexcept`

```

    [[nodiscard]] inline EmbeddingDataType Type() const noexcept { return embedding_data_type_; }

```

[↑ Back to docs](embedding_info_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](embedding_info_h_docs.md)

### `operator`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](embedding_info_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `other`

```

    bool operator==(const TypeInfo &other) const override;

```

[↑ Back to docs](embedding_info_h_docs.md)

### `override`

```

    ~EmbeddingInfo() override = default;

```

[↑ Back to docs](embedding_info_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](embedding_info_h_docs.md)

### `PARSER_EMBEDDING_LIMIT_INTERNAL`

```
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimension <= PAR...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `ParserAssert`

```
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimension <= PAR...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](embedding_info_h_docs.md)

### `private`

```

private:
    EmbeddingDataType embedding_data_type_{EmbeddingDataType::kElemInvalid};
```

[↑ Back to docs](embedding_info_h_docs.md)

### `public`

```

class EmbeddingInfo : public TypeInfo {
public:
```

[↑ Back to docs](embedding_info_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `return`

```
                     "Embedding dimension should less than " + std::to_string(PARSER_EMBEDDING_LIMIT_INTERNAL));
        return std::make_shared<Embed...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](embedding_info_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `Serialize`

```

    [[nodiscard]] nlohmann::json Serialize() const override;

```

[↑ Back to docs](embedding_info_h_docs.md)

### `Size`

```
namespace arrow {
class FixedSizeListType;
class ListType;
```

[↑ Back to docs](embedding_info_h_docs.md)

### `shared_ptr`

```
public:
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimensio...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `should`

```
        ParserAssert(dimension <= PARSER_EMBEDDING_LIMIT_INTERNAL,
                     "Embedding dimension should less than " + std::to_string(PARSE...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `size_t`

```
public:
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimensio...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `static`

```
public:
    inline static std::shared_ptr<EmbeddingInfo> Make(EmbeddingDataType embedding_data_type, size_t dimension) {
        ParserAssert(dimensio...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](embedding_info_h_docs.md)

### `string`

```
        ParserAssert(dimension <= PARSER_EMBEDDING_LIMIT_INTERNAL,
                     "Embedding dimension should less than " + std::to_string(PARSE...
```

[↑ Back to docs](embedding_info_h_docs.md)


## T

### `ToString`

```

    [[nodiscard]] inline std::string ToString() const override {
        return EmbeddingDataTypeToString(embedding_data_type_) + "," + std::to_strin...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `Type`

```
namespace arrow {
class FixedSizeListType;
class ListType;
```

[↑ Back to docs](embedding_info_h_docs.md)

### `TypeInfo`

```

class EmbeddingInfo : public TypeInfo {
public:
```

[↑ Back to docs](embedding_info_h_docs.md)

### `TypeInfoType`

```
    explicit EmbeddingInfo(EmbeddingDataType type, size_t dimension)
        : TypeInfo(TypeInfoType::kEmbedding), embedding_data_type_(type), dimensi...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `than`

```
        ParserAssert(dimension <= PARSER_EMBEDDING_LIMIT_INTERNAL,
                     "Embedding dimension should less than " + std::to_string(PARSE...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `to_string`

```
        ParserAssert(dimension <= PARSER_EMBEDDING_LIMIT_INTERNAL,
                     "Embedding dimension should less than " + std::to_string(PARSE...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `type`

```
#include "default_value.h"
#include "type/complex/embedding_type.h"
#include "type/type_info.h"
```

[↑ Back to docs](embedding_info_h_docs.md)

### `type_info`

```
#include "type/complex/embedding_type.h"
#include "type/type_info.h"

```

[↑ Back to docs](embedding_info_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](embedding_info_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](embedding_info_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](embedding_info_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](embedding_info_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](embedding_info_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
