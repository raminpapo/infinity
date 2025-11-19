# Keywords Index: index_filter_expression_info_tree.cppm

**Source:** `src/planner/optimizer/index_scan/index_filter_expression_info_tree.cppm`
**Total Keywords:** 134

---


## A

### `AND`

```
export constexpr std::array CompareFunctionNames{"<", ">", "<=", ">=", "="};
export constexpr std::array LogicalFunctionNames{"AND", "OR"};

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `ANY`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `All`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `Apache`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `agreed`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `allow`

```
    }
    // TODO: allow more valid cast
    if (valid_cast) {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `and`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `apache`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `applicable`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `argument`

```
    // check cast
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expres...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `arguments`

```
    // check cast
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expres...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `array`

```

export constexpr std::array CompareFunctionNames{"<", ">", "<=", ">=", "="};
export constexpr std::array LogicalFunctionNames{"AND", "OR"};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## B

### `BASIS`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `BaseExpression`

```
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
    std::vector<ExpressionInfoTree> children{};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `BigIntT`

```
    // support:
    // case 1. cast "smaller ints" to BigIntT
    // case 2. cast "ints" or "floats" to DoubleT
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `BuildTree`

```
    // fill tree
    tree.children.push_back(src_info->BuildTree(cast_expression->arguments()[0], depth + 1));
    // check unwind compatibility
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `base_expression`

```

import :base_expression;
import :infinity_exception;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `bool`

```
    // case 2. cast "ints" or "floats" to DoubleT
    bool valid_cast = false;
    switch (cast_expression->Type().type()) {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `break`

```
                    valid_cast = true;
                    break;
                }
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## C

### `CONDITIONS`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `CommonCheckCast`

```
export template <typename T>
void CommonCheckCast(const T *src_info, ExpressionInfoTree<T> &tree, const std::shared_ptr<BaseExpression> &cast_expressi...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `CompareFunctionNames`

```

export constexpr std::array CompareFunctionNames{"<", ">", "<=", ">=", "="};
export constexpr std::array LogicalFunctionNames{"AND", "OR"};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `Copyright`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `case`

```
    // support:
    // case 1. cast "smaller ints" to BigIntT
    // case 2. cast "ints" or "floats" to DoubleT
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `cast`

```
export template <typename T>
void CommonCheckCast(const T *src_info, ExpressionInfoTree<T> &tree, const std::shared_ptr<BaseExpression> &cast_expressi...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `cast_expression`

```
export template <typename T>
void CommonCheckCast(const T *src_info, ExpressionInfoTree<T> &tree, const std::shared_ptr<BaseExpression> &cast_expressi...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `check`

```
void CommonCheckCast(const T *src_info, ExpressionInfoTree<T> &tree, const std::shared_ptr<BaseExpression> &cast_expression, const u32 depth) {
    //...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `children`

```
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
    std::vector<ExpressionInfoTree> children{};
    typename T::Enum info = T::Enum::kUn...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `compatibility`

```
    tree.children.push_back(src_info->BuildTree(cast_expression->arguments()[0], depth + 1));
    // check unwind compatibility
    // support:
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `compliance`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `const`

```
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
    std::vector<ExpressionInfoTree> children{};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `constexpr`

```

export constexpr std::array CompareFunctionNames{"<", ">", "<=", ">=", "="};
export constexpr std::array LogicalFunctionNames{"AND", "OR"};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `copy`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## D

### `DoubleT`

```
    // case 1. cast "smaller ints" to BigIntT
    // case 2. cast "ints" or "floats" to DoubleT
    bool valid_cast = false;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `default`

```
                }
                default: {
                    break;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `depth`

```
export template <typename T>
void CommonCheckCast(const T *src_info, ExpressionInfoTree<T> &tree, const std::shared_ptr<BaseExpression> &cast_expressi...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `distributed`

```
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITH...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## E

### `Enum`

```
    std::vector<ExpressionInfoTree> children{};
    typename T::Enum info = T::Enum::kUnknownExpr;
};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `Expression`

```
export template <typename T>
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `ExpressionInfoTree`

```
export template <typename T>
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `either`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `else`

```
        tree.info = tree.children[0].info;
    } else {
        tree.info = T::Enum::kUnknownExpr;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `except`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `export`

```

export module infinity_core:index_filter_expression_info_tree;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `express`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `expression`

```

export module infinity_core:index_filter_expression_info_tree;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## F

### `false`

```
    // case 2. cast "ints" or "floats" to DoubleT
    bool valid_cast = false;
    switch (cast_expression->Type().type()) {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `file`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `fill`

```
    }
    // fill tree
    tree.children.push_back(src_info->BuildTree(cast_expression->arguments()[0], depth + 1));
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `floats`

```
    // case 1. cast "smaller ints" to BigIntT
    // case 2. cast "ints" or "floats" to DoubleT
    bool valid_cast = false;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `fmt`

```
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expression type: the cas...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `for`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `format`

```
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expression type: the cas...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## G

### `governing`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## H

### `has`

```
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expression type: the cas...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `https`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## I

### `Inc`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `InfiniFlow`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `implied`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `import`

```

import :base_expression;
import :infinity_exception;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `index_filter_expression_info_tree`

```

export module infinity_core:index_filter_expression_info_tree;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `infinity`

```

export module infinity_core:index_filter_expression_info_tree;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:index_filter_expression_info_tree;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `infinity_exception`

```
import :base_expression;
import :infinity_exception;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `info`

```

export module infinity_core:index_filter_expression_info_tree;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `ints`

```
    // support:
    // case 1. cast "smaller ints" to BigIntT
    // case 2. cast "ints" or "floats" to DoubleT
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## K

### `KIND`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## L

### `LICENSE`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `License`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `Licensed`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `LogicalFunctionNames`

```
export constexpr std::array CompareFunctionNames{"<", ">", "<=", ">=", "="};
export constexpr std::array LogicalFunctionNames{"AND", "OR"};

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `LogicalType`

```
    switch (cast_expression->Type().type()) {
        case LogicalType::kBigInt: {
            switch (cast_expression->arguments()[0]->Type().type())...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `language`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `law`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `licenses`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `limitations`

```
//  See the License for the specific language governing permissions and
//  limitations under the License.

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `logical_type`

```

import logical_type;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## M

### `may`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `module`

```

export module infinity_core:index_filter_expression_info_tree;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `more`

```
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expression type: the cas...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## N

### `Name`

```
                                       depth,
                                       cast_expression->Name()));
    }
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `not`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `nullptr`

```
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
    std::vector<ExpressionInfoTree> children{};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## O

### `obtain`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `org`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## P

### `permissions`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `push_back`

```
    // fill tree
    tree.children.push_back(src_info->BuildTree(cast_expression->arguments()[0], depth + 1));
    // check unwind compatibility
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## R

### `required`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `reserved`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `rights`

```
//  Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## S

### `See`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `shared_ptr`

```
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
    std::vector<ExpressionInfoTree> children{};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `size`

```
    // check cast
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expres...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `smaller`

```
    // support:
    // case 1. cast "smaller ints" to BigIntT
    // case 2. cast "ints" or "floats" to DoubleT
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `software`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `specific`

```
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
//  See the License for the specific language governing permissions and
/...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `src_info`

```
export template <typename T>
void CommonCheckCast(const T *src_info, ExpressionInfoTree<T> &tree, const std::shared_ptr<BaseExpression> &cast_expressi...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `src_ptr`

```
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
    std::vector<ExpressionInfoTree> children{};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `std`

```
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
    std::vector<ExpressionInfoTree> children{};
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `struct`

```
export template <typename T>
struct ExpressionInfoTree {
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `support`

```
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expression type: the cas...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `switch`

```
    bool valid_cast = false;
    switch (cast_expression->Type().type()) {
        case LogicalType::kBigInt: {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## T

### `T`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `TODO`

```
    }
    // TODO: allow more valid cast
    if (valid_cast) {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `Type`

```
    bool valid_cast = false;
    switch (cast_expression->Type().type()) {
        case LogicalType::kBigInt: {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `template`

```

export template <typename T>
struct ExpressionInfoTree {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `than`

```
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expression type: the cas...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `the`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `this`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `tree`

```

export module infinity_core:index_filter_expression_info_tree;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `true`

```
                case LogicalType::kInteger: {
                    valid_cast = true;
                    break;
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `type`

```

import logical_type;

```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `typename`

```

export template <typename T>
struct ExpressionInfoTree {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## U

### `Unless`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `UnrecoverableError`

```
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expression type: the cas...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `Unsupported`

```
    if (cast_expression->arguments().size() != 1) {
        UnrecoverableError(fmt::format("Expression depth: {}. Unsupported expression type: the cas...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `u32`

```
export template <typename T>
void CommonCheckCast(const T *src_info, ExpressionInfoTree<T> &tree, const std::shared_ptr<BaseExpression> &cast_expressi...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `under`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `unwind`

```
    tree.children.push_back(src_info->BuildTree(cast_expression->arguments()[0], depth + 1));
    // check unwind compatibility
    // support:
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `use`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## V

### `Version`

```
//
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `valid`

```
    // case 2. cast "ints" or "floats" to DoubleT
    bool valid_cast = false;
    switch (cast_expression->Type().type()) {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `valid_cast`

```
    // case 2. cast "ints" or "floats" to DoubleT
    bool valid_cast = false;
    switch (cast_expression->Type().type()) {
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `vector`

```
    const std::shared_ptr<BaseExpression> *src_ptr = nullptr;
    std::vector<ExpressionInfoTree> children{};
    typename T::Enum info = T::Enum::kUn...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `void`

```
export template <typename T>
void CommonCheckCast(const T *src_info, ExpressionInfoTree<T> &tree, const std::shared_ptr<BaseExpression> &cast_expressi...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## W

### `WARRANTIES`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `WITHOUT`

```
//  distributed under the License is distributed on an "AS IS" BASIS,
//  WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// ...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `with`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `writing`

```
//
//  Unless required by applicable law or agreed to in writing, software
//  distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `www`

```
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


## Y

### `You`

```
//  you may not use this file except in compliance with the License.
//  You may obtain a copy of the License at
//
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)

### `you`

```
//  Licensed under the Apache License, Version 2.0 (the "License");
//  you may not use this file except in compliance with the License.
//  You may o...
```

[↑ Back to docs](index_filter_expression_info_tree_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
