# Keywords Index: resource_manager.cppm

**Source:** `src/main/resource_manager.cppm`
**Total Keywords:** 96

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `atomic_uint64_t`

```
private:
    std::atomic_uint64_t total_cpu_count_;
    std::atomic_uint64_t total_memory_;
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `class`

```

export class ResourceManager : public Singleton<ResourceManager> {
public:
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `cpu_count`

```
public:
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## D

### `DecrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::DecrObjectCount("ResourceManager");
#endif
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## E

### `each`

```
    inline u64 GetMemoryResource() {
        // Get 16MB each time
        return GetMemoryResource(16 * 1024 * 1024);
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `endif`

```
        GlobalResourceUsage::IncrObjectCount("ResourceManager");
#endif
    }
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `explicit`

```
public:
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `export`

```

export module infinity_core:resource_manager;

```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## G

### `Get`

```

    inline u64 GetCpuResource(u64 cpu_count) {
        total_cpu_count_ -= cpu_count;
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `GetCpuResource`

```

    inline u64 GetCpuResource(u64 cpu_count) {
        total_cpu_count_ -= cpu_count;
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `GetMemoryResource`

```

    inline u64 GetMemoryResource(u64 memory_size) {
        total_memory_ -= memory_size;
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `GlobalResourceUsage`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ResourceManager");
#endif
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `global_resource_usage`

```

import global_resource_usage;

```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## H

### `hardware_concurrency`

```
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), hardware...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `hardware_concurrency_`

```
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), hardware...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), hardware_concurrency_(std::thread::hardware_concurrency()) {
#ifdef INFINITY...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `IncrObjectCount`

```
#ifdef INFINITY_DEBUG
        GlobalResourceUsage::IncrObjectCount("ResourceManager");
#endif
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `ifdef`

```
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), hardware_concurrency_(std::thread::hardware_concurrency()) {
#ifdef INFINITY...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `import`

```

import :singleton;
import :infinity_type;
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `infinity`

```

export module infinity_core:resource_manager;

```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:resource_manager;

```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `infinity_type`

```
import :singleton;
import :infinity_type;

```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `inline`

```

    inline u64 GetCpuResource(u64 cpu_count) {
        total_cpu_count_ -= cpu_count;
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](resource_manager_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `memory_size`

```

    inline u64 GetMemoryResource(u64 memory_size) {
        total_memory_ -= memory_size;
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `module`

```

export module infinity_core:resource_manager;

```

[↑ Back to docs](resource_manager_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `private`

```

private:
    std::atomic_uint64_t total_cpu_count_;
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `public`

```

export class ResourceManager : public Singleton<ResourceManager> {
public:
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## R

### `ResourceManager`

```

export class ResourceManager : public Singleton<ResourceManager> {
public:
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `resource_manager`

```

export module infinity_core:resource_manager;

```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `return`

```
        total_cpu_count_ -= cpu_count;
        return cpu_count;
    }
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `Singleton`

```

export class ResourceManager : public Singleton<ResourceManager> {
public:
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `singleton`

```

import :singleton;
import :infinity_type;
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](resource_manager_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `thread`

```
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), hardware...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `time`

```
    inline u64 GetMemoryResource() {
        // Get 16MB each time
        return GetMemoryResource(16 * 1024 * 1024);
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `total_cpu_count`

```
public:
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `total_cpu_count_`

```
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), hardware...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `total_memory`

```
public:
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `total_memory_`

```
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), hardware...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `u64`

```
public:
    explicit ResourceManager(u64 total_cpu_count, u64 total_memory)
        : total_cpu_count_(total_cpu_count), total_memory_(total_memory), ...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](resource_manager_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](resource_manager_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
