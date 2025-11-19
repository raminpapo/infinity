# Keywords Index: search_options.cpp

**Source:** `src/parser/search_options.cpp`
**Total Keywords:** 114

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_options_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_options_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_options_cpp_docs.md)

### `auto`

```
        if (sem_idx == std::string::npos) {
            auto kv = ParseOption(options_str.substr(begin_idx));
            options_[kv.first] = kv.seco...
```

[↑ Back to docs](search_options_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `begin`

```
    }
    size_t begin_idx = 0;
    size_t len = options_str.length();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `begin_idx`

```
    }
    size_t begin_idx = 0;
    size_t len = options_str.length();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `bool`

```

bool SearchOptions::operator==(const SearchOptions &rhs) const {
    if (options_.size() != rhs.options_.size()) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `break`

```
            options_[kv.first] = kv.second;
            break;
        } else {
```

[↑ Back to docs](search_options_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `clear`

```
SearchOptions::SearchOptions(const std::string &options_str) {
    options_.clear();
    if (options_str.empty()) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `cnt`

```
    auto end = options_.end();
    int cnt = 0;
    for (; it != end; ++it, ++cnt) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `compat`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_options_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `const`

```

SearchOptions::SearchOptions(const std::string &options_str) {
    options_.clear();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_options_cpp_docs.md)


## D

### `define`

```
#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
import std.compat;
```

[↑ Back to docs](search_options_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_options_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `else`

```
            break;
        } else {
            auto kv = ParseOption(options_str.substr(begin_idx, sem_idx - begin_idx));
```

[↑ Back to docs](search_options_cpp_docs.md)

### `empty`

```
    options_.clear();
    if (options_str.empty()) {
        return;
```

[↑ Back to docs](search_options_cpp_docs.md)

### `end`

```
import std.compat;
#endif

```

[↑ Back to docs](search_options_cpp_docs.md)

### `endif`

```
import std.compat;
#endif

```

[↑ Back to docs](search_options_cpp_docs.md)

### `eq_idx`

```
std::pair<std::string, std::string> SearchOptions::ParseOption(const std::string_view &option) {
    size_t eq_idx = option.find_first_of('=', 0);
   ...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_options_cpp_docs.md)


## F

### `false`

```
    if (options_.size() != rhs.options_.size()) {
        return false;
    }
```

[↑ Back to docs](search_options_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `find`

```
    while (begin_idx < len) {
        size_t sem_idx = options_str.find_first_of(';', begin_idx);
        if (sem_idx == std::string::npos) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `find_first_of`

```
    while (begin_idx < len) {
        size_t sem_idx = options_str.find_first_of(';', begin_idx);
        if (sem_idx == std::string::npos) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `first`

```
    while (begin_idx < len) {
        size_t sem_idx = options_str.find_first_of(';', begin_idx);
        if (sem_idx == std::string::npos) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_options_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_options_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_options_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `ifndef`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](search_options_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `import`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_options_cpp_docs.md)

### `include`

```

#include "search_options.h"

```

[↑ Back to docs](search_options_cpp_docs.md)

### `infinity`

```

namespace infinity {

```

[↑ Back to docs](search_options_cpp_docs.md)

### `int`

```
    auto end = options_.end();
    int cnt = 0;
    for (; it != end; ++it, ++cnt) {
```

[↑ Back to docs](search_options_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_options_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_options_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_options_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_options_cpp_docs.md)

### `len`

```
    size_t begin_idx = 0;
    size_t len = options_str.length();
    while (begin_idx < len) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `length`

```
    size_t begin_idx = 0;
    size_t len = options_str.length();
    while (begin_idx < len) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](search_options_cpp_docs.md)


## M

### `make_pair`

```
    if (eq_idx == std::string::npos) {
        return std::make_pair(std::string(option), "");
    } else {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](search_options_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `npos`

```
        size_t sem_idx = options_str.find_first_of(';', begin_idx);
        if (sem_idx == std::string::npos) {
            auto kv = ParseOption(opti...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `num_options`

```
    std::ostringstream oss;
    //    size_t num_options = options_.size();
    auto it = options_.begin();
```

[↑ Back to docs](search_options_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `operator`

```

bool SearchOptions::operator==(const SearchOptions &rhs) const {
    if (options_.size() != rhs.options_.size()) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `option`

```

#include "search_options.h"

```

[↑ Back to docs](search_options_cpp_docs.md)

### `option_name`

```
    } else {
        std::string option_name(option.substr(0, eq_idx));
        std::string option_value(option.substr(eq_idx + 1));
```

[↑ Back to docs](search_options_cpp_docs.md)

### `option_value`

```
        std::string option_name(option.substr(0, eq_idx));
        std::string option_value(option.substr(eq_idx + 1));
        return std::make_pair(...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `options_`

```

SearchOptions::SearchOptions(const std::string &options_str) {
    options_.clear();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `options_str`

```

SearchOptions::SearchOptions(const std::string &options_str) {
    options_.clear();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `oss`

```
std::string SearchOptions::ToString() {
    std::ostringstream oss;
    //    size_t num_options = options_.size();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `ostringstream`

```
std::string SearchOptions::ToString() {
    std::ostringstream oss;
    //    size_t num_options = options_.size();
```

[↑ Back to docs](search_options_cpp_docs.md)


## P

### `PARESER_USE_STD_MODULE`

```

#ifndef PARESER_USE_STD_MODULE
#define PARESER_USE_STD_MODULE 1
```

[↑ Back to docs](search_options_cpp_docs.md)

### `PARESER_USE_THIRD_PARTY_MODULE`

```

#ifndef PARESER_USE_THIRD_PARTY_MODULE
#define PARESER_USE_THIRD_PARTY_MODULE 1
```

[↑ Back to docs](search_options_cpp_docs.md)

### `ParseOption`

```
        if (sem_idx == std::string::npos) {
            auto kv = ParseOption(options_str.substr(begin_idx));
            options_[kv.first] = kv.seco...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `pair`

```

std::pair<std::string, std::string> SearchOptions::ParseOption(const std::string_view &option) {
    size_t eq_idx = option.find_first_of('=', 0);
```

[↑ Back to docs](search_options_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_options_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_options_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `return`

```
    if (options_str.empty()) {
        return;
    }
```

[↑ Back to docs](search_options_cpp_docs.md)

### `rhs`

```

bool SearchOptions::operator==(const SearchOptions &rhs) const {
    if (options_.size() != rhs.options_.size()) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](search_options_cpp_docs.md)


## S

### `SearchOptions`

```

SearchOptions::SearchOptions(const std::string &options_str) {
    options_.clear();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `search_options`

```

#include "search_options.h"

```

[↑ Back to docs](search_options_cpp_docs.md)

### `second`

```
            auto kv = ParseOption(options_str.substr(begin_idx));
            options_[kv.first] = kv.second;
            break;
```

[↑ Back to docs](search_options_cpp_docs.md)

### `sem_idx`

```
    while (begin_idx < len) {
        size_t sem_idx = options_str.find_first_of(';', begin_idx);
        if (sem_idx == std::string::npos) {
```

[↑ Back to docs](search_options_cpp_docs.md)

### `size`

```
    }
    size_t begin_idx = 0;
    size_t len = options_str.length();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `size_t`

```
    }
    size_t begin_idx = 0;
    size_t len = options_str.length();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_options_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `std`

```
#define PARESER_USE_STD_MODULE 1
import std.compat;
#endif
```

[↑ Back to docs](search_options_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `string`

```

SearchOptions::SearchOptions(const std::string &options_str) {
    options_.clear();
```

[↑ Back to docs](search_options_cpp_docs.md)

### `string_view`

```

std::pair<std::string, std::string> SearchOptions::ParseOption(const std::string_view &option) {
    size_t eq_idx = option.find_first_of('=', 0);
```

[↑ Back to docs](search_options_cpp_docs.md)

### `substr`

```
        if (sem_idx == std::string::npos) {
            auto kv = ParseOption(options_str.substr(begin_idx));
            options_[kv.first] = kv.seco...
```

[↑ Back to docs](search_options_cpp_docs.md)


## T

### `ToString`

```

std::string SearchOptions::ToString() {
    std::ostringstream oss;
```

[↑ Back to docs](search_options_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_options_cpp_docs.md)

### `third_party`

```
#define PARESER_USE_THIRD_PARTY_MODULE 1
import third_party;
#endif
```

[↑ Back to docs](search_options_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `true`

```
    }
    return true;
}
```

[↑ Back to docs](search_options_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_options_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_options_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](search_options_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `while`

```
    size_t len = options_str.length();
    while (begin_idx < len) {
        size_t sem_idx = options_str.find_first_of(';', begin_idx);
```

[↑ Back to docs](search_options_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](search_options_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](search_options_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](search_options_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](search_options_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
