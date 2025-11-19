# Keywords Index: statement_common.h

**Source:** `src/parser/statement/statement_common.h`
**Total Keywords:** 134

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](statement_common_h_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](statement_common_h_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](statement_common_h_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](statement_common_h_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](statement_common_h_docs.md)

### `auto`

```
    static std::unique_ptr<InitParameter> ReadAdv(const char *&p) {
        auto init_param = std::make_unique<InitParameter>();
        init_param->p...
```

[↑ Back to docs](statement_common_h_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](statement_common_h_docs.md)

### `BVECS`

```
    kCSR,
    kBVECS,
    kPARQUET,
```

[↑ Back to docs](statement_common_h_docs.md)

### `bool`

```

    bool operator==(const InitParameter &other) const { return param_name_ == other.param_name_ && param_value_ == other.param_value_; }
};
```

[↑ Back to docs](statement_common_h_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](statement_common_h_docs.md)

### `CSR`

```
    kFVECS,
    kCSR,
    kBVECS,
```

[↑ Back to docs](statement_common_h_docs.md)

### `CSV`

```
enum class CopyFileType {
    kCSV,
    kJSON,
```

[↑ Back to docs](statement_common_h_docs.md)

### `CopyFileType`

```

enum class CopyFileType {
    kCSV,
```

[↑ Back to docs](statement_common_h_docs.md)

### `CopyFileTypeToStr`

```

inline std::shared_ptr<std::string> CopyFileTypeToStr(CopyFileType copy_file_type) {
    switch (copy_file_type) {
```

[↑ Back to docs](statement_common_h_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `case`

```
    switch (copy_file_type) {
        case CopyFileType::kCSV:
            return std::make_shared<std::string>("CSV");
```

[↑ Back to docs](statement_common_h_docs.md)

### `char`

```
struct TableName {
    char *schema_name_ptr_{nullptr};
    char *table_name_ptr_{nullptr};
```

[↑ Back to docs](statement_common_h_docs.md)

### `class`

```

enum class CopyFileType {
    kCSV,
```

[↑ Back to docs](statement_common_h_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](statement_common_h_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)

### `const`

```

constexpr size_t DEFAULT_MATCH_VECTOR_TOP_N = 10;
constexpr size_t DEFAULT_MATCH_SPARSE_TOP_N = 10;
```

[↑ Back to docs](statement_common_h_docs.md)

### `constexpr`

```

constexpr size_t DEFAULT_MATCH_VECTOR_TOP_N = 10;
constexpr size_t DEFAULT_MATCH_SPARSE_TOP_N = 10;
```

[↑ Back to docs](statement_common_h_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `copy_file_type`

```

inline std::shared_ptr<std::string> CopyFileTypeToStr(CopyFileType copy_file_type) {
    switch (copy_file_type) {
```

[↑ Back to docs](statement_common_h_docs.md)


## D

### `DEFAULT_MATCH_SPARSE_TOP_N`

```
constexpr size_t DEFAULT_MATCH_VECTOR_TOP_N = 10;
constexpr size_t DEFAULT_MATCH_SPARSE_TOP_N = 10;

```

[↑ Back to docs](statement_common_h_docs.md)

### `DEFAULT_MATCH_VECTOR_TOP_N`

```

constexpr size_t DEFAULT_MATCH_VECTOR_TOP_N = 10;
constexpr size_t DEFAULT_MATCH_SPARSE_TOP_N = 10;
```

[↑ Back to docs](statement_common_h_docs.md)

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](statement_common_h_docs.md)

### `delete`

```
        }
        delete init_params;
        return results;
```

[↑ Back to docs](statement_common_h_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](statement_common_h_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](statement_common_h_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](statement_common_h_docs.md)

### `enum`

```

enum class CopyFileType {
    kCSV,
```

[↑ Back to docs](statement_common_h_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)

### `exists_`

```
struct IfExistsInfo {
    bool exists_{false};
    bool if_exists_{false};
```

[↑ Back to docs](statement_common_h_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](statement_common_h_docs.md)


## F

### `FVECS`

```
    kJSONL,
    kFVECS,
    kCSR,
```

[↑ Back to docs](statement_common_h_docs.md)

### `false`

```
struct IfExistsInfo {
    bool exists_{false};
    bool if_exists_{false};
```

[↑ Back to docs](statement_common_h_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](statement_common_h_docs.md)


## G

### `GetSizeInBytes`

```

    size_t GetSizeInBytes() const { return sizeof(int) + param_name_.size() + sizeof(int) + param_value_.size(); }

```

[↑ Back to docs](statement_common_h_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](statement_common_h_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](statement_common_h_docs.md)


## I

### `IfExistsInfo`

```

struct IfExistsInfo {
    bool exists_{false};
```

[↑ Back to docs](statement_common_h_docs.md)

### `IfNotExistsInfo`

```

struct IfNotExistsInfo {
    bool exists_{false};
```

[↑ Back to docs](statement_common_h_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `InitParameter`

```

struct InitParameter {
    std::string param_name_{};
```

[↑ Back to docs](statement_common_h_docs.md)

### `Invalid`

```
    kPARQUET,
    kInvalid,
};
```

[↑ Back to docs](statement_common_h_docs.md)

### `if_exists_`

```
    bool exists_{false};
    bool if_exists_{false};
    std::string info_{};
```

[↑ Back to docs](statement_common_h_docs.md)

### `if_not_exists_`

```
    bool exists_{false};
    bool if_not_exists_{false};
    std::string info_{};
```

[↑ Back to docs](statement_common_h_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](statement_common_h_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](statement_common_h_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](statement_common_h_docs.md)

### `include`

```

#include "../type/serialize.h"

```

[↑ Back to docs](statement_common_h_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](statement_common_h_docs.md)

### `info_`

```
    bool if_exists_{false};
    std::string info_{};
};
```

[↑ Back to docs](statement_common_h_docs.md)

### `init_param`

```
    static std::unique_ptr<InitParameter> ReadAdv(const char *&p) {
        auto init_param = std::make_unique<InitParameter>();
        init_param->p...
```

[↑ Back to docs](statement_common_h_docs.md)

### `init_params`

```

    static std::vector<std::unique_ptr<InitParameter>> MakeInitParameterList(std::vector<InitParameter *> *init_params) {
        std::vector<std::un...
```

[↑ Back to docs](statement_common_h_docs.md)

### `inline`

```

inline std::shared_ptr<std::string> CopyFileTypeToStr(CopyFileType copy_file_type) {
    switch (copy_file_type) {
```

[↑ Back to docs](statement_common_h_docs.md)

### `int`

```

    size_t GetSizeInBytes() const { return sizeof(int) + param_name_.size() + sizeof(int) + param_value_.size(); }

```

[↑ Back to docs](statement_common_h_docs.md)


## J

### `JSON`

```
    kCSV,
    kJSON,
    kJSONL,
```

[↑ Back to docs](statement_common_h_docs.md)

### `JSONL`

```
    kJSON,
    kJSONL,
    kFVECS,
```

[↑ Back to docs](statement_common_h_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](statement_common_h_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](statement_common_h_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](statement_common_h_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](statement_common_h_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](statement_common_h_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](statement_common_h_docs.md)


## M

### `MakeInitParameterList`

```

    static std::vector<std::unique_ptr<InitParameter>> MakeInitParameterList(std::vector<InitParameter *> *init_params) {
        std::vector<std::un...
```

[↑ Back to docs](statement_common_h_docs.md)

### `make_shared`

```
        case CopyFileType::kCSV:
            return std::make_shared<std::string>("CSV");
        case CopyFileType::kJSON:
```

[↑ Back to docs](statement_common_h_docs.md)

### `make_unique`

```
    static std::unique_ptr<InitParameter> ReadAdv(const char *&p) {
        auto init_param = std::make_unique<InitParameter>();
        init_param->p...
```

[↑ Back to docs](statement_common_h_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](statement_common_h_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)

### `nullptr`

```
struct TableName {
    char *schema_name_ptr_{nullptr};
    char *table_name_ptr_{nullptr};
```

[↑ Back to docs](statement_common_h_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `once`

```

#pragma once

```

[↑ Back to docs](statement_common_h_docs.md)

### `operator`

```

    bool operator==(const InitParameter &other) const { return param_name_ == other.param_name_ && param_value_ == other.param_value_; }
};
```

[↑ Back to docs](statement_common_h_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `other`

```

    bool operator==(const InitParameter &other) const { return param_name_ == other.param_name_ && param_value_ == other.param_value_; }
};
```

[↑ Back to docs](statement_common_h_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](statement_common_h_docs.md)

### `PARQUET`

```
    kBVECS,
    kPARQUET,
    kInvalid,
```

[↑ Back to docs](statement_common_h_docs.md)

### `param_name_`

```
struct InitParameter {
    std::string param_name_{};
    std::string param_value_{};
```

[↑ Back to docs](statement_common_h_docs.md)

### `param_value_`

```
    std::string param_name_{};
    std::string param_value_{};

```

[↑ Back to docs](statement_common_h_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](statement_common_h_docs.md)

### `pragma`

```

#pragma once

```

[↑ Back to docs](statement_common_h_docs.md)

### `push_back`

```
        for (auto *init_param : *init_params) {
            results.push_back(std::unique_ptr<InitParameter>(init_param));
        }
```

[↑ Back to docs](statement_common_h_docs.md)


## R

### `ReadAdv`

```

    static std::unique_ptr<InitParameter> ReadAdv(const char *&p) {
        auto init_param = std::make_unique<InitParameter>();
```

[↑ Back to docs](statement_common_h_docs.md)

### `ReadBufAdv`

```
        auto init_param = std::make_unique<InitParameter>();
        init_param->param_name_ = ReadBufAdv<std::string>(p);
        init_param->param_v...
```

[↑ Back to docs](statement_common_h_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](statement_common_h_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `results`

```
    static std::vector<std::unique_ptr<InitParameter>> MakeInitParameterList(std::vector<InitParameter *> *init_params) {
        std::vector<std::uni...
```

[↑ Back to docs](statement_common_h_docs.md)

### `return`

```
        case CopyFileType::kCSV:
            return std::make_shared<std::string>("CSV");
        case CopyFileType::kJSON:
```

[↑ Back to docs](statement_common_h_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](statement_common_h_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](statement_common_h_docs.md)

### `schema_name_ptr_`

```
struct TableName {
    char *schema_name_ptr_{nullptr};
    char *table_name_ptr_{nullptr};
```

[↑ Back to docs](statement_common_h_docs.md)

### `serialize`

```

#include "../type/serialize.h"

```

[↑ Back to docs](statement_common_h_docs.md)

### `shared_ptr`

```

inline std::shared_ptr<std::string> CopyFileTypeToStr(CopyFileType copy_file_type) {
    switch (copy_file_type) {
```

[↑ Back to docs](statement_common_h_docs.md)

### `size`

```

constexpr size_t DEFAULT_MATCH_VECTOR_TOP_N = 10;
constexpr size_t DEFAULT_MATCH_SPARSE_TOP_N = 10;
```

[↑ Back to docs](statement_common_h_docs.md)

### `size_t`

```

constexpr size_t DEFAULT_MATCH_VECTOR_TOP_N = 10;
constexpr size_t DEFAULT_MATCH_SPARSE_TOP_N = 10;
```

[↑ Back to docs](statement_common_h_docs.md)

### `sizeof`

```

    size_t GetSizeInBytes() const { return sizeof(int) + param_name_.size() + sizeof(int) + param_value_.size(); }

```

[↑ Back to docs](statement_common_h_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](statement_common_h_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](statement_common_h_docs.md)

### `static`

```

    static std::unique_ptr<InitParameter> ReadAdv(const char *&p) {
        auto init_param = std::make_unique<InitParameter>();
```

[↑ Back to docs](statement_common_h_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](statement_common_h_docs.md)

### `string`

```

inline std::shared_ptr<std::string> CopyFileTypeToStr(CopyFileType copy_file_type) {
    switch (copy_file_type) {
```

[↑ Back to docs](statement_common_h_docs.md)

### `struct`

```

struct TableName {
    char *schema_name_ptr_{nullptr};
```

[↑ Back to docs](statement_common_h_docs.md)

### `switch`

```
inline std::shared_ptr<std::string> CopyFileTypeToStr(CopyFileType copy_file_type) {
    switch (copy_file_type) {
        case CopyFileType::kCSV:
```

[↑ Back to docs](statement_common_h_docs.md)


## T

### `TableName`

```

struct TableName {
    char *schema_name_ptr_{nullptr};
```

[↑ Back to docs](statement_common_h_docs.md)

### `ToString`

```

    std::string ToString() { return param_name_ + ": " + param_value_; }

```

[↑ Back to docs](statement_common_h_docs.md)

### `table_name_ptr_`

```
    char *schema_name_ptr_{nullptr};
    char *table_name_ptr_{nullptr};
};
```

[↑ Back to docs](statement_common_h_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](statement_common_h_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)

### `type`

```

#include "../type/serialize.h"

```

[↑ Back to docs](statement_common_h_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](statement_common_h_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](statement_common_h_docs.md)

### `unique_ptr`

```

    static std::unique_ptr<InitParameter> ReadAdv(const char *&p) {
        auto init_param = std::make_unique<InitParameter>();
```

[↑ Back to docs](statement_common_h_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](statement_common_h_docs.md)

### `vector`

```

    static std::vector<std::unique_ptr<InitParameter>> MakeInitParameterList(std::vector<InitParameter *> *init_params) {
        std::vector<std::un...
```

[↑ Back to docs](statement_common_h_docs.md)

### `void`

```

    void WriteAdv(char *&p) {
        WriteBufAdv(p, param_name_);
```

[↑ Back to docs](statement_common_h_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](statement_common_h_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](statement_common_h_docs.md)

### `WriteAdv`

```

    void WriteAdv(char *&p) {
        WriteBufAdv(p, param_name_);
```

[↑ Back to docs](statement_common_h_docs.md)

### `WriteBufAdv`

```
    void WriteAdv(char *&p) {
        WriteBufAdv(p, param_name_);
        WriteBufAdv(p, param_value_);
```

[↑ Back to docs](statement_common_h_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](statement_common_h_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](statement_common_h_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](statement_common_h_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](statement_common_h_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
