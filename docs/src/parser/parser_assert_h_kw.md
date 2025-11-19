# Keywords Index: parser_assert.h

**Source:** `src/parser/parser_assert.h`
**Total Keywords:** 109

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parser_assert_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `auto`

```
        std::string path = file_name;
        const auto pos = path.find("/src/");
        if (pos != std::string::npos) {
```

[↑ Back to docs](parser_assert_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `bool`

```
#ifdef INFINITY_DEBUG
inline void ParserAssert(bool is_true,
                         const std::string &message,
```

[↑ Back to docs](parser_assert_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `c_str`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `char`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `class`

```

class ParserException : public std::exception {
public:
```

[↑ Back to docs](parser_assert_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](parser_assert_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `const`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `current`

```
                         const std::string &message,
                         const char *file_name = std::source_location::current().file_name(),
   ...
```

[↑ Back to docs](parser_assert_h_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](parser_assert_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](parser_assert_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `else`

```
}
#else

```

[↑ Back to docs](parser_assert_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](parser_assert_h_docs.md)

### `errmsg`

```

        std::string errmsg = std::string(message) + " @" + path + ":" + std::to_string(line);
        throw ParserException(errmsg);
```

[↑ Back to docs](parser_assert_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `exception`

```

class ParserException : public std::exception {
public:
```

[↑ Back to docs](parser_assert_h_docs.md)

### `explicit`

```
public:
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parser_assert_h_docs.md)


## F

### `false`

```

#define ParserError(message) ParserAssert(false, message)

```

[↑ Back to docs](parser_assert_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `file_name`

```
                         const std::string &message,
                         const char *file_name = std::source_location::current().file_name(),
   ...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `find`

```
        std::string path = file_name;
        const auto pos = path.find("/src/");
        if (pos != std::string::npos) {
```

[↑ Back to docs](parser_assert_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parser_assert_h_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parser_assert_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parser_assert_h_docs.md)


## I

### `INFINITY_DEBUG`

```

#ifdef INFINITY_DEBUG
inline void ParserAssert(bool is_true,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `ifdef`

```

#ifdef INFINITY_DEBUG
inline void ParserAssert(bool is_true,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](parser_assert_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](parser_assert_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](parser_assert_h_docs.md)

### `inline`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `is_true`

```
#ifdef INFINITY_DEBUG
inline void ParserAssert(bool is_true,
                         const std::string &message,
```

[↑ Back to docs](parser_assert_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parser_assert_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parser_assert_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parser_assert_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](parser_assert_h_docs.md)

### `line`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `message`

```
public:
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `message_`

```
public:
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `move`

```
public:
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept...
```

[↑ Back to docs](parser_assert_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](parser_assert_h_docs.md)

### `nodiscard`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `noexcept`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `npos`

```
        const auto pos = path.find("/src/");
        if (pos != std::string::npos) {
            path = path.substr(pos + 1);
```

[↑ Back to docs](parser_assert_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](parser_assert_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `override`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](parser_assert_h_docs.md)

### `ParserAssert`

```
#ifdef INFINITY_DEBUG
inline void ParserAssert(bool is_true,
                         const std::string &message,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `ParserError`

```

#define ParserError(message) ParserAssert(false, message)

```

[↑ Back to docs](parser_assert_h_docs.md)

### `ParserException`

```

class ParserException : public std::exception {
public:
```

[↑ Back to docs](parser_assert_h_docs.md)

### `path`

```
    if (!(is_true)) {
        std::string path = file_name;
        const auto pos = path.find("/src/");
```

[↑ Back to docs](parser_assert_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `pos`

```
        std::string path = file_name;
        const auto pos = path.find("/src/");
        if (pos != std::string::npos) {
```

[↑ Back to docs](parser_assert_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](parser_assert_h_docs.md)

### `private`

```

private:
    std::string message_;
```

[↑ Back to docs](parser_assert_h_docs.md)

### `public`

```

class ParserException : public std::exception {
public:
```

[↑ Back to docs](parser_assert_h_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `return`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](parser_assert_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `source_location`

```
                         const std::string &message,
                         const char *file_name = std::source_location::current().file_name(),
   ...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `src`

```
        std::string path = file_name;
        const auto pos = path.find("/src/");
        if (pos != std::string::npos) {
```

[↑ Back to docs](parser_assert_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](parser_assert_h_docs.md)

### `string`

```
public:
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `substr`

```
        if (pos != std::string::npos) {
            path = path.substr(pos + 1);
        }
```

[↑ Back to docs](parser_assert_h_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parser_assert_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `throw`

```
        std::string errmsg = std::string(message) + " @" + path + ":" + std::to_string(line);
        throw ParserException(errmsg);
    }
```

[↑ Back to docs](parser_assert_h_docs.md)

### `to_string`

```

        std::string errmsg = std::string(message) + " @" + path + ":" + std::to_string(line);
        throw ParserException(errmsg);
```

[↑ Back to docs](parser_assert_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `uint32_t`

```
                         const char *file_name = std::source_location::current().file_name(),
                         uint32_t line = std::source_loc...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parser_assert_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](parser_assert_h_docs.md)

### `void`

```
#ifdef INFINITY_DEBUG
inline void ParserAssert(bool is_true,
                         const std::string &message,
```

[↑ Back to docs](parser_assert_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `what`

```
    explicit ParserException(std::string message) : message_(std::move(message)) {}
    [[nodiscard]] inline const char *what() const noexcept overrid...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](parser_assert_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](parser_assert_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](parser_assert_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](parser_assert_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
