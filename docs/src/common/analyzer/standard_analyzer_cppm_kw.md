# Keywords Index: standard_analyzer.cppm

**Source:** `src/common/analyzer/standard_analyzer.cppm`
**Total Keywords:** 109

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `analyzer`

```

export module infinity_core:standard_analyzer;

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `bool`

```

    inline bool NextToken() override {
        if (DoNext()) {
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `CommonLanguageAnalyzer`

```
namespace infinity {
export class StandardAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `class`

```
namespace infinity {
export class StandardAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `common_analyzer`

```
import :tokenizer;
import :common_analyzer;

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `const`

```
protected:
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `continue`

```
            } else {
                continue;
            }
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## D

### `DoNext`

```
    inline bool NextToken() override {
        if (DoNext()) {
            token_ = tokenizer_.GetToken();
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `else`

```
            return true;
        } else {
            ResetToken();
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `end_offset_`

```
            offset_ = get_char_offset_ ? tokenizer_.GetTokenStartCursor() : local_offset_;
            end_offset_ = tokenizer_.GetInputCursor();
    ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `export`

```

export module infinity_core:standard_analyzer;

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## F

### `false`

```
            ResetToken();
            return false;
        }
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## G

### `GetInputCursor`

```
            offset_ = get_char_offset_ ? tokenizer_.GetTokenStartCursor() : local_offset_;
            end_offset_ = tokenizer_.GetInputCursor();
    ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `GetLength`

```
            token_ = tokenizer_.GetToken();
            len_ = tokenizer_.GetLength();
            offset_ = get_char_offset_ ? tokenizer_.GetTokenSta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `GetToken`

```
        if (DoNext()) {
            token_ = tokenizer_.GetToken();
            len_ = tokenizer_.GetLength();
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `GetTokenStartCursor`

```
            len_ = tokenizer_.GetLength();
            offset_ = get_char_offset_ ? tokenizer_.GetTokenStartCursor() : local_offset_;
            end_...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `get_char_offset_`

```
            len_ = tokenizer_.GetLength();
            offset_ = get_char_offset_ ? tokenizer_.GetTokenStartCursor() : local_offset_;
            end_...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `InitStemmer`

```

    void InitStemmer(Language language) { CommonLanguageAnalyzer::InitStemmer(language); }

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `IsAlpha`

```
    }
    inline bool IsAlpha() override { return true; }

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `IsDelimiter`

```

    inline bool IsSpecialChar() override { return tokenizer_.IsDelimiter(); }
};
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `IsSpecialChar`

```
        while (tokenizer_.NextToken()) {
            if (!IsSpecialChar()) {
                return true;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `import`

```

import :term;
import :stemmer;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `infinity`

```

export module infinity_core:standard_analyzer;

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:standard_analyzer;

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `inline`

```
protected:
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `input`

```
protected:
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `is_index_`

```
            local_offset_++;
            is_index_ = true;
            return true;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `Language`

```
namespace infinity {
export class StandardAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `len_`

```
            token_ = tokenizer_.GetToken();
            len_ = tokenizer_.GetLength();
            offset_ = get_char_offset_ ? tokenizer_.GetTokenSta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `local_offset_`

```
        tokenizer_.Tokenize(input);
        local_offset_ = 0;
        ResetToken();
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `module`

```

export module infinity_core:standard_analyzer;

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## N

### `NextToken`

```

    inline bool NextToken() override {
        if (DoNext()) {
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `namespace`

```

namespace infinity {
export class StandardAnalyzer : public CommonLanguageAnalyzer {
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `offset_`

```
        tokenizer_.Tokenize(input);
        local_offset_ = 0;
        ResetToken();
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `override`

```
protected:
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## P

### `Parse`

```
protected:
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `protected`

```

protected:
    inline void Parse(const std::string &input) override {
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `public`

```
namespace infinity {
export class StandardAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## R

### `ResetToken`

```
        local_offset_ = 0;
        ResetToken();
    }
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `return`

```
            is_index_ = true;
            return true;
        } else {
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `StandardAnalyzer`

```
namespace infinity {
export class StandardAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `standard_analyzer`

```

export module infinity_core:standard_analyzer;

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `std`

```
protected:
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `stemmer`

```
import :term;
import :stemmer;
import :analyzer;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `string`

```
protected:
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## T

### `Tokenize`

```
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
        local_offset_ = 0;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `term`

```

import :term;
import :stemmer;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `token_`

```
        if (DoNext()) {
            token_ = tokenizer_.GetToken();
            len_ = tokenizer_.GetLength();
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `tokenizer`

```
import :analyzer;
import :tokenizer;
import :common_analyzer;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `tokenizer_`

```
    inline void Parse(const std::string &input) override {
        tokenizer_.Tokenize(input);
        local_offset_ = 0;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `true`

```
            local_offset_++;
            is_index_ = true;
            return true;
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `virtual`

```

    virtual ~StandardAnalyzer() {}

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `void`

```

    void InitStemmer(Language language) { CommonLanguageAnalyzer::InitStemmer(language); }

```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `while`

```
    bool DoNext() {
        while (tokenizer_.NextToken()) {
            if (!IsSpecialChar()) {
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](standard_analyzer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
