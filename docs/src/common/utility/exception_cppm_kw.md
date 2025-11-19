# Keywords Index: exception.cppm

**Source:** `src/common/utility/exception.cppm`
**Total Keywords:** 122

---


## A

### `ADD_LOG_INFO`

```

#define ADD_LOG_INFO

```

[↑ Back to docs](exception_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_cppm_docs.md)

### `atomic_bool`

```

std::atomic_bool print_stacktrace = true;

```

[↑ Back to docs](exception_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](exception_cppm_docs.md)

### `bool`

```

std::atomic_bool print_stacktrace = true;

```

[↑ Back to docs](exception_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `c_str`

```
    explicit UnrecoverableException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept ...
```

[↑ Back to docs](exception_cppm_docs.md)

### `char`

```
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept override {...
```

[↑ Back to docs](exception_cppm_docs.md)

### `class`

```

export class RecoverableException : public std::exception {
public:
```

[↑ Back to docs](exception_cppm_docs.md)

### `clone`

```

    RecoverableException(const RecoverableException &other) : status_(other.status_.clone()) {}

```

[↑ Back to docs](exception_cppm_docs.md)

### `code`

```

    inline ErrorCode ErrorCode() const { return status_.code(); }

```

[↑ Back to docs](exception_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)

### `const`

```

export void PrintStacktrace(const std::string &err_msg);
export void PrintTransactionHistory();
```

[↑ Back to docs](exception_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `current`

```
export void RecoverableError(Status status,
                             const char *file_name = std::source_location::current().file_name(),
        ...
```

[↑ Back to docs](exception_cppm_docs.md)


## D

### `define`

```

#define ADD_LOG_INFO

```

[↑ Back to docs](exception_cppm_docs.md)

### `defined`

```

#if defined(INFINITY_DEBUG) || defined(ADD_LOG_INFO)

```

[↑ Back to docs](exception_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](exception_cppm_docs.md)


## E

### `ErrorCode`

```

    inline ErrorCode ErrorCode() const { return status_.code(); }

```

[↑ Back to docs](exception_cppm_docs.md)

### `ErrorMessage`

```

    inline std::string_view ErrorMessage() const { return status_.message(); }

```

[↑ Back to docs](exception_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_cppm_docs.md)

### `else`

```

#else

```

[↑ Back to docs](exception_cppm_docs.md)

### `enable`

```
export bool GetPrintStacktrace() { return print_stacktrace.load(); }
export void SetPrintStacktrace(bool enable) { print_stacktrace.store(enable); }

```

[↑ Back to docs](exception_cppm_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](exception_cppm_docs.md)

### `err_msg`

```

export void PrintStacktrace(const std::string &err_msg);
export void PrintTransactionHistory();
```

[↑ Back to docs](exception_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)

### `exception`

```

export module infinity_core:infinity_exception;

```

[↑ Back to docs](exception_cppm_docs.md)

### `explicit`

```
public:
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept ov...
```

[↑ Back to docs](exception_cppm_docs.md)

### `export`

```

export module infinity_core:infinity_exception;

```

[↑ Back to docs](exception_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_cppm_docs.md)


## F

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)

### `file_name`

```
export void RecoverableError(Status status,
                             const char *file_name = std::source_location::current().file_name(),
        ...
```

[↑ Back to docs](exception_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_cppm_docs.md)


## G

### `GetErrorMsg`

```

export std::string_view GetErrorMsg(const std::string &message);

```

[↑ Back to docs](exception_cppm_docs.md)

### `GetPrintStacktrace`

```

export bool GetPrintStacktrace() { return print_stacktrace.load(); }
export void SetPrintStacktrace(bool enable) { print_stacktrace.store(enable); }
```

[↑ Back to docs](exception_cppm_docs.md)

### `GetPrintTransactionHistory`

```
std::atomic_bool print_transaction_history = true;
export bool GetPrintTransactionHistory() { return print_transaction_history.load(); }
export void S...
```

[↑ Back to docs](exception_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_cppm_docs.md)


## I

### `INFINITY_DEBUG`

```

#if defined(INFINITY_DEBUG) || defined(ADD_LOG_INFO)

```

[↑ Back to docs](exception_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](exception_cppm_docs.md)

### `infinity`

```

export module infinity_core:infinity_exception;

```

[↑ Back to docs](exception_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:infinity_exception;

```

[↑ Back to docs](exception_cppm_docs.md)

### `infinity_exception`

```

export module infinity_core:infinity_exception;

```

[↑ Back to docs](exception_cppm_docs.md)

### `inline`

```
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept override {...
```

[↑ Back to docs](exception_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](exception_cppm_docs.md)

### `line`

```
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept override {...
```

[↑ Back to docs](exception_cppm_docs.md)

### `load`

```

export bool GetPrintStacktrace() { return print_stacktrace.load(); }
export void SetPrintStacktrace(bool enable) { print_stacktrace.store(enable); }
```

[↑ Back to docs](exception_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)

### `message`

```
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept override {...
```

[↑ Back to docs](exception_cppm_docs.md)

### `message_`

```
public:
    explicit UnrecoverableException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const n...
```

[↑ Back to docs](exception_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](exception_cppm_docs.md)

### `move`

```
public:
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept ov...
```

[↑ Back to docs](exception_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](exception_cppm_docs.md)

### `nodiscard`

```
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept override {...
```

[↑ Back to docs](exception_cppm_docs.md)

### `noexcept`

```
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept override {...
```

[↑ Back to docs](exception_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `other`

```

    RecoverableException(const RecoverableException &other) : status_(other.status_.clone()) {}

```

[↑ Back to docs](exception_cppm_docs.md)

### `override`

```
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept override {...
```

[↑ Back to docs](exception_cppm_docs.md)


## P

### `PrintStacktrace`

```

export bool GetPrintStacktrace() { return print_stacktrace.load(); }
export void SetPrintStacktrace(bool enable) { print_stacktrace.store(enable); }
```

[↑ Back to docs](exception_cppm_docs.md)

### `PrintTransactionHistory`

```
std::atomic_bool print_transaction_history = true;
export bool GetPrintTransactionHistory() { return print_transaction_history.load(); }
export void S...
```

[↑ Back to docs](exception_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_cppm_docs.md)

### `print_stacktrace`

```

std::atomic_bool print_stacktrace = true;

```

[↑ Back to docs](exception_cppm_docs.md)

### `print_transaction_history`

```

std::atomic_bool print_transaction_history = true;
export bool GetPrintTransactionHistory() { return print_transaction_history.load(); }
```

[↑ Back to docs](exception_cppm_docs.md)

### `private`

```

private:
    Status status_;
```

[↑ Back to docs](exception_cppm_docs.md)

### `public`

```

export class RecoverableException : public std::exception {
public:
```

[↑ Back to docs](exception_cppm_docs.md)


## R

### `RecoverableError`

```

export void RecoverableError(Status status,
                             const char *file_name = std::source_location::current().file_name(),
```

[↑ Back to docs](exception_cppm_docs.md)

### `RecoverableException`

```

export class RecoverableException : public std::exception {
public:
```

[↑ Back to docs](exception_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `return`

```

export bool GetPrintStacktrace() { return print_stacktrace.load(); }
export void SetPrintStacktrace(bool enable) { print_stacktrace.store(enable); }
```

[↑ Back to docs](exception_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_cppm_docs.md)

### `SetPrintStacktrace`

```
export bool GetPrintStacktrace() { return print_stacktrace.load(); }
export void SetPrintStacktrace(bool enable) { print_stacktrace.store(enable); }

```

[↑ Back to docs](exception_cppm_docs.md)

### `SetPrintTransactionHistory`

```
export bool GetPrintTransactionHistory() { return print_transaction_history.load(); }
export void SetPrintTransactionHistory(bool enable) { print_tran...
```

[↑ Back to docs](exception_cppm_docs.md)

### `Status`

```
public:
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept ov...
```

[↑ Back to docs](exception_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_cppm_docs.md)

### `source_location`

```
export void RecoverableError(Status status,
                             const char *file_name = std::source_location::current().file_name(),
        ...
```

[↑ Back to docs](exception_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_cppm_docs.md)

### `status`

```

import :status;

```

[↑ Back to docs](exception_cppm_docs.md)

### `status_`

```
public:
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept ov...
```

[↑ Back to docs](exception_cppm_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](exception_cppm_docs.md)

### `store`

```
export bool GetPrintStacktrace() { return print_stacktrace.load(); }
export void SetPrintStacktrace(bool enable) { print_stacktrace.store(enable); }

```

[↑ Back to docs](exception_cppm_docs.md)

### `string`

```

export void PrintStacktrace(const std::string &err_msg);
export void PrintTransactionHistory();
```

[↑ Back to docs](exception_cppm_docs.md)

### `string_view`

```

    inline std::string_view ErrorMessage() const { return status_.message(); }

```

[↑ Back to docs](exception_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)

### `true`

```

std::atomic_bool print_stacktrace = true;

```

[↑ Back to docs](exception_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_cppm_docs.md)

### `UnrecoverableError`

```

export void UnrecoverableError(const std::string &message,
                               const char *file_name = std::source_location::current().fil...
```

[↑ Back to docs](exception_cppm_docs.md)

### `UnrecoverableException`

```

export class UnrecoverableException : public std::exception {
public:
```

[↑ Back to docs](exception_cppm_docs.md)

### `u32`

```
                             const char *file_name = std::source_location::current().file_name(),
                             u32 line = std::source_...
```

[↑ Back to docs](exception_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_cppm_docs.md)

### `void`

```
export bool GetPrintStacktrace() { return print_stacktrace.load(); }
export void SetPrintStacktrace(bool enable) { print_stacktrace.store(enable); }

```

[↑ Back to docs](exception_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_cppm_docs.md)

### `what`

```
    explicit RecoverableException(Status status) : status_(std::move(status)) {}
    [[nodiscard]] inline const char *what() const noexcept override {...
```

[↑ Back to docs](exception_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](exception_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
