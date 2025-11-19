# Keywords Index: logical_import_impl.cpp

**Source:** `src/planner/node/logical_import_impl.cpp`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `BVECS`

```
        }
        case CopyFileType::kBVECS: {
            ss << "(BVECS) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `break`

```
            ss << "(CSV) ";
            break;
        }
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `CSR`

```
        }
        case CopyFileType::kCSR: {
            ss << "(CSR) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `CSV`

```
    switch (file_type_) {
        case CopyFileType::kCSV: {
            ss << "(CSV) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalImport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `CopyFileType`

```
    switch (file_type_) {
        case CopyFileType::kCSV: {
            ss << "(CSV) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `case`

```
    switch (file_type_) {
        case CopyFileType::kCSV: {
            ss << "(CSV) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `column_binding`

```
import :logical_import;
import :column_binding;
import :logical_import;
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `const`

```

std::vector<ColumnBinding> LogicalImport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalImport::GetOutputTypes() const {
    return std::make_shared<std::vector<std::shared_p...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `data_type`

```
import statement_common;
import data_type;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `db_name_`

```

    ss << "to " << *table_info_->db_name_ << '.' << *table_info_->table_name_;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## F

### `FVECS`

```
        }
        case CopyFileType::kFVECS: {
            ss << "(FVECS) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `file_path_`

```
    ss << std::string(space, ' ') << "-> "
       << "Import from: " << file_path_;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `file_type_`

```

    switch (file_type_) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `from`

```
    ss << std::string(space, ' ') << "-> "
       << "Import from: " << file_path_;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalImport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalImport::GetOutputNames() const { return std::make_shared<std::vector<std::string>>(); }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalImport::GetOutputTypes() const {
    return std::make_shared<std::vector<std::shared_p...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## I

### `Import`

```

std::vector<ColumnBinding> LogicalImport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `Invalid`

```
        }
        case CopyFileType::kInvalid: {
            ss << "(Invalid) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `i64`

```

std::string LogicalImport::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `import`

```

module infinity_core:logical_import.impl;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_import.impl;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_import.impl;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import statement_common;
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## J

### `JSON`

```
        }
        case CopyFileType::kJSON: {
            ss << "(JSON) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `JSONL`

```
        }
        case CopyFileType::kJSONL: {
            ss << "(JSONL) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `LogicalImport`

```

std::vector<ColumnBinding> LogicalImport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `logical_import`

```

module infinity_core:logical_import.impl;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## M

### `make_shared`

```

std::shared_ptr<std::vector<std::string>> LogicalImport::GetOutputNames() const { return std::make_shared<std::vector<std::string>>(); }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_import.impl;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## P

### `PARQUET`

```
        }
        case CopyFileType::kPARQUET: {
            ss << "(PARQUET) ";
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `return`

```

std::vector<ColumnBinding> LogicalImport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::vector<std::string>> LogicalImport::GetOutputNames() const { return std::make_shared<std::vector<std::string>>(); }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `size`

```

    space += arrow_str.size();

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `statement_common`

```
import internal_types;
import statement_common;
import data_type;
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> LogicalImport::GetOutputNames() const { return std::make_shared<std::vector<std::string>>(); }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `stringstream`

```
std::string LogicalImport::ToString(i64 &space) const {
    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `switch`

```

    switch (file_type_) {
        case CopyFileType::kCSV: {
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## T

### `ToString`

```

std::string LogicalImport::ToString(i64 &space) const {
    std::stringstream ss;
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `table_info_`

```

    ss << "to " << *table_info_->db_name_ << '.' << *table_info_->table_name_;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `table_name_`

```

    ss << "to " << *table_info_->db_name_ << '.' << *table_info_->table_name_;

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `vector`

```

std::vector<ColumnBinding> LogicalImport::GetColumnBindings() const { return {}; }

```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_import_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
