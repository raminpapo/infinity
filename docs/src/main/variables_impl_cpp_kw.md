# Keywords Index: variables_impl.cpp

**Source:** `src/main/variables_impl.cpp`
**Total Keywords:** 111

---


## A

### `ACTIVE_TXN_COUNT_VAR_NAME`

```
    global_name_map_[UNUSED_BUFFER_OBJECT_COUNT_VAR_NAME.data()] = GlobalVariable::kUnusedBufferObjectCount;
    global_name_map_[ACTIVE_TXN_COUNT_VAR...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `ACTIVE_WAL_FILENAME_VAR_NAME`

```
    global_name_map_[TOTAL_ROLLBACK_COUNT_VAR_NAME.data()] = GlobalVariable::kTotalRollbackCount;
    global_name_map_[ACTIVE_WAL_FILENAME_VAR_NAME.da...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `auto`

```
GlobalVariable VarUtil::GetGlobalVarByName(const std::string &variable_name) {
    auto it = global_name_map_.find(variable_name);
    if (it != globa...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `BG_TASK_COUNT_VAR_NAME`

```
    global_name_map_[PROFILE_RECORD_CAPACITY_VAR_NAME.data()] = GlobalVariable::kProfileRecordCapacity;
    global_name_map_[BG_TASK_COUNT_VAR_NAME.da...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `BUFFER_OBJECT_COUNT_VAR_NAME`

```
    global_name_map_[NEXT_TXN_ID_VAR_NAME.data()] = GlobalVariable::kNextTxnID;
    global_name_map_[BUFFER_OBJECT_COUNT_VAR_NAME.data()] = GlobalVari...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `BUFFER_USAGE_VAR_NAME`

```
    global_name_map_[SESSION_COUNT_VAR_NAME.data()] = GlobalVariable::kSessionCount;
    global_name_map_[BUFFER_USAGE_VAR_NAME.data()] = GlobalVariab...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## C

### `CACHE_RESULT_CAPACITY_OPTION_NAME`

```
    global_name_map_[RESULT_CACHE_OPTION_NAME.data()] = GlobalVariable::kResultCache;
    global_name_map_[CACHE_RESULT_CAPACITY_OPTION_NAME.data()] =...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `CACHE_RESULT_NUM_VAR_NAME`

```
    global_name_map_[CACHE_RESULT_CAPACITY_OPTION_NAME.data()] = GlobalVariable::kCacheResultCapacity;
    global_name_map_[CACHE_RESULT_NUM_VAR_NAME....
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `CONNECTED_TS_VAR_NAME`

```
    session_name_map_[TOTAL_ROLLBACK_COUNT_VAR_NAME.data()] = SessionVariable::kTotalRollbackCount;
    session_name_map_[CONNECTED_TS_VAR_NAME.data()...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `CPU_USAGE_VAR_NAME`

```
    global_name_map_[OPEN_FILE_COUNT_VAR_NAME.data()] = GlobalVariable::kOpenFileCount;
    global_name_map_[CPU_USAGE_VAR_NAME.data()] = GlobalVariab...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `CURRENT_TS_VAR_NAME`

```
    global_name_map_[ACTIVE_TXN_COUNT_VAR_NAME.data()] = GlobalVariable::kActiveTxnCount;
    global_name_map_[CURRENT_TS_VAR_NAME.data()] = GlobalVar...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `const`

```

GlobalVariable VarUtil::GetGlobalVarByName(const std::string &variable_name) {
    auto it = global_name_map_.find(variable_name);
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## D

### `DISK_CACHE_MISS_VAR_NAME`

```
    global_name_map_[MEMORY_CACHE_MISS_VAR_NAME.data()] = GlobalVariable::kMemoryCacheMiss;
    global_name_map_[DISK_CACHE_MISS_VAR_NAME.data()] = Gl...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `data`

```
void VarUtil::InitVariablesMap() {
    global_name_map_[QUERY_COUNT_VAR_NAME.data()] = GlobalVariable::kQueryCount;
    global_name_map_[SESSION_COUNT...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `default_values`

```
import :variables;
import :default_values;

```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## E

### `ENABLE_PROFILE_VAR_NAME`

```
    global_name_map_[DISK_CACHE_MISS_VAR_NAME.data()] = GlobalVariable::kDiskCacheMiss;
    global_name_map_[ENABLE_PROFILE_VAR_NAME.data()] = GlobalV...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `end`

```
    auto it = global_name_map_.find(variable_name);
    if (it != global_name_map_.end()) {
        return it->second;
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## F

### `FOLLOWER_NUMBER_VAR_NAME`

```
    global_name_map_["jeprof"] = GlobalVariable::kJeProf;
    global_name_map_[FOLLOWER_NUMBER_VAR_NAME.data()] = GlobalVariable::kFollowerNum;
    gl...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `find`

```
GlobalVariable VarUtil::GetGlobalVarByName(const std::string &variable_name) {
    auto it = global_name_map_.find(variable_name);
    if (it != globa...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## G

### `GetGlobalVarByName`

```

GlobalVariable VarUtil::GetGlobalVarByName(const std::string &variable_name) {
    auto it = global_name_map_.find(variable_name);
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `GetSessionVarByName`

```

SessionVariable VarUtil::GetSessionVarByName(const std::string &variable_name) {
    if (auto it = session_name_map_.find(variable_name); it != sessi...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `GlobalVariable`

```
void VarUtil::InitVariablesMap() {
    global_name_map_[QUERY_COUNT_VAR_NAME.data()] = GlobalVariable::kQueryCount;
    global_name_map_[SESSION_COUNT...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `global_name_map_`

```
void VarUtil::InitVariablesMap() {
    global_name_map_[QUERY_COUNT_VAR_NAME.data()] = GlobalVariable::kQueryCount;
    global_name_map_[SESSION_COUNT...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `InitVariablesMap`

```

void VarUtil::InitVariablesMap() {
    global_name_map_[QUERY_COUNT_VAR_NAME.data()] = GlobalVariable::kQueryCount;
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `import`

```

import :variables;
import :default_values;
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:variables.impl;

```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:variables.impl;

```

[↑ Back to docs](variables_impl_cpp_docs.md)


## J

### `jeprof`

```
    global_name_map_[CPU_USAGE_VAR_NAME.data()] = GlobalVariable::kCPUUsage;
    global_name_map_["jeprof"] = GlobalVariable::kJeProf;
    global_name...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](variables_impl_cpp_docs.md)


## M

### `MEMORY_CACHE_MISS_VAR_NAME`

```
    global_name_map_[CACHE_RESULT_NUM_VAR_NAME.data()] = GlobalVariable::kCacheResultNum;
    global_name_map_[MEMORY_CACHE_MISS_VAR_NAME.data()] = Gl...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `module`

```

module infinity_core:variables.impl;

```

[↑ Back to docs](variables_impl_cpp_docs.md)


## N

### `NEXT_TXN_ID_VAR_NAME`

```
    global_name_map_[SCHEDULE_POLICY_VAR_NAME.data()] = GlobalVariable::kSchedulePolicy;
    global_name_map_[NEXT_TXN_ID_VAR_NAME.data()] = GlobalVar...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## O

### `OPEN_FILE_COUNT_VAR_NAME`

```
    global_name_map_[SYSTEM_MEMORY_USAGE_VAR_NAME.data()] = GlobalVariable::kSystemMemoryUsage;
    global_name_map_[OPEN_FILE_COUNT_VAR_NAME.data()] ...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## P

### `PROFILE_RECORD_CAPACITY_VAR_NAME`

```
    global_name_map_[ACTIVE_WAL_FILENAME_VAR_NAME.data()] = GlobalVariable::kActiveWALFilename;
    global_name_map_[PROFILE_RECORD_CAPACITY_VAR_NAME....
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## Q

### `QUERY_COUNT_VAR_NAME`

```
void VarUtil::InitVariablesMap() {
    global_name_map_[QUERY_COUNT_VAR_NAME.data()] = GlobalVariable::kQueryCount;
    global_name_map_[SESSION_COUNT...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## R

### `RESULT_CACHE_OPTION_NAME`

```
    global_name_map_[FOLLOWER_NUMBER_VAR_NAME.data()] = GlobalVariable::kFollowerNum;
    global_name_map_[RESULT_CACHE_OPTION_NAME.data()] = GlobalVa...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `RUNNING_BG_TASK_VAR_NAME`

```
    global_name_map_[BG_TASK_COUNT_VAR_NAME.data()] = GlobalVariable::kBackgroundTaskCount;
    global_name_map_[RUNNING_BG_TASK_VAR_NAME.data()] = Gl...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `RUNNING_COMPACT_TASK_VAR_NAME`

```
    global_name_map_[RUNNING_BG_TASK_VAR_NAME.data()] = GlobalVariable::kRunningBGTask;
    global_name_map_[RUNNING_COMPACT_TASK_VAR_NAME.data()] = G...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `return`

```
    if (it != global_name_map_.end()) {
        return it->second;
    }
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## S

### `SCHEDULE_POLICY_VAR_NAME`

```
    global_name_map_[BUFFER_USAGE_VAR_NAME.data()] = GlobalVariable::kBufferPoolUsage;
    global_name_map_[SCHEDULE_POLICY_VAR_NAME.data()] = GlobalV...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `SESSION_COUNT_VAR_NAME`

```
    global_name_map_[QUERY_COUNT_VAR_NAME.data()] = GlobalVariable::kQueryCount;
    global_name_map_[SESSION_COUNT_VAR_NAME.data()] = GlobalVariable:...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `SYSTEM_MEMORY_USAGE_VAR_NAME`

```
    global_name_map_[RUNNING_COMPACT_TASK_VAR_NAME.data()] = GlobalVariable::kRunningCompactTask;
    global_name_map_[SYSTEM_MEMORY_USAGE_VAR_NAME.da...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `SessionVariable`

```

    session_name_map_[QUERY_COUNT_VAR_NAME.data()] = SessionVariable::kQueryCount;
    session_name_map_[TOTAL_COMMIT_COUNT_VAR_NAME.data()] = Sessio...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `second`

```
    if (it != global_name_map_.end()) {
        return it->second;
    }
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `session_name_map_`

```

    session_name_map_[QUERY_COUNT_VAR_NAME.data()] = SessionVariable::kQueryCount;
    session_name_map_[TOTAL_COMMIT_COUNT_VAR_NAME.data()] = Sessio...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `string`

```

std::unordered_map<std::string, GlobalVariable> VarUtil::global_name_map_;
std::unordered_map<std::string, SessionVariable> VarUtil::session_name_map...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## T

### `TOTAL_COMMIT_COUNT_VAR_NAME`

```
    global_name_map_[CURRENT_TS_VAR_NAME.data()] = GlobalVariable::kCurrentTs;
    global_name_map_[TOTAL_COMMIT_COUNT_VAR_NAME.data()] = GlobalVariab...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `TOTAL_ROLLBACK_COUNT_VAR_NAME`

```
    global_name_map_[TOTAL_COMMIT_COUNT_VAR_NAME.data()] = GlobalVariable::kTotalCommitCount;
    global_name_map_[TOTAL_ROLLBACK_COUNT_VAR_NAME.data(...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## U

### `UNUSED_BUFFER_OBJECT_COUNT_VAR_NAME`

```
    global_name_map_[BUFFER_OBJECT_COUNT_VAR_NAME.data()] = GlobalVariable::kBufferedObjectCount;
    global_name_map_[UNUSED_BUFFER_OBJECT_COUNT_VAR_...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `unordered_map`

```

std::unordered_map<std::string, GlobalVariable> VarUtil::global_name_map_;
std::unordered_map<std::string, SessionVariable> VarUtil::session_name_map...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## V

### `VarUtil`

```

void VarUtil::InitVariablesMap() {
    global_name_map_[QUERY_COUNT_VAR_NAME.data()] = GlobalVariable::kQueryCount;
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `variable_name`

```

GlobalVariable VarUtil::GetGlobalVarByName(const std::string &variable_name) {
    auto it = global_name_map_.find(variable_name);
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `variables`

```

module infinity_core:variables.impl;

```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `void`

```

void VarUtil::InitVariablesMap() {
    global_name_map_[QUERY_COUNT_VAR_NAME.data()] = GlobalVariable::kQueryCount;
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](variables_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](variables_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
