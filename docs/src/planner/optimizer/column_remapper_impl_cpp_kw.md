# Keywords Index: column_remapper_impl.cpp

**Source:** `src/planner/optimizer/column_remapper_impl.cpp`
**Total Keywords:** 142

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `alias_`

```
                                                 expression->column_name(),
                                                 expression->alias_,
     ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `always`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `append`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `auto`

```
void BindingRemapper::VisitNode(LogicalNode &op) {
    auto load_func = [&]() {
        auto load_metas = op.load_metas();
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `BaseExpression`

```

std::shared_ptr<BaseExpression> BindingRemapper::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special = expression->s...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `BindingRemapper`

```

void BindingRemapper::VisitNode(LogicalNode &op) {
    auto load_func = [&]() {
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `base_expression`

```
import :logical_node_type;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `bind`

```
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always append to the end
                load_meta.index_ = bin...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `binding`

```
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always append to the end
                load_meta.index_ = bin...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `binding_`

```
                load_meta.index_ = bindings_.size();
                bindings_.push_back(load_meta.binding_);
            }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `binding_count`

```

    size_t binding_count = bindings_.size();
    for (size_t idx = 0; idx < binding_count; ++idx) {
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `bindings_`

```
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always append to the end
                load_meta.index_ = bin...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `break`

```
            VisitNodeExpression(op);
            break;
        }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `Can`

```
    }
    UnrecoverableError(fmt::format("Can't bind column expression: {} [{}.{}]",
                                   expression->table_name(),
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `ColumnExpression`

```

std::shared_ptr<BaseExpression> BindingRemapper::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special = expression->s...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `case`

```
    switch (op.operator_type()) {
        case LogicalNodeType::kInsert:
        case LogicalNodeType::kImport:
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `column`

```

module infinity_core:column_remapper.impl;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `column_cnt_`

```
        auto load_metas = op.load_metas();
        column_cnt_ = output_types_ ? output_types_->size() : 0;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `column_expression`

```
import :base_expression;
import :column_expression;
import :reference_expression;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `column_idx`

```
                                   expression->binding().table_idx,
                                   expression->binding().column_idx));
    return ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `column_name`

```
                                                 expression->table_name(),
                                                 expression->column_name(),...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `column_remapper`

```

module infinity_core:column_remapper.impl;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<BaseExpression> BindingRemapper::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special = expression->s...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## D

### `default`

```
import :special_function;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `default_values`

```
import :special_function;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `end`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `expression`

```
import :logical_node_type;
import :base_expression;
import :column_expression;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `fix`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `fmt`

```
            default: {
                LOG_ERROR(fmt::format("Unknown special function: {}", expression->Name()));
            }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `format`

```
            default: {
                LOG_ERROR(fmt::format("Unknown special function: {}", expression->Name()));
            }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `function`

```
import :reference_expression;
import :special_function;
import :default_values;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## G

### `GetColumnBindings`

```
            VisitNodeChildren(op);
            bindings_ = op.GetColumnBindings();
            output_types_ = op.GetOutputTypes();
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `GetOutputTypes`

```
            bindings_ = op.GetColumnBindings();
            output_types_ = op.GetOutputTypes();
            load_func();
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `get`

```

        if (load_metas.get() != nullptr) {
            column_cnt_ += load_metas->size();
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## H

### `has_value`

```
    auto special = expression->special();
    if (special.has_value()) {
        switch (special.value()) {
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `InputLoad`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `idx`

```
    size_t binding_count = bindings_.size();
    for (size_t idx = 0; idx < binding_count; ++idx) {
        if (expression->binding() == bindings_[idx...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `import`

```

import :column_remapper;
import :logical_node;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `index_`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_remapper.impl;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_remapper.impl;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `infinity_exception`

```
import :default_values;
import :infinity_exception;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `LOG_ERROR`

```
            default: {
                LOG_ERROR(fmt::format("Unknown special function: {}", expression->Name()));
            }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `LogicalNode`

```

void BindingRemapper::VisitNode(LogicalNode &op) {
    auto load_func = [&]() {
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `LogicalNodeType`

```
    switch (op.operator_type()) {
        case LogicalNodeType::kInsert:
        case LogicalNodeType::kImport:
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `load_func`

```
void BindingRemapper::VisitNode(LogicalNode &op) {
    auto load_func = [&]() {
        auto load_metas = op.load_metas();
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `load_meta`

```
    auto load_func = [&]() {
        auto load_metas = op.load_metas();
        column_cnt_ = output_types_ ? output_types_->size() : 0;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `load_metas`

```
    auto load_func = [&]() {
        auto load_metas = op.load_metas();
        column_cnt_ = output_types_ ? output_types_->size() : 0;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `logical_node`

```
import :column_remapper;
import :logical_node;
import :logical_node_type;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `logical_node_type`

```
import :logical_node;
import :logical_node_type;
import :base_expression;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## M

### `Make`

```
            case SpecialType::kRowID: {
                return ReferenceExpression::Make(expression->Type(),
                                         ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `module`

```

module infinity_core:column_remapper.impl;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## N

### `Name`

```
            default: {
                LOG_ERROR(fmt::format("Unknown special function: {}", expression->Name()));
            }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `now`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `nullptr`

```

        if (load_metas.get() != nullptr) {
            column_cnt_ += load_metas->size();
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `operator_type`

```

    switch (op.operator_type()) {
        case LogicalNodeType::kInsert:
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `output_types_`

```
        auto load_metas = op.load_metas();
        column_cnt_ = output_types_ ? output_types_->size() : 0;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## P

### `PhysicalOperator`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `push_back`

```
                load_meta.index_ = bindings_.size();
                bindings_.push_back(load_meta.binding_);
            }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## R

### `ReferenceExpression`

```
            case SpecialType::kRowID: {
                return ReferenceExpression::Make(expression->Type(),
                                         ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `reference_expression`

```
import :column_expression;
import :reference_expression;
import :special_function;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `return`

```
            // skip
            return;
        }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `SpecialType`

```
        switch (special.value()) {
            case SpecialType::kRowID: {
                return ReferenceExpression::Make(expression->Type(),
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<BaseExpression> BindingRemapper::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special = expression->s...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `size`

```
        auto load_metas = op.load_metas();
        column_cnt_ = output_types_ ? output_types_->size() : 0;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `size_t`

```
            column_cnt_ += load_metas->size();
            for (size_t i = 0; i < load_metas->size(); ++i) {
                auto &load_meta = (*load_...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `skip`

```
        case LogicalNodeType::kPrepare: {
            // skip
            return;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `special`

```
import :reference_expression;
import :special_function;
import :default_values;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `special_function`

```
import :reference_expression;
import :special_function;
import :default_values;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `std`

```

std::shared_ptr<BaseExpression> BindingRemapper::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special = expression->s...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `switch`

```

    switch (op.operator_type()) {
        case LogicalNodeType::kInsert:
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## T

### `Type`

```
    switch (op.operator_type()) {
        case LogicalNodeType::kInsert:
        case LogicalNodeType::kImport:
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `table_idx`

```
                                   expression->table_name(),
                                   expression->binding().table_idx,
                     ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `table_name`

```
                return ReferenceExpression::Make(expression->Type(),
                                                 expression->table_name(),
      ...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## U

### `Unknown`

```
            default: {
                LOG_ERROR(fmt::format("Unknown special function: {}", expression->Name()));
            }
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `UnrecoverableError`

```
    }
    UnrecoverableError(fmt::format("Can't bind column expression: {} [{}.{}]",
                                   expression->table_name(),
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `used`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `VisitNode`

```

void BindingRemapper::VisitNode(LogicalNode &op) {
    auto load_func = [&]() {
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `VisitNodeChildren`

```
        case LogicalNodeType::kKnnScan: {
            VisitNodeChildren(op);
            bindings_ = op.GetColumnBindings();
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `VisitNodeExpression`

```
            load_func();
            VisitNodeExpression(op);
            break;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `VisitReplace`

```

std::shared_ptr<BaseExpression> BindingRemapper::VisitReplace(const std::shared_ptr<ColumnExpression> &expression) {
    auto special = expression->s...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `value`

```
import :special_function;
import :default_values;
import :infinity_exception;
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `void`

```

void BindingRemapper::VisitNode(LogicalNode &op) {
    auto load_func = [&]() {
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `will`

```
                auto &load_meta = (*load_metas)[i];
                // fix index_ value (will be used in PhysicalOperator::InputLoad), now always appe...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_remapper_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
