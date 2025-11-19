# Keywords Index: logger_impl.cpp

**Source:** `src/main/logger_impl.cpp`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `begin`

```
    }
    infinity_logger = std::make_shared<spdlog::logger>("infinity", sinks.begin(), sinks.end()); // NOLINT
    infinity_logger->set_pattern("[%H:...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `bool`

```
    size_t log_file_rotate_count = config_ptr->LogFileRotateCount();
    bool log_stdout = config_ptr->LogToStdout();

```

[↑ Back to docs](logger_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Config`

```

Status Logger::Initialize(Config *config_ptr) {
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `catch`

```
                                                                                          log_file_rotate_count); // NOLINT
        } catch (const std...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `cause`

```
        } catch (const std::exception &e) {
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
      ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `chrono`

```
    infinity_logger->flush_on(spdlog::level::warn);
    spdlog::flush_every(std::chrono::seconds(3));
    spdlog::details::registry::instance().regist...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `config`

```
import :logger;
import :config;

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `config_ptr`

```

Status Logger::Initialize(Config *config_ptr) {
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `const`

```
                                                                                          log_file_rotate_count); // NOLINT
        } catch (const std...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `create`

```
        } catch (const std::exception &e) {
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
      ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## D

### `details`

```
    spdlog::flush_every(std::chrono::seconds(3));
    spdlog::details::registry::instance().register_logger(infinity_logger);
    SetLogLevel(config_p...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## E

### `Error`

```
        } catch (const std::exception &e) {
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
      ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `else`

```
        spdlog::details::registry::instance().register_logger(infinity_logger);
    } else {
        std::vector<spdlog::sink_ptr> sinks{rotating_file...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `end`

```
    }
    infinity_logger = std::make_shared<spdlog::logger>("infinity", sinks.begin(), sinks.end()); // NOLINT
    infinity_logger->set_pattern("[%H:...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `error_msg`

```
        } catch (const std::exception &e) {
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
      ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `exception`

```
                                                                                          log_file_rotate_count); // NOLINT
        } catch (const std...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## F

### `Flush`

```

void Logger::Flush() {
    if (IS_LOGGER_INITIALIZED()) {
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `flush`

```
    infinity_logger->set_pattern("[%H:%M:%S.%e] [%t] [%^%l%$] %v");
    infinity_logger->flush_on(spdlog::level::warn);
    spdlog::flush_every(std::c...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `flush_every`

```
    infinity_logger->flush_on(spdlog::level::warn);
    spdlog::flush_every(std::chrono::seconds(3));
    spdlog::details::registry::instance().regist...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `flush_on`

```
    infinity_logger->set_pattern("[%H:%M:%S.%e] [%t] [%^%l%$] %v");
    infinity_logger->flush_on(spdlog::level::warn);
    spdlog::flush_every(std::c...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `fmt`

```
        } catch (const std::exception &e) {
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
      ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `format`

```
        } catch (const std::exception &e) {
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
      ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## G

### `GetLogLevel`

```
    spdlog::details::registry::instance().register_logger(infinity_logger);
    SetLogLevel(config_ptr->GetLogLevel());
    LOG_TRACE("Logger is initi...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `get`

```

    if (rotating_file_sinker.get() == nullptr) {
        try {
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## I

### `IS_LOGGER_INITIALIZED`

```
void Logger::Flush() {
    if (IS_LOGGER_INITIALIZED()) {
        infinity_logger->flush();
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Initialize`

```

Status Logger::Initialize(Config *config_ptr) {
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `import`

```

import :logger;
import :config;
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:logger.impl;

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:logger.impl;

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `infinity_logger`

```

std::shared_ptr<spdlog::logger> infinity_logger = nullptr;

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `initialized`

```
    SetLogLevel(config_ptr->GetLogLevel());
    LOG_TRACE("Logger is initialized.");
    return Status::OK();
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `instance`

```
    spdlog::flush_every(std::chrono::seconds(3));
    spdlog::details::registry::instance().register_logger(infinity_logger);
    SetLogLevel(config_p...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `LOG_TRACE`

```
    SetLogLevel(config_ptr->GetLogLevel());
    LOG_TRACE("Logger is initialized.");
    return Status::OK();
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `LogFileMaxSize`

```
Status Logger::Initialize(Config *config_ptr) {
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
    size_t log_file_rotate_count = config...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `LogFilePath`

```
        try {
            rotating_file_sinker = std::make_shared<spdlog::sinks::rotating_file_sink_mt>(config_ptr->LogFilePath(),
                   ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `LogFileRotateCount`

```
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
    size_t log_file_rotate_count = config_ptr->LogFileRotateCount();
    bool log_stdout ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `LogToStdout`

```
    size_t log_file_rotate_count = config_ptr->LogFileRotateCount();
    bool log_stdout = config_ptr->LogToStdout();

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Logger`

```

Status Logger::Initialize(Config *config_ptr) {
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `LoggerConfig`

```

void Logger::Initialize(const LoggerConfig &config) {
    bool log_stdout = config.log_to_stdout_;
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `level`

```
    infinity_logger->set_pattern("[%H:%M:%S.%e] [%t] [%^%l%$] %v");
    infinity_logger->flush_on(spdlog::level::warn);
    spdlog::flush_every(std::c...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log`

```

module infinity_core:logger.impl;

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log_file_max_size`

```
Status Logger::Initialize(Config *config_ptr) {
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
    size_t log_file_rotate_count = config...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log_file_max_size_`

```
        rotating_file_sinker = std::make_shared<spdlog::sinks::rotating_file_sink_mt>(config.log_file_path_,
                                         ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log_file_path_`

```
    if (rotating_file_sinker.get() == nullptr) {
        rotating_file_sinker = std::make_shared<spdlog::sinks::rotating_file_sink_mt>(config.log_file...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log_file_rotate_count`

```
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
    size_t log_file_rotate_count = config_ptr->LogFileRotateCount();
    bool log_stdout ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log_file_rotate_count_`

```
                                                                                      config.log_file_max_size_,
                                     ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log_level_`

```
    }
    SetLogLevel(config.log_level_);
}
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log_stdout`

```
    size_t log_file_rotate_count = config_ptr->LogFileRotateCount();
    bool log_stdout = config_ptr->LogToStdout();

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `log_to_stdout_`

```
void Logger::Initialize(const LoggerConfig &config) {
    bool log_stdout = config.log_to_stdout_;
    if (rotating_file_sinker.get() == nullptr) {
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `logger`

```

module infinity_core:logger.impl;

```

[↑ Back to docs](logger_impl_cpp_docs.md)


## M

### `make_shared`

```
        try {
            rotating_file_sinker = std::make_shared<spdlog::sinks::rotating_file_sink_mt>(config_ptr->LogFilePath(),
                   ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `module`

```

module infinity_core:logger.impl;

```

[↑ Back to docs](logger_impl_cpp_docs.md)


## N

### `NOLINT`

```
                                                                                          log_file_max_size,
                                         ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `nullptr`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `print`

```
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
            fmt::print("{}", error_msg);
         ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `push_back`

```
        }
        sinks.push_back(stdout_sinker);
    }
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## R

### `register_logger`

```
    spdlog::flush_every(std::chrono::seconds(3));
    spdlog::details::registry::instance().register_logger(infinity_logger);
    SetLogLevel(config_p...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `registry`

```
    spdlog::flush_every(std::chrono::seconds(3));
    spdlog::details::registry::instance().register_logger(infinity_logger);
    SetLogLevel(config_p...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `return`

```
            fmt::print("{}", error_msg);
            return Status::UnexpectedError(error_msg);
        }
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `rotating_file_sink_mt`

```
static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rota...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `rotating_file_sinker`

```
static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rota...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `SetLogLevel`

```
    spdlog::details::registry::instance().register_logger(infinity_logger);
    SetLogLevel(config_ptr->GetLogLevel());
    LOG_TRACE("Logger is initi...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Shutdown`

```

void Logger::Shutdown() {
    if (IS_LOGGER_INITIALIZED()) {
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Status`

```

Status Logger::Initialize(Config *config_ptr) {
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `seconds`

```
    infinity_logger->flush_on(spdlog::level::warn);
    spdlog::flush_every(std::chrono::seconds(3));
    spdlog::details::registry::instance().regist...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `set_pattern`

```
    infinity_logger = std::make_shared<spdlog::logger>("infinity", sinks.begin(), sinks.end()); // NOLINT
    infinity_logger->set_pattern("[%H:%M:%S....
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `shared_ptr`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `shutdown`

```
    if (stdout_sinker.get() != nullptr or rotating_file_sinker.get() != nullptr) {
        spdlog::shutdown();
        stdout_sinker = nullptr;
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `sink_ptr`

```
    }
    std::vector<spdlog::sink_ptr> sinks{rotating_file_sinker};

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `sinker`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `sinks`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `size_t`

```
Status Logger::Initialize(Config *config_ptr) {
    size_t log_file_max_size = config_ptr->LogFileMaxSize();
    size_t log_file_rotate_count = config...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `spdlog`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `static`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `std`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `stdout_color_sink_mt`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `stdout_sinker`

```

static std::shared_ptr<spdlog::sinks::stdout_color_sink_mt> stdout_sinker = nullptr;
static std::shared_ptr<spdlog::sinks::rotating_file_sink_mt> rot...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `string`

```
        } catch (const std::exception &e) {
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
      ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `try`

```
    if (rotating_file_sinker.get() == nullptr) {
        try {
            rotating_file_sinker = std::make_shared<spdlog::sinks::rotating_file_sink_m...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## U

### `UnexpectedError`

```
            fmt::print("{}", error_msg);
            return Status::UnexpectedError(error_msg);
        }
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `vector`

```
    }
    std::vector<spdlog::sink_ptr> sinks{rotating_file_sinker};

```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `void`

```

void Logger::Initialize(const LoggerConfig &config) {
    bool log_stdout = config.log_to_stdout_;
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `warn`

```
    infinity_logger->set_pattern("[%H:%M:%S.%e] [%t] [%^%l%$] %v");
    infinity_logger->flush_on(spdlog::level::warn);
    spdlog::flush_every(std::c...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `what`

```
        } catch (const std::exception &e) {
            std::string error_msg = fmt::format("Error to create log sinker, cause: {}", e.what());
      ...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logger_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
