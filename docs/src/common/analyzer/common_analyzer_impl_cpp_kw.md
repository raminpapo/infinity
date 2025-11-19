# Keywords Index: common_analyzer_impl.cpp

**Source:** `src/common/analyzer/common_analyzer_impl.cpp`
**Total Keywords:** 139

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `AnalyzeImpl`

```

int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `Analyzer`

```

CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Ste...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `analyzer`

```

module infinity_core:common_analyzer.impl;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `bool`

```
                }
                bool lowercase_is_different = memcmp(token_, lowercase_term, len_) != 0;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `CommonLanguageAnalyzer`

```

CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Ste...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `c_str`

```
                    stemmer_->Stem(lowercase_term, stem_term);
                    if (strcmp(stem_term.c_str(), lowercase_term)) {
                  ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `case_sensitive_`

```
CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stem...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `char`

```
            if (IsAlpha()) {
                char *lowercase_term = lowercase_string_buffer_.data();
                ToLower(token_, len_, lowercase_t...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `cjk_`

```
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stemmer>()), case_sensitive_(false),
      contain_lo...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `common_analyzer`

```

module infinity_core:common_analyzer.impl;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `const`

```

int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `contain_lower_`

```
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stemmer>()), case_sensitive_(false),
      contain_lo...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `continue`

```
        if (len_ == 0)
            continue;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## D

### `data`

```

int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `default_values`

```
import :common_analyzer;
import :default_values;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## E

### `English`

```

            // foreign language, e.g. English
            if (IsAlpha()) {
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `else`

```
                    temp_offset = offset_;
                } else if (stemming_term_str_size || (case_sensitive_ && contain_lower_ && lowercase_is_dif...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `end_offset_`

```
            if (IsSpecialChar()) {
                func(data, token_, len_, offset_, end_offset_, true, 0);
                temp_offset = offset_;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `extract_eng_stem_`

```
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stemmer>()), case_sensitive_(false),
      contain_lo...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `extract_synonym_`

```
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stemmer>()), case_sensitive_(false),
      contain_lo...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## F

### `false`

```
CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stem...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `foreign`

```

            // foreign language, e.g. English
            if (IsAlpha()) {
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `func`

```

int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## G

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## H

### `HookType`

```

int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `have`

```
                } else if (stemming_term_str_size || (case_sensitive_ && contain_lower_ && lowercase_is_different)) {
                    /// have mor...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `Init`

```

void CommonLanguageAnalyzer::InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `InitStemmer`

```

void CommonLanguageAnalyzer::InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `IsAlpha`

```
            // foreign language, e.g. English
            if (IsAlpha()) {
                char *lowercase_term = lowercase_string_buffer_.data();
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `IsSpecialChar`

```
        if (is_index_) {
            if (IsSpecialChar()) {
                func(data, token_, len_, offset_, end_offset_, true, 0);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `IsStopword`

```

        if (remove_stopwords_ && IsStopword())
            continue;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `import`

```

import :term;
import :stemmer;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `include`

```

#include "string_utils.h"

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:common_analyzer.impl;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:common_analyzer.impl;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `input`

```

int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `int`

```

int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `is_index_`

```

        if (is_index_) {
            if (IsSpecialChar()) {
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `is_raw_`

```
            }
            if (is_raw_) {
                func(data, token_, len_, offset_, end_offset_, false, 0);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `Language`

```

CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Ste...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `len_`

```
    while (NextToken()) {
        if (len_ == 0)
            continue;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `length`

```
                    if (strcmp(stem_term.c_str(), lowercase_term)) {
                        stemming_term_str_size = stem_term.length();
            ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `lowercase_is_different`

```
                }
                bool lowercase_is_different = memcmp(token_, lowercase_term, len_) != 0;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `lowercase_string_buffer_`

```
CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stem...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `lowercase_term`

```
            if (IsAlpha()) {
                char *lowercase_term = lowercase_string_buffer_.data();
                ToLower(token_, len_, lowercase_t...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## M

### `MAX_TUPLE_LENGTH`

```

        if (len_ >= MAX_TUPLE_LENGTH)
            continue;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `make_unique`

```
CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stem...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `memcmp`

```
                }
                bool lowercase_is_different = memcmp(token_, lowercase_term, len_) != 0;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `module`

```

module;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `more`

```
                } else if (stemming_term_str_size || (case_sensitive_ && contain_lower_ && lowercase_is_different)) {
                    /// have mor...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## N

### `NextToken`

```

    while (NextToken()) {
        if (len_ == 0)
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `offset_`

```
            if (IsSpecialChar()) {
                func(data, token_, len_, offset_, end_offset_, true, 0);
                temp_offset = offset_;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `one`

```
                } else if (stemming_term_str_size || (case_sensitive_ && contain_lower_ && lowercase_is_different)) {
                    /// have mor...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `only`

```

                if (stemming_term_str_size && stem_only_) {
                    func(data, stem_term.c_str(), stemming_term_str_size, offset_, end_of...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `output`

```
                } else if (stemming_term_str_size || (case_sensitive_ && contain_lower_ && lowercase_is_different)) {
                    /// have mor...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## P

### `Parse`

```
int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## R

### `remove_stopwords_`

```
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stemmer>()), case_sensitive_(false),
      contain_lo...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `return`

```
    }
    return temp_offset + 1;
}
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `Stem`

```
CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stem...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `Stemmer`

```
CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stem...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `size_t`

```
                ToLower(token_, len_, lowercase_term, term_string_buffer_limit_);
                size_t stemming_term_str_size = 0;
                s...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `stem_only_`

```

                if (stemming_term_str_size && stem_only_) {
                    func(data, stem_term.c_str(), stemming_term_str_size, offset_, end_of...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `stem_term`

```
                size_t stemming_term_str_size = 0;
                std::string stem_term;
                if (extract_eng_stem_) {
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `stemmer`

```
import :term;
import :stemmer;
import :analyzer;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `stemmer_`

```
CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stem...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `stemming_term_str_size`

```
                ToLower(token_, len_, lowercase_term, term_string_buffer_limit_);
                size_t stemming_term_str_size = 0;
                s...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `strcmp`

```
                    stemmer_->Stem(lowercase_term, stem_term);
                    if (strcmp(stem_term.c_str(), lowercase_term)) {
                  ...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `string`

```

#include "string_utils.h"

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `string_utils`

```

#include "string_utils.h"

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## T

### `Term`

```

int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `ToLower`

```
                char *lowercase_term = lowercase_string_buffer_.data();
                ToLower(token_, len_, lowercase_term, term_string_buffer_limit...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `temp_offset`

```

    int temp_offset = 0;

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `term`

```

import :term;
import :stemmer;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `term_string_buffer_limit_`

```
CommonLanguageAnalyzer::CommonLanguageAnalyzer()
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stem...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `text_`

```
int CommonLanguageAnalyzer::AnalyzeImpl(const Term &input, void *data, HookType func) {
    Parse(input.text_);

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `than`

```
                } else if (stemming_term_str_size || (case_sensitive_ && contain_lower_ && lowercase_is_different)) {
                    /// have mor...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `token_`

```
            if (IsSpecialChar()) {
                func(data, token_, len_, offset_, end_offset_, true, 0);
                temp_offset = offset_;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `tokenizer`

```
import :analyzer;
import :tokenizer;
import :common_analyzer;
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `true`

```
    : Analyzer(), lowercase_string_buffer_(term_string_buffer_limit_), stemmer_(std::make_unique<Stemmer>()), case_sensitive_(false),
      contain_lo...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `void`

```

void CommonLanguageAnalyzer::InitStemmer(Language language) { stemmer_->Init(language); }

```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `while`

```

    while (NextToken()) {
        if (len_ == 0)
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](common_analyzer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
