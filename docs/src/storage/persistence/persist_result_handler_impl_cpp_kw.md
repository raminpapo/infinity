# Keywords Index: persist_result_handler_impl.cpp

**Source:** `src/storage/persistence/persist_result_handler_impl.cpp`
**Total Keywords:** 128

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `AddCacheMissCount`

```
            cached.notify_all();
            VirtualStore::AddCacheMissCount();
        } else if (expect == ObjCached::kDownloading) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `AddRequestCount`

```
        if (cached.compare_exchange_strong(expect, ObjCached::kDownloading)) {
            VirtualStore::AddRequestCount();
            std::string re...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `admin_statement`

```

import admin_statement;

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `atomic`

```
        ObjCached expect = ObjCached::kNotCached;
        std::atomic<ObjCached> &cached = result.obj_stat_->cached_;
        if (cached.compare_excha...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `cached`

```
        ObjCached expect = ObjCached::kNotCached;
        std::atomic<ObjCached> &cached = result.obj_stat_->cached_;
        if (cached.compare_excha...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `cached_`

```
        ObjCached expect = ObjCached::kNotCached;
        std::atomic<ObjCached> &cached = result.obj_stat_->cached_;
        if (cached.compare_excha...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `compare_exchange_strong`

```
        std::atomic<ObjCached> &cached = result.obj_stat_->cached_;
        if (cached.compare_exchange_strong(expect, ObjCached::kDownloading)) {
   ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `const`

```

void PersistResultHandler::HandleWriteResult(const PersistWriteResult &result) {
    for (const std::string &persist_key : result.persist_keys_) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## D

### `DeleteFileBG`

```
        std::string drop_path = pm_->GetObjPath(drop_key);
        VirtualStore::DeleteFileBG(drop_path);
    }
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `DownloadObject`

```
            LOG_TRACE(fmt::format("GetObjCache download object {}.", read_path));
            VirtualStore::DownloadObject(read_path, result.obj_addr_...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `done`

```
            VirtualStore::DownloadObject(read_path, result.obj_addr_.obj_key_);
            LOG_TRACE(fmt::format("GetObjCache download object {} done...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `download`

```
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result.obj_addr_.obj_key_);
            LOG_TRACE(fm...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `downloading`

```
        } else if (expect == ObjCached::kDownloading) {
            LOG_TRACE(fmt::format("GetObjCache waiting downloading object {}", result.obj_addr...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `drop_from_remote_keys_`

```
    }
    for (const std::string &drop_key : result.drop_from_remote_keys_) {
        std::string drop_path = pm_->GetObjPath(drop_key);
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `drop_key`

```
    }
    for (const std::string &drop_key : result.drop_keys_) {
        std::string drop_path = pm_->GetObjPath(drop_key);
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `drop_keys_`

```
    }
    for (const std::string &drop_key : result.drop_keys_) {
        std::string drop_path = pm_->GetObjPath(drop_key);
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `drop_path`

```
    for (const std::string &drop_key : result.drop_keys_) {
        std::string drop_path = pm_->GetObjPath(drop_key);
        VirtualStore::DeleteFil...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `else`

```
            VirtualStore::AddCacheMissCount();
        } else if (expect == ObjCached::kDownloading) {
            LOG_TRACE(fmt::format("GetObjCache ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `expect`

```
    if (result.obj_stat_ != nullptr) {
        ObjCached expect = ObjCached::kNotCached;
        std::atomic<ObjCached> &cached = result.obj_stat_->ca...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `finish`

```
            cached.wait(ObjCached::kDownloading);
            LOG_TRACE(fmt::format("GetObjCache finish waiting object {}", result.obj_addr_.obj_key_)...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `fmt`

```
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result.obj_addr_.obj_key_);
            LOG_TRACE(fm...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `format`

```
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result.obj_addr_.obj_key_);
            LOG_TRACE(fm...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## G

### `GetObjCache`

```
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result.obj_addr_.obj_key_);
            LOG_TRACE(fm...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `GetObjPath`

```
    for (const std::string &persist_key : result.persist_keys_) {
        std::string persist_path = pm_->GetObjPath(persist_key);
        if (Infinit...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `GetServerRole`

```
        std::string persist_path = pm_->GetObjPath(persist_key);
        if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader or
     ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## H

### `HandleReadResult`

```

ObjAddr PersistResultHandler::HandleReadResult(const PersistReadResult &result) {
    if (result.obj_stat_ != nullptr) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `HandleWriteResult`

```

void PersistResultHandler::HandleWriteResult(const PersistWriteResult &result) {
    for (const std::string &persist_key : result.persist_keys_) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `InfinityContext`

```
        std::string persist_path = pm_->GetObjPath(persist_key);
        if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader or
     ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `import`

```

import :persist_result_handler;
import :infinity_exception;
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:persist_result_handler.impl;

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `infinity_context`

```
import :virtual_store;
import :infinity_context;
import :peer_task;
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:persist_result_handler.impl;

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `infinity_exception`

```
import :persist_result_handler;
import :infinity_exception;
import :virtual_store;
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `instance`

```
        std::string persist_path = pm_->GetObjPath(persist_key);
        if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader or
     ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `LOG_TRACE`

```
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result.obj_addr_.obj_key_);
            LOG_TRACE(fm...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `logger`

```
import :peer_task;
import :logger;
import :obj_status;
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## N

### `NodeRole`

```
        std::string persist_path = pm_->GetObjPath(persist_key);
        if (InfinityContext::instance().GetServerRole() == NodeRole::kLeader or
     ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `notify_all`

```
            cached.store(ObjCached::kCached);
            cached.notify_all();
            VirtualStore::AddCacheMissCount();
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `nullptr`

```
ObjAddr PersistResultHandler::HandleReadResult(const PersistReadResult &result) {
    if (result.obj_stat_ != nullptr) {
        ObjCached expect = Ob...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## O

### `ObjAddr`

```

ObjAddr PersistResultHandler::HandleReadResult(const PersistReadResult &result) {
    if (result.obj_stat_ != nullptr) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `ObjCached`

```
    if (result.obj_stat_ != nullptr) {
        ObjCached expect = ObjCached::kNotCached;
        std::atomic<ObjCached> &cached = result.obj_stat_->ca...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `obj_addr_`

```
            VirtualStore::AddRequestCount();
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result....
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `obj_key_`

```
            VirtualStore::AddRequestCount();
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result....
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `obj_stat_`

```
ObjAddr PersistResultHandler::HandleReadResult(const PersistReadResult &result) {
    if (result.obj_stat_ != nullptr) {
        ObjCached expect = Ob...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `obj_status`

```
import :logger;
import :obj_status;

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `object`

```
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result.obj_addr_.obj_key_);
            LOG_TRACE(fm...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## P

### `PersistReadResult`

```

ObjAddr PersistResultHandler::HandleReadResult(const PersistReadResult &result) {
    if (result.obj_stat_ != nullptr) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `PersistResultHandler`

```

void PersistResultHandler::HandleWriteResult(const PersistWriteResult &result) {
    for (const std::string &persist_key : result.persist_keys_) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `PersistWriteResult`

```

void PersistResultHandler::HandleWriteResult(const PersistWriteResult &result) {
    for (const std::string &persist_key : result.persist_keys_) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `peer_task`

```
import :infinity_context;
import :peer_task;
import :logger;
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `persist_key`

```
void PersistResultHandler::HandleWriteResult(const PersistWriteResult &result) {
    for (const std::string &persist_key : result.persist_keys_) {
   ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `persist_keys_`

```
void PersistResultHandler::HandleWriteResult(const PersistWriteResult &result) {
    for (const std::string &persist_key : result.persist_keys_) {
   ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `persist_path`

```
    for (const std::string &persist_key : result.persist_keys_) {
        std::string persist_path = pm_->GetObjPath(persist_key);
        if (Infinit...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `persist_result_handler`

```

module infinity_core:persist_result_handler.impl;

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `persistence_manager`

```
            VirtualStore::AddRequestCount();
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result....
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `pm_`

```
    for (const std::string &persist_key : result.persist_keys_) {
        std::string persist_path = pm_->GetObjPath(persist_key);
        if (Infinit...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## R

### `RemoveObject`

```
            InfinityContext::instance().GetServerRole() == NodeRole::kStandalone) {
            VirtualStore::RemoveObject(drop_key);
        }
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `read_path`

```
            VirtualStore::AddRequestCount();
            std::string read_path = InfinityContext::instance().persistence_manager()->GetObjPath(result....
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `result`

```

module infinity_core:persist_result_handler.impl;

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `return`

```
    }
    return result.obj_addr_;
}
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `store`

```
import :infinity_exception;
import :virtual_store;
import :infinity_context;
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `string`

```
void PersistResultHandler::HandleWriteResult(const PersistWriteResult &result) {
    for (const std::string &persist_key : result.persist_keys_) {
   ...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `UploadObject`

```
            InfinityContext::instance().GetServerRole() == NodeRole::kStandalone) {
            VirtualStore::UploadObject(persist_path, persist_key);...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `VirtualStore`

```
            InfinityContext::instance().GetServerRole() == NodeRole::kStandalone) {
            VirtualStore::UploadObject(persist_path, persist_key);...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `virtual_store`

```
import :infinity_exception;
import :virtual_store;
import :infinity_context;
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `void`

```

void PersistResultHandler::HandleWriteResult(const PersistWriteResult &result) {
    for (const std::string &persist_key : result.persist_keys_) {
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `wait`

```
        } else if (expect == ObjCached::kDownloading) {
            LOG_TRACE(fmt::format("GetObjCache waiting downloading object {}", result.obj_addr...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `waiting`

```
        } else if (expect == ObjCached::kDownloading) {
            LOG_TRACE(fmt::format("GetObjCache waiting downloading object {}", result.obj_addr...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](persist_result_handler_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
