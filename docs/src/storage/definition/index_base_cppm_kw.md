# Keywords Index: index_base.cppm

**Source:** `src/storage/definition/index_base.cppm`
**Total Keywords:** 143

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `allowed`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `BuildOtherParamsString`

```
    virtual std::string ToString() const;
    virtual std::string BuildOtherParamsString() const { return ""; }
    virtual nlohmann::json Serialize()...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `bool`

```

    bool operator==(const IndexBase &other) const;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `buffer`

```

    // Write to a char buffer
    virtual void WriteAdv(char *&ptr) const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `bytes`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `ContainsColumn`

```

    bool ContainsColumn(const std::string &column_name) const;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `char`

```

    // Write to a char buffer
    virtual void WriteAdv(char *&ptr) const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `class`

```
// TODO shenyushi: use definition in knn_exprs.h
export enum class MetricType : i8 {
    kMetricCosine,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `column_name`

```
                       const std::string &file_name,
                       std::vector<std::string> column_names)
        : index_type_(index_type), ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `column_names`

```
                       const std::string &file_name,
                       std::vector<std::string> column_names)
        : index_type_(index_type), ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `column_names_`

```
        : index_type_(index_type), index_name_(std::move(index_name)), index_comment_(std::move(index_comment)), file_name_(file_name),
          colu...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `const`

```

export MetricType StringToMetricType(const std::string &str);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `create_index_info`

```

import create_index_info;
import global_resource_usage;
```

[↑ Back to docs](index_base_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("IndexBase");
#endif
```

[↑ Back to docs](index_base_cppm_docs.md)

### `Deserialize`

```

    static std::shared_ptr<IndexBase> Deserialize(std::string_view index_def_str);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `definition`

```

// TODO shenyushi: use definition in knn_exprs.h
export enum class MetricType : i8 {
```

[↑ Back to docs](index_base_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_base_cppm_docs.md)


## E

### `Estimated`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("IndexBase");
#endif
    }
```

[↑ Back to docs](index_base_cppm_docs.md)

### `ensured`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `enum`

```
// TODO shenyushi: use definition in knn_exprs.h
export enum class MetricType : i8 {
    kMetricCosine,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `explicit`

```
protected:
    explicit IndexBase(IndexType index_type,
                       std::shared_ptr<std::string> index_name,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `export`

```

export module infinity_core:index_base;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `file_name`

```
                       std::shared_ptr<std::string> index_comment,
                       const std::string &file_name,
                       std::ve...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `file_name_`

```
                       std::vector<std::string> column_names)
        : index_type_(index_type), index_name_(std::move(index_name)), index_comment_(st...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `from`

```

    // Read char from buffer
    static std::shared_ptr<IndexBase> ReadAdv(const char *&ptr, i32 maxbytes);
```

[↑ Back to docs](index_base_cppm_docs.md)


## G

### `GetSizeInBytes`

```
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("IndexBase");
#endif
```

[↑ Back to docs](index_base_cppm_docs.md)

### `global_resource_usage`

```
import create_index_info;
import global_resource_usage;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
          column_names_(std::move(column_names)) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("IndexBase");
```

[↑ Back to docs](index_base_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("IndexBase");
#endif
```

[↑ Back to docs](index_base_cppm_docs.md)

### `IndexBase`

```

export class IndexBase {
protected:
```

[↑ Back to docs](index_base_cppm_docs.md)

### `IndexType`

```
protected:
    explicit IndexBase(IndexType index_type,
                       std::shared_ptr<std::string> index_name,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `i32`

```
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `ifdef`

```
          column_names_(std::move(column_names)) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("IndexBase");
```

[↑ Back to docs](index_base_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `index_base`

```

export module infinity_core:index_base;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `index_comment`

```
                       std::shared_ptr<std::string> index_name,
                       std::shared_ptr<std::string> index_comment,
                   ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `index_comment_`

```
                       std::vector<std::string> column_names)
        : index_type_(index_type), index_name_(std::move(index_name)), index_comment_(st...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `index_def_str`

```

    static std::shared_ptr<IndexBase> Deserialize(std::string_view index_def_str);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `index_name`

```
    explicit IndexBase(IndexType index_type,
                       std::shared_ptr<std::string> index_name,
                       std::shared_ptr<st...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `index_name_`

```
                       std::vector<std::string> column_names)
        : index_type_(index_type), index_name_(std::move(index_name)), index_comment_(st...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `index_type`

```
protected:
    explicit IndexBase(IndexType index_type,
                       std::shared_ptr<std::string> index_name,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `index_type_`

```
                       std::vector<std::string> column_names)
        : index_type_(index_type), index_name_(std::move(index_name)), index_comment_(st...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `infinity`

```

export module infinity_core:index_base;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:index_base;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `inline`

```

    inline std::string column_name() const { return column_names_[0]; }

```

[↑ Back to docs](index_base_cppm_docs.md)


## J

### `json`

```
    virtual std::string BuildOtherParamsString() const { return ""; }
    virtual nlohmann::json Serialize() const;

```

[↑ Back to docs](index_base_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `knn_exprs`

```

// TODO shenyushi: use definition in knn_exprs.h
export enum class MetricType : i8 {
```

[↑ Back to docs](index_base_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `larger`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](index_base_cppm_docs.md)


## M

### `MetricType`

```
// TODO shenyushi: use definition in knn_exprs.h
export enum class MetricType : i8 {
    kMetricCosine,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `MetricTypeToString`

```

export std::string MetricTypeToString(MetricType metric_type);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `maxbytes`

```
    // Read char from buffer
    static std::shared_ptr<IndexBase> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `metric_type`

```

export std::string MetricTypeToString(MetricType metric_type);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `move`

```
                       std::vector<std::string> column_names)
        : index_type_(index_type), index_name_(std::move(index_name)), index_comment_(st...
```

[↑ Back to docs](index_base_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_base_cppm_docs.md)

### `nlohmann`

```
    virtual std::string BuildOtherParamsString() const { return ""; }
    virtual nlohmann::json Serialize() const;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `operator`

```

    bool operator==(const IndexBase &other) const;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `other`

```

    IndexBase(const IndexBase &other)
        : index_type_(other.index_type_), index_name_(other.index_name_), index_comment_(other.index_comment_),...
```

[↑ Back to docs](index_base_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `protected`

```
export class IndexBase {
protected:
    explicit IndexBase(IndexType index_type,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `ptr`

```
    explicit IndexBase(IndexType index_type,
                       std::shared_ptr<std::string> index_name,
                       std::shared_ptr<st...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `public`

```

public:
    explicit IndexBase(std::shared_ptr<std::string> index_name) : index_name_(std::move(index_name)) {
```

[↑ Back to docs](index_base_cppm_docs.md)


## R

### `Read`

```

    // Read char from buffer
    static std::shared_ptr<IndexBase> ReadAdv(const char *&ptr, i32 maxbytes);
```

[↑ Back to docs](index_base_cppm_docs.md)

### `ReadAdv`

```
    // Read char from buffer
    static std::shared_ptr<IndexBase> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `requires`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `return`

```
    virtual std::string ToString() const;
    virtual std::string BuildOtherParamsString() const { return ""; }
    virtual nlohmann::json Serialize()...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_base_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `Serialize`

```
    virtual std::string BuildOtherParamsString() const { return ""; }
    virtual nlohmann::json Serialize() const;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `StringToMetricType`

```

export MetricType StringToMetricType(const std::string &str);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `serialized`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `shared_ptr`

```
    explicit IndexBase(IndexType index_type,
                       std::shared_ptr<std::string> index_name,
                       std::shared_ptr<st...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `shenyushi`

```

// TODO shenyushi: use definition in knn_exprs.h
export enum class MetricType : i8 {
```

[↑ Back to docs](index_base_cppm_docs.md)

### `size`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `static`

```
    // Read char from buffer
    static std::shared_ptr<IndexBase> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `string`

```

export std::string MetricTypeToString(MetricType metric_type);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `string_view`

```

    static std::shared_ptr<IndexBase> Deserialize(std::string_view index_def_str);

```

[↑ Back to docs](index_base_cppm_docs.md)


## T

### `TODO`

```

// TODO shenyushi: use definition in knn_exprs.h
export enum class MetricType : i8 {
```

[↑ Back to docs](index_base_cppm_docs.md)

### `ToString`

```

export std::string MetricTypeToString(MetricType metric_type);

```

[↑ Back to docs](index_base_cppm_docs.md)

### `than`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_cppm_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_base_cppm_docs.md)

### `vector`

```
                       const std::string &file_name,
                       std::vector<std::string> column_names)
        : index_type_(index_type), ...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `virtual`

```

    virtual ~IndexBase() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](index_base_cppm_docs.md)

### `void`

```
    // Write to a char buffer
    virtual void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](index_base_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `Write`

```
public:
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    virtual i32 GetSizeInBytes() const;
```

[↑ Back to docs](index_base_cppm_docs.md)

### `WriteAdv`

```
    // Write to a char buffer
    virtual void WriteAdv(char *&ptr) const;

```

[↑ Back to docs](index_base_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_base_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_base_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](index_base_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](index_base_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
