# Keywords Index: global_resource_usage.h

**Source:** `src/parser/stats/global_resource_usage.h`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `activate`

```
#else
        return "Not activate";
#endif
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `allocate`

```
        std::unique_lock<std::mutex> unique_locker(raw_memory_mutex_);
        return "allocate count: " + std::to_string(raw_memory_map_.size()) + ",...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `atomic_bool`

```
private:
    static std::atomic_bool initialized_;

```

[↑ Back to docs](global_resource_usage_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `class`

```

class GlobalResourceUsage {
public:
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `const`

```

    static inline void IncrObjectCount(const std::string &key) {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `count`

```
        }
        object_count_ = 0;
        raw_memory_count_ = 0;
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## D

### `DecrObjectCount`

```

    static void DecrObjectCount(const std::string &key) {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `DecrRawMemCount`

```

    static void DecrRawMemCount(const std::string &key) {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `else`

```
        return object_count_;
#else
        return 0;
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## F

### `false`

```
            raw_memory_count_ = 0;
            initialized_ = false;
        }
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## G

### `GetObjectClones`

```

    static std::unordered_map<std::string, int64_t> GetObjectClones() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `GetObjectCount`

```

    static int64_t GetObjectCount() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `GetObjectCountInfo`

```

    static std::string GetObjectCountInfo() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `GetRawMemoryClone`

```

    static std::unordered_map<std::string, int64_t> GetRawMemoryClone() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `GetRawMemoryCount`

```

    static int64_t GetRawMemoryCount() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `GetRawMemoryInfo`

```

    static std::string GetRawMemoryInfo() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `GlobalResourceUsage`

```

class GlobalResourceUsage {
public:
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## I

### `INFINITY_STATS`

```
    static inline void Init() {
#ifdef INFINITY_STATS
        if (initialized_) {
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `IncrObjectCount`

```

    static inline void IncrObjectCount(const std::string &key) {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `IncrRawMemCount`

```

    static void IncrRawMemCount(const std::string &key) {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `Init`

```
public:
    static inline void Init() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `ifdef`

```
    static inline void Init() {
#ifdef INFINITY_STATS
        if (initialized_) {
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `initialized_`

```
#ifdef INFINITY_STATS
        if (initialized_) {
            return;
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `inline`

```
public:
    static inline void Init() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `int64_t`

```

    static int64_t GetObjectCount() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `key`

```

    static inline void IncrObjectCount(const std::string &key) {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](global_resource_usage_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `mutex`

```
#ifdef INFINITY_STATS
        std::unique_lock<std::mutex> unique_locker(object_mutex_);
        ++object_map_[key];
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## N

### `Not`

```
#else
        return "Not activate";
#endif
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## O

### `object_count_`

```
        }
        object_count_ = 0;
        raw_memory_count_ = 0;
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `object_map_`

```
        std::unique_lock<std::mutex> unique_locker(object_mutex_);
        ++object_map_[key];
        ++object_count_;
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `object_mutex_`

```
#ifdef INFINITY_STATS
        std::unique_lock<std::mutex> unique_locker(object_mutex_);
        ++object_map_[key];
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `private`

```

private:
    static std::atomic_bool initialized_;
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `public`

```
class GlobalResourceUsage {
public:
    static inline void Init() {
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## R

### `raw_memory_count_`

```
        object_count_ = 0;
        raw_memory_count_ = 0;
        initialized_ = true;
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `raw_memory_map_`

```
        ++raw_memory_count_;
        ++raw_memory_map_[key];
#endif
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `raw_memory_mutex_`

```
#ifdef INFINITY_STATS
        std::unique_lock<std::mutex> unique_locker(raw_memory_mutex_);
        ++raw_memory_count_;
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `return`

```
        if (initialized_) {
            return;
        }
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `size`

```
        std::unique_lock<std::mutex> unique_locker(raw_memory_mutex_);
        return "allocate count: " + std::to_string(raw_memory_map_.size()) + ",...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `static`

```
public:
    static inline void Init() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `string`

```

    static inline void IncrObjectCount(const std::string &key) {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `to_string`

```
        std::unique_lock<std::mutex> unique_locker(object_mutex_);
        return std::to_string(object_count_);
#else
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `total_size`

```
        std::unique_lock<std::mutex> unique_locker(raw_memory_mutex_);
        return "allocate count: " + std::to_string(raw_memory_map_.size()) + ",...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `true`

```
        raw_memory_count_ = 0;
        initialized_ = true;
#endif
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## U

### `UnInit`

```

    static inline void UnInit() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `unique_lock`

```
#ifdef INFINITY_STATS
        std::unique_lock<std::mutex> unique_locker(object_mutex_);
        ++object_map_[key];
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `unique_locker`

```
#ifdef INFINITY_STATS
        std::unique_lock<std::mutex> unique_locker(object_mutex_);
        ++object_map_[key];
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `unordered_map`

```

    static std::unordered_map<std::string, int64_t> GetObjectClones() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `void`

```
public:
    static inline void Init() {
#ifdef INFINITY_STATS
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](global_resource_usage_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](global_resource_usage_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
