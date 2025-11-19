# Keywords Index: japanese_analyzer.cppm

**Source:** `src/common/analyzer/japanese_analyzer.cppm`
**Total Keywords:** 123

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `Analyzer`

```

export class JapaneseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `analyzer_`

```

    void SetNBest(u32 num = 2) { analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, num); }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `bool`

```

    bool NextToken() override {
        while (DoNext()) {
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `CommonLanguageAnalyzer`

```

export class JapaneseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `c_str`

```
    void Parse(const std::string &input) override {
        sentence_->setString(input.c_str());
        analyzer_->runWithSentence(*sentence_);
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `class`

```

export class JapaneseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `common_analyzer`

```
import :term;
import :common_analyzer;
import :status;
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `const`

```
public:
    JapaneseAnalyzer(const std::string &path);

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## D

### `DoNext`

```
    bool NextToken() override {
        while (DoNext()) {
            token_ = sentence_->getLexicon(list_index_, lexicon_index_);
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `else`

```
            } while (lexicon_index_ == sentence_->getCount(list_index_));
        } else {
            ++local_offset_;
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `export`

```

export module infinity_core:japanese_analyzer;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## F

### `false`

```
        ResetToken();
        return false;
    }
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `fl_morp_`

```

    bool IsAlpha() override { return morpheme_ == fl_morp_; }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `IsAlpha`

```

    bool IsAlpha() override { return morpheme_ == fl_morp_; }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `IsSpecialChar`

```

    bool IsSpecialChar() override { return morpheme_ == sc_morp_; }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `i32`

```

    i32 list_index_;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `ijma`

```

import :ijma;
import :term;
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `import`

```

import :ijma;
import :term;
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `infinity`

```

export module infinity_core:japanese_analyzer;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:japanese_analyzer;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `input`

```
protected:
    void Parse(const std::string &input) override {
        sentence_->setString(input.c_str());
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `is_index_`

```
            morpheme_ = sentence_->getPOS(list_index_, lexicon_index_);
            is_index_ = true; // sentence_->isIndexWord(list_index_, lexicon_i...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## J

### `JapaneseAnalyzer`

```

export class JapaneseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `japanese_analyzer`

```

export module infinity_core:japanese_analyzer;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `jma`

```

import :ijma;
import :term;
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `Knowledge`

```

    jma::Knowledge *knowledge_{nullptr};

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `knowledge_`

```
private:
    std::string knowledge_path_;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `knowledge_path_`

```
private:
    std::string knowledge_path_;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `Load`

```

    Status Load();

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `len_`

```
            token_ = sentence_->getLexicon(list_index_, lexicon_index_);
            len_ = std::strlen(token_);

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `lexicon_index_`

```
        list_index_ = 0;
        lexicon_index_ = -1;
        local_offset_ = -1;
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `list_index_`

```

        list_index_ = 0;
        lexicon_index_ = -1;
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `local_offset_`

```
        lexicon_index_ = -1;
        local_offset_ = -1;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `morpheme_`

```

            morpheme_ = sentence_->getPOS(list_index_, lexicon_index_);
            is_index_ = true; // sentence_->isIndexWord(list_index_, lexicon_...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## N

### `NextToken`

```

    bool NextToken() override {
        while (DoNext()) {
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `nullptr`

```

    jma::Knowledge *knowledge_{nullptr};

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `num`

```

    void SetNBest(u32 num = 2) { analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, num); }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## O

### `OPTION_TYPE_NBEST`

```

    void SetNBest(u32 num = 2) { analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, num); }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `offset_`

```
        lexicon_index_ = -1;
        local_offset_ = -1;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `other`

```

    JapaneseAnalyzer(const JapaneseAnalyzer &other);

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `override`

```
protected:
    void Parse(const std::string &input) override {
        sentence_->setString(input.c_str());
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## P

### `Parse`

```
protected:
    void Parse(const std::string &input) override {
        sentence_->setString(input.c_str());
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `path`

```
public:
    JapaneseAnalyzer(const std::string &path);

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `private`

```

private:
    bool DoNext() {
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `protected`

```

protected:
    void Parse(const std::string &input) override {
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `public`

```

export class JapaneseAnalyzer : public CommonLanguageAnalyzer {
public:
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## R

### `ResetToken`

```

        ResetToken();
    }
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `return`

```
            offset_ = local_offset_;
            return true;
        }
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `Sentence`

```
        sentence_->setString(input.c_str());
        analyzer_->runWithSentence(*sentence_);

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `SetIndexMode`

```

    void SetIndexMode();

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `SetLabelMode`

```

    void SetLabelMode();

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `SetNBest`

```

    void SetNBest(u32 num = 2) { analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, num); }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `Status`

```

    Status Load();

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `sc_morp_`

```

    bool IsSpecialChar() override { return morpheme_ == sc_morp_; }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `segment_`

```

    std::string segment_;
};
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `sentence_`

```
    void Parse(const std::string &input) override {
        sentence_->setString(input.c_str());
        analyzer_->runWithSentence(*sentence_);
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `status`

```
import :common_analyzer;
import :status;

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `std`

```
public:
    JapaneseAnalyzer(const std::string &path);

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `string`

```
public:
    JapaneseAnalyzer(const std::string &path);

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `strlen`

```
            token_ = sentence_->getLexicon(list_index_, lexicon_index_);
            len_ = std::strlen(token_);

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## T

### `term`

```
import :ijma;
import :term;
import :common_analyzer;
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `token_`

```
        while (DoNext()) {
            token_ = sentence_->getLexicon(list_index_, lexicon_index_);
            len_ = std::strlen(token_);
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `true`

```
            morpheme_ = sentence_->getPOS(list_index_, lexicon_index_);
            is_index_ = true; // sentence_->isIndexWord(list_index_, lexicon_i...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `u32`

```

    void SetNBest(u32 num = 2) { analyzer_->setOption(jma::Analyzer::OPTION_TYPE_NBEST, num); }

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `void`

```

    void SetIndexMode();

```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `while`

```
    bool NextToken() override {
        while (DoNext()) {
            token_ = sentence_->getLexicon(list_index_, lexicon_index_);
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](japanese_analyzer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
