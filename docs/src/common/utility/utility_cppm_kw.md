# Keywords Index: utility.cppm

**Source:** `src/common/utility/utility.cppm`
**Total Keywords:** 132

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_cppm_docs.md)

### `auto`

```
void ToLower(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::tolower(c); });
}
```

[↑ Back to docs](utility_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utility_cppm_docs.md)

### `begin`

```
void ToLower(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::tolower(c); });
}
```

[↑ Back to docs](utility_cppm_docs.md)

### `bool`

```

bool ParseIPPort(const std::string &str, std::string &ip, i64 &port);

```

[↑ Back to docs](utility_cppm_docs.md)

### `byte_size`

```
size_t NextPowerOfTwo(size_t input);
std::string FormatByteSize(u64 byte_size);
std::string FormatTimeInfo(u64 seconds);
```

[↑ Back to docs](utility_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_cppm_docs.md)

### `CalcMD5`

```

std::string CalcMD5(const char *input_str, size_t length);

```

[↑ Back to docs](utility_cppm_docs.md)

### `CompareByFirst`

```
template <typename T1, typename T2>
struct CompareByFirst {
    using P = std::pair<T1, T2>;
```

[↑ Back to docs](utility_cppm_docs.md)

### `CompareByFirstReverse`

```
template <typename T1, typename T2>
struct CompareByFirstReverse {
    using P = std::pair<T1, T2>;
```

[↑ Back to docs](utility_cppm_docs.md)

### `Concat`

```

std::string Concat(const std::vector<std::string> &v, char delimiter);

```

[↑ Back to docs](utility_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `char`

```

std::string CalcMD5(const char *input_str, size_t length);

```

[↑ Back to docs](utility_cppm_docs.md)

### `class`

```

enum class IdentifierValidationStatus {
    kOk,
```

[↑ Back to docs](utility_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](utility_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)

### `const`

```

IdentifierValidationStatus IdentifierValidation(const std::string &identifier);

```

[↑ Back to docs](utility_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utility_cppm_docs.md)


## D

### `delimiter`

```

std::vector<std::string> Partition(const std::string &text, char delimiter);

```

[↑ Back to docs](utility_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utility_cppm_docs.md)


## E

### `ExtractU64FromStringSuffix`

```

std::tuple<u64, bool> ExtractU64FromStringSuffix(const std::string &src, size_t offset);

```

[↑ Back to docs](utility_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_cppm_docs.md)

### `enum`

```

enum class IdentifierValidationStatus {
    kOk,
```

[↑ Back to docs](utility_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)

### `export`

```

export module infinity_core:utility;

```

[↑ Back to docs](utility_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_cppm_docs.md)


## F

### `FormatByteSize`

```
size_t NextPowerOfTwo(size_t input);
std::string FormatByteSize(u64 byte_size);
std::string FormatTimeInfo(u64 seconds);
```

[↑ Back to docs](utility_cppm_docs.md)

### `FormatTimeInfo`

```
std::string FormatByteSize(u64 byte_size);
std::string FormatTimeInfo(u64 seconds);

```

[↑ Back to docs](utility_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)

### `filename`

```

std::string CalcMD5(const std::string &filename);

```

[↑ Back to docs](utility_cppm_docs.md)

### `find`

```
std::string TrimPath(const std::string &path) {
    const auto pos = path.find("/src/");
    if (pos == std::string::npos)
```

[↑ Back to docs](utility_cppm_docs.md)

### `first`

```

    bool operator()(const P &lhs, const P &rhs) const { return lhs.first < rhs.first; }
};
```

[↑ Back to docs](utility_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_cppm_docs.md)

### `from`

```

std::string StringTransform(const std::string &source, const std::string &from, const std::string &to);

```

[↑ Back to docs](utility_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_cppm_docs.md)


## I

### `IdentifierValidation`

```

enum class IdentifierValidationStatus {
    kOk,
```

[↑ Back to docs](utility_cppm_docs.md)

### `IdentifierValidationStatus`

```

enum class IdentifierValidationStatus {
    kOk,
```

[↑ Back to docs](utility_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `i64`

```

bool ParseIPPort(const std::string &str, std::string &ip, i64 &port);

```

[↑ Back to docs](utility_cppm_docs.md)

### `identifier`

```

IdentifierValidationStatus IdentifierValidation(const std::string &identifier);

```

[↑ Back to docs](utility_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_cppm_docs.md)

### `import`

```

import :infinity_type;

```

[↑ Back to docs](utility_cppm_docs.md)

### `infinity`

```

export module infinity_core:utility;

```

[↑ Back to docs](utility_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:utility;

```

[↑ Back to docs](utility_cppm_docs.md)

### `infinity_type`

```

import :infinity_type;

```

[↑ Back to docs](utility_cppm_docs.md)

### `input`

```

size_t NextPowerOfTwo(size_t input);
std::string FormatByteSize(u64 byte_size);
```

[↑ Back to docs](utility_cppm_docs.md)

### `input_str`

```

std::string CalcMD5(const char *input_str, size_t length);

```

[↑ Back to docs](utility_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_cppm_docs.md)

### `length`

```

std::string CalcMD5(const char *input_str, size_t length);

```

[↑ Back to docs](utility_cppm_docs.md)

### `lhs`

```

    bool operator()(const P &lhs, const P &rhs) const { return lhs.first < rhs.first; }
};
```

[↑ Back to docs](utility_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](utility_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)

### `module`

```

export module infinity_core:utility;

```

[↑ Back to docs](utility_cppm_docs.md)


## N

### `NextPowerOfTwo`

```

size_t NextPowerOfTwo(size_t input);
std::string FormatByteSize(u64 byte_size);
```

[↑ Back to docs](utility_cppm_docs.md)

### `namespace`

```

export namespace infinity::Utility {

```

[↑ Back to docs](utility_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)

### `npos`

```
    const auto pos = path.find("/src/");
    if (pos == std::string::npos)
        return path;
```

[↑ Back to docs](utility_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `offset`

```

std::tuple<u64, bool> ExtractU64FromStringSuffix(const std::string &src, size_t offset);

```

[↑ Back to docs](utility_cppm_docs.md)

### `operator`

```

    bool operator()(const P &lhs, const P &rhs) const { return lhs.first < rhs.first; }
};
```

[↑ Back to docs](utility_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_cppm_docs.md)


## P

### `P`

```

size_t NextPowerOfTwo(size_t input);
std::string FormatByteSize(u64 byte_size);
```

[↑ Back to docs](utility_cppm_docs.md)

### `ParseIPPort`

```

bool ParseIPPort(const std::string &str, std::string &ip, i64 &port);

```

[↑ Back to docs](utility_cppm_docs.md)

### `Partition`

```

std::vector<std::string> Partition(const std::string &text, char delimiter);

```

[↑ Back to docs](utility_cppm_docs.md)

### `pair`

```
struct CompareByFirst {
    using P = std::pair<T1, T2>;

```

[↑ Back to docs](utility_cppm_docs.md)

### `path`

```

std::string TrimPath(const std::string &path) {
    const auto pos = path.find("/src/");
```

[↑ Back to docs](utility_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_cppm_docs.md)

### `port`

```

export module infinity_core:utility;

```

[↑ Back to docs](utility_cppm_docs.md)

### `pos`

```
std::string TrimPath(const std::string &path) {
    const auto pos = path.find("/src/");
    if (pos == std::string::npos)
```

[↑ Back to docs](utility_cppm_docs.md)


## R

### `ranges`

```
void ToLower(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::tolower(c); });
}
```

[↑ Back to docs](utility_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `return`

```
void ToLower(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::tolower(c); });
}
```

[↑ Back to docs](utility_cppm_docs.md)

### `rhs`

```

    bool operator()(const P &lhs, const P &rhs) const { return lhs.first < rhs.first; }
};
```

[↑ Back to docs](utility_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](utility_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_cppm_docs.md)

### `SplitStrByComma`

```

std::vector<std::string> SplitStrByComma(std::string str);

```

[↑ Back to docs](utility_cppm_docs.md)

### `StringTransform`

```

std::string StringTransform(const std::string &source, const std::string &from, const std::string &to);

```

[↑ Back to docs](utility_cppm_docs.md)

### `seconds`

```
std::string FormatByteSize(u64 byte_size);
std::string FormatTimeInfo(u64 seconds);

```

[↑ Back to docs](utility_cppm_docs.md)

### `size_t`

```

size_t NextPowerOfTwo(size_t input);
std::string FormatByteSize(u64 byte_size);
```

[↑ Back to docs](utility_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_cppm_docs.md)

### `source`

```

std::string StringTransform(const std::string &source, const std::string &from, const std::string &to);

```

[↑ Back to docs](utility_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](utility_cppm_docs.md)

### `src`

```

std::tuple<u64, bool> ExtractU64FromStringSuffix(const std::string &src, size_t offset);

```

[↑ Back to docs](utility_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](utility_cppm_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](utility_cppm_docs.md)

### `string`

```
size_t NextPowerOfTwo(size_t input);
std::string FormatByteSize(u64 byte_size);
std::string FormatTimeInfo(u64 seconds);
```

[↑ Back to docs](utility_cppm_docs.md)

### `struct`

```
template <typename T1, typename T2>
struct CompareByFirst {
    using P = std::pair<T1, T2>;
```

[↑ Back to docs](utility_cppm_docs.md)

### `substr`

```
        return path;
    return path.substr(pos + 1);
}
```

[↑ Back to docs](utility_cppm_docs.md)


## T

### `ToLower`

```

void ToLower(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::tolower(c); });
```

[↑ Back to docs](utility_cppm_docs.md)

### `ToUpper`

```

void ToUpper(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::toupper(c); });
```

[↑ Back to docs](utility_cppm_docs.md)

### `TrimPath`

```

std::string TrimPath(const std::string &path) {
    const auto pos = path.find("/src/");
```

[↑ Back to docs](utility_cppm_docs.md)

### `template`

```

template <typename T1, typename T2>
struct CompareByFirst {
```

[↑ Back to docs](utility_cppm_docs.md)

### `text`

```

std::vector<std::string> Partition(const std::string &text, char delimiter);

```

[↑ Back to docs](utility_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)

### `tolower`

```
void ToLower(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::tolower(c); });
}
```

[↑ Back to docs](utility_cppm_docs.md)

### `toupper`

```
void ToUpper(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::toupper(c); });
}
```

[↑ Back to docs](utility_cppm_docs.md)

### `transform`

```
void ToLower(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::tolower(c); });
}
```

[↑ Back to docs](utility_cppm_docs.md)

### `tuple`

```

std::tuple<u64, bool> ExtractU64FromStringSuffix(const std::string &src, size_t offset);

```

[↑ Back to docs](utility_cppm_docs.md)

### `typename`

```

template <typename T1, typename T2>
struct CompareByFirst {
```

[↑ Back to docs](utility_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_cppm_docs.md)

### `Utility`

```

export namespace infinity::Utility {

```

[↑ Back to docs](utility_cppm_docs.md)

### `u64`

```
size_t NextPowerOfTwo(size_t input);
std::string FormatByteSize(u64 byte_size);
std::string FormatTimeInfo(u64 seconds);
```

[↑ Back to docs](utility_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)

### `using`

```
struct CompareByFirst {
    using P = std::pair<T1, T2>;

```

[↑ Back to docs](utility_cppm_docs.md)

### `utility`

```

export module infinity_core:utility;

```

[↑ Back to docs](utility_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](utility_cppm_docs.md)

### `vector`

```

std::vector<std::string> Partition(const std::string &text, char delimiter);

```

[↑ Back to docs](utility_cppm_docs.md)

### `void`

```

void ToLower(std::string &str) {
    std::ranges::transform(str, str.begin(), [](auto c) { return std::tolower(c); });
```

[↑ Back to docs](utility_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](utility_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](utility_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](utility_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](utility_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](utility_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
