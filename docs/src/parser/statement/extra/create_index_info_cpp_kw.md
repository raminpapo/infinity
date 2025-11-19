# Keywords Index: create_index_info.cpp

**Source:** `src/parser/statement/extra/create_index_info.cpp`
**Total Keywords:** 122

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `auto`

```
    if (index_param_list_ != nullptr) {
        for (auto &index_param : *index_param_list_) {
            delete index_param;
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `BMP`

```
        }
        case IndexType::kBMP: {
            return "BMP";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `break`

```
            ss << "Ignore ";
            break;
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `CREATE`

```
    std::stringstream ss;
    ss << "CREATE INDEX ";
    switch (conflict_type_) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `ConflictType`

```
    switch (conflict_type_) {
        case ConflictType::kIgnore: {
            ss << "Ignore ";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `CreateIndexInfo`

```

CreateIndexInfo::~CreateIndexInfo() {
    if (index_info_ != nullptr) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `case`

```
    switch (index_type) {
        case IndexType::kIVF: {
            return "IVF";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `column_name_`

```
    ss << " ON " << table_name_ << "(";
    ss << index_info_->column_name_;
    ss << " USING " << IndexInfo::IndexTypeToString(index_info_->index_ty...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `conflict`

```
        case IndexType::kInvalid: {
            ParserError("Invalid conflict type.");
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `conflict_type_`

```
    ss << "CREATE INDEX ";
    switch (conflict_type_) {
        case ConflictType::kIgnore: {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `const`

```

IndexType IndexInfo::StringToIndexType(const std::string &index_type_str) {
    if (index_type_str == "IVF") {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `create_index_info`

```

#include "create_index_info.h"
#include "parser_assert.h"
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## D

### `DEFAULT_INDEX_NAME`

```
    if (index_name_.empty()) {
        ss << "DEFAULT_INDEX_NAME ";
    } else {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `DISKANN`

```
        case IndexType::kDiskAnn: {
            return "DISKANN";
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `delete`

```
        for (auto &index_param : *index_param_list_) {
            delete index_param;
            index_param = nullptr;
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## E

### `EMVB`

```
        }
        case IndexType::kEMVB: {
            return "EMVB";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `Error`

```
        case IndexType::kInvalid: {
            ParserError("Invalid conflict type.");
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `else`

```
        return IndexType::kIVF;
    } else if (index_type_str == "HNSW") {
        return IndexType::kHnsw;
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `empty`

```
    }
    if (index_name_.empty()) {
        ss << "DEFAULT_INDEX_NAME ";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## F

### `FULLTEXT`

```
        case IndexType::kFullText: {
            return "FULLTEXT";
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## H

### `HNSW`

```
        case IndexType::kHnsw: {
            return "HNSW";
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## I

### `INDEX`

```
    std::stringstream ss;
    ss << "CREATE INDEX ";
    switch (conflict_type_) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `IVF`

```
    switch (index_type) {
        case IndexType::kIVF: {
            return "IVF";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `Ignore`

```
    switch (conflict_type_) {
        case ConflictType::kIgnore: {
            ss << "Ignore ";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `IndexInfo`

```

std::string IndexInfo::IndexTypeToString(IndexType index_type) {
    switch (index_type) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `IndexType`

```

std::string IndexInfo::IndexTypeToString(IndexType index_type) {
    switch (index_type) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `IndexTypeToString`

```

std::string IndexInfo::IndexTypeToString(IndexType index_type) {
    switch (index_type) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `Invalid`

```
        }
        case IndexType::kInvalid: {
            ParserError("Invalid conflict type.");
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `include`

```

#include "create_index_info.h"
#include "parser_assert.h"
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `index_info_`

```
CreateIndexInfo::~CreateIndexInfo() {
    if (index_info_ != nullptr) {
        delete index_info_;
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `index_name_`

```
    }
    if (index_name_.empty()) {
        ss << "DEFAULT_INDEX_NAME ";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `index_param`

```
IndexInfo::~IndexInfo() {
    if (index_param_list_ != nullptr) {
        for (auto &index_param : *index_param_list_) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `index_param_list_`

```
IndexInfo::~IndexInfo() {
    if (index_param_list_ != nullptr) {
        for (auto &index_param : *index_param_list_) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `index_type`

```

std::string IndexInfo::IndexTypeToString(IndexType index_type) {
    switch (index_type) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `index_type_`

```

IndexType IndexInfo::StringToIndexType(const std::string &index_type_str) {
    if (index_type_str == "IVF") {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `index_type_str`

```

IndexType IndexInfo::StringToIndexType(const std::string &index_type_str) {
    if (index_type_str == "IVF") {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](create_index_info_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](create_index_info_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `nullptr`

```
IndexInfo::~IndexInfo() {
    if (index_param_list_ != nullptr) {
        for (auto &index_param : *index_param_list_) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `ParserError`

```
        case IndexType::kInvalid: {
            ParserError("Invalid conflict type.");
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `param_count`

```
        ss << " WITH(";
        size_t param_count = index_info_->index_param_list_->size();
        for (size_t param_idx = 0; param_idx < param_coun...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `param_idx`

```
        size_t param_count = index_info_->index_param_list_->size();
        for (size_t param_idx = 0; param_idx < param_count; ++param_idx) {
      ...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `param_name_`

```
        for (size_t param_idx = 0; param_idx < param_count; ++param_idx) {
            ss << (*index_info_->index_param_list_)[param_idx]->param_name_...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `param_value_`

```
        for (size_t param_idx = 0; param_idx < param_count; ++param_idx) {
            ss << (*index_info_->index_param_list_)[param_idx]->param_name_...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `parser_assert`

```
#include "create_index_info.h"
#include "parser_assert.h"

```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## R

### `Replace`

```
        }
        case ConflictType::kReplace: {
            ss << "Replace ";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `return`

```
        case IndexType::kIVF: {
            return "IVF";
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## S

### `SECONDARY`

```
        case IndexType::kSecondary: {
            return "SECONDARY";
        }
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `StringToIndexType`

```

IndexType IndexInfo::StringToIndexType(const std::string &index_type_str) {
    if (index_type_str == "IVF") {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `size`

```
        ss << " WITH(";
        size_t param_count = index_info_->index_param_list_->size();
        for (size_t param_idx = 0; param_idx < param_coun...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `size_t`

```
        ss << " WITH(";
        size_t param_count = index_info_->index_param_list_->size();
        for (size_t param_idx = 0; param_idx < param_coun...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `string`

```

std::string IndexInfo::IndexTypeToString(IndexType index_type) {
    switch (index_type) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `stringstream`

```
std::string CreateIndexInfo::ToString() const {
    std::stringstream ss;
    ss << "CREATE INDEX ";
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `switch`

```
std::string IndexInfo::IndexTypeToString(IndexType index_type) {
    switch (index_type) {
        case IndexType::kIVF: {
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## T

### `ToString`

```

std::string IndexInfo::IndexTypeToString(IndexType index_type) {
    switch (index_type) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `table_name_`

```
    }
    ss << " ON " << table_name_ << "(";
    ss << index_info_->column_name_;
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `type`

```

std::string IndexInfo::IndexTypeToString(IndexType index_type) {
    switch (index_type) {
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## U

### `USING`

```
    ss << index_info_->column_name_;
    ss << " USING " << IndexInfo::IndexTypeToString(index_info_->index_type_);
    if (index_info_->index_param_l...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](create_index_info_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](create_index_info_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
