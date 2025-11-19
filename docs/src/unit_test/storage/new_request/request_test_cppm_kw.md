# Keywords Index: request_test.cppm

**Source:** `src/unit_test/storage/new_request/request_test.cppm`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `All`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_test_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_test_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_test_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `BaseTestParamStr`

```

export class NewRequestTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](request_test_cppm_docs.md)

### `base_test`

```

import :ut.base_test;
import :query_context;
```

[↑ Back to docs](request_test_cppm_docs.md)

### `bool`

```

    bool HandleQueryResult(const QueryResult &result, DataTable **result_table = nullptr) {
        if (result.result_table_.get() == nullptr) {
```

[↑ Back to docs](request_test_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `CreateRemoteSession`

```
        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `class`

```

export class NewRequestTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](request_test_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `config`

```
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
        query_context_ptr->Init(InfinityCont...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `const`

```

    bool HandleQueryResult(const QueryResult &result, DataTable **result_table = nullptr) {
        if (result.result_table_.get() == nullptr) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_test_cppm_docs.md)


## D

### `DataTable`

```

    bool HandleQueryResult(const QueryResult &result, DataTable **result_table = nullptr) {
        if (result.result_table_.get() == nullptr) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `data_table`

```
import :query_context;
import :data_table;
import :session_manager;
```

[↑ Back to docs](request_test_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](request_test_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `error`

```
        if (remote_session == nullptr) {
            throw std::runtime_error("remote session is null");
        }
```

[↑ Back to docs](request_test_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `export`

```

export module infinity_core:ut.request_test;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_test_cppm_docs.md)


## F

### `false`

```
            // error
            return false;
        }
```

[↑ Back to docs](request_test_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_test_cppm_docs.md)


## G

### `get`

```
    std::unique_ptr<QueryContext> MakeQueryContext() {
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(sessio...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `gtest_expand`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](request_test_cppm_docs.md)


## H

### `HandleQueryResult`

```

    bool HandleQueryResult(const QueryResult &result, DataTable **result_table = nullptr) {
        if (result.result_table_.get() == nullptr) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `handle`

```
        }
        // handle result value here
        if (result_table) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `here`

```
        }
        // handle result value here
        if (result_table) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_test_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `InfinityContext`

```

        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sess...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `Init`

```
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(session_.get());
        query_context_ptr->Init(InfinityCont...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `import`

```

import :ut.base_test;
import :query_context;
```

[↑ Back to docs](request_test_cppm_docs.md)

### `include`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](request_test_cppm_docs.md)

### `infinity`

```

export module infinity_core:ut.request_test;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ut.request_test;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `instance`

```

        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sess...
```

[↑ Back to docs](request_test_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_test_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_test_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_test_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_test_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](request_test_cppm_docs.md)


## M

### `MakeQueryContext`

```

    std::unique_ptr<QueryContext> MakeQueryContext() {
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `MakeQueryContext2`

```

    std::unique_ptr<QueryContext> MakeQueryContext2() {
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(sess...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `make_unique`

```
    std::unique_ptr<QueryContext> MakeQueryContext() {
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(sessio...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `move`

```

        session_ = std::move(remote_session);

```

[↑ Back to docs](request_test_cppm_docs.md)


## N

### `NewRequestTest`

```

export class NewRequestTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](request_test_cppm_docs.md)

### `namespace`

```

using namespace infinity;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `null`

```
        std::shared_ptr<RemoteSession> remote_session = session_manager->CreateRemoteSession();
        if (remote_session == nullptr) {
            t...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `nullptr`

```
        std::shared_ptr<RemoteSession> remote_session = session_manager->CreateRemoteSession();
        if (remote_session == nullptr) {
            t...
```

[↑ Back to docs](request_test_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `override`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](request_test_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `persistence_manager`

```
                                InfinityContext::instance().session_manager(),
                                InfinityContext::instance().persistence...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `protected`

```
export class NewRequestTest : public BaseTestParamStr {
protected:
    void SetUp() override {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `public`

```

export class NewRequestTest : public BaseTestParamStr {
protected:
```

[↑ Back to docs](request_test_cppm_docs.md)


## Q

### `QueryContext`

```

    std::unique_ptr<QueryContext> MakeQueryContext() {
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `QueryResult`

```

    bool HandleQueryResult(const QueryResult &result, DataTable **result_table = nullptr) {
        if (result.result_table_.get() == nullptr) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `query_context`

```
import :ut.base_test;
import :query_context;
import :data_table;
```

[↑ Back to docs](request_test_cppm_docs.md)

### `query_context_ptr`

```
    std::unique_ptr<QueryContext> MakeQueryContext() {
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(sessio...
```

[↑ Back to docs](request_test_cppm_docs.md)


## R

### `RemoteSession`

```
        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `RemoveSessionByID`

```
        SessionManager *session_manager = InfinityContext::instance().session_manager();
        session_manager->RemoveSessionByID(session_->session_...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `remote`

```
        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `remote_session`

```
        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `remote_session2`

```

        std::shared_ptr<RemoteSession> remote_session2 = session_manager->CreateRemoteSession();
        if (remote_session2 == nullptr) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `request_test`

```

export module infinity_core:ut.request_test;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_test_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `reset`

```

        session_.reset();
        session2_.reset();
```

[↑ Back to docs](request_test_cppm_docs.md)

### `resource_manager`

```
                                InfinityContext::instance().storage(),
                                InfinityContext::instance().resource_manager(),...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `result`

```

    bool HandleQueryResult(const QueryResult &result, DataTable **result_table = nullptr) {
        if (result.result_table_.get() == nullptr) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `result_table`

```

    bool HandleQueryResult(const QueryResult &result, DataTable **result_table = nullptr) {
        if (result.result_table_.get() == nullptr) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `result_table_`

```
    bool HandleQueryResult(const QueryResult &result, DataTable **result_table = nullptr) {
        if (result.result_table_.get() == nullptr) {
     ...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `return`

```
                                InfinityContext::instance().persistence_manager());
        return query_context_ptr;
    }
```

[↑ Back to docs](request_test_cppm_docs.md)

### `rights`

```
// Copyright(C) 2025 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `runtime_error`

```
        if (remote_session == nullptr) {
            throw std::runtime_error("remote session is null");
        }
```

[↑ Back to docs](request_test_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `SessionManager`

```

        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sess...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `SetUp`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](request_test_cppm_docs.md)

### `session`

```
import :data_table;
import :session_manager;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `session2_`

```

        session2_ = std::move(remote_session2);
    }
```

[↑ Back to docs](request_test_cppm_docs.md)

### `session_`

```
import :data_table;
import :session_manager;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `session_id`

```
        SessionManager *session_manager = InfinityContext::instance().session_manager();
        session_manager->RemoveSessionByID(session_->session_...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `session_manager`

```
import :data_table;
import :session_manager;

```

[↑ Back to docs](request_test_cppm_docs.md)

### `shared_ptr`

```
        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_test_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `std`

```
        SessionManager *session_manager = InfinityContext::instance().session_manager();
        std::shared_ptr<RemoteSession> remote_session = sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `storage`

```
                                InfinityContext::instance().task_scheduler(),
                                InfinityContext::instance().storage(),
 ...
```

[↑ Back to docs](request_test_cppm_docs.md)


## T

### `TearDown`

```

    void TearDown() override {
        SessionManager *session_manager = InfinityContext::instance().session_manager();
```

[↑ Back to docs](request_test_cppm_docs.md)

### `task_scheduler`

```
        query_context_ptr->Init(InfinityContext::instance().config(),
                                InfinityContext::instance().task_scheduler(),
  ...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_test_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `throw`

```
        if (remote_session == nullptr) {
            throw std::runtime_error("remote session is null");
        }
```

[↑ Back to docs](request_test_cppm_docs.md)

### `true`

```
        }
        return true;
    }
```

[↑ Back to docs](request_test_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_test_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_test_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<QueryContext> MakeQueryContext() {
        std::unique_ptr<QueryContext> query_context_ptr = std::make_unique<QueryContext>(sessi...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `unit_test`

```

#include "unit_test/gtest_expand.h"

```

[↑ Back to docs](request_test_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `using`

```

using namespace infinity;

```

[↑ Back to docs](request_test_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](request_test_cppm_docs.md)

### `value`

```
        }
        // handle result value here
        if (result_table) {
```

[↑ Back to docs](request_test_cppm_docs.md)

### `void`

```
protected:
    void SetUp() override {
        BaseTestParamStr::SetUp();
```

[↑ Back to docs](request_test_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](request_test_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](request_test_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](request_test_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](request_test_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
