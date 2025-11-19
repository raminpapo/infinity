# Keywords Index: table_info.h

**Source:** `client/cpp/table_info.h`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_info_h_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_info_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_info_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_info_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_info_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_info_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_info_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_info_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_info_h_docs.md)

### `ColumnDefinition`

```

class ColumnDefinition {
public:
```

[↑ Back to docs](table_info_h_docs.md)

### `ColumnType`

```

enum class ExtraColumnType {
    kEmbedding,
```

[↑ Back to docs](table_info_h_docs.md)

### `Constraint`

```

enum class Constraint {
    kPrimaryKey,
```

[↑ Back to docs](table_info_h_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_info_h_docs.md)

### `class`

```

enum class ExtraColumnType {
    kEmbedding,
```

[↑ Back to docs](table_info_h_docs.md)

### `client`

```

namespace infinity::client {

```

[↑ Back to docs](table_info_h_docs.md)

### `column_name`

```
public:
    ColumnDefinition(const std::string &column_name,
                     ColumnType column_type,
```

[↑ Back to docs](table_info_h_docs.md)

### `column_name_`

```
private:
    std::string column_name_;
    ColumnType column_type_;
```

[↑ Back to docs](table_info_h_docs.md)

### `column_type`

```
    ColumnDefinition(const std::string &column_name,
                     ColumnType column_type,
                     std::unique_ptr<ExtraTypeInfo> ...
```

[↑ Back to docs](table_info_h_docs.md)

### `column_type_`

```
    std::string column_name_;
    ColumnType column_type_;
    std::unique_ptr<ExtraTypeInfo> extra_type_info_;
```

[↑ Back to docs](table_info_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)

### `const`

```
public:
    ColumnDefinition(const std::string &column_name,
                     ColumnType column_type,
```

[↑ Back to docs](table_info_h_docs.md)

### `constraints`

```
                     std::unique_ptr<ExtraTypeInfo> extra_type_info,
                     std::set<Constraint> constraints);

```

[↑ Back to docs](table_info_h_docs.md)

### `constraints_`

```
    std::unique_ptr<ExtraTypeInfo> extra_type_info_;
    std::set<Constraint> constraints_;
};
```

[↑ Back to docs](table_info_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_info_h_docs.md)


## D

### `default`

```
public:
    TableProperties() = default;

```

[↑ Back to docs](table_info_h_docs.md)

### `dimension`

```
public:
    explicit EmbeddingTypeInfo(int64_t dimension, EmbeddingElemType elem_type);

```

[↑ Back to docs](table_info_h_docs.md)

### `dimension_`

```
    EmbeddingElemType elem_type_;
    int64_t dimension_;
};
```

[↑ Back to docs](table_info_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_info_h_docs.md)


## E

### `EmbeddingElemType`

```

enum class EmbeddingElemType { kBit, kInt8, kInt16, kInt32, kInt64, kFloat32, kFloat64 };

```

[↑ Back to docs](table_info_h_docs.md)

### `EmbeddingTypeInfo`

```

class EmbeddingTypeInfo : public ExtraTypeInfo {
public:
```

[↑ Back to docs](table_info_h_docs.md)

### `ExtraColumnType`

```

enum class ExtraColumnType {
    kEmbedding,
```

[↑ Back to docs](table_info_h_docs.md)

### `ExtraTypeInfo`

```

class ExtraTypeInfo {
public:
```

[↑ Back to docs](table_info_h_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_info_h_docs.md)

### `elem_type`

```
public:
    explicit EmbeddingTypeInfo(int64_t dimension, EmbeddingElemType elem_type);

```

[↑ Back to docs](table_info_h_docs.md)

### `elem_type_`

```
private:
    EmbeddingElemType elem_type_;
    int64_t dimension_;
```

[↑ Back to docs](table_info_h_docs.md)

### `enum`

```

enum class ExtraColumnType {
    kEmbedding,
```

[↑ Back to docs](table_info_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)

### `explicit`

```
public:
    explicit ExtraTypeInfo(ExtraColumnType type) : type_(ExtraColumnType::kEmbedding) {}

```

[↑ Back to docs](table_info_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_info_h_docs.md)

### `extra_type_info`

```
                     ColumnType column_type,
                     std::unique_ptr<ExtraTypeInfo> extra_type_info,
                     std::set<Constr...
```

[↑ Back to docs](table_info_h_docs.md)

### `extra_type_info_`

```
    ColumnType column_type_;
    std::unique_ptr<ExtraTypeInfo> extra_type_info_;
    std::set<Constraint> constraints_;
```

[↑ Back to docs](table_info_h_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_info_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_info_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_info_h_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_info_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_info_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_info_h_docs.md)

### `include`

```

#include <string>

```

[↑ Back to docs](table_info_h_docs.md)

### `infinity`

```

namespace infinity::client {

```

[↑ Back to docs](table_info_h_docs.md)

### `int64_t`

```
public:
    explicit EmbeddingTypeInfo(int64_t dimension, EmbeddingElemType elem_type);

```

[↑ Back to docs](table_info_h_docs.md)

### `int8_t`

```

enum class ColumnType : int8_t {
    kBoolean = 0,
```

[↑ Back to docs](table_info_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_info_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_info_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_info_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_info_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_info_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_info_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_info_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_info_h_docs.md)


## M

### `map`

```
private:
    std::map<std::string, std::string> properties_;
};
```

[↑ Back to docs](table_info_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)


## N

### `namespace`

```

namespace infinity::client {

```

[↑ Back to docs](table_info_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_info_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_info_h_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_info_h_docs.md)

### `private`

```

private:
    ExtraColumnType type_;
```

[↑ Back to docs](table_info_h_docs.md)

### `properties_`

```
private:
    std::map<std::string, std::string> properties_;
};
```

[↑ Back to docs](table_info_h_docs.md)

### `public`

```
class ExtraTypeInfo {
public:
    explicit ExtraTypeInfo(ExtraColumnType type) : type_(ExtraColumnType::kEmbedding) {}
```

[↑ Back to docs](table_info_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_info_h_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_info_h_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_info_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_info_h_docs.md)

### `set`

```
                     std::unique_ptr<ExtraTypeInfo> extra_type_info,
                     std::set<Constraint> constraints);

```

[↑ Back to docs](table_info_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_info_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_info_h_docs.md)

### `std`

```
public:
    ColumnDefinition(const std::string &column_name,
                     ColumnType column_type,
```

[↑ Back to docs](table_info_h_docs.md)

### `string`

```

#include <string>

```

[↑ Back to docs](table_info_h_docs.md)


## T

### `TableProperties`

```

class TableProperties {
public:
```

[↑ Back to docs](table_info_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_info_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)

### `type`

```
public:
    explicit ExtraTypeInfo(ExtraColumnType type) : type_(ExtraColumnType::kEmbedding) {}

```

[↑ Back to docs](table_info_h_docs.md)

### `type_`

```
public:
    explicit ExtraTypeInfo(ExtraColumnType type) : type_(ExtraColumnType::kEmbedding) {}

```

[↑ Back to docs](table_info_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_info_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_info_h_docs.md)

### `unique_ptr`

```
                     ColumnType column_type,
                     std::unique_ptr<ExtraTypeInfo> extra_type_info,
                     std::set<Constr...
```

[↑ Back to docs](table_info_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_info_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_info_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_info_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_info_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_info_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_info_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_info_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
