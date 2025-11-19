# Keywords Index: physical_flush.cppm

**Source:** `src/executor/operator/physical_flush.cppm`
**Total Keywords:** 112

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `base_expression`

```
import :physical_operator_type;
import :base_expression;
import :load_meta;
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `bool`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_flush_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `class`

```

export class PhysicalFlush final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `const`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## D

### `DataType`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `data_type`

```
import flush_statement;
import data_type;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `default`

```

    ~PhysicalFlush() override = default;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## E

### `Execute`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `explicit`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `export`

```

export module infinity_core:physical_flush;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## F

### `FlushBuffer`

```

    void FlushBuffer(QueryContext *query_context, OperatorState *operator_state);

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `FlushCatalog`

```
private:
    void FlushCatalog(QueryContext *query_context, OperatorState *operator_state);

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `FlushData`

```

    void FlushData(QueryContext *query_context, OperatorState *operator_state);

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `FlushLog`

```

    void FlushLog(QueryContext *query_context, OperatorState *operator_state);

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `FlushType`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `final`

```

export class PhysicalFlush final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `flush_statement`

```
import internal_types;
import flush_statement;
import data_type;
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `flush_type`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `flush_type_`

```
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperato...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## G

### `GetOutputNames`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `GetOutputTypes`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `Init`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `import`

```

import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `infinity`

```

export module infinity_core:physical_flush;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:physical_flush;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `infinity_exception`

```
import :load_meta;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `inline`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `internal_types`

```

import internal_types;
import flush_statement;
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `LoadMeta`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `load_meta`

```
import :base_expression;
import :load_meta;
import :infinity_exception;
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `load_metas`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;

```

[↑ Back to docs](physical_flush_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `module`

```

export module infinity_core:physical_flush;

```

[↑ Back to docs](physical_flush_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `nullptr`

```
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperato...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## O

### `OperatorState`

```

    bool Execute(QueryContext *query_context, OperatorState *operator_state) final;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `operator_state`

```

import :operator_state;
import :physical_operator;
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `output_names_`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `output_types_`

```

    inline std::shared_ptr<std::vector<std::shared_ptr<DataType>>> GetOutputTypes() const final { return output_types_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `override`

```

    ~PhysicalFlush() override = default;

```

[↑ Back to docs](physical_flush_cppm_docs.md)


## P

### `PhysicalFlush`

```

export class PhysicalFlush final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `PhysicalOperator`

```

export class PhysicalFlush final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `PhysicalOperatorType`

```
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(PhysicalOperato...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `physical_flush`

```

export module infinity_core:physical_flush;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `physical_operator`

```
import :operator_state;
import :physical_operator;
import :physical_operator_type;
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `physical_operator_type`

```
import :physical_operator;
import :physical_operator_type;
import :base_expression;
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `private`

```

private:
    void FlushCatalog(QueryContext *query_context, OperatorState *operator_state);
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `public`

```

export class PhysicalFlush final : public PhysicalOperator {
public:
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## Q

### `QueryContext`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `query_context`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_flush_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `return`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `shared_ptr`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `std`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `string`

```

    inline std::shared_ptr<std::vector<std::string>> GetOutputNames() const final { return output_names_; }

```

[↑ Back to docs](physical_flush_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `u64`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `vector`

```
public:
    explicit PhysicalFlush(FlushType flush_type, u64 id, std::shared_ptr<std::vector<LoadMeta>> load_metas)
        : PhysicalOperator(Physica...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `void`

```

    void Init(QueryContext *query_context) override;

```

[↑ Back to docs](physical_flush_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_flush_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_flush_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
