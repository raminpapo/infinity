# Keywords Index: explain_fragment_impl.cpp

**Source:** `src/executor/explain_fragment_impl.cpp`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `after`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result->emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `alignment`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result->emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `auto`

```
    std::vector<PhysicalOperator *> &fragment_operators = plan_fragment_ptr->GetOperators();
    for (auto &fragment_operator : fragment_operators) {
...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `back`

```
void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `blank`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result->emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `bool`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `Children`

```

        if (!plan_fragment_ptr->Children().empty()) {
            std::string fragment_footer = *result->back().get();
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `call`

```

    // NOTE: recursive call this function to explain child fragment
    if (!plan_fragment_ptr->Children().empty()) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `child`

```

    // NOTE: recursive call this function to explain child fragment
    if (!plan_fragment_ptr->Children().empty()) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## E

### `Explain`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `ExplainFragment`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `ExplainPhysicalPlan`

```
    if (plan_fragment_ptr->GetSinkNode()) {
        ExplainPhysicalPlan::Explain(plan_fragment_ptr->GetSinkNode(), result, false, 2);
    }
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `each`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result->emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `elements`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result->emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `emplace_back`

```
void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `empty`

```

        if (!plan_fragment_ptr->Children().empty()) {
            std::string fragment_footer = *result->back().get();
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `explain`

```

module infinity_core:explain_fragment.impl;

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `explain_fragment`

```

module infinity_core:explain_fragment.impl;

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `explain_physical_plan`

```
import :plan_fragment;
import :explain_physical_plan;
import :physical_operator;
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## F

### `FRAGMENT`

```
    if (!is_head) {
        return "FRAGMENT #" + std::to_string(fragment_id) + ", " + FragmentType2String(fragment_type);
    }
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `Fragment`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `FragmentID`

```
void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `FragmentTitle`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `FragmentType`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `FragmentType2String`

```
    if (!is_head) {
        return "FRAGMENT #" + std::to_string(fragment_id) + ", " + FragmentType2String(fragment_type);
    }
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `false`

```
    if (plan_fragment_ptr->GetSinkNode()) {
        ExplainPhysicalPlan::Explain(plan_fragment_ptr->GetSinkNode(), result, false, 2);
    }
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `fragment`

```

module infinity_core:explain_fragment.impl;

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `fragment_footer`

```
        if (!plan_fragment_ptr->Children().empty()) {
            std::string fragment_footer = *result->back().get();

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `fragment_id`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `fragment_operator`

```

    std::vector<PhysicalOperator *> &fragment_operators = plan_fragment_ptr->GetOperators();
    for (auto &fragment_operator : fragment_operators) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `fragment_operators`

```

    std::vector<PhysicalOperator *> &fragment_operators = plan_fragment_ptr->GetOperators();
    for (auto &fragment_operator : fragment_operators) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `fragment_type`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `function`

```

    // NOTE: recursive call this function to explain child fragment
    if (!plan_fragment_ptr->Children().empty()) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## G

### `GetFragmentType`

```
void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `GetOperators`

```

    std::vector<PhysicalOperator *> &fragment_operators = plan_fragment_ptr->GetOperators();
    for (auto &fragment_operator : fragment_operators) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `GetSinkNode`

```

    if (plan_fragment_ptr->GetSinkNode()) {
        ExplainPhysicalPlan::Explain(plan_fragment_ptr->GetSinkNode(), result, false, 2);
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `GetSourceNode`

```

    if (plan_fragment_ptr->GetSourceNode()) {
        ExplainPhysicalPlan::Explain(plan_fragment_ptr->GetSourceNode(), result, false, 2);
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `get`

```
        if (!plan_fragment_ptr->Children().empty()) {
            std::string fragment_footer = *result->back().get();

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `Insert`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result->emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `i64`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `import`

```

import :explain_fragment;
import :plan_fragment;
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:explain_fragment.impl;

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:explain_fragment.impl;

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `intent_size`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `is_head`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## M

### `make_shared`

```
void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## N

### `NOTE`

```
    }
    // NOTE: Insert blank elements after each Fragment for alignment
    result->emplace_back(std::make_shared<std::string>());
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## P

### `PhysicalOperator`

```

    std::vector<PhysicalOperator *> &fragment_operators = plan_fragment_ptr->GetOperators();
    for (auto &fragment_operator : fragment_operators) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `PlanFragment`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `physical_operator`

```
import :explain_physical_plan;
import :physical_operator;
import :explain_fragment;
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `plan_fragment`

```
import :explain_fragment;
import :plan_fragment;
import :explain_physical_plan;
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `plan_fragment_ptr`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## R

### `recursive`

```

    // NOTE: recursive call this function to explain child fragment
    if (!plan_fragment_ptr->Children().empty()) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `result`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `return`

```
    if (!is_head) {
        return "FRAGMENT #" + std::to_string(fragment_id) + ", " + FragmentType2String(fragment_type);
    }
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `shared_ptr`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `size`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `size_t`

```
            fragment_footer += ": ";
            for (size_t i = 0; i < plan_fragment_ptr->Children().size(); ++i) {
                if (i > 0) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `static`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `string`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `to`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `to_string`

```
    if (!is_head) {
        return "FRAGMENT #" + std::to_string(fragment_id) + ", " + FragmentType2String(fragment_type);
    }
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `true`

```
void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {
...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `u64`

```

static std::string FragmentTitle(u64 fragment_id, FragmentType fragment_type, bool is_head) {
    if (!is_head) {
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `vector`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `void`

```

void ExplainFragment::Explain(PlanFragment *plan_fragment_ptr, std::shared_ptr<std::vector<std::shared_ptr<std::string>>> &result, i64 intent_size) {...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](explain_fragment_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
