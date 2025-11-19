# Keywords Index: system_info_impl.cpp

**Source:** `src/metrics/system_info_impl.cpp`
**Total Keywords:** 315

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `actual_free`

```
    u64 kern = vmstat.inactive_count * page_size;
    u64 actual_free = free + kern;
    u64 actual_used = used - kern;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `actual_used`

```
    u64 actual_free = free + kern;
    u64 actual_used = used - kern;
    return (i64)(actual_free + actual_used) / 1024;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `all`

```
        if (task != self) {
            mach_port_deallocate(self, task);
        }
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `auto`

```
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO64, (host_info_t)&vmstat, &c...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `break`

```
                p++;
                break;
            }
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `buffer`

```

    std::unique_ptr<char[]> buffer(new char[static_cast<size_t>(rv)]);
    rv = proc_pidinfo(pid, PROC_PIDLISTFDS, 0, buffer.get(), rv);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `CPUUsage`

```

f64 SystemInfo::CPUUsage() {

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `CPU_STATE_IDLE`

```
    u64 sys = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_SYSTEM]);
    u64 idle = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_IDLE]);
    u64 nice = TICK2MSEC(cp...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `CPU_STATE_NICE`

```
    u64 idle = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_IDLE]);
    u64 nice = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_NICE]);
    u64 total = user + nice ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `CPU_STATE_SYSTEM`

```
    u64 user = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_USER]);
    u64 sys = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_SYSTEM]);
    u64 idle = TICK2MSEC(cp...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `CPU_STATE_USER`

```
    int ticks = sysconf(_SC_CLK_TCK);
    u64 user = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_USER]);
    u64 sys = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `Can`

```
    } catch (std::exception &e) {
        Status status = Status::FailToGetSysInfo(fmt::format("Can't get VmRSS: {}", e.what()));
        RecoverableE...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `c_str`

```

    fd = std::fopen(file_name.c_str(), "r");
    if (nullptr == fd)
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `catch`

```
#endif
    } catch (std::exception &e) {
        Status status = Status::FailToGetSysInfo(fmt::format("Can't get VmRSS: {}", e.what()));
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cerrno`

```

#include <cerrno>
#include <libproc.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `char`

```

u64 get_sysctl_value(const char *name) {
    size_t len = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `closedir`

```

    closedir(dir);
#endif
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `const`

```

u64 get_sysctl_value(const char *name) {
    size_t len = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `constexpr`

```

        constexpr i64 line_length = 128;
        char line_rss[line_length];
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `continue`

```
        if (entry->d_name[0] == '.') {
            continue;
        }
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cost`

```

u64 cpu_total_cost() {
    mach_port_t mach_port = mach_task_self();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `count`

```
    vm_statistics64 vmstat;
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpu`

```

u64 cpu_total_cost() {
    mach_port_t mach_port = mach_task_self();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpu_cost_of_process`

```

u64 cpu_cost_of_process(pid_t pid) {
    // get specific pid cpu use time
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpu_cost_of_process1`

```
    u64 total_cpu_cost1 = cpu_total_cost();
    u64 cpu_cost_of_process1 = cpu_cost_of_process(current_pid);

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpu_cost_of_process2`

```
    u64 total_cpu_cost2 = cpu_total_cost();
    u64 cpu_cost_of_process2 = cpu_cost_of_process(current_pid);

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpu_count`

```

    i32 cpu_count = std::thread::hardware_concurrency();
    cpu_usage *= cpu_count; // should multiply cpu num in multiple cpu machine
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpu_ticks`

```
    int ticks = sysconf(_SC_CLK_TCK);
    u64 user = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_USER]);
    u64 sys = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpu_total_cost`

```

u64 cpu_total_cost() {
    mach_port_t mach_port = mach_task_self();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpu_usage`

```

    f64 cpu_usage = 0.0;
    if (total_cpu_cost2 - total_cpu_cost1 != 0) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cpuload`

```
    mach_msg_type_number_t count = HOST_CPU_LOAD_INFO_COUNT;
    host_cpu_load_info_data_t cpuload;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cstime`

```
    u64 cutime; // all user time
    u64 cstime; // all dead time

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `current_pid`

```

    pid_t current_pid = getpid();
    u64 total_cpu_cost1 = cpu_total_cost();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `cutime`

```
    u64 stime;  // kernel time
    u64 cutime; // all user time
    u64 cstime; // all dead time
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## D

### `DIR`

```
    std::string dir_path;
    DIR *dir;
    struct dirent *entry;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `DeferFn`

```
        FILE *file = fopen("/proc/self/status", "r");
        DeferFn defer_fn([&] { fclose(file); });

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `d_name`

```
    while ((entry = readdir(dir)) != nullptr) {
        LOG_DEBUG(fmt::format("PID: {}, {}", current_pid, entry->d_name));
        if (entry->d_name[0...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `dead`

```
    u64 cutime; // all user time
    u64 cstime; // all dead time

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `default_values`

```
import :infinity_exception;
import :default_values;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `defer_fn`

```
        FILE *file = fopen("/proc/self/status", "r");
        DeferFn defer_fn([&] { fclose(file); });

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `defer_op`

```
import :system_info;
import :defer_op;
import :status;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `define`

```

#if defined(__APPLE__)

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `defined`

```

#if defined(__APPLE__)

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `different`

```
u64 cpu_total_cost() {
    // different mode cpu cost
    u64 user_time{0};
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `dir`

```

#include <dirent.h>
#include <unistd.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `dir_path`

```
#elif defined(linux) || defined(__linux) || defined(__linux__)
    std::string dir_path;
    DIR *dir;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `dirent`

```

#include <dirent.h>
#include <unistd.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `double`

```

#define TICK2MSEC(s) ((u64)(s) * ((u64)MSEC / (double)ticks))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `elif`

```

#elif defined(linux) || defined(__linux) || defined(__linux__)

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `entry`

```
    DIR *dir;
    struct dirent *entry;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `errno`

```

#include <cerrno>
#include <libproc.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `exception`

```
import :logger;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## F

### `FILE`

```

    FILE *fd;
    char line_buff[1024] = {0};
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `FailToGetSysInfo`

```
    } catch (std::exception &e) {
        Status status = Status::FailToGetSysInfo(fmt::format("Can't get VmRSS: {}", e.what()));
        RecoverableE...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `f64`

```

f64 SystemInfo::CPUUsage() {

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `failed`

```
        if (sysctlbyname(name, &ret, &len, nullptr, 0) != 0) {
            LOG_ERROR(fmt::format("get_sysctl_value {} : failed to fetch value", name))...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `fclose`

```

    fclose(fd);

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `fetch`

```
        if (sysctlbyname(name, &ret, &len, nullptr, 0) != 0) {
            LOG_ERROR(fmt::format("get_sysctl_value {} : failed to fetch value", name))...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `fgets`

```

    fgets(line_buff, sizeof(line_buff), fd);

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `file_name`

```
    char line_buff[1024] = {0};
    std::string file_name = fmt::format("/proc/{}/stat", pid);

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `fmt`

```
    if (sysctlbyname(name, nullptr, &len, nullptr, 0) != 0) {
        LOG_ERROR(fmt::format("get_sysctl_value {} ", name));
        return 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `fopen`

```

    fd = std::fopen(file_name.c_str(), "r");
    if (nullptr == fd)
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `format`

```
    if (sysctlbyname(name, nullptr, &len, nullptr, 0) != 0) {
        LOG_ERROR(fmt::format("get_sysctl_value {} ", name));
        return 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `free`

```

    u64 free = vmstat.free_count * page_size;
    u64 used = total_memory - free;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `free_count`

```

    u64 free = vmstat.free_count * page_size;
    u64 used = total_memory - free;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `from`

```
const char *get_items(const char *buffer, u32 item) {
    // read from buffer by offset
    const char *p = buffer;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## G

### `get`

```

u64 get_sysctl_value(const char *name) {
    size_t len = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `get_cpu`

```
    if (status != KERN_SUCCESS) {
        LOG_ERROR(fmt::format("get_cpu(): host_statistics"));
        return 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `get_items`

```

const char *get_items(const char *buffer, u32 item) {
    // read from buffer by offset
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `get_memory`

```

i64 get_memory() {
    u64 total_memory = get_sysctl_value("hw.memsize");
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `get_open_fd_count`

```

int get_open_fd_count(pid_t pid) {
    int rv = proc_pidinfo(pid, PROC_PIDLISTFDS, 0, nullptr, 0);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `get_pinfo`

```
    if (status != KERN_SUCCESS) {
        LOG_ERROR(fmt::format("get_pinfo(): sysctl"));
    }
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `get_proc_times`

```

int get_proc_times(u64 pid, proc_time_t *time) {
    unsigned int count;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `get_sysctl_value`

```

u64 get_sysctl_value(const char *name) {
    size_t len = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `get_vmstat`

```

vm_statistics64 get_vmstat() {
    mach_port_t mach_port = mach_host_self();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `getline`

```
    std::string line;
    if (std::getline(file, line)) {
        std::istringstream iss(line);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `getpid`

```

    pid_t current_pid = getpid();
    u64 total_cpu_cost1 = cpu_total_cost();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## H

### `HOST_CPU_LOAD_INFO`

```
    kern_return_t status;
    mach_msg_type_number_t count = HOST_CPU_LOAD_INFO_COUNT;
    host_cpu_load_info_data_t cpuload;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `HOST_CPU_LOAD_INFO_COUNT`

```
    kern_return_t status;
    mach_msg_type_number_t count = HOST_CPU_LOAD_INFO_COUNT;
    host_cpu_load_info_data_t cpuload;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `HOST_VM_INFO64`

```
    vm_statistics64 vmstat;
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `HOST_VM_INFO64_COUNT`

```
    vm_statistics64 vmstat;
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `hardware_concurrency`

```

    i32 cpu_count = std::thread::hardware_concurrency();
    cpu_usage *= cpu_count; // should multiply cpu num in multiple cpu machine
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `host_cpu_load_info_data_t`

```
    mach_msg_type_number_t count = HOST_CPU_LOAD_INFO_COUNT;
    host_cpu_load_info_data_t cpuload;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `host_info`

```
#include <libproc.h>
#include <mach/host_info.h>
#include <mach/kern_return.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `host_info_t`

```
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO64, (host_info_t)&vmstat, &c...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `host_statistics`

```
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO64, (host_info_t)&vmstat, &c...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `host_statistics64`

```
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO64, (host_info_t)&vmstat, &c...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `i32`

```

    i32 cpu_count = std::thread::hardware_concurrency();
    cpu_usage *= cpu_count; // should multiply cpu num in multiple cpu machine
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `i64`

```

i64 get_memory() {
    u64 total_memory = get_sysctl_value("hw.memsize");
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `idle`

```
    u64 sys = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_SYSTEM]);
    u64 idle = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_IDLE]);
    u64 nice = TICK2MSEC(cp...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `idle_time`

```
    u64 system_time{0};
    u64 idle_time{0};

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `ifstream`

```

    std::ifstream file("/proc/stat");
    if (!file) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `import`

```

import :system_info;
import :defer_op;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `inactive_count`

```

    u64 kern = vmstat.inactive_count * page_size;
    u64 actual_free = free + kern;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `include`

```

#include <cerrno>
#include <libproc.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:system_info.impl;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:system_info.impl;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `infinity_exception`

```
import :logger;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `int`

```

    if (len == sizeof(uint32_t)) {
        uint32_t ret;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `iss`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `istringstream`

```
    if (std::getline(file, line)) {
        std::istringstream iss(line);
        std::string name;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `item`

```

const char *get_items(const char *buffer, u32 item) {
    // read from buffer by offset
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## K

### `KERN_SUCCESS`

```

    if (status != KERN_SUCCESS) {
        LOG_ERROR(fmt::format("get_pinfo(): sysctl"));
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `kern`

```
#include <mach/host_info.h>
#include <mach/kern_return.h>
#include <mach/mach_host.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `kern_return`

```
#include <mach/host_info.h>
#include <mach/kern_return.h>
#include <mach/mach_host.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `kern_return_t`

```
    task_port_t task, self;
    kern_return_t status;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `kernel`

```
    u64 utime;  // user time
    u64 stime;  // kernel time
    u64 cutime; // all user time
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `LOG_DEBUG`

```
            if (std::strncmp(line_rss, "VmRSS:", 6) == 0) {
                LOG_DEBUG(line_rss);
                std::string str(line_rss + 6);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (sysctlbyname(name, nullptr, &len, nullptr, 0) != 0) {
        LOG_ERROR(fmt::format("get_sysctl_value {} ", name));
        return 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `len`

```
u64 get_sysctl_value(const char *name) {
    size_t len = 0;
    if (sysctlbyname(name, nullptr, &len, nullptr, 0) != 0) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `libproc`

```
#include <cerrno>
#include <libproc.h>
#include <mach/host_info.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `line`

```

    std::string line;
    if (std::getline(file, line)) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `line_buff`

```
    FILE *fd;
    char line_buff[1024] = {0};
    std::string file_name = fmt::format("/proc/{}/stat", pid);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `line_length`

```

        constexpr i64 line_length = 128;
        char line_rss[line_length];
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `line_rss`

```
        constexpr i64 line_length = 128;
        char line_rss[line_length];
        std::memset(line_rss, 0, line_length);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `linux`

```

#elif defined(linux) || defined(__linux) || defined(__linux__)

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `logger`

```
import :status;
import :logger;
import :infinity_exception;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `long`

```
    }
    return static_cast<int>(static_cast<unsigned long>(rv) / PROC_PIDLISTFD_SIZE);
}
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## M

### `MSEC`

```
#define OK 0
#define MSEC 1000L
#define USEC MSEC * 1000L
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `MemoryUsage`

```

i64 SystemInfo::MemoryUsage() {
    i64 vm_rss_in_kb = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach`

```
#include <libproc.h>
#include <mach/host_info.h>
#include <mach/kern_return.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_host`

```
#include <mach/kern_return.h>
#include <mach/mach_host.h>
#include <mach/mach_init.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_host_self`

```
vm_statistics64 get_vmstat() {
    mach_port_t mach_port = mach_host_self();
    vm_statistics64 vmstat;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_init`

```
#include <mach/mach_host.h>
#include <mach/mach_init.h>
#include <mach/mach_port.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_msg_type_number_t`

```
    vm_statistics64 vmstat;
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_port`

```
#include <mach/mach_init.h>
#include <mach/mach_port.h>
#include <mach/mach_traps.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_port_deallocate`

```
        if (task != self) {
            mach_port_deallocate(self, task);
        }
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_port_t`

```
vm_statistics64 get_vmstat() {
    mach_port_t mach_port = mach_host_self();
    vm_statistics64 vmstat;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_task_self`

```

    self = mach_task_self();
    status = task_for_pid(self, pid, &task);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mach_traps`

```
#include <mach/mach_port.h>
#include <mach/mach_traps.h>
#include <mach/shared_region.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `machine`

```
    i32 cpu_count = std::thread::hardware_concurrency();
    cpu_usage *= cpu_count; // should multiply cpu num in multiple cpu machine

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `memset`

```
        char line_rss[line_length];
        std::memset(line_rss, 0, line_length);

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `memsize`

```
i64 get_memory() {
    u64 total_memory = get_sysctl_value("hw.memsize");
    u64 page_size = get_sysctl_value("vm.pagesize");
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `microseconds`

```

#define tval2msec(tval) ((tval.seconds * MSEC) + (tval.microseconds / 1000))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `mode`

```
u64 cpu_total_cost() {
    // different mode cpu cost
    u64 user_time{0};
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `multiple`

```
    i32 cpu_count = std::thread::hardware_concurrency();
    cpu_usage *= cpu_count; // should multiply cpu num in multiple cpu machine

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `multiply`

```
    i32 cpu_count = std::thread::hardware_concurrency();
    cpu_usage *= cpu_count; // should multiply cpu num in multiple cpu machine

```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## N

### `NSEC2MSEC`

```

#define NSEC2MSEC(s) ((u64)(s) / ((u64)1000000L))
#define NSEC2USEC(s) ((u64)(s) / ((u64)1000L))
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `NSEC2USEC`

```
#define NSEC2MSEC(s) ((u64)(s) / ((u64)1000000L))
#define NSEC2USEC(s) ((u64)(s) / ((u64)1000L))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `name`

```

namespace infinity {

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `new`

```

    std::unique_ptr<char[]> buffer(new char[static_cast<size_t>(rv)]);
    rv = proc_pidinfo(pid, PROC_PIDLISTFDS, 0, buffer.get(), rv);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `nice`

```
    u64 idle = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_IDLE]);
    u64 nice = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_NICE]);
    u64 total = user + nice ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `nice_time`

```
    u64 user_time{0};
    u64 nice_time{0};
    u64 system_time{0};
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `nullptr`

```
    size_t len = 0;
    if (sysctlbyname(name, nullptr, &len, nullptr, 0) != 0) {
        LOG_ERROR(fmt::format("get_sysctl_value {} ", name));
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `num`

```
    vm_statistics64 vmstat;
    mach_msg_type_number_t count = HOST_VM_INFO64_COUNT;
    const auto status = host_statistics64(mach_port, HOST_VM_INFO...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## O

### `OpenFileCount`

```

i64 SystemInfo::OpenFileCount() {
    int count = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `offset`

```
const char *get_items(const char *buffer, u32 item) {
    // read from buffer by offset
    const char *p = buffer;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `open`

```

int get_open_fd_count(pid_t pid) {
    int rv = proc_pidinfo(pid, PROC_PIDLISTFDS, 0, nullptr, 0);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `opendir`

```
    dir_path = fmt::format("/proc/{}/fd", current_pid);
    dir = opendir(dir_path.c_str());
    if (dir == nullptr) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## P

### `PID`

```
    struct proc_taskinfo pti;
    int sz = proc_pidinfo(pid, PROC_PIDTASKINFO, 0, &pti, sizeof(pti));

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `PROC_PIDLISTFDS`

```
int get_open_fd_count(pid_t pid) {
    int rv = proc_pidinfo(pid, PROC_PIDLISTFDS, 0, nullptr, 0);
    if (rv < 0) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `PROC_PIDLISTFD_SIZE`

```
    }
    return static_cast<int>(static_cast<unsigned long>(rv) / PROC_PIDLISTFD_SIZE);
}
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `PROC_PIDTASKINFO`

```
    struct proc_taskinfo pti;
    int sz = proc_pidinfo(pid, PROC_PIDTASKINFO, 0, &pti, sizeof(pti));

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `page_size`

```
    u64 total_memory = get_sysctl_value("hw.memsize");
    u64 page_size = get_sysctl_value("vm.pagesize");
    const auto vmstat = get_vmstat();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `pagesize`

```
        uint32_t ret;
        if (sysctlbyname("vm.pagesize", &ret, &len, nullptr, 0) != 0) {
            LOG_ERROR(fmt::format("get_sysctl_value {} :...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `pid`

```

int get_proc_times(u64 pid, proc_time_t *time) {
    unsigned int count;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `pid_t`

```

u64 cpu_cost_of_process(pid_t pid) {
    // get specific pid cpu use time
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `point`

```

    usleep(200000); // sleep 200ms to fetch two time point cpu snapshots

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `proc`

```
#include <cerrno>
#include <libproc.h>
#include <mach/host_info.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `proc_pidinfo`

```
    struct proc_taskinfo pti;
    int sz = proc_pidinfo(pid, PROC_PIDTASKINFO, 0, &pti, sizeof(pti));

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `proc_taskinfo`

```

    struct proc_taskinfo pti;
    int sz = proc_pidinfo(pid, PROC_PIDTASKINFO, 0, &pti, sizeof(pti));
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `proc_time_t`

```

struct proc_time_t {
    u64 start_time, user, sys, total;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `proctime`

```
    // get specific pid cpu use time
    proc_time_t proctime;
    int st = get_proc_times(pid, &proctime);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `pti`

```
import :logger;
import :infinity_exception;
import :default_values;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `pti_total_system`

```
        time->user = NSEC2MSEC(pti.pti_total_user);
        time->sys = NSEC2MSEC(pti.pti_total_system);
        time->total = time->user + time->sys;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `pti_total_user`

```
    if (sz == sizeof(pti)) {
        time->user = NSEC2MSEC(pti.pti_total_user);
        time->sys = NSEC2MSEC(pti.pti_total_system);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## R

### `RecoverableError`

```
        Status status = Status::FailToGetSysInfo(fmt::format("Can't get VmRSS: {}", e.what()));
        RecoverableError(status);
    }
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `read`

```
#include <mach/task.h>
#include <mach/thread_act.h>
#include <mach/thread_info.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `readdir`

```

    while ((entry = readdir(dir)) != nullptr) {
        LOG_DEBUG(fmt::format("PID: {}, {}", current_pid, entry->d_name));
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `ret`

```
#include <mach/host_info.h>
#include <mach/kern_return.h>
#include <mach/mach_host.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `return`

```
#include <mach/host_info.h>
#include <mach/kern_return.h>
#include <mach/mach_host.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `Status`

```
    } catch (std::exception &e) {
        Status status = Status::FailToGetSysInfo(fmt::format("Can't get VmRSS: {}", e.what()));
        RecoverableE...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `SystemInfo`

```

i64 SystemInfo::MemoryUsage() {
    i64 vm_rss_in_kb = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `seconds`

```

#define tval2msec(tval) ((tval.seconds * MSEC) + (tval.microseconds / 1000))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `self`

```
vm_statistics64 get_vmstat() {
    mach_port_t mach_port = mach_host_self();
    vm_statistics64 vmstat;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `shared_region`

```
#include <mach/mach_traps.h>
#include <mach/shared_region.h>
#include <mach/task.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `should`

```
    i32 cpu_count = std::thread::hardware_concurrency();
    cpu_usage *= cpu_count; // should multiply cpu num in multiple cpu machine

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `size`

```
u64 get_sysctl_value(const char *name) {
    size_t len = 0;
    if (sysctlbyname(name, nullptr, &len, nullptr, 0) != 0) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `size_t`

```
u64 get_sysctl_value(const char *name) {
    size_t len = 0;
    if (sysctlbyname(name, nullptr, &len, nullptr, 0) != 0) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `sizeof`

```
    }
    if (len == sizeof(u64)) {
        u64 ret = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `sleep`

```

    usleep(200000); // sleep 200ms to fetch two time point cpu snapshots

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `snapshots`

```

    usleep(200000); // sleep 200ms to fetch two time point cpu snapshots

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `sscanf`

```

    sscanf(line_buff, "%u", &tmp_pid);
    const char *q = get_items(line_buff, 14);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `start_time`

```
struct proc_time_t {
    u64 start_time, user, sys, total;
};
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `stat`

```
import :defer_op;
import :status;
import :logger;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `static_cast`

```

    std::unique_ptr<char[]> buffer(new char[static_cast<size_t>(rv)]);
    rv = proc_pidinfo(pid, PROC_PIDLISTFDS, 0, buffer.get(), rv);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `status`

```
import :defer_op;
import :status;
import :logger;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `std`

```
#include <sys/sysctl.h>
#include <unistd.h>

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `stime`

```
    unsigned int count;
    time_value_t utime = {0, 0}, stime = {0, 0};
    task_basic_info_data_t ti;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `string`

```

    std::string line;
    if (std::getline(file, line)) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `strlen`

```

    i64 len = std::strlen(buffer);
    i64 count = 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `strncmp`

```
        while (fgets(line_rss, line_length, file) != nullptr) {
            if (std::strncmp(line_rss, "VmRSS:", 6) == 0) {
                LOG_DEBUG(...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `struct`

```

struct proc_time_t {
    u64 start_time, user, sys, total;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `sys`

```
#include <mach/vm_map.h>
#include <sys/sysctl.h>
#include <unistd.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `sysconf`

```

    int ticks = sysconf(_SC_CLK_TCK);
    u64 user = TICK2MSEC(cpuload.cpu_ticks[CPU_STATE_USER]);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `sysctl`

```
#include <mach/vm_map.h>
#include <sys/sysctl.h>
#include <unistd.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `sysctlbyname`

```
    size_t len = 0;
    if (sysctlbyname(name, nullptr, &len, nullptr, 0) != 0) {
        LOG_ERROR(fmt::format("get_sysctl_value {} ", name));
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `system_info`

```

module infinity_core:system_info.impl;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `system_time`

```
    time_value_add(&utime, &ti.user_time);
    time_value_add(&stime, &ti.system_time);
    time_value_add(&utime, &tti.user_time);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## T

### `TASK_BASIC_INFO`

```

    count = TASK_BASIC_INFO_COUNT;
    status = task_info(task, TASK_BASIC_INFO, (task_info_t)&ti, &count);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `TASK_BASIC_INFO_COUNT`

```

    count = TASK_BASIC_INFO_COUNT;
    status = task_info(task, TASK_BASIC_INFO, (task_info_t)&ti, &count);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `TASK_THREAD_TIMES_INFO`

```

    count = TASK_THREAD_TIMES_INFO_COUNT;
    status = task_info(task, TASK_THREAD_TIMES_INFO, (task_info_t)&tti, &count);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `TASK_THREAD_TIMES_INFO_COUNT`

```

    count = TASK_THREAD_TIMES_INFO_COUNT;
    status = task_info(task, TASK_THREAD_TIMES_INFO, (task_info_t)&tti, &count);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `TICK2MSEC`

```

#define TICK2MSEC(s) ((u64)(s) * ((u64)MSEC / (double)ticks))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `task`

```
#include <mach/shared_region.h>
#include <mach/task.h>
#include <mach/thread_act.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `task_basic_info_data_t`

```
    time_value_t utime = {0, 0}, stime = {0, 0};
    task_basic_info_data_t ti;
    task_thread_times_info_data_t tti;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `task_for_pid`

```
    self = mach_task_self();
    status = task_for_pid(self, pid, &task);
    if (status != KERN_SUCCESS) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `task_info`

```
    count = TASK_BASIC_INFO_COUNT;
    status = task_info(task, TASK_BASIC_INFO, (task_info_t)&ti, &count);
    if (status != KERN_SUCCESS) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `task_info_t`

```
    count = TASK_BASIC_INFO_COUNT;
    status = task_info(task, TASK_BASIC_INFO, (task_info_t)&ti, &count);
    if (status != KERN_SUCCESS) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `task_port_t`

```
    task_thread_times_info_data_t tti;
    task_port_t task, self;
    kern_return_t status;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `task_thread_times_info_data_t`

```
    task_basic_info_data_t ti;
    task_thread_times_info_data_t tti;
    task_port_t task, self;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `thread`

```
#include <mach/task.h>
#include <mach/thread_act.h>
#include <mach/thread_info.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `thread_act`

```
#include <mach/task.h>
#include <mach/thread_act.h>
#include <mach/thread_info.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `thread_info`

```
#include <mach/thread_act.h>
#include <mach/thread_info.h>
#include <mach/vm_map.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `ticks`

```

#define TICK2MSEC(s) ((u64)(s) * ((u64)MSEC / (double)ticks))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `time`

```

struct proc_time_t {
    u64 start_time, user, sys, total;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `time_value_add`

```

    time_value_add(&utime, &ti.user_time);
    time_value_add(&stime, &ti.system_time);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `time_value_t`

```
    unsigned int count;
    time_value_t utime = {0, 0}, stime = {0, 0};
    task_basic_info_data_t ti;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `tmp_pid`

```
    // get specific pid cpu use time
    u32 tmp_pid;
    u64 utime;  // user time
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `total`

```
struct proc_time_t {
    u64 start_time, user, sys, total;
};
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `total_cpu_cost1`

```
    pid_t current_pid = getpid();
    u64 total_cpu_cost1 = cpu_total_cost();
    u64 cpu_cost_of_process1 = cpu_cost_of_process(current_pid);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `total_cpu_cost2`

```

    u64 total_cpu_cost2 = cpu_total_cost();
    u64 cpu_cost_of_process2 = cpu_cost_of_process(current_pid);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `total_memory`

```
i64 get_memory() {
    u64 total_memory = get_sysctl_value("hw.memsize");
    u64 page_size = get_sysctl_value("vm.pagesize");
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `try`

```
    i64 vm_rss_in_kb = 0;
    try {
#if defined(__APPLE__)
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `tti`

```
    task_basic_info_data_t ti;
    task_thread_times_info_data_t tti;
    task_port_t task, self;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `tv2msec`

```

#define tv2msec(tv) (((u64)tv.tv_sec * MSEC) + (((u64)tv.tv_usec) / 1000))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `tv_sec`

```

#define tv2msec(tv) (((u64)tv.tv_sec * MSEC) + (((u64)tv.tv_usec) / 1000))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `tv_usec`

```

#define tv2msec(tv) (((u64)tv.tv_sec * MSEC) + (((u64)tv.tv_usec) / 1000))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `tval`

```

#define tval2msec(tval) ((tval.seconds * MSEC) + (tval.microseconds / 1000))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `tval2msec`

```

#define tval2msec(tval) ((tval.seconds * MSEC) + (tval.microseconds / 1000))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `two`

```

    usleep(200000); // sleep 200ms to fetch two time point cpu snapshots

```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## U

### `USEC`

```
#define MSEC 1000L
#define USEC MSEC * 1000L

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `Unexpected`

```
    }
    LOG_ERROR(fmt::format("get_sysctl_value {} : Unexpected variable size", name));
    return 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `u32`

```

const char *get_items(const char *buffer, u32 item) {
    // read from buffer by offset
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `u64`

```

#define TICK2MSEC(s) ((u64)(s) * ((u64)MSEC / (double)ticks))

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `uint32_t`

```

    if (len == sizeof(uint32_t)) {
        uint32_t ret;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `unique_ptr`

```

    std::unique_ptr<char[]> buffer(new char[static_cast<size_t>(rv)]);
    rv = proc_pidinfo(pid, PROC_PIDLISTFDS, 0, buffer.get(), rv);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `unistd`

```
#include <sys/sysctl.h>
#include <unistd.h>

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `unsigned`

```
int get_proc_times(u64 pid, proc_time_t *time) {
    unsigned int count;
    time_value_t utime = {0, 0}, stime = {0, 0};
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `used`

```
    u64 free = vmstat.free_count * page_size;
    u64 used = total_memory - free;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `user`

```
struct proc_time_t {
    u64 start_time, user, sys, total;
};
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `user_time`

```

    time_value_add(&utime, &ti.user_time);
    time_value_add(&stime, &ti.system_time);
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `usleep`

```

    usleep(200000); // sleep 200ms to fetch two time point cpu snapshots

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `utime`

```
    unsigned int count;
    time_value_t utime = {0, 0}, stime = {0, 0};
    task_basic_info_data_t ti;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `VmRSS`

```
        while (fgets(line_rss, line_length, file) != nullptr) {
            if (std::strncmp(line_rss, "VmRSS:", 6) == 0) {
                LOG_DEBUG(...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `value`

```
import :infinity_exception;
import :default_values;

```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `variable`

```
    }
    LOG_ERROR(fmt::format("get_sysctl_value {} : Unexpected variable size", name));
    return 0;
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `vm_map`

```
#include <mach/thread_info.h>
#include <mach/vm_map.h>
#include <sys/sysctl.h>
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `vm_rss_in_kb`

```
i64 SystemInfo::MemoryUsage() {
    i64 vm_rss_in_kb = 0;
    try {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `vm_statistics64`

```

vm_statistics64 get_vmstat() {
    mach_port_t mach_port = mach_host_self();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `vmstat`

```

vm_statistics64 get_vmstat() {
    mach_port_t mach_port = mach_host_self();
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `what`

```
    } catch (std::exception &e) {
        Status status = Status::FailToGetSysInfo(fmt::format("Can't get VmRSS: {}", e.what()));
        RecoverableE...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `while`

```

        while (fgets(line_rss, line_length, file) != nullptr) {
            if (std::strncmp(line_rss, "VmRSS:", 6) == 0) {
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](system_info_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](system_info_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
