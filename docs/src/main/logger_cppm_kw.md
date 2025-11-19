# Keywords Index: logger.cppm

**Source:** `src/main/logger.cppm`
**Total Keywords:** 126

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logger_cppm_docs.md)

### `bool`

```
export struct LoggerConfig {
    bool log_to_stdout_ = true;
    std::string log_file_path_ = "tmp.log";
```

[↑ Back to docs](logger_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_cppm_docs.md)

### `Config`

```

class Config;

```

[↑ Back to docs](logger_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `class`

```

class Config;

```

[↑ Back to docs](logger_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](logger_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)

### `config`

```
public:
    static Status Initialize(Config *config_ptr);

```

[↑ Back to docs](logger_cppm_docs.md)

### `config_ptr`

```
public:
    static Status Initialize(Config *config_ptr);

```

[↑ Back to docs](logger_cppm_docs.md)

### `const`

```

    static void Initialize(const LoggerConfig &config);
    static void Flush();
```

[↑ Back to docs](logger_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `critical`

```
    if (IS_LOGGER_INITIALIZED()) {
        infinity_logger->critical(msg);
    } else {
```

[↑ Back to docs](logger_cppm_docs.md)


## D

### `debug`

```

export inline bool SHOULD_LOG_DEBUG() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::debug); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](logger_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_cppm_docs.md)

### `else`

```
        infinity_logger->trace(msg);
    } else {
        fmt::print("[trace] {}\n", msg);
```

[↑ Back to docs](logger_cppm_docs.md)

### `error`

```
    if (IS_LOGGER_INITIALIZED()) {
        infinity_logger->error(msg);
    } else {
```

[↑ Back to docs](logger_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)

### `export`

```

export module infinity_core:logger;

```

[↑ Back to docs](logger_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_cppm_docs.md)

### `extern`

```

export extern std::shared_ptr<spdlog::logger> infinity_logger;

```

[↑ Back to docs](logger_cppm_docs.md)


## F

### `Flush`

```
    static void Initialize(const LoggerConfig &config);
    static void Flush();

```

[↑ Back to docs](logger_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)

### `flush`

```
    if (IS_LOGGER_INITIALIZED()) {
        infinity_logger->flush();
    }
```

[↑ Back to docs](logger_cppm_docs.md)

### `fmt`

```
    } else {
        fmt::print("[trace] {}\n", msg);
    }
```

[↑ Back to docs](logger_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_cppm_docs.md)


## G

### `get`

```

export inline bool IS_LOGGER_INITIALIZED() { return infinity_logger.get() != nullptr; }

```

[↑ Back to docs](logger_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_cppm_docs.md)


## I

### `IS_LOGGER_INITIALIZED`

```

export inline bool IS_LOGGER_INITIALIZED() { return infinity_logger.get() != nullptr; }

```

[↑ Back to docs](logger_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `Initialize`

```
public:
    static Status Initialize(Config *config_ptr);

```

[↑ Back to docs](logger_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_cppm_docs.md)

### `import`

```

import :status;

```

[↑ Back to docs](logger_cppm_docs.md)

### `infinity`

```

export module infinity_core:logger;

```

[↑ Back to docs](logger_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:logger;

```

[↑ Back to docs](logger_cppm_docs.md)

### `infinity_logger`

```

export extern std::shared_ptr<spdlog::logger> infinity_logger;

```

[↑ Back to docs](logger_cppm_docs.md)

### `info`

```

export inline bool SHOULD_LOG_INFO() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::info); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `inline`

```

export inline bool IS_LOGGER_INITIALIZED() { return infinity_logger.get() != nullptr; }

```

[↑ Back to docs](logger_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `LOG_CRITICAL`

```

export inline void LOG_CRITICAL(const std::string &msg) {
    if (IS_LOGGER_INITIALIZED()) {
```

[↑ Back to docs](logger_cppm_docs.md)

### `LOG_DEBUG`

```

export inline bool SHOULD_LOG_DEBUG() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::debug); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `LOG_ERROR`

```

export inline void LOG_ERROR(const std::string &msg) {
    if (IS_LOGGER_INITIALIZED()) {
```

[↑ Back to docs](logger_cppm_docs.md)

### `LOG_FLUSH`

```

export inline void LOG_FLUSH() {
    if (IS_LOGGER_INITIALIZED()) {
```

[↑ Back to docs](logger_cppm_docs.md)

### `LOG_INFO`

```

export inline bool SHOULD_LOG_INFO() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::info); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `LOG_TRACE`

```

export inline bool SHOULD_LOG_TRACE() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::trace); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `LOG_WARN`

```

export inline void LOG_WARN(const std::string &msg) {
    if (IS_LOGGER_INITIALIZED()) {
```

[↑ Back to docs](logger_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_cppm_docs.md)

### `LogLevel`

```
    size_t log_file_rotate_count_ = 5;
    LogLevel log_level_ = LogLevel::kInfo;
};
```

[↑ Back to docs](logger_cppm_docs.md)

### `Logger`

```

export struct LoggerConfig {
    bool log_to_stdout_ = true;
```

[↑ Back to docs](logger_cppm_docs.md)

### `LoggerConfig`

```

export struct LoggerConfig {
    bool log_to_stdout_ = true;
```

[↑ Back to docs](logger_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_cppm_docs.md)

### `level`

```
    size_t log_file_rotate_count_ = 5;
    LogLevel log_level_ = LogLevel::kInfo;
};
```

[↑ Back to docs](logger_cppm_docs.md)

### `level_enum`

```

export inline bool SHOULD_LOG_TRACE() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::trace); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](logger_cppm_docs.md)

### `log`

```

export module infinity_core:logger;

```

[↑ Back to docs](logger_cppm_docs.md)

### `log_file_max_size_`

```
    std::string log_file_path_ = "tmp.log";
    size_t log_file_max_size_ = 1024 * 1024 * 10;
    size_t log_file_rotate_count_ = 5;
```

[↑ Back to docs](logger_cppm_docs.md)

### `log_file_path_`

```
    bool log_to_stdout_ = true;
    std::string log_file_path_ = "tmp.log";
    size_t log_file_max_size_ = 1024 * 1024 * 10;
```

[↑ Back to docs](logger_cppm_docs.md)

### `log_file_rotate_count_`

```
    size_t log_file_max_size_ = 1024 * 1024 * 10;
    size_t log_file_rotate_count_ = 5;
    LogLevel log_level_ = LogLevel::kInfo;
```

[↑ Back to docs](logger_cppm_docs.md)

### `log_level_`

```
    size_t log_file_rotate_count_ = 5;
    LogLevel log_level_ = LogLevel::kInfo;
};
```

[↑ Back to docs](logger_cppm_docs.md)

### `log_to_stdout_`

```
export struct LoggerConfig {
    bool log_to_stdout_ = true;
    std::string log_file_path_ = "tmp.log";
```

[↑ Back to docs](logger_cppm_docs.md)

### `logger`

```

export module infinity_core:logger;

```

[↑ Back to docs](logger_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)

### `module`

```

export module infinity_core:logger;

```

[↑ Back to docs](logger_cppm_docs.md)

### `msg`

```

export inline void LOG_TRACE(const std::string &msg) {
    if (IS_LOGGER_INITIALIZED()) {
```

[↑ Back to docs](logger_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](logger_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)

### `nullptr`

```

export inline bool IS_LOGGER_INITIALIZED() { return infinity_logger.get() != nullptr; }

```

[↑ Back to docs](logger_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_cppm_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_cppm_docs.md)

### `print`

```
    } else {
        fmt::print("[trace] {}\n", msg);
    }
```

[↑ Back to docs](logger_cppm_docs.md)

### `public`

```
export class Logger {
public:
    static Status Initialize(Config *config_ptr);
```

[↑ Back to docs](logger_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `return`

```

export inline bool IS_LOGGER_INITIALIZED() { return infinity_logger.get() != nullptr; }

```

[↑ Back to docs](logger_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](logger_cppm_docs.md)


## S

### `SHOULD_LOG_DEBUG`

```

export inline bool SHOULD_LOG_DEBUG() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::debug); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `SHOULD_LOG_INFO`

```

export inline bool SHOULD_LOG_INFO() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::info); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `SHOULD_LOG_TRACE`

```

export inline bool SHOULD_LOG_TRACE() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::trace); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_cppm_docs.md)

### `Shutdown`

```

    static void Shutdown();
};
```

[↑ Back to docs](logger_cppm_docs.md)

### `Status`

```
public:
    static Status Initialize(Config *config_ptr);

```

[↑ Back to docs](logger_cppm_docs.md)

### `shared_ptr`

```

export extern std::shared_ptr<spdlog::logger> infinity_logger;

```

[↑ Back to docs](logger_cppm_docs.md)

### `should_log`

```

export inline bool SHOULD_LOG_TRACE() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::trace); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `size_t`

```
    std::string log_file_path_ = "tmp.log";
    size_t log_file_max_size_ = 1024 * 1024 * 10;
    size_t log_file_rotate_count_ = 5;
```

[↑ Back to docs](logger_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_cppm_docs.md)

### `spdlog`

```

export extern std::shared_ptr<spdlog::logger> infinity_logger;

```

[↑ Back to docs](logger_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](logger_cppm_docs.md)

### `static`

```
public:
    static Status Initialize(Config *config_ptr);

```

[↑ Back to docs](logger_cppm_docs.md)

### `status`

```

import :status;

```

[↑ Back to docs](logger_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](logger_cppm_docs.md)

### `string`

```
    bool log_to_stdout_ = true;
    std::string log_file_path_ = "tmp.log";
    size_t log_file_max_size_ = 1024 * 1024 * 10;
```

[↑ Back to docs](logger_cppm_docs.md)

### `struct`

```

export struct LoggerConfig {
    bool log_to_stdout_ = true;
```

[↑ Back to docs](logger_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](logger_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)

### `tmp`

```
    bool log_to_stdout_ = true;
    std::string log_file_path_ = "tmp.log";
    size_t log_file_max_size_ = 1024 * 1024 * 10;
```

[↑ Back to docs](logger_cppm_docs.md)

### `trace`

```

export inline bool SHOULD_LOG_TRACE() { return IS_LOGGER_INITIALIZED() && infinity_logger->should_log(spdlog::level::level_enum::trace); }

```

[↑ Back to docs](logger_cppm_docs.md)

### `true`

```
export struct LoggerConfig {
    bool log_to_stdout_ = true;
    std::string log_file_path_ = "tmp.log";
```

[↑ Back to docs](logger_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](logger_cppm_docs.md)

### `void`

```

    static void Initialize(const LoggerConfig &config);
    static void Flush();
```

[↑ Back to docs](logger_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](logger_cppm_docs.md)

### `warn`

```
    if (IS_LOGGER_INITIALIZED()) {
        infinity_logger->warn(msg);
    } else {
```

[↑ Back to docs](logger_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](logger_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](logger_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](logger_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](logger_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
