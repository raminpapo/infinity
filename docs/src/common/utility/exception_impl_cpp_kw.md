# Keywords Index: exception_impl.cpp

**Source:** `src/common/utility/exception_impl.cpp`
**Total Keywords:** 143

---


## A

### `ADD_LOG_INFO`

```

#define ADD_LOG_INFO

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `AppendMessage`

```
void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name), ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `auto`

```
void PrintTransactionHistory() {
    auto *txn_manager = InfinityContext::instance().storage()->new_txn_manager();
    if (!txn_manager) {
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `CleanupInfoTracer`

```
    // if (storage != nullptr) {
    //     CleanupInfoTracer *cleanup_tracer = storage->cleanup_info_tracer();
    //     std::string error_msg = cle...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `char`

```

void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name),...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `cleanup_info_tracer`

```
    // if (storage != nullptr) {
    //     CleanupInfoTracer *cleanup_tracer = storage->cleanup_info_tracer();
    //     std::string error_msg = cle...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `cleanup_tracer`

```
    // if (storage != nullptr) {
    //     CleanupInfoTracer *cleanup_tracer = storage->cleanup_info_tracer();
    //     std::string error_msg = cle...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `const`

```

void PrintStacktrace(const std::string &err_msg) {
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `current`

```
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
    LOG_CRITICAL(to_string(std::stacktrace::current()));
}
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## D

### `data`

```
    auto pos = message.find_first_of('@', 0);
    return {message.data(), pos};
}
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `define`

```

#define ADD_LOG_INFO

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `defined`

```

#if defined(INFINITY_DEBUG) || defined(ADD_LOG_INFO)

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## E

### `Error`

```
void PrintStacktrace(const std::string &err_msg) {
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
    LOG_CRITICAL(to_string(std::stacktrace::cu...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `else`

```

#else

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `endif`

```

#endif

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `err_msg`

```

void PrintStacktrace(const std::string &err_msg) {
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `error_msg`

```
    //     CleanupInfoTracer *cleanup_tracer = storage->cleanup_info_tracer();
    //     std::string error_msg = cleanup_tracer->GetCleanupInfo();
  ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## F

### `Flush`

```
    }
    Logger::Flush();
    throw UnrecoverableException(location_message);
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `file_name`

```

void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name),...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `find_first_of`

```
std::string_view GetErrorMsg(const std::string &message) {
    auto pos = message.find_first_of('@', 0);
    return {message.data(), pos};
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `fmt`

```
void PrintStacktrace(const std::string &err_msg) {
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
    LOG_CRITICAL(to_string(std::stacktrace::cu...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `format`

```
void PrintStacktrace(const std::string &err_msg) {
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
    LOG_CRITICAL(to_string(std::stacktrace::cu...
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## G

### `GetCleanupInfo`

```
    //     CleanupInfoTracer *cleanup_tracer = storage->cleanup_info_tracer();
    //     std::string error_msg = cleanup_tracer->GetCleanupInfo();
  ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `GetErrorMsg`

```

std::string_view GetErrorMsg(const std::string &message) {
    auto pos = message.find_first_of('@', 0);
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `GetPrintStacktrace`

```
    auto location_message = fmt::format("{}@{}:{}", message, infinity::TrimPath(file_name), line);
    if (GetPrintStacktrace()) {
        PrintStackt...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `GetPrintTransactionHistory`

```
    if (storage != nullptr) {
        if (storage->new_txn_manager() != nullptr && GetPrintTransactionHistory()) {
            infinity::PrintTransact...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `GetTxnContextHistoriesNoLock`

```
    }
    std::vector<std::shared_ptr<TxnContext>> txn_contexts = txn_manager->GetTxnContextHistoriesNoLock();

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## H

### `history_count`

```
    std::ostringstream oss;
    size_t history_count = txn_contexts.size();
    for (size_t idx = 0; idx < history_count; ++idx) {
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## I

### `INFINITY_DEBUG`

```

#if defined(INFINITY_DEBUG) || defined(ADD_LOG_INFO)

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `IS_LOGGER_INITIALIZED`

```
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name), line));
    if (IS_LOGGER_INITIALIZED()) {
        LOG_ERROR(status.mess...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `InfinityContext`

```
void PrintTransactionHistory() {
    auto *txn_manager = InfinityContext::instance().storage()->new_txn_manager();
    if (!txn_manager) {
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `idx`

```
    size_t history_count = txn_contexts.size();
    for (size_t idx = 0; idx < history_count; ++idx) {
        std::shared_ptr<TxnContext> txn_history...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `import`

```

import :infinity_exception;
import :logger;
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:infinity_exception.impl;

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `infinity_context`

```
import :logger;
import :infinity_context;
import :new_txn_manager;
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:infinity_exception.impl;

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `infinity_exception`

```

module infinity_core:infinity_exception.impl;

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `instance`

```
void PrintTransactionHistory() {
    auto *txn_manager = InfinityContext::instance().storage()->new_txn_manager();
    if (!txn_manager) {
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `LOG_CRITICAL`

```
    }
    LOG_CRITICAL(oss.str());
}
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `LOG_ERROR`

```
    if (IS_LOGGER_INITIALIZED()) {
        LOG_ERROR(status.message());
    }
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `LOG_WARN`

```
    if (!txn_manager) {
        LOG_WARN("TxnManager is null");
        return;
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `Logger`

```
    }
    Logger::Flush();
    throw UnrecoverableException(location_message);
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `line`

```

void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name),...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `location_message`

```
    // }
    auto location_message = fmt::format("{}@{}:{}", message, infinity::TrimPath(file_name), line);
    if (GetPrintStacktrace()) {
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `logger`

```
import :infinity_exception;
import :logger;
import :infinity_context;
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `message`

```
    if (IS_LOGGER_INITIALIZED()) {
        LOG_ERROR(status.message());
    }
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `module`

```

module infinity_core:infinity_exception.impl;

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `move`

```
    //     std::string error_msg = cleanup_tracer->GetCleanupInfo();
    //     LOG_ERROR(std::move(error_msg));
    // }
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `new_txn_manager`

```
import :infinity_context;
import :new_txn_manager;
import :txn_context;
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `null`

```
    if (!txn_manager) {
        LOG_WARN("TxnManager is null");
        return;
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `nullptr`

```
    auto *storage = InfinityContext::instance().storage();
    if (storage != nullptr) {
        if (storage->new_txn_manager() != nullptr && GetPrint...
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `oss`

```

    std::ostringstream oss;
    size_t history_count = txn_contexts.size();
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `ostringstream`

```

    std::ostringstream oss;
    size_t history_count = txn_contexts.size();
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## P

### `PrintStacktrace`

```

void PrintStacktrace(const std::string &err_msg) {
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `PrintTransactionHistory`

```

void PrintTransactionHistory() {
    auto *txn_manager = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `pos`

```
std::string_view GetErrorMsg(const std::string &message) {
    auto pos = message.find_first_of('@', 0);
    return {message.data(), pos};
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## R

### `RecoverableError`

```

void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name),...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `RecoverableException`

```
    }
    throw RecoverableException(status);
}
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `return`

```
        LOG_WARN("TxnManager is null");
        return;
    }
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `Status`

```

void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name),...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `shared_ptr`

```
    }
    std::vector<std::shared_ptr<TxnContext>> txn_contexts = txn_manager->GetTxnContextHistoriesNoLock();

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `size`

```
    std::ostringstream oss;
    size_t history_count = txn_contexts.size();
    for (size_t idx = 0; idx < history_count; ++idx) {
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `size_t`

```
    std::ostringstream oss;
    size_t history_count = txn_contexts.size();
    for (size_t idx = 0; idx < history_count; ++idx) {
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `stacktrace`

```
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
    LOG_CRITICAL(to_string(std::stacktrace::current()));
}
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `status`

```

void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name),...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `storage`

```
void PrintTransactionHistory() {
    auto *txn_manager = InfinityContext::instance().storage()->new_txn_manager();
    if (!txn_manager) {
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `string`

```

    std::ostringstream oss;
    size_t history_count = txn_contexts.size();
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `string_view`

```

std::string_view GetErrorMsg(const std::string &message) {
    auto pos = message.find_first_of('@', 0);
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## T

### `ToString`

```
        std::shared_ptr<TxnContext> txn_history = txn_contexts[idx];
        oss << txn_history->ToString() << "\n";
    }
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `TrimPath`

```
void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name), ...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `TxnContext`

```
    }
    std::vector<std::shared_ptr<TxnContext>> txn_contexts = txn_manager->GetTxnContextHistoriesNoLock();

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `TxnManager`

```
    if (!txn_manager) {
        LOG_WARN("TxnManager is null");
        return;
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `throw`

```
    }
    throw RecoverableException(status);
}
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `to_string`

```
    LOG_CRITICAL(fmt::format("Error: {}", err_msg));
    LOG_CRITICAL(to_string(std::stacktrace::current()));
}
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `txn_context`

```
import :new_txn_manager;
import :txn_context;
import :utility;
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `txn_contexts`

```
    }
    std::vector<std::shared_ptr<TxnContext>> txn_contexts = txn_manager->GetTxnContextHistoriesNoLock();

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `txn_history`

```
    for (size_t idx = 0; idx < history_count; ++idx) {
        std::shared_ptr<TxnContext> txn_history = txn_contexts[idx];
        oss << txn_history...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `txn_manager`

```
import :infinity_context;
import :new_txn_manager;
import :txn_context;
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `UnrecoverableError`

```

void UnrecoverableError(const std::string &message, const char *file_name, u32 line) {
    auto *storage = InfinityContext::instance().storage();
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `UnrecoverableException`

```
    Logger::Flush();
    throw UnrecoverableException(location_message);
}
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `u32`

```

void RecoverableError(Status status, const char *file_name, u32 line) {
    status.AppendMessage(fmt::format("@{}:{}", infinity::TrimPath(file_name),...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `utility`

```
import :txn_context;
import :utility;

```

[↑ Back to docs](exception_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `vector`

```
    }
    std::vector<std::shared_ptr<TxnContext>> txn_contexts = txn_manager->GetTxnContextHistoriesNoLock();

```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `void`

```

void PrintTransactionHistory() {
    auto *txn_manager = InfinityContext::instance().storage()->new_txn_manager();
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](exception_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](exception_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
