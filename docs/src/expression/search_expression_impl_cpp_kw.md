# Keywords Index: search_expression_impl.cpp

**Source:** `src/expression/search_expression_impl.cpp`
**Total Keywords:** 94

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `alias_`

```
std::string SearchExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `auto`

```
    int cnt = 0;
    for (auto &match_expr : match_exprs_) {
        if (cnt != 0)
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `BaseExpression`

```

SearchExpression::SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs,
                                   std::vector<std::sha...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `cnt`

```
    oss << "SEARCH(";
    int cnt = 0;
    for (auto &match_expr : match_exprs_) {
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `const`

```

std::string SearchExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## E

### `ExpressionType`

```
                                   std::vector<std::shared_ptr<FusionExpression>> &fusion_exprs)
    : BaseExpression(ExpressionType::kSearch, std::ve...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `empty`

```
std::string SearchExpression::ToString() const {
    if (!alias_.empty()) {
        return alias_;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `expression_type`

```

import :expression_type;
import :scalar_function;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## F

### `FusionExpression`

```
SearchExpression::SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs,
                                   std::vector<std::shar...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `fusion_expr_`

```
    }
    for (auto &fusion_expr_ : fusion_exprs_) {
        if (cnt != 0)
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `fusion_expression`

```
import :match_tensor_expression;
import :fusion_expression;

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `fusion_exprs`

```
SearchExpression::SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs,
                                   std::vector<std::shar...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `fusion_exprs_`

```
    : BaseExpression(ExpressionType::kSearch, std::vector<std::shared_ptr<BaseExpression>>()), match_exprs_(match_exprs),
      fusion_exprs_(fusion_e...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `import`

```

import :search_expression;

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:search_expression.impl;

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:search_expression.impl;

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `int`

```
    oss << "SEARCH(";
    int cnt = 0;
    for (auto &match_expr : match_exprs_) {
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `knn_expression`

```
import :match_expression;
import :knn_expression;
import :match_tensor_expression;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## M

### `match_expr`

```
import :scalar_function;
import :match_expression;
import :knn_expression;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `match_expression`

```
import :scalar_function;
import :match_expression;
import :knn_expression;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `match_exprs`

```

SearchExpression::SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs,
                                   std::vector<std::sha...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `match_exprs_`

```
                                   std::vector<std::shared_ptr<FusionExpression>> &fusion_exprs)
    : BaseExpression(ExpressionType::kSearch, std::ve...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `match_tensor_expression`

```
import :knn_expression;
import :match_tensor_expression;
import :fusion_expression;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `oss`

```

    std::ostringstream oss;
    oss << "SEARCH(";
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `ostringstream`

```

    std::ostringstream oss;
    oss << "SEARCH(";
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `return`

```
    if (!alias_.empty()) {
        return alias_;
    }
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## S

### `SEARCH`

```
    std::ostringstream oss;
    oss << "SEARCH(";
    int cnt = 0;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `SearchExpression`

```

SearchExpression::SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs,
                                   std::vector<std::sha...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `scalar_function`

```
import :expression_type;
import :scalar_function;
import :match_expression;
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `search_expression`

```

module infinity_core:search_expression.impl;

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `shared_ptr`

```

SearchExpression::SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs,
                                   std::vector<std::sha...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `string`

```

std::string SearchExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## T

### `ToString`

```

std::string SearchExpression::ToString() const {
    if (!alias_.empty()) {
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `vector`

```

SearchExpression::SearchExpression(std::vector<std::shared_ptr<BaseExpression>> &match_exprs,
                                   std::vector<std::sha...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_expression_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
