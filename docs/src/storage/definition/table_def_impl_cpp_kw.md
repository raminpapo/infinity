# Keywords Index: table_def_impl.cpp

**Source:** `src/storage/definition/table_def_impl.cpp`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `auto`

```
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
        ss << column_ptr->ToString();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `begin`

```
    this->columns_.reserve(this_column_count + other_column_count);
    this->columns_.insert(this->columns_.end(), other->columns_.begin(), other->co...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `bool`

```

bool TableDef::operator==(const TableDef &other) const {
    if (this->schema_name_.get() == nullptr || other.schema_name_.get() == nullptr || this->...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `ColumnDef`

```
        // Compare each column
        const ColumnDef &cd1 = *(this->columns_[i]);
        const ColumnDef &cd2 = *(other.columns_[i]);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `Compare`

```
    for (u32 i = 0; i < this->columns_.size(); i++) {
        // Compare each column
        const ColumnDef &cd1 = *(this->columns_[i]);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `cd1`

```
        // Compare each column
        const ColumnDef &cd1 = *(this->columns_[i]);
        const ColumnDef &cd2 = *(other.columns_[i]);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `cd2`

```
        const ColumnDef &cd1 = *(this->columns_[i]);
        const ColumnDef &cd2 = *(other.columns_[i]);
        if (cd1 != cd2) {
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `char`

```

void TableDef::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, *schema_name_);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `column`

```

import column_def;
import data_type;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `column_count`

```
        ++i;
        if (i != this->column_count()) {
            ss << ", ";
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `column_def`

```

import column_def;
import data_type;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `column_name2id_`

```
    for (size_t idx = this_column_count; idx < total_column_count; ++idx) {
        column_name2id_[columns_[idx]->name()] = idx;
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `column_ptr`

```
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
        ss << column_ptr->ToString();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `columns`

```
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
        ss << column_ptr->ToString();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `columns_`

```
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
        ss << column_ptr->ToString();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `columns_size`

```
    std::string table_comment = ReadBufAdv<std::string>(ptr);
    i32 columns_size = ReadBufAdv<i32>(ptr);
    std::vector<std::shared_ptr<ColumnDef>>...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `const`

```
import parsed_expr;
import constant_expr;
import internal_types;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `constant_expr`

```
import parsed_expr;
import constant_expr;
import internal_types;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## D

### `data_type`

```
import column_def;
import data_type;
import serialize;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## E

### `each`

```
    for (u32 i = 0; i < this->columns_.size(); i++) {
        // Compare each column
        const ColumnDef &cd1 = *(this->columns_[i]);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `end`

```
    this->columns_.reserve(this_column_count + other_column_count);
    this->columns_.insert(this->columns_.end(), other->columns_.begin(), other->co...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## F

### `false`

```
        this->columns_.size() != other.columns_.size() || this->column_name2id_.size() != other.column_name2id_.size()) {
        return false;
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## G

### `GetSizeInBytes`

```

i32 TableDef::GetSizeInBytes() const {
    i32 size = 0;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `get`

```
bool TableDef::operator==(const TableDef &other) const {
    if (this->schema_name_.get() == nullptr || other.schema_name_.get() == nullptr || this->t...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `goes`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading TableDef");
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `i32`

```

i32 TableDef::GetSizeInBytes() const {
    i32 size = 0;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `idx`

```
    size_t total_column_count = this_column_count + other_column_count;
    for (size_t idx = this_column_count; idx < total_column_count; ++idx) {
  ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `import`

```

import :table_def;
import :infinity_exception;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:table_def.impl;

```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:table_def.impl;

```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `infinity_exception`

```
import :table_def;
import :infinity_exception;

```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `insert`

```
    this->columns_.reserve(this_column_count + other_column_count);
    this->columns_.insert(this->columns_.end(), other->columns_.begin(), other->co...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `internal_types`

```
import constant_expr;
import internal_types;

```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `length`

```
    i32 size = 0;
    size += sizeof(i32) + schema_name_->length();
    size += sizeof(i32) + table_name_->length();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## M

### `Make`

```
    }
    return TableDef::Make(std::make_shared<std::string>(schema_name),
                          std::make_shared<std::string>(table_name),
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `make_shared`

```
    }
    return TableDef::Make(std::make_shared<std::string>(schema_name),
                          std::make_shared<std::string>(table_name),
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `maxbytes`

```

std::shared_ptr<TableDef> TableDef::ReadAdv(const char *&ptr, i32 maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## N

### `name`

```

namespace infinity {

```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `nullptr`

```
bool TableDef::operator==(const TableDef &other) const {
    if (this->schema_name_.get() == nullptr || other.schema_name_.get() == nullptr || this->t...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `operator`

```

bool TableDef::operator==(const TableDef &other) const {
    if (this->schema_name_.get() == nullptr || other.schema_name_.get() == nullptr || this->...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `other`

```

void TableDef::UnionWith(const std::shared_ptr<TableDef> &other) {
    size_t this_column_count = this->column_count();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `other_column_count`

```
    size_t this_column_count = this->column_count();
    size_t other_column_count = other->column_count();
    this->columns_.reserve(this_column_cou...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `out`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading TableDef");
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## P

### `parsed_expr`

```
import serialize;
import parsed_expr;
import constant_expr;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `ptr`

```
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
        ss << column_ptr->ToString();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `ptr_end`

```
std::shared_ptr<TableDef> TableDef::ReadAdv(const char *&ptr, i32 maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
    if (maxbytes <= 0) {
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `push_back`

```
        auto cd = ColumnDef::ReadAdv(ptr, maxbytes);
        columns.push_back(cd);
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## R

### `ReadAdv`

```

std::shared_ptr<TableDef> TableDef::ReadAdv(const char *&ptr, i32 maxbytes) {
    const char *const ptr_end = ptr + maxbytes;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `ReadBufAdv`

```
    }
    std::string schema_name = ReadBufAdv<std::string>(ptr);
    std::string table_name = ReadBufAdv<std::string>(ptr);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `range`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading TableDef");
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `reading`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading TableDef");
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `return`

```
    ss << ']';
    return ss.str();
}
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `schema_name`

```
bool TableDef::operator==(const TableDef &other) const {
    if (this->schema_name_.get() == nullptr || other.schema_name_.get() == nullptr || this->t...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `schema_name_`

```
bool TableDef::operator==(const TableDef &other) const {
    if (this->schema_name_.get() == nullptr || other.schema_name_.get() == nullptr || this->t...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `serialize`

```
import data_type;
import serialize;
import parsed_expr;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `shared_ptr`

```

void TableDef::UnionWith(const std::shared_ptr<TableDef> &other) {
    size_t this_column_count = this->column_count();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `size`

```
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
        ss << column_ptr->ToString();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `size_t`

```
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
        ss << column_ptr->ToString();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `sizeof`

```
    i32 size = 0;
    size += sizeof(i32) + schema_name_->length();
    size += sizeof(i32) + table_name_->length();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `static_cast`

```
    WriteBufAdv(ptr, *table_comment_);
    WriteBufAdv(ptr, static_cast<i32>(columns_.size()));
    size_t column_count = columns_.size();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `string`

```

std::string TableDef::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `stringstream`

```
std::string TableDef::ToString() const {
    std::stringstream ss;
    ss << *table_name_ << '[';
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## T

### `TableDef`

```

std::string TableDef::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `ToString`

```

std::string TableDef::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `table_comment`

```
    size += sizeof(i32) + table_name_->length();
    size += sizeof(i32) + table_comment_->length();
    size += sizeof(i32);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `table_comment_`

```
    size += sizeof(i32) + table_name_->length();
    size += sizeof(i32) + table_comment_->length();
    size += sizeof(i32);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `table_def`

```

module infinity_core:table_def.impl;

```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `table_name`

```
    std::stringstream ss;
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `table_name_`

```
    std::stringstream ss;
    ss << *table_name_ << '[';
    for (size_t i = 0; auto &column_ptr : this->columns_) {
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `this_column_count`

```
void TableDef::UnionWith(const std::shared_ptr<TableDef> &other) {
    size_t this_column_count = this->column_count();
    size_t other_column_count ...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `total_column_count`

```

    size_t total_column_count = this_column_count + other_column_count;
    for (size_t idx = this_column_count; idx < total_column_count; ++idx) {
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## U

### `UnionWith`

```

void TableDef::UnionWith(const std::shared_ptr<TableDef> &other) {
    size_t this_column_count = this->column_count();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `UnrecoverableError`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading TableDef");
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `u32`

```
    }
    for (u32 i = 0; i < this->columns_.size(); i++) {
        // Compare each column
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `vector`

```
    i32 columns_size = ReadBufAdv<i32>(ptr);
    std::vector<std::shared_ptr<ColumnDef>> columns;
    for (i32 i = 0; i < columns_size; i++) {
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `void`

```

void TableDef::UnionWith(const std::shared_ptr<TableDef> &other) {
    size_t this_column_count = this->column_count();
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `WriteAdv`

```

void TableDef::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, *schema_name_);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `WriteBufAdv`

```
void TableDef::WriteAdv(char *&ptr) const {
    WriteBufAdv(ptr, *schema_name_);
    WriteBufAdv(ptr, *table_name_);
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `when`

```
    if (maxbytes <= 0) {
        UnrecoverableError("ptr goes out of range when reading TableDef");
    }
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](table_def_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](table_def_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
