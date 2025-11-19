# Keywords Index: plan_fragment_impl.cpp

**Source:** `src/executor/fragment/plan_fragment_impl.cpp`
**Total Keywords:** 129

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `AddChild`

```
    for (auto &leaf : next_leaves) {
        leaf->AddChild(root);
    }
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `AddNext`

```

void PlanFragment::AddNext(std::shared_ptr<PlanFragment> root, PlanFragment *next) {
    std::vector<PlanFragment *> next_leaves;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `all_fragment_n`

```
size_t PlanFragment::GetStartFragments(std::vector<PlanFragment *> &leaf_fragments) {
    size_t all_fragment_n = 0;
    std::unordered_set<PlanFragme...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `auto`

```
std::shared_ptr<std::vector<std::string>> PlanFragment::ToString() {
    auto result = std::make_shared<std::vector<std::string>>();
    if (source_.g...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `Children`

```
        }
        for (auto &child : fragment->Children()) {
            TraversePlanFragmentGraph(child.get());
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `child`

```
        }
        for (auto &child : fragment->Children()) {
            TraversePlanFragmentGraph(child.get());
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `const`

```
                                 SourceType source_type,
                                 const std::shared_ptr<std::vector<std::string>> &names,
    ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `context_`

```

std::shared_ptr<DataTable> PlanFragment::GetResult() { return context_->GetResult(); }

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## D

### `DataTable`

```

std::shared_ptr<DataTable> PlanFragment::GetResult() { return context_->GetResult(); }

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `DataType`

```
                                 const std::shared_ptr<std::vector<std::string>> &names,
                                 const std::shared_ptr<std::v...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `data_table`

```
import :physical_sink;
import :data_table;
import :query_context;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `data_type`

```

import data_type;

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `emplace_back`

```
        if (!fragment->HasChild()) {
            leaf_fragments.emplace_back(fragment);
            return;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `end`

```
    std::function<void(PlanFragment *)> TraversePlanFragmentGraph = [&](PlanFragment *fragment) {
        if (visited.find(fragment) != visited.end())...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `find`

```
    std::function<void(PlanFragment *)> TraversePlanFragmentGraph = [&](PlanFragment *fragment) {
        if (visited.find(fragment) != visited.end())...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `fragment`

```

module infinity_core:plan_fragment.impl;

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `function`

```
    std::unordered_set<PlanFragment *> visited;
    std::function<void(PlanFragment *)> TraversePlanFragmentGraph = [&](PlanFragment *fragment) {
    ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## G

### `GetContext`

```
        visited.insert(fragment);
        if (fragment->GetContext()) {
            all_fragment_n += fragment->GetContext()->Tasks().size();
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `GetName`

```
    if (source_.get() != nullptr) {
        result->push_back(source_->GetName());
    }
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `GetNextNodeID`

```
                                 const std::shared_ptr<std::vector<std::shared_ptr<DataType>>> &types) {
    source_ = std::make_unique<PhysicalSource...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `GetResult`

```

std::shared_ptr<DataTable> PlanFragment::GetResult() { return context_->GetResult(); }

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `GetStartFragments`

```
    std::vector<PlanFragment *> next_leaves;
    next->GetStartFragments(next_leaves);
    for (auto &leaf : next_leaves) {
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `get`

```
    auto result = std::make_shared<std::vector<std::string>>();
    if (source_.get() != nullptr) {
        result->push_back(source_->GetName());
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## H

### `HasChild`

```
        }
        if (!fragment->HasChild()) {
            leaf_fragments.emplace_back(fragment);
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `import`

```

import :plan_fragment;
import :physical_source;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:plan_fragment.impl;

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:plan_fragment.impl;

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `insert`

```
        }
        visited.insert(fragment);
        if (fragment->GetContext()) {
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `leaf`

```
    next->GetStartFragments(next_leaves);
    for (auto &leaf : next_leaves) {
        leaf->AddChild(root);
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `leaf_fragments`

```

size_t PlanFragment::GetStartFragments(std::vector<PlanFragment *> &leaf_fragments) {
    size_t all_fragment_n = 0;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## M

### `make_shared`

```
std::shared_ptr<std::vector<std::string>> PlanFragment::ToString() {
    auto result = std::make_shared<std::vector<std::string>>();
    if (source_.g...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `make_unique`

```
                                 const std::shared_ptr<std::vector<std::shared_ptr<DataType>>> &types) {
    source_ = std::make_unique<PhysicalSource...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `module`

```

module infinity_core:plan_fragment.impl;

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## N

### `names`

```

namespace infinity {

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `next`

```

void PlanFragment::AddNext(std::shared_ptr<PlanFragment> root, PlanFragment *next) {
    std::vector<PlanFragment *> next_leaves;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `next_leaves`

```
void PlanFragment::AddNext(std::shared_ptr<PlanFragment> root, PlanFragment *next) {
    std::vector<PlanFragment *> next_leaves;
    next->GetStartFr...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `nullptr`

```
                                 const std::shared_ptr<std::vector<std::shared_ptr<DataType>>> &types) {
    source_ = std::make_unique<PhysicalSource...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `operators_`

```
    }
    for (auto &op : operators_) {
        result->push_back(op->GetName());
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## P

### `PhysicalSink`

```
                               const std::shared_ptr<std::vector<std::shared_ptr<DataType>>> &types) {
    sink_ = std::make_unique<PhysicalSink>(quer...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `PhysicalSource`

```
                                 const std::shared_ptr<std::vector<std::shared_ptr<DataType>>> &types) {
    source_ = std::make_unique<PhysicalSource...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `PlanFragment`

```

void PlanFragment::SetSourceNode(QueryContext *query_context,
                                 SourceType source_type,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `physical_sink`

```
import :physical_source;
import :physical_sink;
import :data_table;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `physical_source`

```
import :plan_fragment;
import :physical_source;
import :physical_sink;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `plan_fragment`

```

module infinity_core:plan_fragment.impl;

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `push_back`

```
    if (source_.get() != nullptr) {
        result->push_back(source_->GetName());
    }
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PlanFragment::SetSourceNode(QueryContext *query_context,
                                 SourceType source_type,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `query_context`

```
import :data_table;
import :query_context;
import :plan_fragment;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `result`

```
std::shared_ptr<std::vector<std::string>> PlanFragment::ToString() {
    auto result = std::make_shared<std::vector<std::string>>();
    if (source_.g...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `return`

```
    }
    return result;
}
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `root`

```

void PlanFragment::AddNext(std::shared_ptr<PlanFragment> root, PlanFragment *next) {
    std::vector<PlanFragment *> next_leaves;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `SetSinkNode`

```

void PlanFragment::SetSinkNode(QueryContext *query_context,
                               SinkType sink_type,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `SetSourceNode`

```

void PlanFragment::SetSourceNode(QueryContext *query_context,
                                 SourceType source_type,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `SinkType`

```
void PlanFragment::SetSinkNode(QueryContext *query_context,
                               SinkType sink_type,
                               const st...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `SourceType`

```
void PlanFragment::SetSourceNode(QueryContext *query_context,
                                 SourceType source_type,
                               ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `shared_ptr`

```
                                 SourceType source_type,
                                 const std::shared_ptr<std::vector<std::string>> &names,
    ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `sink_`

```
void PlanFragment::SetSinkNode(QueryContext *query_context,
                               SinkType sink_type,
                               const st...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `sink_type`

```
void PlanFragment::SetSinkNode(QueryContext *query_context,
                               SinkType sink_type,
                               const st...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `size`

```

size_t PlanFragment::GetStartFragments(std::vector<PlanFragment *> &leaf_fragments) {
    size_t all_fragment_n = 0;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `size_t`

```

size_t PlanFragment::GetStartFragments(std::vector<PlanFragment *> &leaf_fragments) {
    size_t all_fragment_n = 0;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `source_`

```
void PlanFragment::SetSourceNode(QueryContext *query_context,
                                 SourceType source_type,
                               ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `source_type`

```
void PlanFragment::SetSourceNode(QueryContext *query_context,
                                 SourceType source_type,
                               ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `string`

```
                                 SourceType source_type,
                                 const std::shared_ptr<std::vector<std::string>> &names,
    ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## T

### `Tasks`

```
        if (fragment->GetContext()) {
            all_fragment_n += fragment->GetContext()->Tasks().size();
        }
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `ToString`

```

std::shared_ptr<std::vector<std::string>> PlanFragment::ToString() {
    auto result = std::make_shared<std::vector<std::string>>();
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `TraversePlanFragmentGraph`

```
    std::unordered_set<PlanFragment *> visited;
    std::function<void(PlanFragment *)> TraversePlanFragmentGraph = [&](PlanFragment *fragment) {
    ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `types`

```
                                 const std::shared_ptr<std::vector<std::string>> &names,
                                 const std::shared_ptr<std::v...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `unordered_set`

```
    size_t all_fragment_n = 0;
    std::unordered_set<PlanFragment *> visited;
    std::function<void(PlanFragment *)> TraversePlanFragmentGraph = [&]...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `vector`

```
                                 SourceType source_type,
                                 const std::shared_ptr<std::vector<std::string>> &names,
    ...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `visited`

```
    size_t all_fragment_n = 0;
    std::unordered_set<PlanFragment *> visited;
    std::function<void(PlanFragment *)> TraversePlanFragmentGraph = [&]...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `void`

```

void PlanFragment::SetSourceNode(QueryContext *query_context,
                                 SourceType source_type,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
