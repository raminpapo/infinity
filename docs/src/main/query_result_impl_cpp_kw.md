# Keywords Index: query_result_impl.cpp

**Source:** `src/main/query_result_impl.cpp`
**Total Keywords:** 103

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `all`

```

    // Iterate all blocks
    for (size_t idx = 0; idx < block_count; ++idx) {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `Block`

```

    // Get Block count
    size_t block_count = result_table_->DataBlockCount();
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `block`

```
import :logical_node_type;
import :data_block;
import :data_table;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `block_count`

```
    // Get Block count
    size_t block_count = result_table_->DataBlockCount();

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `blocks`

```

    // Iterate all blocks
    for (size_t idx = 0; idx < block_count; ++idx) {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `ColumnCount`

```

    size_t column_count = result_table_->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `case`

```
    switch (root_operator_type_) {
        case LogicalNodeType::kInsert: {
            return "INSERT 0 1";
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `column_count`

```

    size_t column_count = result_table_->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `const`

```

std::string QueryResult::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `count`

```

    size_t column_count = result_table_->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `current`

```
    for (size_t idx = 0; idx < block_count; ++idx) {
        // Get current block
        DataBlock *current_block = result_table_->GetDataBlockById(i...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `current_block`

```
        // Get current block
        DataBlock *current_block = result_table_->GetDataBlockById(idx).get();
        ss << current_block->ToString();
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## D

### `DELETE`

```
        case LogicalNodeType::kDelete: {
            return "DELETE 0 1";
        }
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `DataBlock`

```
    // Get Block count
    size_t block_count = result_table_->DataBlockCount();

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `DataBlockCount`

```
    // Get Block count
    size_t block_count = result_table_->DataBlockCount();

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `data_block`

```
import :logical_node_type;
import :data_block;
import :data_table;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `data_table`

```
import :data_block;
import :data_table;

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            ss << std::endl;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `end`

```
        default: {
            ss << std::endl;
        }
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `endl`

```
        default: {
            ss << std::endl;
        }
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## G

### `Get`

```
        }
        ss << result_table_->GetColumnNameById(idx) << end;
    }
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `GetColumnNameById`

```
        }
        ss << result_table_->GetColumnNameById(idx) << end;
    }
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `GetDataBlockById`

```
        // Get current block
        DataBlock *current_block = result_table_->GetDataBlockById(idx).get();
        ss << current_block->ToString();
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `get`

```
        // Get current block
        DataBlock *current_block = result_table_->GetDataBlockById(idx).get();
        ss << current_block->ToString();
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## I

### `INSERT`

```
        case LogicalNodeType::kInsert: {
            return "INSERT 0 1";
        }
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `Iterate`

```

    // Iterate all blocks
    for (size_t idx = 0; idx < block_count; ++idx) {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `idx`

```
    size_t column_count = result_table_->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
        std::string end;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `import`

```

import :query_result;
import :logical_node_type;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:query_result.impl;

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:query_result.impl;

```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `LogicalNodeType`

```
    switch (root_operator_type_) {
        case LogicalNodeType::kInsert: {
            return "INSERT 0 1";
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `logical_node_type`

```
import :query_result;
import :logical_node_type;
import :data_block;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `module`

```

module infinity_core:query_result.impl;

```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## Q

### `QueryResult`

```

std::string QueryResult::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `query_result`

```

module infinity_core:query_result.impl;

```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `result_table_`

```

    size_t column_count = result_table_->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `return`

```
        case LogicalNodeType::kInsert: {
            return "INSERT 0 1";
        }
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `root_operator_type_`

```

    switch (root_operator_type_) {
        case LogicalNodeType::kInsert: {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `size_t`

```

    size_t column_count = result_table_->ColumnCount();
    for (size_t idx = 0; idx < column_count; ++idx) {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `string`

```

std::string QueryResult::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `stringstream`

```
std::string QueryResult::ToString() const {
    std::stringstream ss;

```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `switch`

```

    switch (root_operator_type_) {
        case LogicalNodeType::kInsert: {
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## T

### `ToString`

```

std::string QueryResult::ToString() const {
    std::stringstream ss;
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## U

### `UPDATE`

```
        case LogicalNodeType::kUpdate: {
            return "UPDATE 0 1";
        }
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](query_result_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](query_result_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
