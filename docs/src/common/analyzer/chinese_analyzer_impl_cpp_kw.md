# Keywords Index: chinese_analyzer_impl.cpp

**Source:** `src/common/analyzer/chinese_analyzer_impl.cpp`
**Total Keywords:** 171

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Accept_token`

```
        cursor_++;
        if (Accept_token(cut_words_[cursor_].word)) {
            ++local_offset_;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:chinese_analyzer.impl;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `bool`

```

bool ChineseAnalyzer::NextToken() {
    while (DoNext()) {
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `ChineseAnalyzer`

```

ChineseAnalyzer::ChineseAnalyzer(const std::string &path) : dict_path_(path) { cjk_ = true; }

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Cut`

```
void ChineseAnalyzer::Parse(const std::string &input) {
    if (cut_grain_ == CutGrain::kCoarse)
        jieba_->Cut(input, cut_words_, true);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `CutForSearch`

```
    else
        jieba_->CutForSearch(input, cut_words_);
    local_offset_ = -1;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `CutGrain`

```
void ChineseAnalyzer::Parse(const std::string &input) {
    if (cut_grain_ == CutGrain::kCoarse)
        jieba_->Cut(input, cut_words_, true);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `c_str`

```
        offset_ = local_offset_;
        token_ = cut_words_[cursor_].word.c_str();
        len_ = cut_words_[cursor_].word.length();
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `catch`

```
        jieba_ = new cppjieba::Jieba(dict_path.string(), hmm_path.string(), userdict_path.string(), idf_path.string(), stopwords_path.string());
    }...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `chinese_analyzer`

```

module infinity_core:chinese_analyzer.impl;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `cjk_`

```

ChineseAnalyzer::ChineseAnalyzer(const std::string &path) : dict_path_(path) { cjk_ = true; }

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `clang`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `common_analyzer`

```
import :analyzer;
import :common_analyzer;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `config`

```
    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `const`

```
namespace infinity {
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `continue`

```
        } else {
            continue;
        }
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `cppjieba`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <cppjieba/Jieba.hpp>
#pragma clang diagnostic pop
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `cursor_`

```
    local_offset_ = -1;
    cursor_ = -1;
    cut_size_ = cut_words_.size();
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `cut_grain_`

```
void ChineseAnalyzer::Parse(const std::string &input) {
    if (cut_grain_ == CutGrain::kCoarse)
        jieba_->Cut(input, cut_words_, true);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `cut_size_`

```
    cursor_ = -1;
    cut_size_ = cut_words_.size();
    ResetToken();
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `cut_words_`

```
    if (cut_grain_ == CutGrain::kCoarse)
        jieba_->Cut(input, cut_words_, true);
    else
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## D

### `DICT_PATH`

```
namespace infinity {
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `DoNext`

```
bool ChineseAnalyzer::NextToken() {
    while (DoNext()) {
        is_index_ = true;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `delete`

```
    if (own_jieba_ && jieba_) {
        delete jieba_;
    }
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `diagnostic`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `dict`

```
namespace infinity {
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `dict_path`

```

ChineseAnalyzer::ChineseAnalyzer(const std::string &path) : dict_path_(path) { cjk_ = true; }

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `dict_path_`

```

ChineseAnalyzer::ChineseAnalyzer(const std::string &path) : dict_path_(path) { cjk_ = true; }

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `does`

```
    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `else`

```
        jieba_->Cut(input, cut_words_, true);
    else
        jieba_->CutForSearch(input, cut_words_);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `exception`

```
        jieba_ = new cppjieba::Jieba(dict_path.string(), hmm_path.string(), userdict_path.string(), idf_path.string(), stopwords_path.string());
    }...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `exist`

```

    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string(...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `exists`

```

    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string(...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## F

### `Failed`

```
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load Jieba analyzer");
    }
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `FlatHashSet`

```
    std::string line;
    stopwords_ = std::make_shared<FlatHashSet<std::string>>();
    while (getline(ifs, line)) {
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `false`

```
    cjk_ = true;
    own_jieba_ = false;
    jieba_ = other.jieba_;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `filesystem`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `fmt`

```
    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `format`

```
    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `fs`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## G

### `getline`

```
    stopwords_ = std::make_shared<FlatHashSet<std::string>>();
    while (getline(ifs, line)) {
        stopwords_->insert(line);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## H

### `HMM_PATH`

```
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8";
static const std::...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `hmm`

```
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8";
static const std::...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `hmm_model`

```
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8";
static const std::...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `hmm_path`

```
    fs::path dict_path(root / DICT_PATH);
    fs::path hmm_path(root / HMM_PATH);
    fs::path userdict_path(root / USER_DICT_PATH);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `hpp`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <cppjieba/Jieba.hpp>
#pragma clang diagnostic pop
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## I

### `IDF_PATH`

```
static const std::string USER_DICT_PATH = "jieba/dict/user.dict.utf8";
static const std::string IDF_PATH = "jieba/dict/idf.utf8";
static const std::st...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Invalid`

```
    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `InvalidAnalyzerFile`

```
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()));
        return Status::Invalid...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `idf`

```
static const std::string USER_DICT_PATH = "jieba/dict/user.dict.utf8";
static const std::string IDF_PATH = "jieba/dict/idf.utf8";
static const std::st...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `idf_path`

```
    fs::path userdict_path(root / USER_DICT_PATH);
    fs::path idf_path(root / IDF_PATH);
    fs::path stopwords_path(root / STOP_WORD_PATH);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `ifs`

```
void ChineseAnalyzer::LoadStopwordsDict(const std::string &stopwords_path) {
    std::ifstream ifs(stopwords_path);
    std::string line;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `ifstream`

```
void ChineseAnalyzer::LoadStopwordsDict(const std::string &stopwords_path) {
    std::ifstream ifs(stopwords_path);
    std::string line;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `ignored`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `import`

```

import :chinese_analyzer;
import :term;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `include`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <cppjieba/Jieba.hpp>
#pragma clang diagnostic pop
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:chinese_analyzer.impl;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:chinese_analyzer.impl;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `input`

```

void ChineseAnalyzer::Parse(const std::string &input) {
    if (cut_grain_ == CutGrain::kCoarse)
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `insert`

```
    while (getline(ifs, line)) {
        stopwords_->insert(line);
    }
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `is_index_`

```
    while (DoNext()) {
        is_index_ = true;
        offset_ = local_offset_;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## J

### `Jieba`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <cppjieba/Jieba.hpp>
#pragma clang diagnostic pop
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `jieba`

```
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <cppjieba/Jieba.hpp>
#pragma clang diagnostic pop
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `jieba_`

```
    cjk_ = true;
    own_jieba_ = false;
    jieba_ = other.jieba_;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `jieba_analyzer`

```
    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `LOG_INFO`

```
    if (!fs::exists(dict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Load`

```

Status ChineseAnalyzer::Load() {
    fs::path root(dict_path_);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `LoadStopwordsDict`

```
    own_jieba_ = true;
    LoadStopwordsDict(stopwords_path.string());
    return Status::OK();
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `len_`

```
        token_ = cut_words_[cursor_].word.c_str();
        len_ = cut_words_[cursor_].word.length();

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `length`

```
        token_ = cut_words_[cursor_].word.c_str();
        len_ = cut_words_[cursor_].word.length();

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `line`

```
    std::ifstream ifs(stopwords_path);
    std::string line;
    stopwords_ = std::make_shared<FlatHashSet<std::string>>();
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `load`

```
    } catch (const std::exception &e) {
        return Status::InvalidAnalyzerFile("Failed to load Jieba analyzer");
    }
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `local_offset_`

```
        jieba_->CutForSearch(input, cut_words_);
    local_offset_ = -1;
    cursor_ = -1;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## M

### `make_shared`

```
    std::string line;
    stopwords_ = std::make_shared<FlatHashSet<std::string>>();
    while (getline(ifs, line)) {
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## N

### `NextToken`

```

bool ChineseAnalyzer::NextToken() {
    while (DoNext()) {
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `namespace`

```

namespace fs = std::filesystem;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `new`

```
    try {
        jieba_ = new cppjieba::Jieba(dict_path.string(), hmm_path.string(), userdict_path.string(), idf_path.string(), stopwords_path.string...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `offset_`

```
        jieba_->CutForSearch(input, cut_words_);
    local_offset_ = -1;
    cursor_ = -1;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `other`

```

ChineseAnalyzer::ChineseAnalyzer(const ChineseAnalyzer &other) {
    cjk_ = true;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `own_jieba_`

```
    cjk_ = true;
    own_jieba_ = false;
    jieba_ = other.jieba_;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## P

### `Parse`

```

void ChineseAnalyzer::Parse(const std::string &input) {
    if (cut_grain_ == CutGrain::kCoarse)
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `path`

```

ChineseAnalyzer::ChineseAnalyzer(const std::string &path) : dict_path_(path) { cjk_ = true; }

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `pop`

```
#include <cppjieba/Jieba.hpp>
#pragma clang diagnostic pop

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `pragma`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `push`

```

#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## R

### `ResetToken`

```
    cut_size_ = cut_words_.size();
    ResetToken();
}
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `return`

```
        // LOG_INFO(fmt::format("Invalid jieba config {} dict for jieba_analyzer does not exist", dict_path.string()));
        return Status::Invalid...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `root`

```
Status ChineseAnalyzer::Load() {
    fs::path root(dict_path_);
    fs::path dict_path(root / DICT_PATH);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## S

### `STOP_WORD_PATH`

```
static const std::string IDF_PATH = "jieba/dict/idf.utf8";
static const std::string STOP_WORD_PATH = "jieba/dict/stop_words.utf8";

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Status`

```

Status ChineseAnalyzer::Load() {
    fs::path root(dict_path_);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `set`

```
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
#include <cppjieba/Jieba.hpp>
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `size`

```
    cursor_ = -1;
    cut_size_ = cut_words_.size();
    ResetToken();
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `static`

```
namespace infinity {
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `stop_words`

```
static const std::string IDF_PATH = "jieba/dict/idf.utf8";
static const std::string STOP_WORD_PATH = "jieba/dict/stop_words.utf8";

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `stopword`

```
    jieba_ = other.jieba_;
    stopwords_ = other.stopwords_;
}
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `stopwords_`

```
    jieba_ = other.jieba_;
    stopwords_ = other.stopwords_;
}
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `stopwords_path`

```
    fs::path idf_path(root / IDF_PATH);
    fs::path stopwords_path(root / STOP_WORD_PATH);

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `string`

```
namespace infinity {
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## T

### `term`

```
import :chinese_analyzer;
import :term;
import :analyzer;
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `token_`

```
        offset_ = local_offset_;
        token_ = cut_words_[cursor_].word.c_str();
        len_ = cut_words_[cursor_].word.length();
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `true`

```

ChineseAnalyzer::ChineseAnalyzer(const std::string &path) : dict_path_(path) { cjk_ = true; }

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `try`

```

    try {
        jieba_ = new cppjieba::Jieba(dict_path.string(), hmm_path.string(), userdict_path.string(), idf_path.string(), stopwords_path.strin...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## U

### `USER_DICT_PATH`

```
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8";
static const std::string USER_DICT_PATH = "jieba/dict/user.dict.utf8";
static const s...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `user`

```
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8";
static const std::string USER_DICT_PATH = "jieba/dict/user.dict.utf8";
static const s...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `user_dict`

```
    if (!fs::exists(userdict_path)) {
        // LOG_INFO(fmt::format("Invalid jieba config {} user_dict for jieba_analyzer does not exist", userdict_...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `userdict_path`

```
    fs::path hmm_path(root / HMM_PATH);
    fs::path userdict_path(root / USER_DICT_PATH);
    fs::path idf_path(root / IDF_PATH);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `utf8`

```
namespace infinity {
static const std::string DICT_PATH = "jieba/dict/jieba.dict.utf8";
static const std::string HMM_PATH = "jieba/dict/hmm_model.utf8...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `variable`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `void`

```

void ChineseAnalyzer::LoadStopwordsDict(const std::string &stopwords_path) {
    std::ifstream ifs(stopwords_path);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `Wunused`

```
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Wunused-variable"
#pragma clang diagnostic ignored "-Wunused-but-set-variable"
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `while`

```
    stopwords_ = std::make_shared<FlatHashSet<std::string>>();
    while (getline(ifs, line)) {
        stopwords_->insert(line);
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `word`

```
static const std::string IDF_PATH = "jieba/dict/idf.utf8";
static const std::string STOP_WORD_PATH = "jieba/dict/stop_words.utf8";

```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](chinese_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
