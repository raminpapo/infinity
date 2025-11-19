# Keywords Index: korean_analyzer.cppm

**Source:** `src/common/analyzer/korean_analyzer.cppm`
**Total Keywords:** 111

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `bool`

```

    bool NextToken() override {
        while (DoNext()) {
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `CommonLanguageAnalyzer`

```

export class KoreanAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `c_str`

```
            mecab_->GetToken(token_str_);
            token_ = token_str_.c_str();
            len_ = token_str_.size();
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `class`

```

export class KoreanAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `common_analyzer`

```
import :term;
import :common_analyzer;
import :status;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `const`

```
public:
    KoreanAnalyzer(const std::string &path);

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## D

### `DoNext`

```
    bool NextToken() override {
        while (DoNext()) {
            mecab_->GetToken(token_str_);
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `export`

```

export module infinity_core:korean_analyzer;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## F

### `false`

```
        ResetToken();
        return false;
    }
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## G

### `GetToken`

```
        while (DoNext()) {
            mecab_->GetToken(token_str_);
            token_ = token_str_.c_str();
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `IsAlpha`

```

    bool IsAlpha() override { return mecab_->IsAlpha(); }

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `IsEnd`

```
    bool DoNext() {
        while (!mecab_->IsEnd()) {
            mecab_->Next();
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `IsSpecialChar`

```

    bool IsSpecialChar() override { return false; }

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `ijma`

```

import :ijma;
import :term;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `import`

```

import :ijma;
import :term;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `infinity`

```

export module infinity_core:korean_analyzer;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:korean_analyzer;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `input`

```
protected:
    void Parse(const std::string &input) override {
        mecab_->SetSentence(input);
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `is_index_`

```
            offset_ = local_offset_;
            is_index_ = true;
            return true;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## J

### `jma`

```

import :ijma;
import :term;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `KoreanAnalyzer`

```

export class KoreanAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `knowledge_path_`

```

    std::string knowledge_path_;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `korean_analyzer`

```

export module infinity_core:korean_analyzer;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `Load`

```

    Status Load();

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `len_`

```
            token_ = token_str_.c_str();
            len_ = token_str_.size();
            offset_ = local_offset_;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `local_offset_`

```
        mecab_->SetSentence(input);
        local_offset_ = -1;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## M

### `MeCab`

```

    jma::MeCab *mecab_{nullptr};

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `mecab_`

```
    void Parse(const std::string &input) override {
        mecab_->SetSentence(input);
        local_offset_ = -1;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## N

### `Next`

```

    bool NextToken() override {
        while (DoNext()) {
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `NextToken`

```

    bool NextToken() override {
        while (DoNext()) {
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `nullptr`

```

    jma::MeCab *mecab_{nullptr};

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `offset_`

```
        mecab_->SetSentence(input);
        local_offset_ = -1;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `other`

```

    KoreanAnalyzer(const KoreanAnalyzer &other);

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `override`

```
protected:
    void Parse(const std::string &input) override {
        mecab_->SetSentence(input);
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `own_mecab_`

```

    bool own_mecab_;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## P

### `Parse`

```
protected:
    void Parse(const std::string &input) override {
        mecab_->SetSentence(input);
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `path`

```
public:
    KoreanAnalyzer(const std::string &path);

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `private`

```

private:
    bool DoNext() {
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `protected`

```

protected:
    void Parse(const std::string &input) override {
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `public`

```

export class KoreanAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## R

### `ResetToken`

```

        ResetToken();
    }
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `return`

```
            is_index_ = true;
            return true;
        }
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `SetSentence`

```
    void Parse(const std::string &input) override {
        mecab_->SetSentence(input);
        local_offset_ = -1;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `Status`

```

    Status Load();

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `size`

```
            token_ = token_str_.c_str();
            len_ = token_str_.size();
            offset_ = local_offset_;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `status`

```
import :common_analyzer;
import :status;

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `std`

```
public:
    KoreanAnalyzer(const std::string &path);

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `string`

```
public:
    KoreanAnalyzer(const std::string &path);

```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## T

### `term`

```
import :ijma;
import :term;
import :common_analyzer;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `token_`

```
        while (DoNext()) {
            mecab_->GetToken(token_str_);
            token_ = token_str_.c_str();
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `token_str_`

```
        while (DoNext()) {
            mecab_->GetToken(token_str_);
            token_ = token_str_.c_str();
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `true`

```
            offset_ = local_offset_;
            is_index_ = true;
            return true;
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `void`

```
protected:
    void Parse(const std::string &input) override {
        mecab_->SetSentence(input);
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `while`

```
    bool NextToken() override {
        while (DoNext()) {
            mecab_->GetToken(token_str_);
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](korean_analyzer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
