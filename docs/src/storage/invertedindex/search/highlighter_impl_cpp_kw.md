# Keywords Index: highlighter_impl.cpp

**Source:** `src/storage/invertedindex/search/highlighter_impl.cpp`
**Total Keywords:** 148

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `AhoCorasick`

```
    const u32 max_results = 1024;
    std::vector<AhoCorasick::ResultType> matches(max_results + 1);
    auto num_results = sentence_delimiter_.Find(r...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `Analyze`

```
                                          std::string &output,
                                          Analyzer *analyzer) {
    analyzer->SetCharOf...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `Analyzer`

```
                                          std::string &output,
                                          Analyzer *analyzer) {
    analyzer->SetCharOf...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `aho_corasick`

```
import :highlighter;
import :aho_corasick;
import :analyzer;
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `analyzer`

```

#include "common/analyzer/string_utils.h"

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `append`

```
            if (i > (last_sentence_pos + 1))
                output.append("...");

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `auto`

```
    std::vector<AhoCorasick::ResultType> matches(max_results + 1);
    auto num_results = sentence_delimiter_.Find(raw_text, matches.data(), max_resul...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `automaton`

```
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    AhoCorasick automaton;
    automaton.Build(pattern_vector);
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `Build`

```
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    sentence_delimiter_.Build(pattern_vector);
}
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `begin`

```
    patterns.insert("；");
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    sentence_delimiter_.Build(pattern_vector)...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `common`

```

#include "common/analyzer/string_utils.h"

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `const`

```

void Highlighter::GetHighlightWithoutStemmer(const std::vector<std::string> &query, const std::string &raw_text, std::string &output) {
    const u32...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `continue`

```
            if (end_offset == 0)
                continue;
            sentences.push_back(raw_text.substr(last_position, end_offset));
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## D

### `data`

```
    std::vector<AhoCorasick::ResultType> matches(max_results + 1);
    auto num_results = sentence_delimiter_.Find(raw_text, matches.data(), max_resul...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `distance`

```
        } else {
            std::size_t distance = it - last_sentence_iter;
            if (distance > 1) {
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `element`

```
    for (auto &query_term : query) {
        auto lower = std::lower_bound(term_list.begin(), term_list.end(), query_term, [](auto element, auto query...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `else`

```
            output.append(raw_text.substr(last_sentence_pos, term.word_offset_ - last_sentence_pos));
        } else {
            std::size_t distanc...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `end`

```
    patterns.insert("；");
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    sentence_delimiter_.Build(pattern_vector)...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `end_offset`

```
        if (r.position > 0) {
            std::size_t end_offset = r.position - last_position + r.length;
            while (raw_text[last_position + ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `end_offset_`

```
        output.append("<em>");
        output.append(raw_text.substr(term.word_offset_, term.end_offset_ - term.word_offset_));
        output.append(...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## F

### `Find`

```
    std::vector<AhoCorasick::ResultType> matches(max_results + 1);
    auto num_results = sentence_delimiter_.Find(raw_text, matches.data(), max_resul...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## G

### `GetHighlightWithStemmer`

```

void Highlighter::GetHighlightWithStemmer(const std::vector<std::string> &query,
                                          const std::string &raw_tex...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `GetHighlightWithoutStemmer`

```

void Highlighter::GetHighlightWithoutStemmer(const std::vector<std::string> &query, const std::string &raw_text, std::string &output) {
    const u32...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## H

### `Highlighter`

```

Highlighter::Highlighter() {
    std::set<std::string> patterns;
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `highlighter`

```

module infinity_core:highlighter.impl;

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `hit`

```

    TermList hit_list;
    for (auto &query_term : query) {
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `hit_list`

```

    TermList hit_list;
    for (auto &query_term : query) {
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `import`

```

import :highlighter;
import :aho_corasick;
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `include`

```

#include "common/analyzer/string_utils.h"

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:highlighter.impl;

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:highlighter.impl;

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `insert`

```
    std::set<std::string> patterns;
    patterns.insert(".");
    patterns.insert(",");
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `iter`

```
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    sentence_delimiter_.Build(pattern_vector);
}
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `iterator`

```
    std::size_t last_term_pos = 0;
    std::vector<std::size_t>::iterator last_sentence_iter = sentence_boundaries.end();
    for (auto &term : hit_li...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `last_position`

```
    sentences.reserve(num_results);
    std::size_t last_position = 0;
    for (u32 i = 0; i < num_results; ++i) {
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `last_sentence_iter`

```
    std::size_t last_term_pos = 0;
    std::vector<std::size_t>::iterator last_sentence_iter = sentence_boundaries.end();
    for (auto &term : hit_li...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `last_sentence_pos`

```
    automaton.Build(pattern_vector);
    std::size_t last_sentence_pos = 0;
    for (unsigned i = 0; i < sentences.size(); ++i) {
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `last_term_pos`

```
    std::size_t last_sentence_pos = 0;
    std::size_t last_term_pos = 0;
    std::vector<std::size_t>::iterator last_sentence_iter = sentence_boundar...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `length`

```
        if (r.position > 0) {
            std::size_t end_offset = r.position - last_position + r.length;
            while (raw_text[last_position + ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `lhs`

```

    std::sort(term_list.begin(), term_list.end(), [](const Term &lhs, const Term &rhs) noexcept { return lhs.text_ < rhs.text_; });

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.module;

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `lower`

```
    for (auto &query_term : query) {
        auto lower = std::lower_bound(term_list.begin(), term_list.end(), query_term, [](auto element, auto query...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `lower_bound`

```
    for (auto &query_term : query) {
        auto lower = std::lower_bound(term_list.begin(), term_list.end(), query_term, [](auto element, auto query...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## M

### `matches`

```
    const u32 max_results = 1024;
    std::vector<AhoCorasick::ResultType> matches(max_results + 1);
    auto num_results = sentence_delimiter_.Find(r...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `max_results`

```
void Highlighter::GetHighlightWithoutStemmer(const std::vector<std::string> &query, const std::string &raw_text, std::string &output) {
    const u32 ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `module`

```
// See the License for the specific language governing permissions and
// limitations under the License.module;

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `multiple`

```
            } else {
                // multiple terms hit in one sentence
                output.append(raw_text.substr(last_term_pos, term.word_offs...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `noexcept`

```

    std::sort(term_list.begin(), term_list.end(), [](const Term &lhs, const Term &rhs) noexcept { return lhs.text_ < rhs.text_; });

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `num_results`

```
    std::vector<AhoCorasick::ResultType> matches(max_results + 1);
    auto num_results = sentence_delimiter_.Find(raw_text, matches.data(), max_resul...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `one`

```
            } else {
                // multiple terms hit in one sentence
                output.append(raw_text.substr(last_term_pos, term.word_offs...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `output`

```

void Highlighter::GetHighlightWithoutStemmer(const std::vector<std::string> &query, const std::string &raw_text, std::string &output) {
    const u32...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## P

### `pattern_vector`

```
    patterns.insert("；");
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    sentence_delimiter_.Build(pattern_vector)...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `patterns`

```
Highlighter::Highlighter() {
    std::set<std::string> patterns;
    patterns.insert(".");
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `position`

```
    sentences.reserve(num_results);
    std::size_t last_position = 0;
    for (u32 i = 0; i < num_results; ++i) {
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `push_back`

```
                continue;
            sentences.push_back(raw_text.substr(last_position, end_offset));
            last_position = r.position + r.leng...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## Q

### `query`

```

void Highlighter::GetHighlightWithoutStemmer(const std::vector<std::string> &query, const std::string &raw_text, std::string &output) {
    const u32...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `query_term`

```
    std::set<std::string> patterns;
    for (auto &query_term : query) {
        patterns.insert(ToLowerString(query_term));
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## R

### `ResultType`

```
    const u32 max_results = 1024;
    std::vector<AhoCorasick::ResultType> matches(max_results + 1);
    auto num_results = sentence_delimiter_.Find(r...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `raw_text`

```

void Highlighter::GetHighlightWithoutStemmer(const std::vector<std::string> &query, const std::string &raw_text, std::string &output) {
    const u32...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `reserve`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `return`

```

    std::sort(term_list.begin(), term_list.end(), [](const Term &lhs, const Term &rhs) noexcept { return lhs.text_ < rhs.text_; });

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `rhs`

```

    std::sort(term_list.begin(), term_list.end(), [](const Term &lhs, const Term &rhs) noexcept { return lhs.text_ < rhs.text_; });

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2024 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `SetCharOffset`

```
                                          Analyzer *analyzer) {
    analyzer->SetCharOffset(true);
    TermList term_list;
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `sentence`

```
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    sentence_delimiter_.Build(pattern_vector);
}
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `sentence_boundaries`

```
    auto num_results = sentence_delimiter_.Find(raw_text, matches.data(), max_results);
    std::vector<std::size_t> sentence_boundaries;
    sentence...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `sentence_delimiter_`

```
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    sentence_delimiter_.Build(pattern_vector);
}
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `sentence_raw`

```
    for (unsigned i = 0; i < sentences.size(); ++i) {
        std::string &sentence_raw = sentences[i];
        std::string sentence = ToLowerString(s...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `sentences`

```
    auto num_results = sentence_delimiter_.Find(raw_text, matches.data(), max_results);
    std::vector<std::string> sentences;
    sentences.reserve(...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `set`

```
Highlighter::Highlighter() {
    std::set<std::string> patterns;
    patterns.insert(".");
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `size`

```
    sentences.reserve(num_results);
    std::size_t last_position = 0;
    for (u32 i = 0; i < num_results; ++i) {
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `size_t`

```
    sentences.reserve(num_results);
    std::size_t last_position = 0;
    for (u32 i = 0; i < num_results; ++i) {
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `sort`

```

    std::sort(term_list.begin(), term_list.end(), [](const Term &lhs, const Term &rhs) noexcept { return lhs.text_ < rhs.text_; });

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `string`

```

#include "common/analyzer/string_utils.h"

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `string_utils`

```

#include "common/analyzer/string_utils.h"

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `substr`

```
                continue;
            sentences.push_back(raw_text.substr(last_position, end_offset));
            last_position = r.position + r.leng...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## T

### `Term`

```
    analyzer->SetCharOffset(true);
    TermList term_list;
    analyzer->Analyze(raw_text, term_list);
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `TermList`

```
    analyzer->SetCharOffset(true);
    TermList term_list;
    analyzer->Analyze(raw_text, term_list);
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `ToLowerString`

```
    for (auto &query_term : query) {
        patterns.insert(ToLowerString(query_term));
    }
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `term`

```
import :analyzer;
import :term;

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `term_list`

```
    analyzer->SetCharOffset(true);
    TermList term_list;
    analyzer->Analyze(raw_text, term_list);
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `terms`

```
            } else {
                // multiple terms hit in one sentence
                output.append(raw_text.substr(last_term_pos, term.word_offs...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `text_`

```

    std::sort(term_list.begin(), term_list.end(), [](const Term &lhs, const Term &rhs) noexcept { return lhs.text_ < rhs.text_; });

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `true`

```
                                          Analyzer *analyzer) {
    analyzer->SetCharOffset(true);
    TermList term_list;
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `u32`

```
void Highlighter::GetHighlightWithoutStemmer(const std::vector<std::string> &query, const std::string &raw_text, std::string &output) {
    const u32 ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `unsigned`

```
    std::size_t last_sentence_pos = 0;
    for (unsigned i = 0; i < sentences.size(); ++i) {
        std::string &sentence_raw = sentences[i];
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `value`

```
                output.append("<em>");
                output.append(pattern_vector[r.value]);
                output.append("</em>");
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `vector`

```
    patterns.insert("；");
    std::vector<std::string> pattern_vector(patterns.begin(), patterns.end());
    sentence_delimiter_.Build(pattern_vector)...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `void`

```

void Highlighter::GetHighlightWithoutStemmer(const std::vector<std::string> &query, const std::string &raw_text, std::string &output) {
    const u32...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `while`

```
            std::size_t end_offset = r.position - last_position + r.length;
            while (raw_text[last_position + end_offset - 1] == '\n') {
   ...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `word_offset_`

```
    }
    std::sort(hit_list.begin(), hit_list.end(), [](const Term &lhs, const Term &rhs) noexcept { return lhs.word_offset_ < rhs.word_offset_; });

```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](highlighter_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
