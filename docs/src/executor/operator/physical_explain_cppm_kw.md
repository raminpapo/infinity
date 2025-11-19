# Keywords Index: physical_explain.cppm

**Source:** `src/executor/operator/physical_explain.cppm`
**Total Keywords:** 125

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `AlignParagraphs`

```

    static void AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2);

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `array1`

```

    static void AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2);

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `array2`

```

    static void AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2);

```

[↑ Back to docs](physical_explain_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_explain_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `class`

```
namespace infinity {
class QueryProfiler;
class PlanFragment;
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## D

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `default`

```

    ~PhysicalExplain() override = default;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `ExplainAnalyze`

```
private:
    void ExplainAnalyze(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr, QueryProfiler *query_profiler);
 ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `ExplainPipeline`

```
    void ExplainAnalyze(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr, QueryProfiler *query_profiler);
    void E...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `ExplainType`

```
    explicit PhysicalExplain(u64 id,
                             ExplainType type,
                             std::shared_ptr<std::vector<std::shar...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `explain_statement`

```

import explain_statement;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `explain_type`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kExplain, std::move(l...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `explain_type_`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kExplain, std::move(l...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalExplain(u64 id,
                             ExplainType type,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `export`

```

export module infinity_core:physical_explain;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `final`

```

export class PhysicalExplain final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `import`

```

import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_explain;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_explain;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_explain_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `LoadMeta`

```
                             std::unique_ptr<PhysicalOperator> left,
                             std::shared_ptr<std::vector<LoadMeta>> load_metas)
 ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `left`

```
                             std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text_array,
                             std::unique_ptr<Physi...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `load_metas`

```
                             std::unique_ptr<PhysicalOperator> left,
                             std::shared_ptr<std::vector<LoadMeta>> load_metas)
 ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `module`

```

export module infinity_core:physical_explain;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `move`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kExplain, std::move(l...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
class QueryProfiler;
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `nullptr`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kExplain, std::move(l...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `operator_state`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `override`

```

    ~PhysicalExplain() override = default;

```

[↑ Back to docs](physical_explain_cppm_docs.md)


## P

### `PhysicalExplain`

```

export class PhysicalExplain final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalExplain final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `PhysicalOperatorType`

```
                             std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperatorType::kExplain, std::move(l...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `PlanFragment`

```
class QueryProfiler;
class PlanFragment;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `physical_explain`

```

export module infinity_core:physical_explain;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `physical_operator`

```

import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `plan_fragment_ptr`

```

    void SetPlanFragment(PlanFragment *plan_fragment_ptr);

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `plan_fragment_ptr_`

```

    PlanFragment *plan_fragment_ptr_;
};
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `private`

```

private:
    void ExplainAnalyze(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr, QueryProfiler *query_profiler);
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `public`

```

export class PhysicalExplain final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `QueryProfiler`

```
namespace infinity {
class QueryProfiler;
class PlanFragment;
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `query_context`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `query_profiler`

```
private:
    void ExplainAnalyze(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr, QueryProfiler *query_profiler);
 ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `result`

```
private:
    void ExplainAnalyze(std::vector<std::shared_ptr<std::string>> &result, PlanFragment *plan_fragment_ptr, QueryProfiler *query_profiler);
 ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `SetExplainTaskText`

```

    void SetExplainTaskText(std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text) { task_texts_ = std::move(text); }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `SetExplainText`

```

    void SetExplainText(std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text) { texts_ = std::move(text); }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `SetPlanFragment`

```

    void SetPlanFragment(PlanFragment *plan_fragment_ptr);

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `shared_ptr`

```
                             ExplainType type,
                             std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text_array,
   ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `static`

```

    static void AlignParagraphs(std::vector<std::shared_ptr<std::string>> &array1, std::vector<std::shared_ptr<std::string>> &array2);

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `std`

```
                             ExplainType type,
                             std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text_array,
   ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `string`

```
                             ExplainType type,
                             std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text_array,
   ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## T

### `task_texts_`

```

    void SetExplainTaskText(std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text) { task_texts_ = std::move(text); }

```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `text`

```
                             ExplainType type,
                             std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text_array,
   ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `text_array`

```
                             ExplainType type,
                             std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text_array,
   ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `texts_`

```
        : PhysicalOperator(PhysicalOperatorType::kExplain, std::move(left), nullptr, id, load_metas), explain_type_(type),
          texts_(std::move(...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `type`

```
import :physical_operator;
import :physical_operator_type;

```

[↑ Back to docs](physical_explain_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalExplain(u64 id,
                             ExplainType type,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `unique_ptr`

```
                             std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text_array,
                             std::unique_ptr<Physi...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `vector`

```
                             ExplainType type,
                             std::shared_ptr<std::vector<std::shared_ptr<std::string>>> text_array,
   ...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_explain_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_explain_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_explain_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
