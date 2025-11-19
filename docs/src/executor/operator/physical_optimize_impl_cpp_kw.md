# Keywords Index: physical_optimize_impl.cpp

**Source:** `src/executor/operator/physical_optimize_impl.cpp`
**Total Keywords:** 105

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `auto`

```
bool PhysicalOptimize::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *optimize_operator_state = static_cast<OptimizeO...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `base_table_ref`

```
import :logger;
import :base_table_ref;
import :wal_manager;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `bg_task`

```
import :optimization_process;
import :bg_task;

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `bool`

```

bool PhysicalOptimize::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *optimize_operator_state = static_cast<Optimize...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## D

### `db_name_`

```

    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instan...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## E

### `Execute`

```

bool PhysicalOptimize::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *optimize_operator_state = static_cast<Optimize...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## G

### `GetNewTxn`

```
    auto *optimize_operator_state = static_cast<OptimizeOperatorState *>(operator_state);
    auto *new_txn = query_context->GetNewTxn();

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `InfinityContext`

```
    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instanc...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `Init`

```

void PhysicalOptimize::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `import`

```

import :physical_optimize;
import :query_context;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_optimize.impl;

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `infinity_context`

```
import :wal_manager;
import :infinity_context;
import :new_txn;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_optimize.impl;

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `infinity_exception`

```
import :operator_state;
import :infinity_exception;
import :table_def;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `instance`

```
    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instanc...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :base_table_ref;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## M

### `ManualOptimizeTask`

```

    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instan...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `make_shared`

```

    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instan...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_optimize.impl;

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `new_txn`

```
import :infinity_context;
import :new_txn;
import :optimization_process;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalOptimize::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *optimize_operator_state = static_cast<Optimize...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `OptimizeOperatorState`

```
bool PhysicalOptimize::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *optimize_operator_state = static_cast<OptimizeO...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `operator_state`

```
import :query_context;
import :operator_state;
import :infinity_exception;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `optimization_process`

```
import :new_txn;
import :optimization_process;
import :bg_task;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `optimization_processor`

```
    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instanc...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `optimize_operator_state`

```
bool PhysicalOptimize::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *optimize_operator_state = static_cast<OptimizeO...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `optimize_processor`

```
    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instanc...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `optimize_task`

```

    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instan...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## P

### `PhysicalOptimize`

```

void PhysicalOptimize::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `physical_optimize`

```

module infinity_core:physical_optimize.impl;

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalOptimize::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `query_context`

```
import :physical_optimize;
import :query_context;
import :operator_state;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `result_status_`

```

    optimize_operator_state->status_ = optimize_task->result_status_;
    optimize_operator_state->SetComplete();
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `return`

```
    optimize_operator_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `SetComplete`

```
    optimize_operator_state->status_ = optimize_task->result_status_;
    optimize_operator_state->SetComplete();
    return true;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `Submit`

```
    auto *optimize_processor = InfinityContext::instance().storage()->optimization_processor();
    optimize_processor->Submit(optimize_task);
    opt...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `static_cast`

```
bool PhysicalOptimize::Execute(QueryContext *query_context, OperatorState *operator_state) {
    auto *optimize_operator_state = static_cast<OptimizeO...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `status`

```
import :table_def;
import :status;
import :logger;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `status_`

```

    optimize_operator_state->status_ = optimize_task->result_status_;
    optimize_operator_state->SetComplete();
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `storage`

```
    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instanc...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## T

### `table_def`

```
import :infinity_exception;
import :table_def;
import :status;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `table_name_`

```

    auto optimize_task = std::make_shared<ManualOptimizeTask>(new_txn, db_name_, table_name_);
    auto *optimize_processor = InfinityContext::instan...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `true`

```
    optimize_operator_state->SetComplete();
    return true;
}
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `void`

```

void PhysicalOptimize::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `Wait`

```
    optimize_processor->Submit(optimize_task);
    optimize_task->Wait();

```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `wal_manager`

```
import :base_table_ref;
import :wal_manager;
import :infinity_context;
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_optimize_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
