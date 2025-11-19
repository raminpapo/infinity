# Keywords Index: fragment_builder.cppm

**Source:** `src/executor/fragment_builder.cppm`
**Total Keywords:** 95

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `BuildExplain`

```

    void BuildExplain(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `BuildFragment`

```

    std::shared_ptr<PlanFragment> BuildFragment(const std::vector<PhysicalOperator *> &physical_plans);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `BuildFragments`

```
private:
    void BuildFragments(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `class`

```

export class FragmentBuilder {
public:
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `const`

```

    std::shared_ptr<PlanFragment> BuildFragment(const std::vector<PhysicalOperator *> &physical_plans);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `current_fragment_ptr`

```
private:
    void BuildFragments(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("FragmentBuilder");
#endif
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("FragmentBuilder");
#endif
    }
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `explicit`

```
public:
    explicit FragmentBuilder(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `export`

```

export module infinity_core:fragment_builder;

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## F

### `FragmentBuilder`

```

export class FragmentBuilder {
public:
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `fragment_builder`

```

export module infinity_core:fragment_builder;

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `fragment_id_`

```

    idx_t GetFragmentId() { return fragment_id_++; }

```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## G

### `GetFragmentId`

```

    idx_t GetFragmentId() { return fragment_id_++; }

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("FragmentBuilder");
#endif
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
    explicit FragmentBuilder(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
        GlobalResourceUs...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("FragmentBuilder");
#endif
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `idx_t`

```

    idx_t GetFragmentId() { return fragment_id_++; }

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `ifdef`

```
    explicit FragmentBuilder(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
        GlobalResourceUs...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `import`

```

import :plan_fragment;
import :physical_operator;
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `infinity`

```

export module infinity_core:fragment_builder;

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:fragment_builder;

```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `module`

```

export module infinity_core:fragment_builder;

```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## P

### `PhysicalOperator`

```

    std::shared_ptr<PlanFragment> BuildFragment(const std::vector<PhysicalOperator *> &physical_plans);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `PlanFragment`

```

    std::shared_ptr<PlanFragment> BuildFragment(const std::vector<PhysicalOperator *> &physical_plans);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `phys_op`

```
private:
    void BuildFragments(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `physical_operator`

```
import :plan_fragment;
import :physical_operator;

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `physical_plans`

```

    std::shared_ptr<PlanFragment> BuildFragment(const std::vector<PhysicalOperator *> &physical_plans);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `plan_fragment`

```

import :plan_fragment;
import :physical_operator;
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `private`

```

private:
    void BuildFragments(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr);
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `public`

```
export class FragmentBuilder {
public:
    explicit FragmentBuilder(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    explicit FragmentBuilder(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `query_context_ptr`

```
public:
    explicit FragmentBuilder(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `query_context_ptr_`

```
public:
    explicit FragmentBuilder(QueryContext *query_context_ptr) : query_context_ptr_(query_context_ptr) {
#ifdef INFINITY_DEBUG
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `return`

```

    idx_t GetFragmentId() { return fragment_id_++; }

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `shared_ptr`

```

    std::shared_ptr<PlanFragment> BuildFragment(const std::vector<PhysicalOperator *> &physical_plans);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `std`

```

    std::shared_ptr<PlanFragment> BuildFragment(const std::vector<PhysicalOperator *> &physical_plans);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `vector`

```

    std::shared_ptr<PlanFragment> BuildFragment(const std::vector<PhysicalOperator *> &physical_plans);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `void`

```
private:
    void BuildFragments(PhysicalOperator *phys_op, PlanFragment *current_fragment_ptr);

```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](fragment_builder_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](fragment_builder_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
