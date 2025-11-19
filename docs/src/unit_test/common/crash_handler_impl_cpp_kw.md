# Keywords Index: crash_handler_impl.cpp

**Source:** `src/unit_test/common/crash_handler_impl.cpp`
**Total Keywords:** 164

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Abort`

```
        case SIGABRT:
            signal_name = "SIGABRT (Abort)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `asctime`

```
    std::time_t now = std::time(nullptr);
    fmt::print(stderr, "Time: {}", std::asctime(std::localtime(&now)));

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Bus`

```
        case SIGBUS:
            signal_name = "SIGBUS (Bus error)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `bool`

```

bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `break`

```
            signal_name = "SIGSEGV (Segmentation fault)";
            break;
        case SIGABRT:
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `CRASH`

```
    fmt::print(stderr, "=====================================\n");
    fmt::print(stderr, "         CRASH DETECTED\n");
    fmt::print(stderr, "======...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `CrashHandler`

```

bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `c_str`

```
        }
        fmt::print(stderr, "Error: {}\n", crash_msg.c_str());

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `case`

```
    switch (signal) {
        case SIGSEGV:
            signal_name = "SIGSEGV (Segmentation fault)";
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `catch`

```

    } catch (...) {
        fmt::print(stderr, "Failed to generate stacktrace\n");
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `char`

```
bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `const`

```
bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `core`

```

module infinity_core:ut.crash_handler.impl;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `crash`

```

module infinity_core:ut.crash_handler.impl;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `crash_handler`

```

module infinity_core:ut.crash_handler.impl;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `crash_msg`

```
        // Print error message first
        std::string crash_msg = std::string("Test crash with signal ") + std::to_string(signal) + " (" + signal_n...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `csignal`

```

#include <csignal>
#include <cstdio>
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `cstdio`

```
#include <csignal>
#include <cstdio>

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `current`

```
bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `current_test_name_`

```
bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## D

### `DETECTED`

```
    fmt::print(stderr, "=====================================\n");
    fmt::print(stderr, "         CRASH DETECTED\n");
    fmt::print(stderr, "======...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `default`

```

    // Restore default handler and re-raise to generate core dump
    std::signal(signal, SIG_DFL);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `directly`

```

    // Use directly (same as Infinity's PrintStacktrace)
    try {
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `dump`

```

    // Restore default handler and re-raise to generate core dump
    std::signal(signal, SIG_DFL);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## E

### `END`

```
    fmt::print(stderr, "=====================================\n");
    fmt::print(stderr, "       END CRASH REPORT\n");
    fmt::print(stderr, "======...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Error`

```
        }
        fmt::print(stderr, "Error: {}\n", crash_msg.c_str());

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `enabled_`

```

bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `error`

```
        case SIGBUS:
            signal_name = "SIGBUS (Bus error)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `exception`

```
        case SIGFPE:
            signal_name = "SIGFPE (Floating point exception)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## F

### `Failed`

```
    } catch (...) {
        fmt::print(stderr, "Failed to generate stacktrace\n");
    }
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Floating`

```
        case SIGFPE:
            signal_name = "SIGFPE (Floating point exception)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `fault`

```

    // Restore default handler and re-raise to generate core dump
    std::signal(signal, SIG_DFL);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `first`

```

        // Print error message first
        std::string crash_msg = std::string("Test crash with signal ") + std::to_string(signal) + " (" + signal_...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `fmt`

```
    // Print crash header to stderr
    fmt::print(stderr, "\n");
    fmt::print(stderr, "=====================================\n");
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `fprintf`

```

    fprintf(stderr, "[CrashHandler] Installed for test: %s\n", test_name);
}
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## G

### `Get`

```

    // Get current time
    std::time_t now = std::time(nullptr);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `generate`

```

    // Restore default handler and re-raise to generate core dump
    std::signal(signal, SIG_DFL);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## H

### `handler`

```

module infinity_core:ut.crash_handler.impl;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `handlers`

```

    // Install signal handlers
    old_sigsegv_ = std::signal(SIGSEGV, SignalHandler);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `header`

```

    // Print crash header to stderr
    fmt::print(stderr, "\n");
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## I

### `Illegal`

```
        case SIGILL:
            signal_name = "SIGILL (Illegal instruction)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Infinity`

```

    // Use directly (same as Infinity's PrintStacktrace)
    try {
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Install`

```

void CrashHandler::InstallForTest(const char *test_name) {
    if (!enabled_)
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `InstallForTest`

```

void CrashHandler::InstallForTest(const char *test_name) {
    if (!enabled_)
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Installed`

```

    fprintf(stderr, "[CrashHandler] Installed for test: %s\n", test_name);
}
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `import`

```

import :ut.crash_handler;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `include`

```

#include <csignal>
#include <cstdio>
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:ut.crash_handler.impl;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:ut.crash_handler.impl;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `instruction`

```
        case SIGILL:
            signal_name = "SIGILL (Illegal instruction)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `int`

```
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
void (*CrashHandler::old_sigabrt_)(int) = n...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `localtime`

```
    std::time_t now = std::time(nullptr);
    fmt::print(stderr, "Time: {}", std::asctime(std::localtime(&now)));

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `message`

```

        // Print error message first
        std::string crash_msg = std::string("Test crash with signal ") + std::to_string(signal) + " (" + signal_...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `now`

```
    // Get current time
    std::time_t now = std::time(nullptr);
    fmt::print(stderr, "Time: {}", std::asctime(std::localtime(&now)));
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `nullptr`

```
bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `old_sigabrt_`

```
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
void (*CrashHandler::old_sigabrt_)(int) = nullptr;
void (*CrashHandler::old_sigfpe_)(int) = nullptr...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `old_sigbus_`

```
void (*CrashHandler::old_sigill_)(int) = nullptr;
void (*CrashHandler::old_sigbus_)(int) = nullptr;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `old_sigfpe_`

```
void (*CrashHandler::old_sigabrt_)(int) = nullptr;
void (*CrashHandler::old_sigfpe_)(int) = nullptr;
void (*CrashHandler::old_sigill_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `old_sigill_`

```
void (*CrashHandler::old_sigfpe_)(int) = nullptr;
void (*CrashHandler::old_sigill_)(int) = nullptr;
void (*CrashHandler::old_sigbus_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `old_sigsegv_`

```
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
void (*CrashHandler::old_sigabrt_)(int) = n...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `original`

```

    // Restore original handlers
    if (old_sigsegv_)
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## P

### `Print`

```

    PrintCrashInfo(signal, current_test_name_);

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `PrintCrashInfo`

```

    PrintCrashInfo(signal, current_test_name_);

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `PrintStacktrace`

```

    // Use directly (same as Infinity's PrintStacktrace)
    try {
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `point`

```
        case SIGFPE:
            signal_name = "SIGFPE (Floating point exception)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `print`

```

    fprintf(stderr, "[CrashHandler] Installed for test: %s\n", test_name);
}
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## R

### `REPORT`

```
    fmt::print(stderr, "=====================================\n");
    fmt::print(stderr, "       END CRASH REPORT\n");
    fmt::print(stderr, "======...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Restore`

```

    // Restore original handlers
    if (old_sigsegv_)
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `raise`

```

    // Restore default handler and re-raise to generate core dump
    std::signal(signal, SIG_DFL);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `return`

```
    if (!enabled_)
        return;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## S

### `SIGABRT`

```
    old_sigsegv_ = std::signal(SIGSEGV, SignalHandler);
    old_sigabrt_ = std::signal(SIGABRT, SignalHandler);
    old_sigfpe_ = std::signal(SIGFPE, ...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `SIGBUS`

```
    old_sigill_ = std::signal(SIGILL, SignalHandler);
    old_sigbus_ = std::signal(SIGBUS, SignalHandler);

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `SIGFPE`

```
    old_sigabrt_ = std::signal(SIGABRT, SignalHandler);
    old_sigfpe_ = std::signal(SIGFPE, SignalHandler);
    old_sigill_ = std::signal(SIGILL, Si...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `SIGILL`

```
    old_sigfpe_ = std::signal(SIGFPE, SignalHandler);
    old_sigill_ = std::signal(SIGILL, SignalHandler);
    old_sigbus_ = std::signal(SIGBUS, Sign...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `SIGSEGV`

```
    // Install signal handlers
    old_sigsegv_ = std::signal(SIGSEGV, SignalHandler);
    old_sigabrt_ = std::signal(SIGABRT, SignalHandler);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `SIG_DFL`

```
    // Restore default handler and re-raise to generate core dump
    std::signal(signal, SIG_DFL);
    std::raise(signal);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `STACK`

```
    fmt::print(stderr, "=====================================\n");
    fmt::print(stderr, "         STACK TRACE\n");
    fmt::print(stderr, "=========...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Segmentation`

```
        case SIGSEGV:
            signal_name = "SIGSEGV (Segmentation fault)";
            break;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Signal`

```
    // Install signal handlers
    old_sigsegv_ = std::signal(SIGSEGV, SignalHandler);
    old_sigabrt_ = std::signal(SIGABRT, SignalHandler);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `SignalHandler`

```
    // Install signal handlers
    old_sigsegv_ = std::signal(SIGSEGV, SignalHandler);
    old_sigabrt_ = std::signal(SIGABRT, SignalHandler);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `same`

```

    // Use directly (same as Infinity's PrintStacktrace)
    try {
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `signal`

```

#include <csignal>
#include <cstdio>
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `signal_name`

```
void CrashHandler::PrintCrashInfo(int signal, const char *test_name) {
    const char *signal_name = "UNKNOWN";
    switch (signal) {
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `stack`

```
    try {
        std::string trace = to_string(std::stacktrace::current());

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `stacktrace`

```
    try {
        std::string trace = to_string(std::stacktrace::current());

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `std`

```
#include <csignal>
#include <cstdio>

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `stderr`

```

    fprintf(stderr, "[CrashHandler] Installed for test: %s\n", test_name);
}
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `string`

```
    try {
        std::string trace = to_string(std::stacktrace::current());

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `switch`

```
    const char *signal_name = "UNKNOWN";
    switch (signal) {
        case SIGSEGV:
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## T

### `TRACE`

```
    fmt::print(stderr, "=====================================\n");
    fmt::print(stderr, "         STACK TRACE\n");
    fmt::print(stderr, "=========...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Test`

```

void CrashHandler::InstallForTest(const char *test_name) {
    if (!enabled_)
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Time`

```
    std::time_t now = std::time(nullptr);
    fmt::print(stderr, "Time: {}", std::asctime(std::localtime(&now)));

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `test`

```
bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `test_name`

```
bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `time`

```

    // Get current time
    std::time_t now = std::time(nullptr);
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `time_t`

```
    // Get current time
    std::time_t now = std::time(nullptr);
    fmt::print(stderr, "Time: {}", std::asctime(std::localtime(&now)));
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `to_string`

```
    try {
        std::string trace = to_string(std::stacktrace::current());

```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `trace`

```

    // Use directly (same as Infinity's PrintStacktrace)
    try {
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `true`

```

bool CrashHandler::enabled_ = true;
const char *CrashHandler::current_test_name_ = nullptr;
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `try`

```
    // Use directly (same as Infinity's PrintStacktrace)
    try {
        std::string trace = to_string(std::stacktrace::current());
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## U

### `UNKNOWN`

```
void CrashHandler::PrintCrashInfo(int signal, const char *test_name) {
    const char *signal_name = "UNKNOWN";
    switch (signal) {
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Uninstall`

```

void CrashHandler::Uninstall() {
    if (!enabled_)
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `Use`

```

    // Use directly (same as Infinity's PrintStacktrace)
    try {
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `void`

```
const char *CrashHandler::current_test_name_ = nullptr;
void (*CrashHandler::old_sigsegv_)(int) = nullptr;
void (*CrashHandler::old_sigabrt_)(int) = n...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
