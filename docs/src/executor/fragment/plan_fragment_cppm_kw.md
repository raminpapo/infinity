# Keywords Index: plan_fragment.cppm

**Source:** `src/executor/fragment/plan_fragment.cppm`
**Total Keywords:** 150

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `AddChild`

```

    inline void AddChild(std::shared_ptr<PlanFragment> child_fragment) {
        child_fragment->parents_.emplace_back(this);
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `AddNext`

```

    static void AddNext(std::shared_ptr<PlanFragment> root, PlanFragment *next);

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `AddOperator`

```

    inline void AddOperator(PhysicalOperator *op) { operators_.emplace_back(op); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `bool`

```

    inline bool HasChild() { return !children_.empty(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `Children`

```

    inline std::vector<std::shared_ptr<PlanFragment>> &Children() { return children_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `child_fragment`

```

    inline void AddChild(std::shared_ptr<PlanFragment> child_fragment) {
        child_fragment->parents_.emplace_back(this);
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `children_`

```
        child_fragment->parents_.emplace_back(this);
        children_.emplace_back(std::move(child_fragment));
    }
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `class`

```

export class PlanFragment {
public:
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `const`

```

    [[nodiscard]] inline FragmentType GetFragmentType() const { return fragment_type_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `context`

```
import :data_table;
import :fragment_context;
import :physical_operator;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `context_`

```

    inline void SetContext(std::unique_ptr<FragmentContext> context) { context_ = std::move(context); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## D

### `DataTable`

```

    std::shared_ptr<DataTable> GetResult();

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `DataType`

```
                       const std::shared_ptr<std::vector<std::string>> &names,
                       const std::shared_ptr<std::vector<std::shared_pt...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("PlanFragment");
#endif
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `data_table`

```

import :data_table;
import :fragment_context;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `data_type`

```
import internal_types;
import data_type;
import global_resource_usage;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `default`

```
public:
    PlanFragment() = default;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `emplace_back`

```

    inline void AddOperator(PhysicalOperator *op) { operators_.emplace_back(op); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `empty`

```

    inline bool HasChild() { return !children_.empty(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("PlanFragment");
#endif
    }
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `explicit`

```

    explicit inline PlanFragment(u64 fragment_id) : fragment_id_(fragment_id) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `export`

```

export module infinity_core:plan_fragment;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## F

### `FragmentContext`

```

    inline void SetContext(std::unique_ptr<FragmentContext> context) { context_ = std::move(context); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `FragmentID`

```

    [[nodiscard]] inline u64 FragmentID() const { return fragment_id_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `FragmentType`

```

    void SetFragmentType(FragmentType fragment_type) { fragment_type_ = fragment_type; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `fragment_context`

```
import :data_table;
import :fragment_context;
import :physical_operator;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `fragment_id`

```

    explicit inline PlanFragment(u64 fragment_id) : fragment_id_(fragment_id) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `fragment_id_`

```

    explicit inline PlanFragment(u64 fragment_id) : fragment_id_(fragment_id) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `fragment_type`

```

    void SetFragmentType(FragmentType fragment_type) { fragment_type_ = fragment_type; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `fragment_type_`

```

    void SetFragmentType(FragmentType fragment_type) { fragment_type_ = fragment_type; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## G

### `GetContext`

```

    inline FragmentContext *GetContext() { return context_.get(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `GetFragmentType`

```

    [[nodiscard]] inline FragmentType GetFragmentType() const { return fragment_type_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `GetOperators`

```

    inline std::vector<PhysicalOperator *> &GetOperators() { return operators_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `GetParents`

```

    [[nodiscard]] inline std::vector<PlanFragment *> GetParents() const { return parents_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `GetResult`

```

    std::shared_ptr<DataTable> GetResult();

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `GetSinkNode`

```

    [[nodiscard]] inline PhysicalSink *GetSinkNode() const { return sink_.get(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `GetSourceNode`

```

    [[nodiscard]] inline PhysicalSource *GetSourceNode() const { return source_.get(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `GetStartFragments`

```

    size_t GetStartFragments(std::vector<PlanFragment *> &leaf_fragments);

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PlanFragment");
#endif
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `get`

```

    [[nodiscard]] inline PhysicalSource *GetSourceNode() const { return source_.get(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `global_resource_usage`

```
import data_type;
import global_resource_usage;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## H

### `HasChild`

```

    inline bool HasChild() { return !children_.empty(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit inline PlanFragment(u64 fragment_id) : fragment_id_(fragment_id) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("Pl...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("PlanFragment");
#endif
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `ifdef`

```
    explicit inline PlanFragment(u64 fragment_id) : fragment_id_(fragment_id) {
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("Pl...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `import`

```

import :data_table;
import :fragment_context;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `infinity`

```

export module infinity_core:plan_fragment;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:plan_fragment;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `inline`

```

    explicit inline PlanFragment(u64 fragment_id) : fragment_id_(fragment_id) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `internal_types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `leaf_fragments`

```

    size_t GetStartFragments(std::vector<PlanFragment *> &leaf_fragments);

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `module`

```

export module infinity_core:plan_fragment;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `move`

```
        child_fragment->parents_.emplace_back(this);
        children_.emplace_back(std::move(child_fragment));
    }
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## N

### `names`

```

namespace infinity {

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `next`

```

    static void AddNext(std::shared_ptr<PlanFragment> root, PlanFragment *next);

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `nodiscard`

```

    [[nodiscard]] inline FragmentType GetFragmentType() const { return fragment_type_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `operators_`

```

    inline void AddOperator(PhysicalOperator *op) { operators_.emplace_back(op); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## P

### `PhysicalOperator`

```

    inline void AddOperator(PhysicalOperator *op) { operators_.emplace_back(op); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `PhysicalSink`

```

    [[nodiscard]] inline PhysicalSink *GetSinkNode() const { return sink_.get(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `PhysicalSource`

```

    [[nodiscard]] inline PhysicalSource *GetSourceNode() const { return source_.get(); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `PlanFragment`

```

export class PlanFragment {
public:
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `parents_`

```

    [[nodiscard]] inline std::vector<PlanFragment *> GetParents() const { return parents_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `physical_operator`

```
import :fragment_context;
import :physical_operator;
import :physical_source;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `physical_sink`

```
import :physical_source;
import :physical_sink;
import :query_context;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `physical_source`

```
import :physical_operator;
import :physical_source;
import :physical_sink;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `plan_fragment`

```

export module infinity_core:plan_fragment;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `private`

```

private:
    u64 fragment_id_{};
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `public`

```
export class PlanFragment {
public:
    PlanFragment() = default;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## Q

### `QueryContext`

```

    void SetSourceNode(QueryContext *query_context,
                       SourceType source_type,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `query_context`

```
import :physical_sink;
import :query_context;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `return`

```

    [[nodiscard]] inline FragmentType GetFragmentType() const { return fragment_type_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `root`

```

    static void AddNext(std::shared_ptr<PlanFragment> root, PlanFragment *next);

```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `SetContext`

```

    inline void SetContext(std::unique_ptr<FragmentContext> context) { context_ = std::move(context); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `SetFragmentType`

```

    void SetFragmentType(FragmentType fragment_type) { fragment_type_ = fragment_type; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `SetSinkNode`

```

    void SetSinkNode(QueryContext *query_context,
                     SinkType sink_type,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `SetSourceNode`

```

    void SetSourceNode(QueryContext *query_context,
                       SourceType source_type,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `SinkType`

```
    void SetSinkNode(QueryContext *query_context,
                     SinkType sink_type,
                     const std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `SourceType`

```
    void SetSourceNode(QueryContext *query_context,
                       SourceType source_type,
                       const std::shared_ptr<std::v...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `shared_ptr`

```
                       SourceType source_type,
                       const std::shared_ptr<std::vector<std::string>> &names,
                       c...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `sink_`

```
    void SetSinkNode(QueryContext *query_context,
                     SinkType sink_type,
                     const std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `sink_type`

```
    void SetSinkNode(QueryContext *query_context,
                     SinkType sink_type,
                     const std::shared_ptr<std::vector<std:...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `size_t`

```

    size_t GetStartFragments(std::vector<PlanFragment *> &leaf_fragments);

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `source_`

```
import data_type;
import global_resource_usage;

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `source_type`

```
    void SetSourceNode(QueryContext *query_context,
                       SourceType source_type,
                       const std::shared_ptr<std::v...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `static`

```

    static void AddNext(std::shared_ptr<PlanFragment> root, PlanFragment *next);

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `std`

```

    inline std::vector<PhysicalOperator *> &GetOperators() { return operators_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `string`

```
                       SourceType source_type,
                       const std::shared_ptr<std::vector<std::string>> &names,
                       c...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## T

### `ToString`

```

    std::shared_ptr<std::vector<std::string>> ToString();

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `types`

```

import internal_types;
import data_type;
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `u64`

```

    explicit inline PlanFragment(u64 fragment_id) : fragment_id_(fragment_id) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `unique_ptr`

```

    inline void SetContext(std::unique_ptr<FragmentContext> context) { context_ = std::move(context); }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `vector`

```

    inline std::vector<PhysicalOperator *> &GetOperators() { return operators_; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `virtual`

```

    virtual ~PlanFragment() {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `void`

```

    void SetFragmentType(FragmentType fragment_type) { fragment_type_ = fragment_type; }

```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](plan_fragment_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](plan_fragment_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
