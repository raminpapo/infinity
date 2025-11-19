# Keywords Index: physical_source_impl.cpp

**Source:** `src/executor/operator/physical_source_impl.cpp`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `bool`

```

bool PhysicalSource::Execute(QueryContext *, OperatorState *) { return true; }

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `break`

```
            UnrecoverableError("Unsupported source state type.");
            break;
        }
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `case`

```
    switch (source_type) {
        case SourceType::kInvalid: {
            return "Invalid";
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `complete`

```

// A true return value indicates the source op of the task is complete.
bool PhysicalSource::Execute(QueryContext *, SourceState *source_state) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## D

### `data_block`

```
import :operator_state;
import :data_block;
import :fragment_data;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `data_table`

```
import :table_def;
import :data_table;
import :physical_operator_type;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `default`

```
        }
        default: {
            Status status = Status::NotSupport("Not support source state type");
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## E

### `Empty`

```
        }
        case SourceType::kEmpty: {
            return "Empty";
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Execute`

```

bool PhysicalSource::Execute(QueryContext *, OperatorState *) { return true; }

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `empty_source_`

```
        case SourceStateType::kEmpty: {
            source_state->next_op_state_->empty_source_ = true;
            return true;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `fragment_data`

```
import :data_block;
import :fragment_data;
import :status;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## G

### `GetData`

```
            QueueSourceState *queue_source_state = static_cast<QueueSourceState *>(source_state);
            return queue_source_state->GetData();
  ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Init`

```

void PhysicalSource::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Invalid`

```
    switch (source_type) {
        case SourceType::kInvalid: {
            return "Invalid";
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `import`

```

import :physical_source;
import :query_context;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `indicates`

```

// A true return value indicates the source op of the task is complete.
bool PhysicalSource::Execute(QueryContext *, SourceState *source_state) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:physical_source.impl;

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:physical_source.impl;

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `infinity_exception`

```
import :status;
import :infinity_exception;
import :logger;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `LocalQueue`

```
        }
        case SourceType::kLocalQueue: {
            return "LocalQueue";
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :physical_source;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `module`

```

module infinity_core:physical_source.impl;

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## N

### `Not`

```
        default: {
            Status status = Status::NotSupport("Not support source state type");
            RecoverableError(status);
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `NotSupport`

```
        default: {
            Status status = Status::NotSupport("Not support source state type");
            RecoverableError(status);
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `next_op_state_`

```
        case SourceStateType::kEmpty: {
            source_state->next_op_state_->empty_source_ = true;
            return true;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## O

### `OperatorState`

```

bool PhysicalSource::Execute(QueryContext *, OperatorState *) { return true; }

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `operator_state`

```
import :physical_operator_type;
import :operator_state;
import :data_block;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## P

### `PhysicalSource`

```

void PhysicalSource::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `physical_operator_type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `physical_source`

```

module infinity_core:physical_source.impl;

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## Q

### `QueryContext`

```

void PhysicalSource::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `QueueSourceState`

```
        case SourceStateType::kQueue: {
            QueueSourceState *queue_source_state = static_cast<QueueSourceState *>(source_state);
            ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `query_context`

```
import :physical_source;
import :query_context;
import :table_def;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `queue_source_state`

```
        case SourceStateType::kQueue: {
            QueueSourceState *queue_source_state = static_cast<QueueSourceState *>(source_state);
            ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## R

### `RecoverableError`

```
            Status status = Status::NotSupport("Not support source state type");
            RecoverableError(status);
        }
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Remote`

```
        }
        case SourceType::kRemote: {
            return "Remote";
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `return`

```
        case SourceType::kInvalid: {
            return "Invalid";
        }
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `SourceState`

```
// A true return value indicates the source op of the task is complete.
bool PhysicalSource::Execute(QueryContext *, SourceState *source_state) {
    ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `SourceStateType`

```
    switch (source_state->state_type_) {
        case SourceStateType::kInvalid: {
            UnrecoverableError("Unsupported source state type.");
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `SourceType`

```

std::string ToString(SourceType source_type) {
    switch (source_type) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Status`

```
        default: {
            Status status = Status::NotSupport("Not support source state type");
            RecoverableError(status);
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `source`

```

module infinity_core:physical_source.impl;

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `source_state`

```
// A true return value indicates the source op of the task is complete.
bool PhysicalSource::Execute(QueryContext *, SourceState *source_state) {
    ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `source_type`

```

std::string ToString(SourceType source_type) {
    switch (source_type) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `state`

```
import :physical_operator_type;
import :operator_state;
import :data_block;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `state_type_`

```
bool PhysicalSource::Execute(QueryContext *, SourceState *source_state) {
    switch (source_state->state_type_) {
        case SourceStateType::kInva...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `static_cast`

```
        case SourceStateType::kQueue: {
            QueueSourceState *queue_source_state = static_cast<QueueSourceState *>(source_state);
            ...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `status`

```
import :fragment_data;
import :status;
import :infinity_exception;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `std`

```

std::string ToString(SourceType source_type) {
    switch (source_type) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `string`

```

std::string ToString(SourceType source_type) {
    switch (source_type) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `support`

```
        case SourceStateType::kInvalid: {
            UnrecoverableError("Unsupported source state type.");
            break;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `switch`

```
std::string ToString(SourceType source_type) {
    switch (source_type) {
        case SourceType::kInvalid: {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## T

### `Table`

```
        }
        case SourceType::kTable: {
            return "Table";
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `ToString`

```

std::string ToString(SourceType source_type) {
    switch (source_type) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `table_def`

```
import :query_context;
import :table_def;
import :data_table;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `task`

```

// A true return value indicates the source op of the task is complete.
bool PhysicalSource::Execute(QueryContext *, SourceState *source_state) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `true`

```

bool PhysicalSource::Execute(QueryContext *, OperatorState *) { return true; }

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `type`

```
import :data_table;
import :physical_operator_type;
import :operator_state;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `UnrecoverableError`

```
        case SourceStateType::kInvalid: {
            UnrecoverableError("Unsupported source state type.");
            break;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `Unsupported`

```
        case SourceStateType::kInvalid: {
            UnrecoverableError("Unsupported source state type.");
            break;
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `value`

```

// A true return value indicates the source op of the task is complete.
bool PhysicalSource::Execute(QueryContext *, SourceState *source_state) {
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `void`

```

void PhysicalSource::Init(QueryContext *query_context) {}

```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](physical_source_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
