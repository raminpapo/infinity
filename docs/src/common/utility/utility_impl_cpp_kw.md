# Keywords Index: utility_impl.cpp

**Source:** `src/common/utility/utility_impl.cpp`
**Total Keywords:** 186

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `auto`

```
    std::string tmp_str;
    for (auto c : text) {
        if (c == delimiter) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `beg`

```
    size_t raw_file_size = input.tellg();
    input.seekg(0, input.beg);
    std::vector<char> raw_data(raw_file_size);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `begin`

```
    for (const auto &token : str | std::views::split(',')) {
        tokens.emplace_back(token.begin(), token.end());
    }
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `binary`

```
std::string CalcMD5(const std::string &input_file) {
    std::ifstream input(input_file, std::ios::binary);
    input.seekg(0, input.end);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `bool`

```

bool ParseIPPort(const std::string &str, std::string &ip, i64 &port) {
    static const std::regex pattern("^(\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `byte_size`

```

std::string FormatByteSize(u64 byte_size) {
    static const char *sizeSuffixes[] = {"B", "KB", "MB", "GB", "TB", "PB", "EB", "ZB", "YB"};
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `CalcMD5`

```

std::string CalcMD5(const char *input_str, size_t length) {
    MD5_CTX ctx;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `Concat`

```

std::string Concat(const std::vector<std::string> &v, char delimiter) {
    std::string ret;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `catch`

```
        return false;
    } catch (std::exception &e) {
        return false;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `char`

```
std::string FormatByteSize(u64 byte_size) {
    static const char *sizeSuffixes[] = {"B", "KB", "MB", "GB", "TB", "PB", "EB", "ZB", "YB"};

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `clear`

```
            parts.emplace_back(tmp_str);
            tmp_str.clear();
            continue;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `close`

```
    input.read(raw_data.data(), raw_file_size);
    input.close();
    std::string md5 = CalcMD5(raw_data.data(), raw_file_size);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `const`

```
std::string FormatByteSize(u64 byte_size) {
    static const char *sizeSuffixes[] = {"B", "KB", "MB", "GB", "TB", "PB", "EB", "ZB", "YB"};

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `continue`

```
            tmp_str.clear();
            continue;
        }
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `ctx`

```
std::string CalcMD5(const char *input_str, size_t length) {
    MD5_CTX ctx;
    MD5_Init(&ctx);
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## D

### `data`

```
    input.seekg(0, input.beg);
    std::vector<char> raw_data(raw_file_size);
    input.read(raw_data.data(), raw_file_size);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `default_values`

```
import :utility;
import :default_values;

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `delimiter`

```

std::vector<std::string> Partition(const std::string &text, char delimiter) {
    std::vector<std::string> parts;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `double`

```
    int suffixIndex = static_cast<int>(std::log2(byte_size) / 10);
    double size = static_cast<double>(byte_size) / (1 << (suffixIndex * 10));

```

[↑ Back to docs](utility_impl_cpp_docs.md)


## E

### `ExtractU64FromStringSuffix`

```

std::tuple<u64, bool> ExtractU64FromStringSuffix(const std::string &src, size_t offset) {
    size_t len = src.size();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `else`

```
            res = res * 10 + (ch - '0');
        } else {
            return {std::numeric_limits<u64>::max(), false};
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `emplace_back`

```
        if (c == delimiter) {
            parts.emplace_back(tmp_str);
            tmp_str.clear();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `empty`

```
IdentifierValidationStatus IdentifierValidation(const std::string &identifier) {
    if (identifier.empty()) {
        return IdentifierValidationStat...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `end`

```
    std::ifstream input(input_file, std::ios::binary);
    input.seekg(0, input.end);
    size_t raw_file_size = input.tellg();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `exception`

```
        return false;
    } catch (std::exception &e) {
        return false;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## F

### `FormatByteSize`

```

std::string FormatByteSize(u64 byte_size) {
    static const char *sizeSuffixes[] = {"B", "KB", "MB", "GB", "TB", "PB", "EB", "ZB", "YB"};
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `FormatTimeInfo`

```

std::string FormatTimeInfo(u64 seconds) {
    u64 second = seconds % 60;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `false`

```

        return false;
    } catch (std::exception &e) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `find`

```
    size_t start_pos = 0;
    while ((start_pos = ret.find(from, start_pos)) != std::string::npos) {
        ret.replace(start_pos, from.length(), to)...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `fixed`

```
    std::ostringstream oss;
    oss << std::fixed << std::setprecision(2) << size << sizeSuffixes[suffixIndex];
    return oss.str();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `fmt`

```
    if (seconds == 0) {
        return fmt::format("{}s", second);
    }
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `format`

```
    if (seconds == 0) {
        return fmt::format("{}s", second);
    }
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `from`

```

std::string StringTransform(const std::string &source, const std::string &from, const std::string &to) {
    std::string ret(source);
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## H

### `hex`

```

    std::stringstream hex_stream;
    for (int i = 0; i < MD5_DIGEST_LENGTH; ++i) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `hex_stream`

```

    std::stringstream hex_stream;
    for (int i = 0; i < MD5_DIGEST_LENGTH; ++i) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## I

### `IdentifierValidation`

```

IdentifierValidationStatus IdentifierValidation(const std::string &identifier) {
    if (identifier.empty()) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `IdentifierValidationStatus`

```

IdentifierValidationStatus IdentifierValidation(const std::string &identifier) {
    if (identifier.empty()) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `i64`

```

bool ParseIPPort(const std::string &str, std::string &ip, i64 &port) {
    static const std::regex pattern("^(\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `identifier`

```

IdentifierValidationStatus IdentifierValidation(const std::string &identifier) {
    if (identifier.empty()) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `identifier_len`

```

    u64 identifier_len = identifier.length();
    if (identifier_len >= MAX_IDENTIFIER_NAME_LENGTH) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `ifstream`

```
std::string CalcMD5(const std::string &input_file) {
    std::ifstream input(input_file, std::ios::binary);
    input.seekg(0, input.end);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `import`

```

import :utility;
import :default_values;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `include`

```

#include <openssl/md5.h>

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:utility.impl;

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:utility.impl;

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `input`

```

size_t NextPowerOfTwo(size_t input) {
    --input;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `input_file`

```

std::string CalcMD5(const std::string &input_file) {
    std::ifstream input(input_file, std::ios::binary);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `input_str`

```

std::string CalcMD5(const char *input_str, size_t length) {
    MD5_CTX ctx;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `int`

```

    int suffixIndex = static_cast<int>(std::log2(byte_size) / 10);
    double size = static_cast<double>(byte_size) / (1 << (suffixIndex * 10));
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `ios`

```
std::string CalcMD5(const std::string &input_file) {
    std::ifstream input(input_file, std::ios::binary);
    input.seekg(0, input.end);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `isalnum`

```
        char ch = identifier[i];
        if (!std::isalnum(ch) && ch != '_') {
            return IdentifierValidationStatus::kInvalidName;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `isalpha`

```

    if (!std::isalpha(identifier[0]) && identifier[0] != '_') {
        return IdentifierValidationStatus::kInvalidName;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `isspace`

```

    while (i < len && isspace(s[i])) {
        i++;
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `len`

```

    u64 identifier_len = identifier.length();
    if (identifier_len >= MAX_IDENTIFIER_NAME_LENGTH) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `length`

```

    u64 identifier_len = identifier.length();
    if (identifier_len >= MAX_IDENTIFIER_NAME_LENGTH) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `log2`

```

    int suffixIndex = static_cast<int>(std::log2(byte_size) / 10);
    double size = static_cast<double>(byte_size) / (1 << (suffixIndex * 10));
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## M

### `MAX_IDENTIFIER_NAME_LENGTH`

```
    u64 identifier_len = identifier.length();
    if (identifier_len >= MAX_IDENTIFIER_NAME_LENGTH) {
        return IdentifierValidationStatus::kExce...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `MD5_CTX`

```
std::string CalcMD5(const char *input_str, size_t length) {
    MD5_CTX ctx;
    MD5_Init(&ctx);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `MD5_DIGEST_LENGTH`

```

    unsigned char md[MD5_DIGEST_LENGTH];
    MD5_Final(md, &ctx);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `MD5_Final`

```
    unsigned char md[MD5_DIGEST_LENGTH];
    MD5_Final(md, &ctx);

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `MD5_Init`

```
    MD5_CTX ctx;
    MD5_Init(&ctx);
    MD5_Update(&ctx, input_str, length);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `MD5_Update`

```
    MD5_Init(&ctx);
    MD5_Update(&ctx, input_str, length);

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `matches`

```
    static const std::regex pattern("^(\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}):(\\d{1,5})$");
    std::smatch matches;

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `max`

```
        } else {
            return {std::numeric_limits<u64>::max(), false};
        }
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `md5`

```

#include <openssl/md5.h>

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `minute`

```
    seconds /= 60;
    u64 minute = seconds % 60;
    seconds -= minute;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](utility_impl_cpp_docs.md)


## N

### `NextPowerOfTwo`

```

size_t NextPowerOfTwo(size_t input) {
    --input;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `namespace`

```

namespace infinity::Utility {

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `npos`

```
    size_t start_pos = 0;
    while ((start_pos = ret.find(from, start_pos)) != std::string::npos) {
        ret.replace(start_pos, from.length(), to)...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `numeric_limits`

```
        } else {
            return {std::numeric_limits<u64>::max(), false};
        }
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `offset`

```

std::tuple<u64, bool> ExtractU64FromStringSuffix(const std::string &src, size_t offset) {
    size_t len = src.size();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `openssl`

```

#include <openssl/md5.h>

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `oss`

```

    std::ostringstream oss;
    oss << std::fixed << std::setprecision(2) << size << sizeSuffixes[suffixIndex];
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `ostringstream`

```

    std::ostringstream oss;
    oss << std::fixed << std::setprecision(2) << size << sizeSuffixes[suffixIndex];
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## P

### `ParseIPPort`

```

bool ParseIPPort(const std::string &str, std::string &ip, i64 &port) {
    static const std::regex pattern("^(\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `Partition`

```

std::vector<std::string> Partition(const std::string &text, char delimiter) {
    std::vector<std::string> parts;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `parts`

```
std::vector<std::string> Partition(const std::string &text, char delimiter) {
    std::vector<std::string> parts;
    std::string tmp_str;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `pattern`

```
bool ParseIPPort(const std::string &str, std::string &ip, i64 &port) {
    static const std::regex pattern("^(\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `pop_back`

```
    }
    ret.pop_back();
    return ret;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `port`

```

import :utility;
import :default_values;
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## R

### `raw_data`

```
    input.seekg(0, input.beg);
    std::vector<char> raw_data(raw_file_size);
    input.read(raw_data.data(), raw_file_size);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `raw_file_size`

```
    input.seekg(0, input.end);
    size_t raw_file_size = input.tellg();
    input.seekg(0, input.beg);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `read`

```
    std::vector<char> raw_data(raw_file_size);
    input.read(raw_data.data(), raw_file_size);
    input.close();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `regex`

```
bool ParseIPPort(const std::string &str, std::string &ip, i64 &port) {
    static const std::regex pattern("^(\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `regex_match`

```
    try {
        if (std::regex_match(str, matches, pattern)) {
            ip = matches[1];
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `replace`

```
    while ((start_pos = ret.find(from, start_pos)) != std::string::npos) {
        ret.replace(start_pos, from.length(), to);
        start_pos += to....
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `res`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `ret`

```
    input |= input >> 32;
    return ++input;
}
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `return`

```
    input |= input >> 32;
    return ++input;
}
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `SplitStrByComma`

```

std::vector<std::string> SplitStrByComma(std::string str) {
    std::vector<std::string> tokens;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `StringTransform`

```

std::string StringTransform(const std::string &source, const std::string &from, const std::string &to) {
    std::string ret(source);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `second`

```

std::string FormatTimeInfo(u64 seconds) {
    u64 second = seconds % 60;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `seconds`

```

std::string FormatTimeInfo(u64 seconds) {
    u64 second = seconds % 60;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `seekg`

```
    std::ifstream input(input_file, std::ios::binary);
    input.seekg(0, input.end);
    size_t raw_file_size = input.tellg();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `setfill`

```
    for (int i = 0; i < MD5_DIGEST_LENGTH; ++i) {
        hex_stream << std::hex << std::setw(2) << std::setfill('0') << static_cast<int>(md[i]);
    ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `setprecision`

```
    std::ostringstream oss;
    oss << std::fixed << std::setprecision(2) << size << sizeSuffixes[suffixIndex];
    return oss.str();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `setw`

```
    for (int i = 0; i < MD5_DIGEST_LENGTH; ++i) {
        hex_stream << std::hex << std::setw(2) << std::setfill('0') << static_cast<int>(md[i]);
    ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `size`

```

size_t NextPowerOfTwo(size_t input) {
    --input;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `size_t`

```

size_t NextPowerOfTwo(size_t input) {
    --input;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `smatch`

```
    static const std::regex pattern("^(\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}):(\\d{1,5})$");
    std::smatch matches;

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `source`

```

std::string StringTransform(const std::string &source, const std::string &from, const std::string &to) {
    std::string ret(source);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `split`

```
    std::vector<std::string> tokens;
    for (const auto &token : str | std::views::split(',')) {
        tokens.emplace_back(token.begin(), token.end...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `src`

```

std::tuple<u64, bool> ExtractU64FromStringSuffix(const std::string &src, size_t offset) {
    size_t len = src.size();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `start_pos`

```
    std::string ret(source);
    size_t start_pos = 0;
    while ((start_pos = ret.find(from, start_pos)) != std::string::npos) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `static`

```
std::string FormatByteSize(u64 byte_size) {
    static const char *sizeSuffixes[] = {"B", "KB", "MB", "GB", "TB", "PB", "EB", "ZB", "YB"};

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `static_cast`

```

    int suffixIndex = static_cast<int>(std::log2(byte_size) / 10);
    double size = static_cast<double>(byte_size) / (1 << (suffixIndex * 10));
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `stoi`

```
            ip = matches[1];
            port = std::stoi(matches[2]);
            return true;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `string`

```

std::string FormatByteSize(u64 byte_size) {
    static const char *sizeSuffixes[] = {"B", "KB", "MB", "GB", "TB", "PB", "EB", "ZB", "YB"};
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `stringstream`

```

    std::ostringstream oss;
    oss << std::fixed << std::setprecision(2) << size << sizeSuffixes[suffixIndex];
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `substr`

```

    std::string ss = s.substr(i, len - i);
    return ss;
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## T

### `TrimString`

```

std::string TrimString(const std::string &s) {
    int len = s.length();
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `tellg`

```
    input.seekg(0, input.end);
    size_t raw_file_size = input.tellg();
    input.seekg(0, input.beg);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `text`

```

std::vector<std::string> Partition(const std::string &text, char delimiter) {
    std::vector<std::string> parts;
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `tmp_str`

```
    std::vector<std::string> parts;
    std::string tmp_str;
    for (auto c : text) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `token`

```
std::vector<std::string> SplitStrByComma(std::string str) {
    std::vector<std::string> tokens;
    for (const auto &token : str | std::views::split(...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `tokens`

```
std::vector<std::string> SplitStrByComma(std::string str) {
    std::vector<std::string> tokens;
    for (const auto &token : str | std::views::split(...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `true`

```
            port = std::stoi(matches[2]);
            return true;
        }
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `try`

```

    try {
        if (std::regex_match(str, matches, pattern)) {
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `tuple`

```

std::tuple<u64, bool> ExtractU64FromStringSuffix(const std::string &src, size_t offset) {
    size_t len = src.size();
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `Utility`

```

namespace infinity::Utility {

```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `u64`

```

std::string FormatByteSize(u64 byte_size) {
    static const char *sizeSuffixes[] = {"B", "KB", "MB", "GB", "TB", "PB", "EB", "ZB", "YB"};
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `unsigned`

```

    unsigned char md[MD5_DIGEST_LENGTH];
    MD5_Final(md, &ctx);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `utility`

```

module infinity_core:utility.impl;

```

[↑ Back to docs](utility_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `vector`

```
    input.seekg(0, input.beg);
    std::vector<char> raw_data(raw_file_size);
    input.read(raw_data.data(), raw_file_size);
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `views`

```
    std::vector<std::string> tokens;
    for (const auto &token : str | std::views::split(',')) {
        tokens.emplace_back(token.begin(), token.end...
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `while`

```
    size_t start_pos = 0;
    while ((start_pos = ret.find(from, start_pos)) != std::string::npos) {
        ret.replace(start_pos, from.length(), to)...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utility_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
