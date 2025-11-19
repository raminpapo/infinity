# Keywords Index: create_table_info.cpp

**Source:** `src/parser/statement/extra/create_table_info.cpp`
**Total Keywords:** 115

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `any`

```
    } else {
        ParserError("Table constraint without any columns involved.");
    }
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `auto`

```
CreateTableInfo::~CreateTableInfo() {
    for (auto *&column_def : column_defs_) {
        delete column_def;
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `back`

```
        }
        ss << names_ptr_->back();
    } else {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `break`

```
            ss << "Ignore ";
            break;
        }
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `CREATE`

```
    std::stringstream ss;
    ss << "CREATE TABLE " << table_name_ << " ";
    switch (this->conflict_type_) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `ConflictType`

```
    switch (this->conflict_type_) {
        case ConflictType::kIgnore: {
            ss << "Ignore ";
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `ConstrainTypeToString`

```
    std::stringstream ss;
    ss << ConstrainTypeToString(constraint_) << "(";
    size_t name_count = names_ptr_->size();
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `CreateTableInfo`

```

CreateTableInfo::~CreateTableInfo() {
    for (auto *&column_def : column_defs_) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `case`

```
    switch (this->conflict_type_) {
        case ConflictType::kIgnore: {
            ss << "Ignore ";
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `column_def`

```
CreateTableInfo::~CreateTableInfo() {
    for (auto *&column_def : column_defs_) {
        delete column_def;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `column_defs_`

```
CreateTableInfo::~CreateTableInfo() {
    for (auto *&column_def : column_defs_) {
        delete column_def;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `columns`

```
    } else {
        ParserError("Table constraint without any columns involved.");
    }
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `conflict`

```
    ss << "CREATE TABLE " << table_name_ << " ";
    switch (this->conflict_type_) {
        case ConflictType::kIgnore: {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `conflict_type_`

```
    ss << "CREATE TABLE " << table_name_ << " ";
    switch (this->conflict_type_) {
        case ConflictType::kIgnore: {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `const`

```

    for (auto *&table_constraint : constraints_) {
        delete table_constraint;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `constraint`

```

    for (auto *&table_constraint : constraints_) {
        delete table_constraint;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `constraint_`

```
    std::stringstream ss;
    ss << ConstrainTypeToString(constraint_) << "(";
    size_t name_count = names_ptr_->size();
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `constraints_`

```

    for (auto *&table_constraint : constraints_) {
        delete table_constraint;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `create_table_info`

```

#include "create_table_info.h"

```

[↑ Back to docs](create_table_info_cpp_docs.md)


## D

### `default`

```
        }
        default: {
            ParserError("Invalid conflict type.");
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `delete`

```
    for (auto *&column_def : column_defs_) {
        delete column_def;
        column_def = nullptr;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## E

### `Error`

```
        }
        case ConflictType::kError: {
            ss << "Error ";
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `else`

```
        ss << names_ptr_->back();
    } else {
        ParserError("Table constraint without any columns involved.");
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## I

### `Ignore`

```
    switch (this->conflict_type_) {
        case ConflictType::kIgnore: {
            ss << "Ignore ";
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `Invalid`

```
        default: {
            ParserError("Invalid conflict type.");
        }
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `idx`

```
    if (name_count > 0) {
        for (size_t idx = 0; idx < name_count - 1; ++idx) {
            ss << names_ptr_->at(idx) << ", ";
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `include`

```

#include "create_table_info.h"

```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `involved`

```
    } else {
        ParserError("Table constraint without any columns involved.");
    }
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](create_table_info_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## N

### `name_count`

```
    ss << ConstrainTypeToString(constraint_) << "(";
    size_t name_count = names_ptr_->size();
    if (name_count > 0) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `names_ptr_`

```
    ss << ConstrainTypeToString(constraint_) << "(";
    size_t name_count = names_ptr_->size();
    if (name_count > 0) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `nullptr`

```
        delete column_def;
        column_def = nullptr;
    }
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `ParserError`

```
        default: {
            ParserError("Invalid conflict type.");
        }
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `properties_`

```

    for (auto *&property : properties_) {
        delete property;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `property`

```

    for (auto *&property : properties_) {
        delete property;
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## R

### `Replace`

```
        }
        case ConflictType::kReplace: {
            ss << "Replace ";
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `return`

```
    }
    return ss.str();
}
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `select_`

```

    if (select_ != nullptr) {
        delete select_;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `size`

```
    ss << ConstrainTypeToString(constraint_) << "(";
    size_t name_count = names_ptr_->size();
    if (name_count > 0) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `size_t`

```
    ss << ConstrainTypeToString(constraint_) << "(";
    size_t name_count = names_ptr_->size();
    if (name_count > 0) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `string`

```

std::string CreateTableInfo::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `stringstream`

```
std::string CreateTableInfo::ToString() const {
    std::stringstream ss;
    ss << "CREATE TABLE " << table_name_ << " ";
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `switch`

```
    ss << "CREATE TABLE " << table_name_ << " ";
    switch (this->conflict_type_) {
        case ConflictType::kIgnore: {
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## T

### `TABLE`

```
    std::stringstream ss;
    ss << "CREATE TABLE " << table_name_ << " ";
    switch (this->conflict_type_) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `Table`

```

CreateTableInfo::~CreateTableInfo() {
    for (auto *&column_def : column_defs_) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `TableConstraint`

```

std::string TableConstraint::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `ToString`

```

std::string CreateTableInfo::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `table_constraint`

```

    for (auto *&table_constraint : constraints_) {
        delete table_constraint;
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `table_name_`

```
    std::stringstream ss;
    ss << "CREATE TABLE " << table_name_ << " ";
    switch (this->conflict_type_) {
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `type`

```
    ss << "CREATE TABLE " << table_name_ << " ";
    switch (this->conflict_type_) {
        case ConflictType::kIgnore: {
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `without`

```
    } else {
        ParserError("Table constraint without any columns involved.");
    }
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_table_info_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_table_info_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
