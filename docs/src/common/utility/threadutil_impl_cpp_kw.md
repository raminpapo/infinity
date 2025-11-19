# Keywords Index: threadutil_impl.cpp

**Source:** `src/common/utility/threadutil_impl.cpp`
**Total Keywords:** 134

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `auto`

```
namespace mac {
const auto SYSCTL_CORE_COUNT = "machdep.cpu.core_count";

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `binding`

```
    }
    // printf("binding to core %d\n", core);
    thread_affinity_policy_data_t policy = {core};
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `bool`

```

bool ThreadUtil::pin(std::thread &thread, const u16 cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `break`

```
        if (CPU_ISSET(core, cpu_set))
            break;
    }
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `CPU_ISSET`

```

inline int CPU_ISSET(int num, cpu_set_t *cs) { return (cs->count & (1 << num)); }

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `CPU_SET`

```

inline void CPU_SET(int num, cpu_set_t *cs) { cs->count |= (1 << num); }

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `CPU_ZERO`

```

inline void CPU_ZERO(cpu_set_t *cs) { cs->count = 0; }

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `Can`

```
    if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
        std::cerr << "Can not pin thread!" << std::endl;
 ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `cerr`

```
    if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
        std::cerr << "Can not pin thread!" << std::endl;
 ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `const`

```
namespace mac {
const auto SYSCTL_CORE_COUNT = "machdep.cpu.core_count";

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `core`

```

module infinity_core:threadutil.impl;

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `core_count`

```
namespace mac {
const auto SYSCTL_CORE_COUNT = "machdep.cpu.core_count";

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `count`

```
namespace mac {
const auto SYSCTL_CORE_COUNT = "machdep.cpu.core_count";

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `cpu`

```
namespace mac {
const auto SYSCTL_CORE_COUNT = "machdep.cpu.core_count";

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `cpu_id`

```

bool ThreadUtil::pin(std::thread &thread, const u16 cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `cpu_set`

```

struct cpu_set_t {
    uint32_t count;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `cpu_set_t`

```

struct cpu_set_t {
    uint32_t count;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `cpu_size`

```

inline int pthread_setaffinity_np(pthread_t thread, size_t cpu_size, cpu_set_t *cpu_set) {
    thread_port_t mach_thread;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `cpuset`

```
#if defined(__APPLE__)
    mac::cpu_set_t cpuset;
    CPU_ZERO(&cpuset);
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## D

### `defined`

```
bool ThreadUtil::pin(std::thread &thread, const u16 cpu_id) {
#if defined(__APPLE__)
    mac::cpu_set_t cpuset;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `else`

```
    return true;
#else
    cpu_set_t cpu_set;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `endif`

```
#include <sys/sysctl.h>
#endif

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `endl`

```
    if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
        std::cerr << "Can not pin thread!" << std::endl;
 ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `error`

```
    if (ret) {
        printf("error while get core count %d\n", ret);
        return -1;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## F

### `false`

```
        std::cerr << "Can not pin thread!" << std::endl;
        return false;
    }
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## G

### `get`

```

inline int sched_getaffinity(pid_t, size_t, cpu_set_t *cpu_set) {
    int32_t core_count = 0;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `ifdef`

```

#ifdef __APPLE__
#include <mach/mach_init.h>
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `import`

```

import :threadutil;

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `include`

```

#include <pthread.h>

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:threadutil.impl;

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:threadutil.impl;

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `inline`

```

inline void CPU_ZERO(cpu_set_t *cs) { cs->count = 0; }

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `int`

```
struct cpu_set_t {
    uint32_t count;
};
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `int32_t`

```
struct cpu_set_t {
    uint32_t count;
};
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `len`

```
    int32_t core_count = 0;
    size_t len = sizeof(core_count);
    int ret = sysctlbyname(SYSCTL_CORE_COUNT, &core_count, &len, 0, 0);
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## M

### `mac`

```
#ifdef __APPLE__
#include <mach/mach_init.h>
#include <mach/thread_act.h>
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `mach`

```
#ifdef __APPLE__
#include <mach/mach_init.h>
#include <mach/thread_act.h>
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `mach_init`

```
#ifdef __APPLE__
#include <mach/mach_init.h>
#include <mach/thread_act.h>
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `mach_thread`

```
inline int pthread_setaffinity_np(pthread_t thread, size_t cpu_size, cpu_set_t *cpu_set) {
    thread_port_t mach_thread;
    int core = 0;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `machdep`

```
namespace mac {
const auto SYSCTL_CORE_COUNT = "machdep.cpu.core_count";

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `native_handle`

```
    CPU_SET(cpu_id, &cpuset);
    auto nh = thread.native_handle();
    mac::pthread_setaffinity_np(nh, sizeof(mac::cpu_set_t), &cpuset);
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `num`

```

inline void CPU_SET(int num, cpu_set_t *cs) { cs->count |= (1 << num); }

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `pid_t`

```

inline int sched_getaffinity(pid_t, size_t, cpu_set_t *cpu_set) {
    int32_t core_count = 0;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `pin`

```

bool ThreadUtil::pin(std::thread &thread, const u16 cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `policy`

```
#include <mach/thread_act.h>
#include <mach/thread_policy.h>
#include <sys/sysctl.h>
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `printf`

```
    if (ret) {
        printf("error while get core count %d\n", ret);
        return -1;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `pthread`

```

#include <pthread.h>

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `pthread_mach_thread_np`

```
    thread_affinity_policy_data_t policy = {core};
    mach_thread = pthread_mach_thread_np(thread);
    thread_policy_set(mach_thread, THREAD_AFFINIT...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `pthread_setaffinity_np`

```

inline int pthread_setaffinity_np(pthread_t thread, size_t cpu_size, cpu_set_t *cpu_set) {
    thread_port_t mach_thread;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `pthread_t`

```

inline int pthread_setaffinity_np(pthread_t thread, size_t cpu_size, cpu_set_t *cpu_set) {
    thread_port_t mach_thread;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `ret`

```

inline int CPU_ISSET(int num, cpu_set_t *cs) { return (cs->count & (1 << num)); }

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `return`

```

inline int CPU_ISSET(int num, cpu_set_t *cs) { return (cs->count & (1 << num)); }

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## S

### `SYSCTL_CORE_COUNT`

```
namespace mac {
const auto SYSCTL_CORE_COUNT = "machdep.cpu.core_count";

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `sched_getaffinity`

```

inline int sched_getaffinity(pid_t, size_t, cpu_set_t *cpu_set) {
    int32_t core_count = 0;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `size_t`

```

inline int sched_getaffinity(pid_t, size_t, cpu_set_t *cpu_set) {
    int32_t core_count = 0;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `sizeof`

```
    int32_t core_count = 0;
    size_t len = sizeof(core_count);
    int ret = sysctlbyname(SYSCTL_CORE_COUNT, &core_count, &len, 0, 0);
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `std`

```

bool ThreadUtil::pin(std::thread &thread, const u16 cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `struct`

```

struct cpu_set_t {
    uint32_t count;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `sys`

```
#include <mach/thread_policy.h>
#include <sys/sysctl.h>
#endif
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `sysctl`

```
#include <mach/thread_policy.h>
#include <sys/sysctl.h>
#endif
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `sysctlbyname`

```
    size_t len = sizeof(core_count);
    int ret = sysctlbyname(SYSCTL_CORE_COUNT, &core_count, &len, 0, 0);
    if (ret) {
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## T

### `THREAD_AFFINITY_POLICY`

```
    mach_thread = pthread_mach_thread_np(thread);
    thread_policy_set(mach_thread, THREAD_AFFINITY_POLICY, (thread_policy_t)&policy, 1);
    return ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `ThreadUtil`

```

bool ThreadUtil::pin(std::thread &thread, const u16 cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `thread`

```

#include <pthread.h>

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `thread_act`

```
#include <mach/mach_init.h>
#include <mach/thread_act.h>
#include <mach/thread_policy.h>
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `thread_affinity_policy_data_t`

```
    // printf("binding to core %d\n", core);
    thread_affinity_policy_data_t policy = {core};
    mach_thread = pthread_mach_thread_np(thread);
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `thread_policy`

```
#include <mach/thread_act.h>
#include <mach/thread_policy.h>
#include <sys/sysctl.h>
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `thread_policy_set`

```
    mach_thread = pthread_mach_thread_np(thread);
    thread_policy_set(mach_thread, THREAD_AFFINITY_POLICY, (thread_policy_t)&policy, 1);
    return ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `thread_policy_t`

```
    mach_thread = pthread_mach_thread_np(thread);
    thread_policy_set(mach_thread, THREAD_AFFINITY_POLICY, (thread_policy_t)&policy, 1);
    return ...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `thread_port_t`

```
inline int pthread_setaffinity_np(pthread_t thread, size_t cpu_size, cpu_set_t *cpu_set) {
    thread_port_t mach_thread;
    int core = 0;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `threadutil`

```

module infinity_core:threadutil.impl;

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `true`

```
    mac::pthread_setaffinity_np(nh, sizeof(mac::cpu_set_t), &cpuset);
    return true;
#else
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `u16`

```

bool ThreadUtil::pin(std::thread &thread, const u16 cpu_id) {
#if defined(__APPLE__)
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `uint32_t`

```
struct cpu_set_t {
    uint32_t count;
};
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `void`

```

inline void CPU_ZERO(cpu_set_t *cs) { cs->count = 0; }

```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `while`

```
    if (ret) {
        printf("error while get core count %d\n", ret);
        return -1;
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](threadutil_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
