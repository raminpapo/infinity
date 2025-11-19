# Keywords Index: whitespace_analyzer_impl.cpp

**Source:** `src/common/analyzer/whitespace_analyzer_impl.cpp`
**Total Keywords:** 104

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `AnalyzeImpl`

```

int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:whitespace_analyzer.impl;

```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `auto`

```
    std::sort(delimiters_.begin(), delimiters_.end());
    const auto last_unique = std::unique(delimiters_.begin(), delimiters_.end());
    delimiter...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `begin`

```
    delimiters_ = delimiters;
    std::sort(delimiters_.begin(), delimiters_.end());
    const auto last_unique = std::unique(delimiters_.begin(), del...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `break`

```
                func(data, input_text.data() + search_start, input_text.size() - search_start, offset++, 0, false, 0);
                break;
        ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `const`

```

WhitespaceAnalyzer::WhitespaceAnalyzer(const std::string_view delimiters) {
    delimiters_ = delimiters;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## D

### `data`

```

int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `delimiters`

```

WhitespaceAnalyzer::WhitespaceAnalyzer(const std::string_view delimiters) {
    delimiters_ = delimiters;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `delimiters_`

```
WhitespaceAnalyzer::WhitespaceAnalyzer(const std::string_view delimiters) {
    delimiters_ = delimiters;
    std::sort(delimiters_.begin(), delimiter...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `else`

```
        return 0;
    } else {
        // split by delimiters
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `empty`

```
int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
        // split by std::isspace()
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `end`

```
    delimiters_ = delimiters;
    std::sort(delimiters_.begin(), delimiters_.end());
    const auto last_unique = std::unique(delimiters_.begin(), del...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `erase`

```
    const auto last_unique = std::unique(delimiters_.begin(), delimiters_.end());
    delimiters_.erase(last_unique, delimiters_.end());
}
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## F

### `false`

```
        while (is >> t) {
            func(data, t.data(), t.size(), offset++, 0, false, 0);
        }
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `find_first_of`

```
        while (search_start < input_text.size()) {
            const auto found = input_text.find_first_of(delimiters, search_start);
            if (...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `found`

```
        while (search_start < input_text.size()) {
            const auto found = input_text.find_first_of(delimiters, search_start);
            if (...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `func`

```

int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## H

### `HookType`

```

int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `import`

```

import :term;
import :analyzer;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:whitespace_analyzer.impl;

```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:whitespace_analyzer.impl;

```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `input`

```

int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `input_text`

```
        const std::string_view delimiters = delimiters_;
        const std::string_view input_text = input.text_;
        u32 search_start = 0;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `int`

```

int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `isspace`

```
    if (delimiters_.empty()) {
        // split by std::isspace()
        std::istringstream is(input.text_);
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `istringstream`

```
        // split by std::isspace()
        std::istringstream is(input.text_);
        std::string t;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `last_unique`

```
    std::sort(delimiters_.begin(), delimiters_.end());
    const auto last_unique = std::unique(delimiters_.begin(), delimiters_.end());
    delimiter...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `module`

```

module infinity_core:whitespace_analyzer.impl;

```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `npos`

```
            const auto found = input_text.find_first_of(delimiters, search_start);
            if (found == std::string_view::npos) {
                ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `offset`

```
        std::string t;
        u32 offset = 0;
        while (is >> t) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `return`

```
        }
        return 0;
    } else {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `search_start`

```
        const std::string_view input_text = input.text_;
        u32 search_start = 0;
        u32 offset = 0;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `size`

```
        while (is >> t) {
            func(data, t.data(), t.size(), offset++, 0, false, 0);
        }
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `sort`

```
    delimiters_ = delimiters;
    std::sort(delimiters_.begin(), delimiters_.end());
    const auto last_unique = std::unique(delimiters_.begin(), del...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `split`

```
    if (delimiters_.empty()) {
        // split by std::isspace()
        std::istringstream is(input.text_);
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `string`

```

WhitespaceAnalyzer::WhitespaceAnalyzer(const std::string_view delimiters) {
    delimiters_ = delimiters;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `string_view`

```

WhitespaceAnalyzer::WhitespaceAnalyzer(const std::string_view delimiters) {
    delimiters_ = delimiters;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## T

### `Term`

```

int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `term`

```

import :term;
import :analyzer;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `text_`

```
        // split by std::isspace()
        std::istringstream is(input.text_);
        std::string t;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `u32`

```
        std::string t;
        u32 offset = 0;
        while (is >> t) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `unique`

```
    std::sort(delimiters_.begin(), delimiters_.end());
    const auto last_unique = std::unique(delimiters_.begin(), delimiters_.end());
    delimiter...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `void`

```

int WhitespaceAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    if (delimiters_.empty()) {
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `WhitespaceAnalyzer`

```

WhitespaceAnalyzer::WhitespaceAnalyzer(const std::string_view delimiters) {
    delimiters_ = delimiters;
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `while`

```
        u32 offset = 0;
        while (is >> t) {
            func(data, t.data(), t.size(), offset++, 0, false, 0);
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `whitespace_analyzer`

```

module infinity_core:whitespace_analyzer.impl;

```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](whitespace_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
