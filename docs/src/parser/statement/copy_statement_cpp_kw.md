# Keywords Index: copy_statement.cpp

**Source:** `src/parser/statement/copy_statement.cpp`
**Total Keywords:** 103

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `auto`

```
    if (expr_array_ != nullptr) {
        for (auto &expr_ptr : *expr_array_) {
            delete expr_ptr;
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `BVECS`

```
        }
        case CopyFileType::kBVECS: {
            file_format = "BVECS";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `break`

```
            file_format = "CSV";
            break;
        }
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `COPY`

```

    ss << "COPY: " << schema_name_ << "." << table_name_ << copy_direction << file_path_ << " WITH " << file_format << " delimiter: " << delimiter_;
...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `CSR`

```
        }
        case CopyFileType::kCSR: {
            file_format = "CSR";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `CSV`

```
    switch (copy_file_type_) {
        case CopyFileType::kCSV: {
            file_format = "CSV";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `CopyFileType`

```
    switch (copy_file_type_) {
        case CopyFileType::kCSV: {
            file_format = "CSV";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `CopyStatement`

```

CopyStatement::~CopyStatement() {
    if (expr_array_ != nullptr) {
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `case`

```
    switch (copy_file_type_) {
        case CopyFileType::kCSV: {
            file_format = "CSV";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `const`

```

std::string CopyStatement::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `copy_direction`

```
    std::stringstream ss;
    std::string copy_direction;
    if (copy_from_) {
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `copy_file_type_`

```
    std::string file_format;
    switch (copy_file_type_) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `copy_from_`

```
    std::string copy_direction;
    if (copy_from_) {
        copy_direction = " FROM ";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `copy_statement`

```

#include "copy_statement.h"

```

[↑ Back to docs](copy_statement_cpp_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `delete`

```
        for (auto &expr_ptr : *expr_array_) {
            delete expr_ptr;
        }
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `delimiter`

```

    ss << "COPY: " << schema_name_ << "." << table_name_ << copy_direction << file_path_ << " WITH " << file_format << " delimiter: " << delimiter_;
...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `delimiter_`

```

    ss << "COPY: " << schema_name_ << "." << table_name_ << copy_direction << file_path_ << " WITH " << file_format << " delimiter: " << delimiter_;
...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `else`

```
        copy_direction = " FROM ";
    } else {
        copy_direction = " TO ";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `expr_array_`

```
CopyStatement::~CopyStatement() {
    if (expr_array_ != nullptr) {
        for (auto &expr_ptr : *expr_array_) {
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `expr_ptr`

```
    if (expr_array_ != nullptr) {
        for (auto &expr_ptr : *expr_array_) {
            delete expr_ptr;
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## F

### `FROM`

```
    if (copy_from_) {
        copy_direction = " FROM ";
    } else {
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `FVECS`

```
        }
        case CopyFileType::kFVECS: {
            file_format = "FVECS";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `file_format`

```

    std::string file_format;
    switch (copy_file_type_) {
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `file_path_`

```

    ss << "COPY: " << schema_name_ << "." << table_name_ << copy_direction << file_path_ << " WITH " << file_format << " delimiter: " << delimiter_;
...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `Invalid`

```
        }
        case CopyFileType::kInvalid: {
            file_format = "Invalid";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `include`

```

#include "copy_statement.h"

```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](copy_statement_cpp_docs.md)


## J

### `JSON`

```
        }
        case CopyFileType::kJSON: {
            file_format = "JSON";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `JSONL`

```
        }
        case CopyFileType::kJSONL: {
            file_format = "JSONL";
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](copy_statement_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `nullptr`

```
CopyStatement::~CopyStatement() {
    if (expr_array_ != nullptr) {
        for (auto &expr_ptr : *expr_array_) {
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `PARQUET`

```
        }
        case CopyFileType::kPARQUET: {
            file_format = "PARQUET";
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `return`

```
    ss << "COPY: " << schema_name_ << "." << table_name_ << copy_direction << file_path_ << " WITH " << file_format << " delimiter: " << delimiter_;
 ...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `schema_name_`

```

    ss << "COPY: " << schema_name_ << "." << table_name_ << copy_direction << file_path_ << " WITH " << file_format << " delimiter: " << delimiter_;
...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `string`

```

std::string CopyStatement::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `stringstream`

```
std::string CopyStatement::ToString() const {
    std::stringstream ss;
    std::string copy_direction;
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `switch`

```
    std::string file_format;
    switch (copy_file_type_) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## T

### `ToString`

```

std::string CopyStatement::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `table_name_`

```

    ss << "COPY: " << schema_name_ << "." << table_name_ << copy_direction << file_path_ << " WITH " << file_format << " delimiter: " << delimiter_;
...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `WITH`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](copy_statement_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](copy_statement_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
