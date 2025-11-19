# Keywords Index: rag_analyzer.cppm

**Source:** `src/common/analyzer/rag_analyzer.cppm`
**Total Keywords:** 182

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `AnalyzeImpl`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Analyzer`

```
class NLTKWordTokenizer;
export class RAGAnalyzer : public Analyzer {
public:
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `analyzer`

```

export module infinity_core:rag_analyzer;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `best_tokens`

```
            std::vector<std::vector<std::pair<std::string, int>>> &token_list,
            std::vector<std::string> &best_tokens,
            double &...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `blank_pattern_`

```

    re2::RE2 blank_pattern_{"( )"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `blob`

```
// C++ reimplementation of
// https://github.com/infiniflow/ragflow/blob/main/rag/nlp/rag_tokenizer.py

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `bool`

```

    void SetFineGrained(bool fine_grained) { fine_grained_ = fine_grained; }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `char`

```

    int DFS(const std::string &chars,
            int s,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `chars`

```

    int DFS(const std::string &chars,
            int s,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `class`

```

class NLTKWordTokenizer;
export class RAGAnalyzer : public Analyzer {
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `com`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `const`

```
public:
    RAGAnalyzer(const std::string &path);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `constexpr`

```
private:
    static constexpr float DENOMINATOR = 1000000;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## D

### `DENOMINATOR`

```
private:
    static constexpr float DENOMINATOR = 1000000;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `DFS`

```

    int DFS(const std::string &chars,
            int s,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `DartsTrie`

```

    DartsTrie *trie_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `darts_trie`

```
import :status;
import :darts_trie;
import :lemmatizer;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `data`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `dict_path_`

```

    std::string dict_path_;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `double`

```

    static std::pair<std::vector<std::string>, double> Score(const std::vector<std::pair<std::string, int>> &token_freqs);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## E

### `EnglishNormalize`

```

    void EnglishNormalize(const std::vector<std::string> &tokens, std::vector<std::string> &res);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `export`

```

export module infinity_core:rag_analyzer;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## F

### `FineGrainedTokenize`

```

    void FineGrainedTokenize(const std::string &tokens, std::vector<std::string> &result);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Freq`

```

    i32 Freq(std::string_view key) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `false`

```

    bool fine_grained_{false};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `fine_grained`

```

    void SetFineGrained(bool fine_grained) { fine_grained_ = fine_grained; }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `fine_grained_`

```

    void SetFineGrained(bool fine_grained) { fine_grained_ = fine_grained; }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `float`

```
private:
    static constexpr float DENOMINATOR = 1000000;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `func`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## G

### `GetBestTokensTopN`

```
public:
    std::vector<std::pair<std::vector<std::string_view>, double>> GetBestTokensTopN(std::string_view chars, u32 n) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `github`

```
// C++ reimplementation of
// https://github.com/infiniflow/ragflow/blob/main/rag/nlp/rag_tokenizer.py

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## H

### `HookType`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Init`

```

    void InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `InitStemmer`

```

    void InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `i32`

```

    i32 Freq(std::string_view key) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `import`

```

import :term;
import :status;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `include`

```

#include "opencc/openccxx.h"

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `infiniflow`

```
// C++ reimplementation of
// https://github.com/infiniflow/ragflow/blob/main/rag/nlp/rag_tokenizer.py

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `infinity`

```

export module infinity_core:rag_analyzer;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:rag_analyzer;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `input`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `int`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Key`

```

    static std::string Key(std::string_view line);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `key`

```

    i32 Freq(std::string_view key) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Language`

```

    void InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Lemmatizer`

```

    Lemmatizer *lemma_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Load`

```

    Status Load();

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `lemma_`

```

    Lemmatizer *lemma_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `lemmatizer`

```
import :darts_trie;
import :lemmatizer;
import :stemmer;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `length`

```

    void SplitLongText(const std::string &L, u32 length, std::vector<std::string> &sublines) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `line`

```

    std::string Tokenize(const std::string &line);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `lowercase_string_buffer_`

```

    std::vector<char> lowercase_string_buffer_;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## M

### `MaxBackward`

```

    std::pair<std::vector<std::string>, double> MaxBackward(const std::string &line) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `MaxForward`

```

    std::pair<std::vector<std::string>, double> MaxForward(const std::string &line) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Merge`

```

    std::string Merge(const std::string &tokens) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `main`

```
// C++ reimplementation of
// https://github.com/infiniflow/ragflow/blob/main/rag/nlp/rag_tokenizer.py

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `max_score`

```
            std::vector<std::string> &best_tokens,
            double &max_score,
            bool memo_all) const;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `memo_all`

```
            double &max_score,
            bool memo_all) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## N

### `NLTKWordTokenizer`

```

class NLTKWordTokenizer;
export class RAGAnalyzer : public Analyzer {
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `nlp`

```
// C++ reimplementation of
// https://github.com/infiniflow/ragflow/blob/main/rag/nlp/rag_tokenizer.py

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `nltk_tokenizer_`

```

    std::unique_ptr<NLTKWordTokenizer> nltk_tokenizer_;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `nullptr`

```

    DartsTrie *trie_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## O

### `OpenCC`

```

    OpenCC *opencc_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `opencc`

```

#include "opencc/openccxx.h"

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `opencc_`

```

    OpenCC *opencc_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `openccxx`

```

#include "opencc/openccxx.h"

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `other`

```

    RAGAnalyzer(const RAGAnalyzer &other);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `override`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `own_dict_`

```

    bool own_dict_{};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## P

### `POSTable`

```

    POSTable *pos_table_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `pair`

```

    static std::pair<std::vector<std::string>, double> Score(const std::vector<std::pair<std::string, int>> &token_freqs);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `path`

```
public:
    RAGAnalyzer(const std::string &path);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `pattern1_`

```

    re2::RE2 pattern1_{"[a-zA-Z_-]+$"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `pattern2_`

```

    re2::RE2 pattern2_{"[a-z\\.-]+$"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `pattern3_`

```

    re2::RE2 pattern3_{"[0-9\\.-]+$"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `pattern4_`

```

    re2::RE2 pattern4_{"[0-9,\\.-]+$"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `pattern5_`

```

    re2::RE2 pattern5_{"[a-z\\.-]+"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `pos_table_`

```

    POSTable *pos_table_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `pre_tokens`

```
            int s,
            std::vector<std::pair<std::string, int>> &pre_tokens,
            std::vector<std::vector<std::pair<std::string, int>>>...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `private`

```

private:
    static constexpr float DENOMINATOR = 1000000;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `protected`

```

protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `public`

```
class NLTKWordTokenizer;
export class RAGAnalyzer : public Analyzer {
public:
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## R

### `RAGAnalyzer`

```
class NLTKWordTokenizer;
export class RAGAnalyzer : public Analyzer {
public:
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `RE2`

```

    re2::RE2 pattern1_{"[a-zA-Z_-]+$"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `RKey`

```

    static std::string RKey(std::string_view line);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `rag`

```

export module infinity_core:rag_analyzer;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `rag_analyzer`

```

export module infinity_core:rag_analyzer;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `rag_tokenizer`

```
// C++ reimplementation of
// https://github.com/infiniflow/ragflow/blob/main/rag/nlp/rag_tokenizer.py

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `ragflow`

```
// C++ reimplementation of
// https://github.com/infiniflow/ragflow/blob/main/rag/nlp/rag_tokenizer.py

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `re2`

```

    re2::RE2 pattern1_{"[a-zA-Z_-]+$"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `regex_split_pattern_`

```

    re2::RE2 regex_split_pattern_{R"#(([ ,\.<>/?;'\[\]\`!@#$%^&*$$\{\}\|_+=《》，。？、；‘’：“”【】~！￥%……（）——-]+|[a-zA-Z\.-]+|[0-9,\.-]+))#"};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `reimplementation`

```

// C++ reimplementation of
// https://github.com/infiniflow/ragflow/blob/main/rag/nlp/rag_tokenizer.py
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `replace_space_pattern_`

```

    re2::RE2 replace_space_pattern_{R"#(([ ]+))#"};
};
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `res`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `result`

```

    void FineGrainedTokenize(const std::string &tokens, std::vector<std::string> &result);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## S

### `Score`

```

    static std::pair<std::vector<std::string>, double> Score(const std::vector<std::pair<std::string, int>> &token_freqs);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `SetFineGrained`

```

    void SetFineGrained(bool fine_grained) { fine_grained_ = fine_grained; }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `SortTokens`

```

    static void SortTokens(const std::vector<std::vector<std::pair<std::string, int>>> &token_list,
                           std::vector<std::pair<...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `SplitLongText`

```

    void SplitLongText(const std::string &L, u32 length, std::vector<std::string> &sublines) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Status`

```

    Status Load();

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Stemmer`

```

    void InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `StrQ2B`

```

    static std::string StrQ2B(const std::string &input);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `size_t`

```

    static const size_t term_string_buffer_limit_ = 4096 * 3;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `static`

```
private:
    static constexpr float DENOMINATOR = 1000000;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `status`

```
import :term;
import :status;
import :darts_trie;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `std`

```
public:
    RAGAnalyzer(const std::string &path);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `stemmer`

```
import :lemmatizer;
import :stemmer;
import :analyzer;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `stemmer_`

```

    void InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `string`

```
public:
    RAGAnalyzer(const std::string &path);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `string_view`

```

    i32 Freq(std::string_view key) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `sublines`

```

    void SplitLongText(const std::string &L, u32 length, std::vector<std::string> &sublines) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## T

### `Term`

```
protected:
    int AnalyzeImpl(const Term &input, void *data, HookType func) override;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `Tokenize`

```

class NLTKWordTokenizer;
export class RAGAnalyzer : public Analyzer {
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `TokenizeInner`

```

    void TokenizeInner(std::vector<std::string> &res, const std::string &L) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `term`

```

import :term;
import :status;
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `term_string_buffer_limit_`

```

    static const size_t term_string_buffer_limit_ = 4096 * 3;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `token_freqs`

```

    static std::pair<std::vector<std::string>, double> Score(const std::vector<std::pair<std::string, int>> &token_freqs);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `token_list`

```

    static void SortTokens(const std::vector<std::vector<std::pair<std::string, int>>> &token_list,
                           std::vector<std::pair<...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `tokens`

```

    void FineGrainedTokenize(const std::string &tokens, std::vector<std::string> &result);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `trie_`

```

    DartsTrie *trie_{nullptr};

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `u32`

```

    void SplitLongText(const std::string &L, u32 length, std::vector<std::string> &sublines) const;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<Stemmer> stemmer_;

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `vector`

```

    void FineGrainedTokenize(const std::string &tokens, std::vector<std::string> &result);

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `void`

```

    void InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](rag_analyzer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
