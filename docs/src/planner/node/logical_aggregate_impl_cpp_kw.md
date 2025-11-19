# Keywords Index: logical_aggregate_impl.cpp

**Source:** `src/planner/node/logical_aggregate_impl.cpp`
**Total Keywords:** 104

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `Aggregate`

```

std::vector<ColumnBinding> LogicalAggregate::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `aggregate_index_`

```
    for (size_t i = 0; i < aggregates_count; ++i) {
        result.emplace_back(aggregate_index_, i);
    }
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `aggregates_`

```
    size_t groups_count = groups_.size();
    size_t aggregates_count = aggregates_.size();
    result.reserve(groups_count + aggregates_count);
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `aggregates_count`

```
    size_t groups_count = groups_.size();
    size_t aggregates_count = aggregates_.size();
    result.reserve(groups_count + aggregates_count);
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `arrow_str`

```
    std::stringstream ss;
    std::string arrow_str;
    if (space > 3) {
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `back`

```
    for (size_t i = 0; i < groups_count; ++i) {
        result.emplace_back(groupby_index_, i);
    }
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `base_expression`

```
import :column_binding;
import :base_expression;

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `ColumnBinding`

```

std::vector<ColumnBinding> LogicalAggregate::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `column_binding`

```
import :logical_aggregate;
import :column_binding;
import :base_expression;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `const`

```

std::vector<ColumnBinding> LogicalAggregate::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## D

### `DataType`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalAggregate::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<Da...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `data_type`

```
import internal_types;
import data_type;

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `else`

```
            ss << "Group by: ";
        } else {
            ss << ", Group by: ";
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `emplace_back`

```
    for (size_t i = 0; i < groups_count; ++i) {
        result.emplace_back(groupby_index_, i);
    }
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `empty`

```

    if (!aggregates_.empty()) {
        ss << "Aggregate on: ";
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `expression_count`

```
        ss << "Aggregate on: ";
        size_t expression_count = aggregates_.size();
        for (size_t i = 0; i < expression_count - 1; ++i) {
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```

std::vector<ColumnBinding> LogicalAggregate::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `GetOutputNames`

```

std::shared_ptr<std::vector<std::string>> LogicalAggregate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `GetOutputTypes`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalAggregate::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<Da...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `Group`

```
        if (aggregates_.empty()) {
            ss << "Group by: ";
        } else {
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `groupby_index_`

```
    for (size_t i = 0; i < groups_count; ++i) {
        result.emplace_back(groupby_index_, i);
    }
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `groups_`

```
    std::vector<ColumnBinding> result;
    size_t groups_count = groups_.size();
    size_t aggregates_count = aggregates_.size();
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `groups_count`

```
    std::vector<ColumnBinding> result;
    size_t groups_count = groups_.size();
    size_t aggregates_count = aggregates_.size();
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `i64`

```

std::string LogicalAggregate::ToString(i64 &space) const {

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `import`

```

import :logical_aggregate;
import :column_binding;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logical_aggregate.impl;

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logical_aggregate.impl;

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `LogicalAggregate`

```

std::vector<ColumnBinding> LogicalAggregate::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `logical_aggregate`

```

module infinity_core:logical_aggregate.impl;

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> LogicalAggregate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make_...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `module`

```

module infinity_core:logical_aggregate.impl;

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## N

### `Name`

```

std::shared_ptr<std::vector<std::string>> LogicalAggregate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `result`

```
std::vector<ColumnBinding> LogicalAggregate::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
    size_t groups_count = groups_.size...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<std::vector<std::string>> LogicalAggregate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `size`

```
    std::vector<ColumnBinding> result;
    size_t groups_count = groups_.size();
    size_t aggregates_count = aggregates_.size();
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `size_t`

```
    std::vector<ColumnBinding> result;
    size_t groups_count = groups_.size();
    size_t aggregates_count = aggregates_.size();
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `string`

```

std::shared_ptr<std::vector<std::string>> LogicalAggregate::GetOutputNames() const {
    std::shared_ptr<std::vector<std::string>> result = std::make...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `stringstream`

```

    std::stringstream ss;
    std::string arrow_str;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## T

### `ToString`

```

std::string LogicalAggregate::ToString(i64 &space) const {

```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `Type`

```

std::shared_ptr<std::vector<std::shared_ptr<DataType>>> LogicalAggregate::GetOutputTypes() const {
    std::shared_ptr<std::vector<std::shared_ptr<Da...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `vector`

```

std::vector<ColumnBinding> LogicalAggregate::GetColumnBindings() const {
    std::vector<ColumnBinding> result;
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logical_aggregate_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
