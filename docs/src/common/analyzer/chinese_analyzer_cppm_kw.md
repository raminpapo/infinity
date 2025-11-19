# Keywords Index: chinese_analyzer.cppm

**Source:** `src/common/analyzer/chinese_analyzer.cppm`
**Total Keywords:** 117

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `Accept_token`

```

    bool Accept_token(const std::string &term) { return !stopwords_->contains(term); }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `analyzer`

```

export module infinity_core:chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `bool`

```

    bool NextToken() override;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `ChineseAnalyzer`

```

export class ChineseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `CommonLanguageAnalyzer`

```

export class ChineseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `CutGrain`

```

    void SetCutGrain(CutGrain cut_grain) { cut_grain_ = cut_grain; }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `chinese_analyzer`

```

export module infinity_core:chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `class`

```

export class ChineseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `common_analyzer`

```
import :analyzer;
import :common_analyzer;
import :status;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `const`

```
public:
    ChineseAnalyzer(const std::string &path);

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `contains`

```

    bool Accept_token(const std::string &term) { return !stopwords_->contains(term); }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `cppjieba`

```
protected:
    cppjieba::Jieba *jieba_{nullptr};
    std::string dict_path_;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `cursor_`

```
    std::vector<cppjieba::Word> cut_words_;
    i32 cursor_{};
    i32 cut_size_{};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `cut_grain`

```

    void SetCutGrain(CutGrain cut_grain) { cut_grain_ = cut_grain; }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `cut_grain_`

```

    void SetCutGrain(CutGrain cut_grain) { cut_grain_ = cut_grain; }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `cut_size_`

```
    i32 cursor_{};
    i32 cut_size_{};
    std::shared_ptr<FlatHashSet<std::string>> stopwords_{};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `cut_words_`

```
    bool own_jieba_{};
    std::vector<cppjieba::Word> cut_words_;
    i32 cursor_{};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## D

### `DoNext`

```

    bool DoNext();

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `dict_path_`

```
    cppjieba::Jieba *jieba_{nullptr};
    std::string dict_path_;
    bool own_jieba_{};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `export`

```

export module infinity_core:chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## F

### `FlatHashSet`

```
    i32 cut_size_{};
    std::shared_ptr<FlatHashSet<std::string>> stopwords_{};
    CutGrain cut_grain_{CutGrain::kCoarse};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `false`

```

    bool IsSpecialChar() override { return false; }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `IsAlpha`

```

    bool IsAlpha() override { return jieba_->IsAlpha(token_); }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `IsSpecialChar`

```

    bool IsSpecialChar() override { return false; }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `i32`

```
    std::vector<cppjieba::Word> cut_words_;
    i32 cursor_{};
    i32 cut_size_{};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `import`

```

import :jieba;
import :term;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `infinity`

```

export module infinity_core:chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:chinese_analyzer;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `input`

```
protected:
    void Parse(const std::string &input) override;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## J

### `Jieba`

```
protected:
    cppjieba::Jieba *jieba_{nullptr};
    std::string dict_path_;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `jieba`

```

import :jieba;
import :term;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `jieba_`

```

    bool IsAlpha() override { return jieba_->IsAlpha(token_); }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `Load`

```

    Status Load();

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `LoadStopwordsDict`

```
private:
    void LoadStopwordsDict(const std::string &stopwords_path);

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## N

### `NextToken`

```

    bool NextToken() override;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `nullptr`

```
protected:
    cppjieba::Jieba *jieba_{nullptr};
    std::string dict_path_;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `other`

```

    ChineseAnalyzer(const ChineseAnalyzer &other);

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `override`

```
protected:
    void Parse(const std::string &input) override;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `own_jieba_`

```
    std::string dict_path_;
    bool own_jieba_{};
    std::vector<cppjieba::Word> cut_words_;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## P

### `Parse`

```
protected:
    void Parse(const std::string &input) override;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `path`

```
public:
    ChineseAnalyzer(const std::string &path);

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `private`

```

private:
    void LoadStopwordsDict(const std::string &stopwords_path);
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `protected`

```

protected:
    void Parse(const std::string &input) override;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `public`

```

export class ChineseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `return`

```

    bool IsAlpha() override { return jieba_->IsAlpha(token_); }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `SetCutGrain`

```

    void SetCutGrain(CutGrain cut_grain) { cut_grain_ = cut_grain; }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `Status`

```

    Status Load();

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `shared_ptr`

```
    i32 cut_size_{};
    std::shared_ptr<FlatHashSet<std::string>> stopwords_{};
    CutGrain cut_grain_{CutGrain::kCoarse};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `status`

```
import :common_analyzer;
import :status;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `std`

```
public:
    ChineseAnalyzer(const std::string &path);

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `stopwords_`

```
private:
    void LoadStopwordsDict(const std::string &stopwords_path);

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `stopwords_path`

```
private:
    void LoadStopwordsDict(const std::string &stopwords_path);

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `string`

```
public:
    ChineseAnalyzer(const std::string &path);

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## T

### `term`

```
import :jieba;
import :term;
import :analyzer;
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `token_`

```

    bool IsAlpha() override { return jieba_->IsAlpha(token_); }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `vector`

```
    bool own_jieba_{};
    std::vector<cppjieba::Word> cut_words_;
    i32 cursor_{};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `virtual`

```

    virtual ~ChineseAnalyzer();

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `void`

```

    void SetCutGrain(CutGrain cut_grain) { cut_grain_ = cut_grain; }

```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `Word`

```
    bool own_jieba_{};
    std::vector<cppjieba::Word> cut_words_;
    i32 cursor_{};
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
