# Keywords Index: fragment_builder_impl.cpp

**Source:** `src/executor/fragment_builder_impl.cpp`
**Total Keywords:** 185

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `AddChild`

```
            if (explain_op->explain_type() == ExplainType::kPipeline or explain_op->explain_type() == ExplainType::kAnalyze) {
                current...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `AddNext`

```
        } else {
            PlanFragment::AddNext(result, plan_fragment.get());
            result = std::move(plan_fragment);
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `AddOperator`

```
        case ExplainType::kPhysical: {
            current_fragment_ptr->AddOperator(phys_op);
            break;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `aggregate`

```
            if (phys_op->left() == nullptr) {
                UnrecoverableError("No input node of aggregate operator");
            } else {
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `auto`

```
    std::shared_ptr<PlanFragment> result = nullptr;
    for (auto *phys_op : phys_ops) {
        auto plan_fragment = std::make_unique<PlanFragment>(G...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Build`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `BuildExplain`

```

void FragmentBuilder::BuildExplain(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr) {

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `BuildFragment`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `BuildFragments`

```
        plan_fragment->SetSinkNode(query_context_ptr_, SinkType::kResult, phys_op->GetOutputNames(), phys_op->GetOutputTypes());
        BuildFragment...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Builder`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `break`

```
            current_fragment_ptr->AddOperator(phys_op);
            break;
        }
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `build`

```

module infinity_core:fragment_builder.impl;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `CreateQueryProfiler`

```
            query_context_ptr_->set_explain_analyze();
            query_context_ptr_->CreateQueryProfiler();
        }
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `call`

```
                current_fragment_ptr->AddOperator(phys_op);
                // call next Fusion operator
                BuildFragments(phys_op->left(...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `case`

```

        case ExplainType::kAst:
        case ExplainType::kUnOpt:
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `child`

```
            std::vector<PhysicalOperator *> phys_ops{phys_op->left()};
            auto explain_child_fragment = this->BuildFragment(phys_ops);

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `child_op`

```
                PhysicalFusion *phys_fusion = static_cast<PhysicalFusion *>(phys_op);
                for (auto &child_op : phys_fusion->other_childre...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `const`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `context`

```
import :explain_fragment;
import :fragment_context;
import :logger;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `current_fragment_ptr`

```

void FragmentBuilder::BuildExplain(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr) {

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## D

### `DELETE`

```
            if (phys_op->left() != nullptr) {
                // INSERT SELECT case: build child operators in the same fragment (like UPDATE/DELETE)
 ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            UnrecoverableError(fmt::format("Invalid operator type: {} in Fragment Builder", phys_op->GetName()));
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## E

### `Explain`

```

void FragmentBuilder::BuildExplain(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr) {

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `ExplainFragment`

```
            // Generate explain context of the child fragment
            ExplainFragment::Explain(explain_child_fragment.get(), texts_ptr);

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `ExplainType`

```

        case ExplainType::kAst:
        case ExplainType::kUnOpt:
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `else`

```
            result = std::move(plan_fragment);
        } else {
            PlanFragment::AddNext(result, plan_fragment.get());
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `explain`

```
import :physical_source;
import :physical_explain;
import :physical_knn_scan;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `explain_child_fragment`

```
            std::vector<PhysicalOperator *> phys_ops{phys_op->left()};
            auto explain_child_fragment = this->BuildFragment(phys_ops);

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `explain_fragment`

```
import :infinity_exception;
import :explain_fragment;
import :fragment_context;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `explain_op`

```

    PhysicalExplain *explain_op = (PhysicalExplain *)phys_op;
    switch (explain_op->explain_type()) {
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `explain_statement`

```

import explain_statement;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `explain_type`

```
    PhysicalExplain *explain_op = (PhysicalExplain *)phys_op;
    switch (explain_op->explain_type()) {

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## F

### `Fragment`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `FragmentBuilder`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `FragmentType`

```
        case PhysicalOperatorType::kExplain: {
            current_fragment_ptr->SetFragmentType(FragmentType::kSerialMaterialize);
            BuildE...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Fusion`

```
        }
        case PhysicalOperatorType::kFusion: {
            if (phys_op->left() == nullptr) {
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `fallthrough`

```
            }
            [[fallthrough]];
        }
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `fmt`

```
            if (phys_op->left() != nullptr or phys_op->right() != nullptr) {
                UnrecoverableError(fmt::format("{} shouldn't have child."...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `format`

```
            if (phys_op->left() != nullptr or phys_op->right() != nullptr) {
                UnrecoverableError(fmt::format("{} shouldn't have child."...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `fragment`

```

module infinity_core:fragment_builder.impl;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `fragment_builder`

```

module infinity_core:fragment_builder.impl;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `fragment_context`

```
import :explain_fragment;
import :fragment_context;
import :logger;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `fusion`

```
import :physical_knn_scan;
import :physical_fusion;
import :status;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## G

### `Generate`

```

            // Generate explain context of the child fragment
            ExplainFragment::Explain(explain_child_fragment.get(), texts_ptr);
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `GetFragmentId`

```
    for (auto *phys_op : phys_ops) {
        auto plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
        plan_fragment->SetSinkNode(...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `GetName`

```
            if (phys_op->left() != nullptr or phys_op->right() != nullptr) {
                UnrecoverableError(fmt::format("{} shouldn't have child."...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `GetOutputNames`

```
        auto plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
        plan_fragment->SetSinkNode(query_context_ptr_, SinkType::kResult...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `GetOutputTypes`

```
        auto plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
        plan_fragment->SetSinkNode(query_context_ptr_, SinkType::kResult...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `GetSourceNode`

```
        BuildFragments(phys_op, plan_fragment.get());
        if (plan_fragment->GetSourceNode() == nullptr) {
            plan_fragment->SetSourceNod...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `get`

```
        plan_fragment->SetSinkNode(query_context_ptr_, SinkType::kResult, phys_op->GetOutputNames(), phys_op->GetOutputTypes());
        BuildFragment...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## H

### `have`

```
            if (phys_op->left() != nullptr or phys_op->right() != nullptr) {
                UnrecoverableError(fmt::format("{} shouldn't have child."...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## I

### `INSERT`

```
            if (phys_op->left() != nullptr) {
                // INSERT SELECT case: build child operators in the same fragment (like UPDATE/DELETE)
 ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Invalid`

```
        }
        case ExplainType::kInvalid: {
            UnrecoverableError("Invalid explain type");
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `import`

```

import :fragment_builder;
import :plan_fragment;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:fragment_builder.impl;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:fragment_builder.impl;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :explain_fragment;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `input`

```
            if (phys_op->left() == nullptr) {
                UnrecoverableError("No input node of aggregate operator");
            } else {
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `left`

```
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std::vector<std::shared_ptr<std::string>>>();
    ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `like`

```
            if (phys_op->left() != nullptr) {
                // INSERT SELECT case: build child operators in the same fragment (like UPDATE/DELETE)
 ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `logger`

```
import :fragment_context;
import :logger;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## M

### `make_shared`

```
            // Build explain pipeline fragment
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `make_unique`

```
    for (auto *phys_op : phys_ops) {
        auto plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
        plan_fragment->SetSinkNode(...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `module`

```

module infinity_core:fragment_builder.impl;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `move`

```
        if (result.get() == nullptr) {
            result = std::move(plan_fragment);
        } else {
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## N

### `Not`

```
        case PhysicalOperatorType::kCrossProduct: {
            UnrecoverableError(fmt::format("Not support {}.", phys_op->GetName()));
        }
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `needed`

```
            } else {
                // INSERT VALUES case: no child needed
                current_fragment_ptr->SetSourceNode(query_context_ptr_, So...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `next`

```
                current_fragment_ptr->AddOperator(phys_op);
                // call next Fusion operator
                BuildFragments(phys_op->left(...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `next_plan_fragment`

```

            auto next_plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
            next_plan_fragment->SetSinkNode(query_context_ptr_...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `node`

```
            if (phys_op->left() == nullptr) {
                UnrecoverableError("No input node of aggregate operator");
            } else {
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `nullptr`

```
std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> resu...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `only`

```
            if (phys_op->left() == nullptr) {
                // Project will be only operator
                current_fragment_ptr->SetFragmentType(F...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `operator`

```
import :plan_fragment;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :physical_sink;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `operators`

```
            if (phys_op->left() != nullptr) {
                // INSERT SELECT case: build child operators in the same fragment (like UPDATE/DELETE)
 ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `other_children_`

```
                PhysicalFusion *phys_fusion = static_cast<PhysicalFusion *>(phys_op);
                for (auto &child_op : phys_fusion->other_childre...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## P

### `PhysicalExplain`

```

    PhysicalExplain *explain_op = (PhysicalExplain *)phys_op;
    switch (explain_op->explain_type()) {
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `PhysicalFusion`

```
            if (phys_op->operator_type() == PhysicalOperatorType::kFusion) {
                PhysicalFusion *phys_fusion = static_cast<PhysicalFusion ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `PhysicalOperator`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `PhysicalOperatorType`

```
    switch (phys_op->operator_type()) {
        case PhysicalOperatorType::kInvalid: {
            UnrecoverableError("Invalid physical operator type"...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `PlanFragment`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Project`

```

        case PhysicalOperatorType::kProjection: {
            current_fragment_ptr->AddOperator(phys_op);
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `phys_fusion`

```
            if (phys_op->operator_type() == PhysicalOperatorType::kFusion) {
                PhysicalFusion *phys_fusion = static_cast<PhysicalFusion ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `phys_op`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `phys_ops`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `physical`

```
import :plan_fragment;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `physical_explain`

```
import :physical_source;
import :physical_explain;
import :physical_knn_scan;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `physical_fusion`

```
import :physical_knn_scan;
import :physical_fusion;
import :status;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `physical_knn_scan`

```
import :physical_explain;
import :physical_knn_scan;
import :physical_fusion;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `physical_operator`

```
import :plan_fragment;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :physical_sink;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `physical_sink`

```
import :physical_operator_type;
import :physical_sink;
import :physical_source;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `physical_source`

```
import :physical_sink;
import :physical_source;
import :physical_explain;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `pipeline`

```
        case ExplainType::kFragment: {
            // Build explain pipeline fragment
            std::shared_ptr<std::vector<std::shared_ptr<std::str...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `plan_fragment`

```
import :fragment_builder;
import :plan_fragment;
import :physical_operator;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## Q

### `query_context_ptr_`

```
        auto plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
        plan_fragment->SetSinkNode(query_context_ptr_, SinkType::kResult...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> resu...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## S

### `SELECT`

```
            if (phys_op->left() != nullptr) {
                // INSERT SELECT case: build child operators in the same fragment (like UPDATE/DELETE)
 ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Set`

```
        auto plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
        plan_fragment->SetSinkNode(query_context_ptr_, SinkType::kResult...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `SetExplainText`

```

            explain_op->SetExplainText(texts_ptr);

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `SetFragmentType`

```
        case PhysicalOperatorType::kExplain: {
            current_fragment_ptr->SetFragmentType(FragmentType::kSerialMaterialize);
            BuildE...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `SetSinkNode`

```
        auto plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
        plan_fragment->SetSinkNode(query_context_ptr_, SinkType::kResult...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `SetSourceNode`

```
        if (plan_fragment->GetSourceNode() == nullptr) {
            plan_fragment->SetSourceNode(query_context_ptr_, SourceType::kEmpty, phys_op->Get...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `SinkType`

```
        auto plan_fragment = std::make_unique<PlanFragment>(GetFragmentId());
        plan_fragment->SetSinkNode(query_context_ptr_, SinkType::kResult...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `SourceType`

```
        if (plan_fragment->GetSourceNode() == nullptr) {
            plan_fragment->SetSourceNode(query_context_ptr_, SourceType::kEmpty, phys_op->Get...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `same`

```
            if (phys_op->left() != nullptr) {
                // INSERT SELECT case: build child operators in the same fragment (like UPDATE/DELETE)
 ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `set_explain_analyze`

```
        case ExplainType::kPipeline: {
            query_context_ptr_->set_explain_analyze();
            query_context_ptr_->CreateQueryProfiler();
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `shared_ptr`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `shouldn`

```
            if (phys_op->left() != nullptr or phys_op->right() != nullptr) {
                UnrecoverableError(fmt::format("{} shouldn't have child."...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `static_cast`

```
            if (phys_op->operator_type() == PhysicalOperatorType::kFusion) {
                PhysicalFusion *phys_fusion = static_cast<PhysicalFusion ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `status`

```
import :physical_fusion;
import :status;
import :infinity_exception;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `string`

```
            // Build explain pipeline fragment
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `support`

```
        case PhysicalOperatorType::kCrossProduct: {
            UnrecoverableError(fmt::format("Not support {}.", phys_op->GetName()));
        }
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `switch`

```
    PhysicalExplain *explain_op = (PhysicalExplain *)phys_op;
    switch (explain_op->explain_type()) {

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## T

### `TaskletCount`

```
            }
            if (phys_op->TaskletCount() == 1) {
                current_fragment_ptr->SetFragmentType(FragmentType::kSerialMaterialize);
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `texts`

```
            // Build explain pipeline fragment
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `texts_ptr`

```
            // Build explain pipeline fragment
            std::shared_ptr<std::vector<std::shared_ptr<std::string>>> texts_ptr = std::make_shared<std...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;
import :physical_sink;
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## U

### `UPDATE`

```
            if (phys_op->left() != nullptr) {
                // INSERT SELECT case: build child operators in the same fragment (like UPDATE/DELETE)
 ...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case ExplainType::kInvalid: {
            UnrecoverableError("Invalid explain type");
        }
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## V

### `VALUES`

```
            } else {
                // INSERT VALUES case: no child needed
                current_fragment_ptr->SetSourceNode(query_context_ptr_, So...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `vector`

```

std::shared_ptr<PlanFragment> FragmentBuilder::BuildFragment(const std::vector<PhysicalOperator *> &phys_ops) {
    std::shared_ptr<PlanFragment> res...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `void`

```

void FragmentBuilder::BuildExplain(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr) {

```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `will`

```
            if (phys_op->left() == nullptr) {
                // Project will be only operator
                current_fragment_ptr->SetFragmentType(F...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
