# Keywords Index: dependent_join_flattener.cppm

**Source:** `src/planner/subquery/dependent_join_flattener.cppm`
**Total Keywords:** 95

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `BindContext`

```
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `BuildNoCorrelatedInternal`

```

    std::shared_ptr<LogicalNode> BuildNoCorrelatedInternal(const std::shared_ptr<LogicalNode> &logical_node);

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `base_binding_`

```
    std::unordered_map<u64, bool> operator2correlated_expression_map_;
    ColumnBinding base_binding_{};
    size_t correlated_expression_offset_{};
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `bind_context`

```

import :bind_context;
import :logical_node;
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `bind_context_ptr`

```
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `bind_context_ptr_`

```
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_ptr_(bin...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `bool`

```

    bool DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node);

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `ColumnBinding`

```
    std::unordered_map<u64, bool> operator2correlated_expression_map_;
    ColumnBinding base_binding_{};
    size_t correlated_expression_offset_{};
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `CorrelatedColumnBaseIndex`

```

    inline size_t CorrelatedColumnBaseIndex() const { return correlated_expression_offset_; }

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `class`

```

export class DependentJoinFlattener {
public:
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `column_binding`

```
import :logical_node;
import :column_binding;

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `const`

```
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `correlated_expression_offset_`

```

    inline size_t CorrelatedColumnBaseIndex() const { return correlated_expression_offset_; }

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## D

### `DependentJoinFlattener`

```

export class DependentJoinFlattener {
public:
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `DetectCorrelatedExpressions`

```

    bool DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node);

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `dependent_join_flattener`

```

export module infinity_core:dependent_join_flattener;

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `explicit`

```
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `export`

```

export module infinity_core:dependent_join_flattener;

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `import`

```

import :bind_context;
import :logical_node;
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `infinity`

```

export module infinity_core:dependent_join_flattener;

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:dependent_join_flattener;

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `inline`

```

    inline size_t CorrelatedColumnBaseIndex() const { return correlated_expression_offset_; }

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `LogicalNode`

```

    bool DetectCorrelatedExpressions(const std::shared_ptr<LogicalNode> &logical_node);

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `logical_node`

```
import :bind_context;
import :logical_node;
import :column_binding;
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `module`

```

export module infinity_core:dependent_join_flattener;

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `operator2correlated_expression_map_`

```
    QueryContext *query_context_{};
    std::unordered_map<u64, bool> operator2correlated_expression_map_;
    ColumnBinding base_binding_{};
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## P

### `PushDependentJoin`

```

    std::shared_ptr<LogicalNode> PushDependentJoin(const std::shared_ptr<LogicalNode> &logical_node);

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `PushDependentJoinInternal`

```
private:
    std::shared_ptr<LogicalNode> PushDependentJoinInternal(const std::shared_ptr<LogicalNode> &logical_node);

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<LogicalNode> PushDependentJoinInternal(const std::shared_ptr<LogicalNode> &logical_node);
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `public`

```
export class DependentJoinFlattener {
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## Q

### `QueryContext`

```
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `query_context`

```
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `query_context_`

```
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_ptr_(bin...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `return`

```

    inline size_t CorrelatedColumnBaseIndex() const { return correlated_expression_offset_; }

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `size_t`

```

    inline size_t CorrelatedColumnBaseIndex() const { return correlated_expression_offset_; }

```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `std`

```
public:
    explicit DependentJoinFlattener(const std::shared_ptr<BindContext> &bind_context_ptr, QueryContext *query_context)
        : bind_context_...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `u64`

```
    QueryContext *query_context_{};
    std::unordered_map<u64, bool> operator2correlated_expression_map_;
    ColumnBinding base_binding_{};
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `unordered_map`

```
    QueryContext *query_context_{};
    std::unordered_map<u64, bool> operator2correlated_expression_map_;
    ColumnBinding base_binding_{};
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](dependent_join_flattener_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
