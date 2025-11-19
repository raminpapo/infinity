# Keywords Index: reference_expression_impl.cpp

**Source:** `src/expression/reference_expression_impl.cpp`
**Total Keywords:** 98

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `alias_`

```
std::string ReferenceExpression::ToString() const {
    if (alias_.empty()) {
        bool all_digits{true};
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `all_digits`

```
    if (alias_.empty()) {
        bool all_digits{true};
        size_t name_len = column_name_.size();
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `BaseExpression`

```

bool ReferenceExpression::Eq(const BaseExpression &other) const {
    if (other.type() != ExpressionType::kReference) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `bool`

```
    if (alias_.empty()) {
        bool all_digits{true};
        size_t name_len = column_name_.size();
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `break`

```
                all_digits = false;
                break;
            }
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `char`

```
        for (size_t idx = 0; idx < name_len; ++idx) {
            char a = column_name_[idx];
            if (!std::isdigit(a)) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `column_index_`

```
    h ^= std::hash<std::string>{}(column_name_);
    h ^= std::hash<size_t>{}(column_index_);
    return h;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `column_name_`

```
        bool all_digits{true};
        size_t name_len = column_name_.size();
        for (size_t idx = 0; idx < name_len; ++idx) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `const`

```

std::string ReferenceExpression::ToString() const {
    if (alias_.empty()) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## D

### `data_type_`

```
    const ReferenceExpression &other_ref = static_cast<const ReferenceExpression &>(other);
    return data_type_ == other_ref.data_type_ && table_nam...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
bool ReferenceExpression::Eq(const BaseExpression &other) const {
    if (other.type() != ExpressionType::kReference) {
        return false;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `else`

```
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
            return column_name_;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `empty`

```
std::string ReferenceExpression::ToString() const {
    if (alias_.empty()) {
        bool all_digits{true};
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## F

### `false`

```
            if (!std::isdigit(a)) {
                all_digits = false;
                break;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `fmt`

```
        if (all_digits) {
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `format`

```
        if (all_digits) {
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## H

### `Hash`

```

u64 ReferenceExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `hash`

```
    u64 h = 0;
    h ^= std::hash<std::string>{}(table_name_);
    h ^= std::hash<std::string>{}(column_name_);
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `idx`

```
        size_t name_len = column_name_.size();
        for (size_t idx = 0; idx < name_len; ++idx) {
            char a = column_name_[idx];
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `import`

```

import :reference_expression;

```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:reference_expression.impl;

```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:reference_expression.impl;

```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `isdigit`

```
            char a = column_name_[idx];
            if (!std::isdigit(a)) {
                all_digits = false;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## N

### `name_len`

```
        bool all_digits{true};
        size_t name_len = column_name_.size();
        for (size_t idx = 0; idx < name_len; ++idx) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `other`

```

bool ReferenceExpression::Eq(const BaseExpression &other) const {
    if (other.type() != ExpressionType::kReference) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `other_ref`

```

    const ReferenceExpression &other_ref = static_cast<const ReferenceExpression &>(other);
    return data_type_ == other_ref.data_type_ && table_na...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## R

### `ReferenceExpression`

```

std::string ReferenceExpression::ToString() const {
    if (alias_.empty()) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `reference_expression`

```

module infinity_core:reference_expression.impl;

```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `return`

```
        if (all_digits) {
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `size`

```
        bool all_digits{true};
        size_t name_len = column_name_.size();
        for (size_t idx = 0; idx < name_len; ++idx) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `size_t`

```
        bool all_digits{true};
        size_t name_len = column_name_.size();
        for (size_t idx = 0; idx < name_len; ++idx) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `static_cast`

```

    const ReferenceExpression &other_ref = static_cast<const ReferenceExpression &>(other);
    return data_type_ == other_ref.data_type_ && table_na...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `string`

```

std::string ReferenceExpression::ToString() const {
    if (alias_.empty()) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string ReferenceExpression::ToString() const {
    if (alias_.empty()) {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `table_name_`

```
        if (all_digits) {
            return fmt::format("{}.{}", table_name_, column_name_);
        } else {
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `true`

```
    if (alias_.empty()) {
        bool all_digits{true};
        size_t name_len = column_name_.size();
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `type`

```
bool ReferenceExpression::Eq(const BaseExpression &other) const {
    if (other.type() != ExpressionType::kReference) {
        return false;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `u64`

```

u64 ReferenceExpression::Hash() const {
    u64 h = 0;
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](reference_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
