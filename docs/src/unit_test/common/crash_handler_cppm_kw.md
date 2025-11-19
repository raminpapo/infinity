# Keywords Index: crash_handler.cppm

**Source:** `src/unit_test/common/crash_handler.cppm`
**Total Keywords:** 102

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `bool`

```
    // Enable/disable crash detection
    static void SetEnabled(bool enabled) { enabled_ = enabled; }

```

[↑ Back to docs](crash_handler_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `CrashHandler`

```

class CrashHandler {
public:
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `CrashHandlerGuard`

```

class CrashHandlerGuard {
public:
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `char`

```
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `class`

```

class CrashHandler {
public:
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `const`

```
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `copyable`

```

    // Non-copyable
    CrashHandlerGuard(const CrashHandlerGuard &) = delete;
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `crash`

```

export module infinity_core:ut.crash_handler;

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `crash_handler`

```

export module infinity_core:ut.crash_handler;

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `current`

```
public:
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `current_test_name_`

```
    static bool enabled_;
    static const char *current_test_name_;
    static void (*old_sigsegv_)(int);
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## D

### `delete`

```
    // Non-copyable
    CrashHandlerGuard(const CrashHandlerGuard &) = delete;
    CrashHandlerGuard &operator=(const CrashHandlerGuard &) = delete;
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `detection`

```

    // Enable/disable crash detection
    static void SetEnabled(bool enabled) { enabled_ = enabled; }
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `disable`

```

    // Enable/disable crash detection
    static void SetEnabled(bool enabled) { enabled_ = enabled; }
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## E

### `Enable`

```

    // Enable/disable crash detection
    static void SetEnabled(bool enabled) { enabled_ = enabled; }
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `enabled`

```
    // Enable/disable crash detection
    static void SetEnabled(bool enabled) { enabled_ = enabled; }

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `enabled_`

```
    // Enable/disable crash detection
    static void SetEnabled(bool enabled) { enabled_ = enabled; }

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `explicit`

```
public:
    explicit CrashHandlerGuard(const char *test_name = nullptr) { CrashHandler::InstallForTest(test_name); }

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `export`

```

export module infinity_core:ut.crash_handler;

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## H

### `handlers`

```
public:
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `Install`

```
public:
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `InstallForTest`

```
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `infinity`

```

export module infinity_core:ut.crash_handler;

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:ut.crash_handler;

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `int`

```
private:
    static void SignalHandler(int signal);
    static void PrintCrashInfo(int signal, const char *test_name);
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](crash_handler_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `module`

```

export module infinity_core:ut.crash_handler;

```

[↑ Back to docs](crash_handler_cppm_docs.md)


## N

### `Non`

```

    // Non-copyable
    CrashHandlerGuard(const CrashHandlerGuard &) = delete;
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `namespace`

```

export namespace infinity {

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `nullptr`

```
public:
    explicit CrashHandlerGuard(const char *test_name = nullptr) { CrashHandler::InstallForTest(test_name); }

```

[↑ Back to docs](crash_handler_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `old_sigabrt_`

```
    static void (*old_sigsegv_)(int);
    static void (*old_sigabrt_)(int);
    static void (*old_sigfpe_)(int);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `old_sigbus_`

```
    static void (*old_sigill_)(int);
    static void (*old_sigbus_)(int);
};
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `old_sigfpe_`

```
    static void (*old_sigabrt_)(int);
    static void (*old_sigfpe_)(int);
    static void (*old_sigill_)(int);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `old_sigill_`

```
    static void (*old_sigfpe_)(int);
    static void (*old_sigill_)(int);
    static void (*old_sigbus_)(int);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `old_sigsegv_`

```
    static const char *current_test_name_;
    static void (*old_sigsegv_)(int);
    static void (*old_sigabrt_)(int);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `operator`

```
    CrashHandlerGuard(const CrashHandlerGuard &) = delete;
    CrashHandlerGuard &operator=(const CrashHandlerGuard &) = delete;
};
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## P

### `PrintCrashInfo`

```
    static void SignalHandler(int signal);
    static void PrintCrashInfo(int signal, const char *test_name);

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `private`

```

private:
    static void SignalHandler(int signal);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `public`

```
class CrashHandler {
public:
    // Install crash handlers for the current test
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## R

### `Remove`

```

    // Remove crash handlers
    static void Uninstall();
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `SetEnabled`

```
    // Enable/disable crash detection
    static void SetEnabled(bool enabled) { enabled_ = enabled; }

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `SignalHandler`

```
private:
    static void SignalHandler(int signal);
    static void PrintCrashInfo(int signal, const char *test_name);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `signal`

```
private:
    static void SignalHandler(int signal);
    static void PrintCrashInfo(int signal, const char *test_name);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `static`

```
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);

```

[↑ Back to docs](crash_handler_cppm_docs.md)


## T

### `test`

```
public:
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `test_name`

```
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## U

### `Uninstall`

```
    // Remove crash handlers
    static void Uninstall();

```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `void`

```
    // Install crash handlers for the current test
    static void InstallForTest(const char *test_name);

```

[↑ Back to docs](crash_handler_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](crash_handler_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](crash_handler_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
