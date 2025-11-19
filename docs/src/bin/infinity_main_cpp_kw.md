# Keywords Index: infinity_main.cpp

**Source:** `src/bin/infinity_main.cpp`
**Total Keywords:** 273

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `AddThriftServerFn`

```

    InfinityContext::instance().AddThriftServerFn(start_thrift_servers, stop_thrift_servers);
    InfinityContext::instance().StartThriftServers();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `App`

```

    CLI::App app{"infinity_main"};

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `abort`

```
    infinity::PrintStacktrace(message);
    std::abort();
}
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `add_flag`

```
    app.add_option("-f,--config", *config_path, "Specify the config file path. No default config file");
    app.add_flag("-m,--maintenance", m_flag, ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `add_option`

```
    bool m_flag{false};
    app.add_option("-f,--config", *config_path, "Specify the config file path. No default config file");
    app.add_flag("-m,...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `admp`

```
            // http://jemalloc.net/jemalloc.3.html
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump",...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `again`

```

            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `app`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `argc`

```

auto main(int argc, char **argv) -> int {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `argv`

```

auto main(int argc, char **argv) -> int {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `auto`

```

auto main(int argc, char **argv) -> int {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `back`

```
        case SIGABRT: {
            // Print back strace
            const char *signal_name = strsignal(signal_number);
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `behavior`

```

            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `bool`

```

bool server_running = false;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `branch`

```

    fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
               version_major(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `break`

```

            break;
        }
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `build`

```

    fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
               version_major(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `build_type`

```
               system_build_time(),
               build_type(),
               git_branch_name(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## C

### `CLI`

```

    CLI::App app{"infinity_main"};

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `ClientPort`

```
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `ConnectionPoolSize`

```

    int32_t thrift_server_pool_size = InfinityContext::instance().config()->ConnectionPoolSize();
    pool_thrift_server.Init(InfinityContext::instan...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Currently`

```

    fmt::print("Currently enabled SIMD support: {}\n", fmt::join(GetSupportedSimdTypesList(), ", "));

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `case`

```
    switch (signal_number) {
        case SIGUSR1:
        case SIGINT:
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `catch`

```
        }
    } catch (const std::exception &ex) {
        message += "Unhandled Exception: ";
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `char`

```
            // Print back strace
            const char *signal_name = strsignal(signal_number);
            infinity::PrintTransactionHistory();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `commit`

```

    fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
               version_major(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `compat`

```
import infinity_core;
import std.compat;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `compilation_config`

```

import compilation_config;
import infinity_core;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `condition_variable`

```
std::mutex server_mutex;
std::condition_variable server_cv;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `config`

```

import compilation_config;
import infinity_core;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `config_path`

```

    auto config_path = std::make_shared<std::string>();
    bool m_flag{false};
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `const`

```
            // Print back strace
            const char *signal_name = strsignal(signal_number);
            infinity::PrintTransactionHistory();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `coredump`

```

            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `csignal`

```

#include <csignal>
#include <cstring>
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `cstring`

```
#include <csignal>
#include <cstring>

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `current_exception`

```
    try {
        std::exception_ptr eptr{std::current_exception()};
        if (eptr) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## D

### `Dump`

```
            int rc = mallctl("prof.dump", nullptr, nullptr, nullptr, 0);
            infinity::LOG_INFO(fmt::format("Dump memory profile %d", rc));
  ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `default`

```

            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `define`

```

#define THRIFT_SERVER_TYPE 0

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `defined`

```
        }
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
        case SIGUSR2: {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `down`

```

// Used for server shutdown
std::mutex server_mutex;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `due`

```
        case SIGTERM: {
            infinity::LOG_INFO(fmt::format("Shutdown infinity server due to signal {}", strsignal(signal_number)));

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `dump`

```

            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## E

### `ENABLE_JEMALLOC_PROF`

```

#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Exception`

```
    } catch (const std::exception &ex) {
        message += "Unhandled Exception: ";
        message += ex.what();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Exiting`

```
        } else {
            message += "Exiting without exception";
        }
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `elif`

```

#elif THRIFT_SERVER_TYPE == 1

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `else`

```

#else

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `enabled`

```

    fmt::print("Currently enabled SIMD support: {}\n", fmt::join(GetSupportedSimdTypesList(), ", "));

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `endif`

```
#include <jemalloc/jemalloc.h>
#endif

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `eptr`

```
    try {
        std::exception_ptr eptr{std::current_exception()};
        if (eptr) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `exception`

```
    try {
        std::exception_ptr eptr{std::current_exception()};
        if (eptr) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `exception_ptr`

```
    try {
        std::exception_ptr eptr{std::current_exception()};
        if (eptr) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `exit`

```
    }
    //    exit(0);
}
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## F

### `false`

```

bool server_running = false;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `fmt`

```

    fmt::print("Shutdown infinity server successfully\n");
}
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `format`

```
        case SIGTERM: {
            infinity::LOG_INFO(fmt::format("Shutdown infinity server due to signal {}", strsignal(signal_number)));

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `from`

```

    fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
               version_major(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## G

### `GetSupportedSimdTypesList`

```

    fmt::print("Currently enabled SIMD support: {}\n", fmt::join(GetSupportedSimdTypesList(), ", "));

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `generate`

```

            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `git_branch_name`

```
               build_type(),
               git_branch_name(),
               git_commit_id());
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `git_commit_id`

```
               git_branch_name(),
               git_commit_id());

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## H

### `HTTP`

```
std::thread http_server_thread;
infinity::HTTPServer http_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `HTTPPort`

```

    http_server_thread = http_server.Start(InfinityContext::instance().config()->ServerAddress(), InfinityContext::instance().config()->HTTPPort());

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `HTTPServer`

```
std::thread http_server_thread;
infinity::HTTPServer http_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `html`

```
        case SIGUSR2: {
            // http://jemalloc.net/jemalloc.3.html
            malloc_stats_print(nullptr, nullptr, "admp");
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `http`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `http_server`

```

std::thread http_server_thread;
infinity::HTTPServer http_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `http_server_thread`

```

std::thread http_server_thread;
infinity::HTTPServer http_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## I

### `Ignore`

```
        default: {
            // Ignore
            infinity::LOG_INFO(fmt::format("Other type of signal: {}", strsignal(signal_number)));
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Infinity`

```
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `InfinityContext`

```
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Init`

```
    int32_t thrift_server_pool_size = InfinityContext::instance().config()->ConnectionPoolSize();
    pool_thrift_server.Init(InfinityContext::instanc...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `InitPhase1`

```

    InfinityContext::instance().InitPhase1(config_path, nullptr);

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `InitPhase2`

```

    InfinityContext::instance().InitPhase2(m_flag);

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `i32`

```

    i32 thrift_server_pool_size = InfinityContext::instance().config()->ConnectionPoolSize();
    non_block_pool_thrift_server.Init(InfinityContext::...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `ifdef`

```

#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `import`

```

import compilation_config;
import infinity_core;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `include`

```

#include <csignal>
#include <cstring>
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `infinity`

```
import compilation_config;
import infinity_core;
import std.compat;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `infinity_core`

```
import compilation_config;
import infinity_core;
import std.compat;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `infinity_main`

```

    CLI::App app{"infinity_main"};

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `instance`

```
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `int`

```
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `int32_t`

```
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();

```

[↑ Back to docs](infinity_main_cpp_docs.md)


## J

### `jemalloc`

```
#ifdef ENABLE_JEMALLOC_PROF
#include <jemalloc/jemalloc.h>
#endif
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `join`

```
    pool_thrift_server.Shutdown();
    pool_thrift_thread.join();
#elif THRIFT_SERVER_TYPE == 1
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `LOG_INFO`

```
#endif
    LOG_INFO("Thrift server is started.");
}
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `lock`

```

std::thread non_block_pool_thrift_thread;
infinity::NonBlockPoolThriftServer non_block_pool_thrift_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## M

### `m_flag`

```
    auto config_path = std::make_shared<std::string>();
    bool m_flag{false};
    app.add_option("-f,--config", *config_path, "Specify the config fi...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `main`

```

auto main(int argc, char **argv) -> int {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `maintenance`

```
    app.add_option("-f,--config", *config_path, "Specify the config file path. No default config file");
    app.add_flag("-m,--maintenance", m_flag, ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `make_shared`

```

    auto config_path = std::make_shared<std::string>();
    bool m_flag{false};
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `mallctl`

```
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump", nullptr, nullptr, nullptr, 0);
            infinit...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `malloc_stats_print`

```
            // http://jemalloc.net/jemalloc.3.html
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump",...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `memory`

```
            int rc = mallctl("prof.dump", nullptr, nullptr, nullptr, 0);
            infinity::LOG_INFO(fmt::format("Dump memory profile %d", rc));
  ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `message`

```
void TerminateHandler() {
    std::string message = "TerminateHandler: ";
    try {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `mode`

```

    fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
               version_major(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `mutex`

```
// Used for server shutdown
std::mutex server_mutex;
std::condition_variable server_cv;
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## N

### `NonBlockPoolThriftServer`

```
std::thread non_block_pool_thrift_thread;
infinity::NonBlockPoolThriftServer non_block_pool_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `namespace`

```

namespace {

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `net`

```
        case SIGUSR2: {
            // http://jemalloc.net/jemalloc.3.html
            malloc_stats_print(nullptr, nullptr, "admp");
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `non_block_pool_thrift_server`

```
std::thread non_block_pool_thrift_thread;
infinity::NonBlockPoolThriftServer non_block_pool_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `non_block_pool_thrift_thread`

```

std::thread non_block_pool_thrift_thread;
infinity::NonBlockPoolThriftServer non_block_pool_thrift_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `notify_one`

```
            server_running = false;
            server_cv.notify_one();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `nullptr`

```
            sa.sa_flags = 0;
            sigaction(signal_number, &sa, nullptr);
            raise(signal_number);
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## O

### `Other`

```
            // Ignore
            infinity::LOG_INFO(fmt::format("Other type of signal: {}", strsignal(signal_number)));
        }
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## P

### `PGServer`

```
std::thread pg_thread;
infinity::PGServer pg_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `ParseError`

```
        app.parse(argc, argv);
    } catch (const CLI::ParseError &e) {
        return app.exit(e);
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Peer`

```
std::thread pool_peer_thrift_thread;
infinity::PoolPeerThriftServer pool_peer_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `PeerServerConnectionPoolSize`

```
    uint32_t peer_server_port = InfinityContext::instance().config()->PeerServerPort();
    int32_t peer_server_connection_pool_size = InfinityContext...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `PeerServerIP`

```
    int32_t peer_server_connection_pool_size = InfinityContext::instance().config()->PeerServerConnectionPoolSize();
    pool_peer_thrift_server.Init(...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `PeerServerPort`

```
    using namespace infinity;
    uint32_t peer_server_port = InfinityContext::instance().config()->PeerServerPort();
    int32_t peer_server_connecti...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `PoolPeerThriftServer`

```
std::thread pool_peer_thrift_thread;
infinity::PoolPeerThriftServer pool_peer_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `PoolThriftServer`

```
std::thread pool_thrift_thread;
infinity::PoolThriftServer pool_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Print`

```
        case SIGABRT: {
            // Print back strace
            const char *signal_name = strsignal(signal_number);
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `PrintStacktrace`

```
            infinity::PrintTransactionHistory();
            infinity::PrintStacktrace(signal_name);

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `PrintTransactionHistory`

```
            const char *signal_name = strsignal(signal_number);
            infinity::PrintTransactionHistory();
            infinity::PrintStacktrace...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `parse`

```
    try {
        app.parse(argc, argv);
    } catch (const CLI::ParseError &e) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `path`

```

    auto config_path = std::make_shared<std::string>();
    bool m_flag{false};
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `peer_server_connection_pool_size`

```
    uint32_t peer_server_port = InfinityContext::instance().config()->PeerServerPort();
    int32_t peer_server_connection_pool_size = InfinityContext...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `peer_server_port`

```
    using namespace infinity;
    uint32_t peer_server_port = InfinityContext::instance().config()->PeerServerPort();
    int32_t peer_server_connecti...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `pg_server`

```
std::thread pg_thread;
infinity::PGServer pg_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `pg_thread`

```

std::thread pg_thread;
infinity::PGServer pg_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `pool_peer_thrift_server`

```
std::thread pool_peer_thrift_thread;
infinity::PoolPeerThriftServer pool_peer_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `pool_peer_thrift_thread`

```

std::thread pool_peer_thrift_thread;
infinity::PoolPeerThriftServer pool_peer_thrift_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `pool_thrift_server`

```
std::thread pool_thrift_thread;
infinity::PoolThriftServer pool_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `pool_thrift_thread`

```

std::thread pool_thrift_thread;
infinity::PoolThriftServer pool_thrift_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `print`

```

    fmt::print("Shutdown infinity server successfully\n");
}
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `prof`

```
            malloc_stats_print(nullptr, nullptr, "admp");
            int rc = mallctl("prof.dump", nullptr, nullptr, nullptr, 0);
            infinit...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `profile`

```
            int rc = mallctl("prof.dump", nullptr, nullptr, nullptr, 0);
            infinity::LOG_INFO(fmt::format("Dump memory profile %d", rc));
  ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## R

### `RegisterSignal`

```

void RegisterSignal() {
    struct sigaction sig_action;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Release`

```

    fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
               version_major(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Restore`

```

            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Run`

```

    pg_thread = pg_server.Run();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `raise`

```

            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `rethrow_exception`

```
        if (eptr) {
            std::rethrow_exception(eptr);
        } else {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `return`

```
        server_running = true;
        server_cv.wait(lock, [&] { return !server_running; });
    }
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## S

### `SA_SIGINFO`

```
    struct sigaction sig_action;
    sig_action.sa_flags = SA_SIGINFO;
    sig_action.sa_sigaction = SignalHandler;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIGABRT`

```
        case SIGILL:
        case SIGABRT: {
            // Print back strace
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIGILL`

```
        case SIGSEGV:
        case SIGILL:
        case SIGABRT: {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIGINT`

```
        case SIGUSR1:
        case SIGINT:
        case SIGQUIT:
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIGQUIT`

```
        case SIGINT:
        case SIGQUIT:
        case SIGTERM: {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIGSEGV`

```
        }
        case SIGSEGV:
        case SIGILL:
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIGTERM`

```
        case SIGQUIT:
        case SIGTERM: {
            infinity::LOG_INFO(fmt::format("Shutdown infinity server due to signal {}", strsignal(signal...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIGUSR1`

```
    switch (signal_number) {
        case SIGUSR1:
        case SIGINT:
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIGUSR2`

```
#if defined(ENABLE_JEMALLOC_PROF) && !defined(__APPLE__)
        case SIGUSR2: {
            // http://jemalloc.net/jemalloc.3.html
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIG_DFL`

```
            struct sigaction sa;
            sa.sa_handler = SIG_DFL;
            sigemptyset(&sa.sa_mask);
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SIMD`

```

    fmt::print("Currently enabled SIMD support: {}\n", fmt::join(GetSupportedSimdTypesList(), ", "));

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Server`

```
std::thread pool_thrift_thread;
infinity::PoolThriftServer pool_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `ServerAddress`

```
    int32_t thrift_server_pool_size = InfinityContext::instance().config()->ConnectionPoolSize();
    pool_thrift_server.Init(InfinityContext::instanc...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Shutdown`

```
#if THRIFT_SERVER_TYPE == 0
    pool_thrift_server.Shutdown();
    pool_thrift_thread.join();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `ShutdownServer`

```

void ShutdownServer() {
    {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `SignalHandler`

```

void SignalHandler(int signal_number, siginfo_t *, void *) {
    switch (signal_number) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Specify`

```
    bool m_flag{false};
    app.add_option("-f,--config", *config_path, "Specify the config file path. No default config file");
    app.add_flag("-m,...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Start`

```

void StartThriftServer() {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `StartPeerServer`

```

void StartPeerServer() {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `StartThriftServer`

```

void StartThriftServer() {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `StartThriftServers`

```
    InfinityContext::instance().AddThriftServerFn(start_thrift_servers, stop_thrift_servers);
    InfinityContext::instance().StartThriftServers();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `StopPeerServer`

```

void StopPeerServer() {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `StopThriftServer`

```

void StopThriftServer() {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `sa_flags`

```
            sigemptyset(&sa.sa_mask);
            sa.sa_flags = 0;
            sigaction(signal_number, &sa, nullptr);
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `sa_handler`

```
            struct sigaction sa;
            sa.sa_handler = SIG_DFL;
            sigemptyset(&sa.sa_mask);
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `sa_mask`

```
            sa.sa_handler = SIG_DFL;
            sigemptyset(&sa.sa_mask);
            sa.sa_flags = 0;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `sa_sigaction`

```
    sig_action.sa_flags = SA_SIGINFO;
    sig_action.sa_sigaction = SignalHandler;
    sigemptyset(&sig_action.sa_mask);
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `server`

```
std::thread pool_thrift_thread;
infinity::PoolThriftServer pool_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `server_cv`

```
std::mutex server_mutex;
std::condition_variable server_cv;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `server_mutex`

```
// Used for server shutdown
std::mutex server_mutex;
std::condition_variable server_cv;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `server_running`

```

bool server_running = false;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `set_terminate`

```

    std::set_terminate(TerminateHandler);

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `shut`

```

// Used for server shutdown
std::mutex server_mutex;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `shutdown`

```

// Used for server shutdown
std::mutex server_mutex;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `shutdown_thread`

```

std::thread shutdown_thread;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `sig_action`

```
void RegisterSignal() {
    struct sigaction sig_action;
    sig_action.sa_flags = SA_SIGINFO;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `sigaction`

```
            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
            sa.sa_handler = SIG_DFL;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `sigemptyset`

```
            sa.sa_handler = SIG_DFL;
            sigemptyset(&sa.sa_mask);
            sa.sa_flags = 0;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `siginfo_t`

```

void SignalHandler(int signal_number, siginfo_t *, void *) {
    switch (signal_number) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `signal`

```

#include <csignal>
#include <cstring>
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `signal_name`

```
            // Print back strace
            const char *signal_name = strsignal(signal_number);
            infinity::PrintTransactionHistory();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `signal_number`

```

void SignalHandler(int signal_number, siginfo_t *, void *) {
    switch (signal_number) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `start_thrift_servers`

```

    auto start_thrift_servers = [&]() {
        StartThriftServer();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `started`

```
#endif
    LOG_INFO("Thrift server is started.");
}
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `std`

```
import infinity_core;
import std.compat;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `stop_thrift_servers`

```

    auto stop_thrift_servers = [&]() {
        StopPeerServer();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `strace`

```
        case SIGABRT: {
            // Print back strace
            const char *signal_name = strsignal(signal_number);
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `string`

```
#include <csignal>
#include <cstring>

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `strsignal`

```
        case SIGTERM: {
            infinity::LOG_INFO(fmt::format("Shutdown infinity server due to signal {}", strsignal(signal_number)));

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `struct`

```
            // Restore default behavior and raise again to generate a coredump
            struct sigaction sa;
            sa.sa_handler = SIG_DFL;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `successfully`

```

    fmt::print("Shutdown infinity server successfully\n");
}
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `support`

```

    fmt::print("Currently enabled SIMD support: {}\n", fmt::join(GetSupportedSimdTypesList(), ", "));

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `switch`

```
void SignalHandler(int signal_number, siginfo_t *, void *) {
    switch (signal_number) {
        case SIGUSR1:
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `system_build_time`

```
               version_patch(),
               system_build_time(),
               build_type(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## T

### `THRIFT_SERVER_TYPE`

```

#define THRIFT_SERVER_TYPE 0

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `TerminateHandler`

```

void TerminateHandler() {
    std::string message = "TerminateHandler: ";
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `ThreadedThriftServer`

```
std::thread threaded_thrift_thread;
infinity::ThreadedThriftServer threaded_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Thrift`

```
std::thread pool_thrift_thread;
infinity::PoolThriftServer pool_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `thread`

```

std::thread pool_thrift_thread;
infinity::PoolThriftServer pool_thrift_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `threaded_thrift_server`

```
std::thread threaded_thrift_thread;
infinity::ThreadedThriftServer threaded_thrift_server;

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `threaded_thrift_thread`

```

std::thread threaded_thrift_thread;
infinity::ThreadedThriftServer threaded_thrift_server;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `thrift_server_pool_size`

```

    int32_t thrift_server_pool_size = InfinityContext::instance().config()->ConnectionPoolSize();
    pool_thrift_server.Init(InfinityContext::instan...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `thrift_server_port`

```
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `true`

```
        std::unique_lock<std::mutex> lock(server_mutex);
        server_running = true;
        server_cv.wait(lock, [&] { return !server_running; });
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `try`

```
    std::string message = "TerminateHandler: ";
    try {
        std::exception_ptr eptr{std::current_exception()};
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `type`

```
            // Ignore
            infinity::LOG_INFO(fmt::format("Other type of signal: {}", strsignal(signal_number)));
        }
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## U

### `UnInit`

```

    infinity::InfinityContext::instance().UnInit();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Unhandled`

```
    } catch (const std::exception &ex) {
        message += "Unhandled Exception: ";
        message += ex.what();
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Unknown`

```
    } catch (...) {
        message += "Unknown Unhandled Exception";
    }
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `Used`

```

// Used for server shutdown
std::mutex server_mutex;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `uint32_t`

```
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();

```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `unique_lock`

```
    {
        std::unique_lock<std::mutex> lock(server_mutex);
        server_running = true;
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `using`

```
void StartThriftServer() {
    using namespace infinity;
    uint32_t thrift_server_port = InfinityContext::instance().config()->ClientPort();
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `version_major`

```
    fmt::print("Release: {}.{}.{} build on {} with {} mode from branch: {}, commit-id: {}\n",
               version_major(),
               version_m...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `version_minor`

```
               version_major(),
               version_minor(),
               version_patch(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `version_patch`

```
               version_minor(),
               version_patch(),
               system_build_time(),
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `void`

```

void StartThriftServer() {
    using namespace infinity;
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `wait`

```
        server_running = true;
        server_cv.wait(lock, [&] { return !server_running; });
    }
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `what`

```
        message += "Unhandled Exception: ";
        message += ex.what();
    } catch (...) {
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `without`

```
        } else {
            message += "Exiting without exception";
        }
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](infinity_main_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](infinity_main_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
