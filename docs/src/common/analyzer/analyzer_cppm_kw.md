# Keywords Index: analyzer.cppm

**Source:** `src/common/analyzer/analyzer.cppm`
**Total Keywords:** 141

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `Add`

```
            if (output->empty() == true || output->back().text_.compare(PLACE_HOLDER) != 0)
                output->Add(PLACE_HOLDER.c_str(), PLACE_HO...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `Analyze`

```

export class Analyzer {
public:
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `AnalyzeImpl`

```
        void *array[2] = {&output, this};
        return AnalyzeImpl(input, &array, &Analyzer::AppendTermList);
    }
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `Analyzer`

```

export class Analyzer {
public:
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `AppendTermList`

```
        void *array[2] = {&output, this};
        return AnalyzeImpl(input, &array, &Analyzer::AppendTermList);
    }
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `analyzer`

```

export module infinity_core:analyzer;

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `array`

```
    int Analyze(const Term &input, TermList &output) {
        void *array[2] = {&output, this};
        return AnalyzeImpl(input, &array, &Analyzer::...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `back`

```
        if (is_special_char && analyzer->convert_to_placeholder_) {
            if (output->empty() == true || output->back().text_.compare(PLACE_HOLD...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `bool`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `CutGrain`

```

export enum class CutGrain {
    kCoarse,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `c_str`

```
            if (output->empty() == true || output->back().text_.compare(PLACE_HOLDER) != 0)
                output->Add(PLACE_HOLDER.c_str(), PLACE_HO...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `char`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `characters`

```

    /// Whether including speical characters (e.g. puncutations) in the result.
    bool extract_special_char_;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `class`

```

export enum class CutGrain {
    kCoarse,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `compare`

```
        if (is_special_char && analyzer->convert_to_placeholder_) {
            if (output->empty() == true || output->back().text_.compare(PLACE_HOLD...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `conf`

```

    void SetTokenizerConfig(const TokenizeConfig &conf) { tokenizer_.SetConfig(conf); }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `const`

```

    void SetTokenizerConfig(const TokenizeConfig &conf) { tokenizer_.SetConfig(conf); }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `convert_to_placeholder`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `convert_to_placeholder_`

```
        extract_special_char_ = extract_special_char;
        convert_to_placeholder_ = convert_to_placeholder;
    }
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `converting`

```

    /// Whether converting speical characters (e.g. puncutations) into a particular place holder
    /// symbol in the result.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_cppm_docs.md)


## D

### `data`

```
protected:
    typedef void (*HookType)(void *data,
                             const char *text,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `default`

```
public:
    Analyzer() = default;

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## E

### `effect`

```
    /// symbol in the result.
    /// Be effect only when extract_special_char_ is set.
    bool convert_to_placeholder_;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `else`

```
                output->Add(PLACE_HOLDER.c_str(), PLACE_HOLDER.length(), offset, end_offset, payload);
        } else {
            output->Add(text, ...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `empty`

```
        if (is_special_char && analyzer->convert_to_placeholder_) {
            if (output->empty() == true || output->back().text_.compare(PLACE_HOLD...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `end_offset`

```
                             const u32 offset,
                             const u32 end_offset,
                             const bool is_special_c...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `enum`

```

export enum class CutGrain {
    kCoarse,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `export`

```

export module infinity_core:analyzer;

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `extract_special_char`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `extract_special_char_`

```
    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## F

### `false`

```

    bool get_char_offset_{false};
};
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `func`

```

    virtual int AnalyzeImpl(const Term &input, void *data, HookType func) { return -1; }

```

[↑ Back to docs](analyzer_cppm_docs.md)


## G

### `get_char_offset_`

```

    void SetCharOffset(bool set) { get_char_offset_ = set; }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## H

### `HookType`

```
protected:
    typedef void (*HookType)(void *data,
                             const char *text,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `holder`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `import`

```

import :jieba;
import :term;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `including`

```

    /// Whether including speical characters (e.g. puncutations) in the result.
    bool extract_special_char_;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `infinity`

```

export module infinity_core:analyzer;

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:analyzer;

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `input`

```

    int Analyze(const Term &input, TermList &output) {
        void *array[2] = {&output, this};
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `int`

```

    int Analyze(const Term &input, TermList &output) {
        void *array[2] = {&output, this};
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `into`

```

    /// Whether converting speical characters (e.g. puncutations) into a particular place holder
    /// symbol in the result.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `is_special_char`

```
                             const u32 end_offset,
                             const bool is_special_char,
                             const u16 pay...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## J

### `jieba`

```

import :jieba;
import :term;
```

[↑ Back to docs](analyzer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `len`

```
                             const char *text,
                             const u32 len,
                             const u32 offset,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `length`

```
            if (output->empty() == true || output->back().text_.compare(PLACE_HOLDER) != 0)
                output->Add(PLACE_HOLDER.c_str(), PLACE_HO...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](analyzer_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](analyzer_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `offset`

```

    void SetCharOffset(bool set) { get_char_offset_ = set; }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `only`

```
    /// symbol in the result.
    /// Be effect only when extract_special_char_ is set.
    bool convert_to_placeholder_;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `output`

```

    int Analyze(const Term &input, TermList &output) {
        void *array[2] = {&output, this};
```

[↑ Back to docs](analyzer_cppm_docs.md)


## P

### `PLACE_HOLDER`

```
        if (is_special_char && analyzer->convert_to_placeholder_) {
            if (output->empty() == true || output->back().text_.compare(PLACE_HOLD...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `parameters`

```
                               const u16 payload) {
        void **parameters = (void **)data;
        TermList *output = (TermList *)parameters[0];
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `particular`

```

    /// Whether converting speical characters (e.g. puncutations) into a particular place holder
    /// symbol in the result.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `payload`

```
                             const bool is_special_char,
                             const u16 payload);

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `place`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `protected`

```

protected:
    typedef void (*HookType)(void *data,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `public`

```
export class Analyzer {
public:
    Analyzer() = default;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `puncutations`

```

    /// Whether including speical characters (e.g. puncutations) in the result.
    bool extract_special_char_;
```

[↑ Back to docs](analyzer_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `result`

```

    /// Whether including speical characters (e.g. puncutations) in the result.
    bool extract_special_char_;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `return`

```
        void *array[2] = {&output, this};
        return AnalyzeImpl(input, &array, &Analyzer::AppendTermList);
    }
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](analyzer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `SetCharOffset`

```

    void SetCharOffset(bool set) { get_char_offset_ = set; }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `SetConfig`

```

    void SetTokenizerConfig(const TokenizeConfig &conf) { tokenizer_.SetConfig(conf); }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `SetExtractSpecialChar`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `SetTokenizerConfig`

```

    void SetTokenizerConfig(const TokenizeConfig &conf) { tokenizer_.SetConfig(conf); }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `set`

```

    void SetCharOffset(bool set) { get_char_offset_ = set; }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `speical`

```

    /// Whether including speical characters (e.g. puncutations) in the result.
    bool extract_special_char_;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `static`

```

    static void AppendTermList(void *data,
                               const char *text,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `symbol`

```
    /// Whether converting speical characters (e.g. puncutations) into a particular place holder
    /// symbol in the result.
    /// Be effect only ...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## T

### `Term`

```

    int Analyze(const Term &input, TermList &output) {
        void *array[2] = {&output, this};
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `TermList`

```

    int Analyze(const Term &input, TermList &output) {
        void *array[2] = {&output, this};
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `TokenizeConfig`

```

    void SetTokenizerConfig(const TokenizeConfig &conf) { tokenizer_.SetConfig(conf); }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `Tokenizer`

```

    void SetTokenizerConfig(const TokenizeConfig &conf) { tokenizer_.SetConfig(conf); }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `term`

```
import :jieba;
import :term;
import :tokenizer;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `text`

```
    typedef void (*HookType)(void *data,
                             const char *text,
                             const u32 len,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `text_`

```
        if (is_special_char && analyzer->convert_to_placeholder_) {
            if (output->empty() == true || output->back().text_.compare(PLACE_HOLD...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `tokenizer`

```
import :term;
import :tokenizer;

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `tokenizer_`

```

    void SetTokenizerConfig(const TokenizeConfig &conf) { tokenizer_.SetConfig(conf); }

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `true`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `typedef`

```
protected:
    typedef void (*HookType)(void *data,
                             const char *text,
```

[↑ Back to docs](analyzer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `u16`

```
                             const bool is_special_char,
                             const u16 payload);

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `u32`

```
                             const char *text,
                             const u32 len,
                             const u32 offset,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `virtual`

```

    virtual ~Analyzer() = default;

```

[↑ Back to docs](analyzer_cppm_docs.md)

### `void`

```

    void SetExtractSpecialChar(bool extract_special_char, bool convert_to_placeholder = true) {
        extract_special_char_ = extract_special_char;
```

[↑ Back to docs](analyzer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `Whether`

```

    /// Whether including speical characters (e.g. puncutations) in the result.
    bool extract_special_char_;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `when`

```
    /// symbol in the result.
    /// Be effect only when extract_special_char_ is set.
    bool convert_to_placeholder_;
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](analyzer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](analyzer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](analyzer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
