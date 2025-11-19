# Keywords Index: table_def.cppm

**Source:** `src/storage/definition/table_def.cppm`
**Total Keywords:** 137

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_cppm_docs.md)

### `allowed`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `BaseResult`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
#endif
```

[↑ Back to docs](table_def_cppm_docs.md)

### `bool`

```

    bool operator==(const TableDef &other) const;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `buffer`

```

    // Write to a char buffer
    void WriteAdv(char *&ptr) const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `bytes`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `ColumnDef`

```
                                                 std::shared_ptr<std::string> table_comment,
                                                 std::vec...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `char`

```

    // Write to a char buffer
    void WriteAdv(char *&ptr) const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `class`

```

export class TableDef {

```

[↑ Back to docs](table_def_cppm_docs.md)

### `column_count`

```
          columns_(std::move(columns)) {
        size_t column_count = columns_.size();
        for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](table_def_cppm_docs.md)

### `column_def`

```

import column_def;
import global_resource_usage;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `column_name2id_`

```
        for (size_t idx = 0; idx < column_count; ++idx) {
            column_name2id_[columns_[idx]->name()] = idx;
        }
```

[↑ Back to docs](table_def_cppm_docs.md)

### `columns`

```
                                                 std::shared_ptr<std::string> table_comment,
                                                 std::vec...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `columns_`

```
        : schema_name_(std::move(schema)), table_name_(std::move(table_name)), table_comment_(std::move(table_comment)),
          columns_(std::move(...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `const`

```

    bool operator==(const TableDef &other) const;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `contains`

```
    [[nodiscard]] inline size_t GetColIdByName(const std::string &name) const {
        if (column_name2id_.contains(name)) {
            return colum...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("BaseResult");
#endif
```

[↑ Back to docs](table_def_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_def_cppm_docs.md)


## E

### `Estimated`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `else`

```
            return column_name2id_.at(name);
        } else {
            return -1;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("BaseResult");
#endif
    }
```

[↑ Back to docs](table_def_cppm_docs.md)

### `ensured`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `explicit`

```
public:
    explicit TableDef(std::shared_ptr<std::string> schema,
                      std::shared_ptr<std::string> table_name,
```

[↑ Back to docs](table_def_cppm_docs.md)

### `export`

```

export module infinity_core:table_def;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `from`

```
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
    static std::shared_ptr<TableDef> ReadAdv(const char *&ptr, i32 maxbytes...
```

[↑ Back to docs](table_def_cppm_docs.md)


## G

### `GetColIdByName`

```

    [[nodiscard]] inline size_t GetColIdByName(const std::string &name) const {
        if (column_name2id_.contains(name)) {
```

[↑ Back to docs](table_def_cppm_docs.md)

### `GetSizeInBytes`

```
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
#endif
```

[↑ Back to docs](table_def_cppm_docs.md)

### `global_resource_usage`

```
import column_def;
import global_resource_usage;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```

#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
```

[↑ Back to docs](table_def_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
#endif
```

[↑ Back to docs](table_def_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `i32`

```
    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `idx`

```
        size_t column_count = columns_.size();
        for (size_t idx = 0; idx < column_count; ++idx) {
            column_name2id_[columns_[idx]->na...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `ifdef`

```

#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("BaseResult");
```

[↑ Back to docs](table_def_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `import`

```

import :index_base;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `index_base`

```

import :index_base;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `infinity`

```

export module infinity_core:table_def;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:table_def;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `inline`

```
public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::sh...
```

[↑ Back to docs](table_def_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `larger`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_cppm_docs.md)

### `less`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_def_cppm_docs.md)


## M

### `Make`

```
public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::sh...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `make_shared`

```
                                                 std::vector<std::shared_ptr<ColumnDef>> columns) {
        return std::make_shared<TableDef>(std::mov...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `maxbytes`

```
    // Read from a serialized version
    static std::shared_ptr<TableDef> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](table_def_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `module`

```

export module infinity_core:table_def;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `move`

```
                                                 std::vector<std::shared_ptr<ColumnDef>> columns) {
        return std::make_shared<TableDef>(std::mov...
```

[↑ Back to docs](table_def_cppm_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](table_def_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](table_def_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline const std::vector<std::shared_ptr<ColumnDef>> &columns() const { return columns_; }

```

[↑ Back to docs](table_def_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `operator`

```

    bool operator==(const TableDef &other) const;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `other`

```

    bool operator==(const TableDef &other) const;

```

[↑ Back to docs](table_def_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<std::string> schema_name_{};
```

[↑ Back to docs](table_def_cppm_docs.md)

### `ptr`

```
public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::sh...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `public`

```

public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
```

[↑ Back to docs](table_def_cppm_docs.md)


## R

### `Read`

```
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
    static std::shared_ptr<TableDef> ReadAdv(const char *&ptr, i32 maxbytes...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `ReadAdv`

```
    // Read from a serialized version
    static std::shared_ptr<TableDef> ReadAdv(const char *&ptr, i32 maxbytes);

```

[↑ Back to docs](table_def_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_cppm_docs.md)

### `requires`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `return`

```
                                                 std::vector<std::shared_ptr<ColumnDef>> columns) {
        return std::make_shared<TableDef>(std::mov...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `schema`

```
public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::sh...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `schema_name`

```
                      std::vector<std::shared_ptr<ColumnDef>> columns)
        : schema_name_(std::move(schema)), table_name_(std::move(table_name)), ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `schema_name_`

```
                      std::vector<std::shared_ptr<ColumnDef>> columns)
        : schema_name_(std::move(schema)), table_name_(std::move(table_name)), ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `serialized`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `shared_ptr`

```
public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::sh...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `size`

```
          columns_(std::move(columns)) {
        size_t column_count = columns_.size();
        for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](table_def_cppm_docs.md)

### `size_t`

```
          columns_(std::move(columns)) {
        size_t column_count = columns_.size();
        for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](table_def_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `static`

```
public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::sh...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `std`

```
public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::sh...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `string`

```
public:
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::sh...
```

[↑ Back to docs](table_def_cppm_docs.md)


## T

### `TableDef`

```

export class TableDef {

```

[↑ Back to docs](table_def_cppm_docs.md)

### `ToString`

```

    std::string ToString() const;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `table_comment`

```
                                                 std::shared_ptr<std::string> table_name,
                                                 std::shared...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `table_comment_`

```
                      std::vector<std::shared_ptr<ColumnDef>> columns)
        : schema_name_(std::move(schema)), table_name_(std::move(table_name)), ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `table_def`

```

export module infinity_core:table_def;

```

[↑ Back to docs](table_def_cppm_docs.md)

### `table_name`

```
    static inline std::shared_ptr<TableDef> Make(std::shared_ptr<std::string> schema,
                                                 std::shared_ptr...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `table_name_`

```
                      std::vector<std::shared_ptr<ColumnDef>> columns)
        : schema_name_(std::move(schema)), table_name_(std::move(table_name)), ...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `than`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)


## U

### `UnionWith`

```

    void UnionWith(const std::shared_ptr<TableDef> &other);

```

[↑ Back to docs](table_def_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_cppm_docs.md)

### `unordered_map`

```
    std::vector<std::shared_ptr<ColumnDef>> columns_{};
    std::unordered_map<std::string, size_t> column_name2id_{};
};
```

[↑ Back to docs](table_def_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_cppm_docs.md)

### `vector`

```
                                                 std::shared_ptr<std::string> table_comment,
                                                 std::vec...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `version`

```
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
    static std::shared_ptr<TableDef> ReadAdv(const char *&ptr, i32 maxbytes...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `virtual`

```

    virtual ~TableDef() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](table_def_cppm_docs.md)

### `void`

```
    // Write to a char buffer
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
```

[↑ Back to docs](table_def_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `Write`

```

    // Estimated serialized size in bytes, ensured be no less than Write requires, allowed be larger.
    i32 GetSizeInBytes() const;
```

[↑ Back to docs](table_def_cppm_docs.md)

### `WriteAdv`

```
    // Write to a char buffer
    void WriteAdv(char *&ptr) const;
    // Read from a serialized version
```

[↑ Back to docs](table_def_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
