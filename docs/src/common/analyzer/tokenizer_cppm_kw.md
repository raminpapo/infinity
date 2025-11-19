# Keywords Index: tokenizer.cppm

**Source:** `src/common/analyzer/tokenizer.cppm`
**Total Keywords:** 161

---


## A

### `ALLOW_CHR`

```

export extern const CharType ALLOW_CHR;     /// < regular term
export extern const CharType DELIMITER_CHR; /// < delimiter
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `AddAllows`

```
public:
    void AddAllows(std::string astr) { allows_ += astr; }
    void AddDivides(std::string dstr) { divides_ += dstr; }
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `AddDivides`

```
    void AddAllows(std::string astr) { allows_ += astr; }
    void AddDivides(std::string dstr) { divides_ += dstr; }
    void AddUnites(std::string u...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `AddUnites`

```
    void AddDivides(std::string dstr) { divides_ += dstr; }
    void AddUnites(std::string ustr) { unites_ += ustr; }
    std::string allows_;
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `allows_`

```
public:
    void AddAllows(std::string astr) { allows_ += astr; }
    void AddDivides(std::string dstr) { divides_ += dstr; }
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `astr`

```
public:
    void AddAllows(std::string astr) { allows_ += astr; }
    void AddDivides(std::string dstr) { divides_ += dstr; }
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `BYTE_MAX`

```
namespace infinity {
constexpr unsigned BYTE_MAX = 255;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `bool`

```
public:
    CharTypeTable(bool use_def_delim = true);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `brief`

```

    /// \brief set the user defined char types
    /// \param list char type option list
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `CharType`

```

export typedef unsigned char CharType;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `CharTypeTable`

```

export class CharTypeTable {
    CharType char_type_table_[BYTE_MAX];
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `call`

```

    /// \brief tokenize the input text, call nextToken(), getToken(), getLength() to get the result.
    /// \param input input text string
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `char`

```

export typedef unsigned char CharType;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `char_type_table_`

```
export class CharTypeTable {
    CharType char_type_table_[BYTE_MAX];

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `chars`

```

    /// \brief tokenize the input text, remove the space chars, output raw term list
    bool TokenizeWhite(const std::string &input_string, TermList...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `class`

```

export class TokenizeConfig {
public:
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `conf`

```

    void SetConfig(const TokenizeConfig &conf);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `const`

```
namespace infinity {
constexpr unsigned BYTE_MAX = 255;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `constexpr`

```
namespace infinity {
constexpr unsigned BYTE_MAX = 255;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## D

### `DELIMITER_CHR`

```
export extern const CharType ALLOW_CHR;     /// < regular term
export extern const CharType DELIMITER_CHR; /// < delimiter
export extern const CharTyp...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `defined`

```

    /// \brief set the user defined char types
    /// \param list char type option list
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `delimiter`

```
export extern const CharType ALLOW_CHR;     /// < regular term
export extern const CharType DELIMITER_CHR; /// < delimiter
export extern const CharTyp...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `divides_`

```
    void AddAllows(std::string astr) { allows_ += astr; }
    void AddDivides(std::string dstr) { divides_ += dstr; }
    void AddUnites(std::string u...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `dstr`

```
    void AddAllows(std::string astr) { allows_ += astr; }
    void AddDivides(std::string dstr) { divides_ += dstr; }
    void AddUnites(std::string u...
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `export`

```

export module infinity_core:tokenizer;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `extern`

```

export extern const CharType ALLOW_CHR;     /// < regular term
export extern const CharType DELIMITER_CHR; /// < delimiter
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## F

### `false`

```

    bool is_delimiter_{false};
};
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## G

### `GetInputCursor`

```

    inline size_t GetInputCursor() const { return input_cursor_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `GetLength`

```

    inline size_t GetLength() { return output_buffer_cursor_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `GetToken`

```

    inline const char *GetToken() { return output_buffer_.get(); }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `GetTokenStartCursor`

```

    inline size_t GetTokenStartCursor() const { return token_start_cursor_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `GetType`

```

    CharType GetType(u8 c) { return char_type_table_[c]; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `GrowOutputBuffer`

```
private:
    bool GrowOutputBuffer();

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `get`

```

    /// \brief tokenize the input text, call nextToken(), getToken(), getLength() to get the result.
    /// \param input input text string
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `IsAllow`

```

    bool IsAllow(u8 c) { return char_type_table_[c] == ALLOW_CHR; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `IsDelimiter`

```

    inline bool IsDelimiter() { return is_delimiter_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `IsDivide`

```

    bool IsDivide(u8 c) { return char_type_table_[c] == DELIMITER_CHR; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `IsEqualType`

```

    bool IsEqualType(u8 c1, u8 c2) { return char_type_table_[c1] == char_type_table_[c2]; }
};
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `IsUnite`

```

    bool IsUnite(u8 c) { return char_type_table_[c] == UNITE_CHR; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `import`

```

import :term;
import :infinity_type;
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `infinity`

```

export module infinity_core:tokenizer;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:tokenizer;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `infinity_type`

```
import :term;
import :infinity_type;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `inline`

```

    inline const char *GetToken() { return output_buffer_.get(); }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `input`

```

    /// \brief tokenize the input text, call nextToken(), getToken(), getLength() to get the result.
    /// \param input input text string
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `input_`

```

    inline size_t GetInputCursor() const { return input_cursor_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `input_cursor_`

```

    inline size_t GetInputCursor() const { return input_cursor_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `input_string`

```

    bool Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `is_delimiter_`

```

    inline bool IsDelimiter() { return is_delimiter_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `list`

```
    /// \brief set the user defined char types
    /// \param list char type option list
    void SetConfig(const TokenizeConfig &conf);
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `lists`

```

    /// \brief tokenize the input text, output two term lists: raw term list and primary term list
    bool Tokenize(const std::string &input_string,...
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## M

### `make_unique`

```
public:
    Tokenizer(bool use_def_delim = true) : table_(use_def_delim) { output_buffer_ = std::make_unique<char[]>(output_buffer_size_); }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](tokenizer_cppm_docs.md)


## N

### `NextToken`

```

    bool NextToken();

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `namespace`

```

namespace infinity {
constexpr unsigned BYTE_MAX = 255;
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `nullptr`

```

    std::string *input_{nullptr};

```

[↑ Back to docs](tokenizer_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `option`

```
    /// \brief set the user defined char types
    /// \param list char type option list
    void SetConfig(const TokenizeConfig &conf);
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `output`

```
public:
    Tokenizer(bool use_def_delim = true) : table_(use_def_delim) { output_buffer_ = std::make_unique<char[]>(output_buffer_size_); }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `output_buffer_`

```
public:
    Tokenizer(bool use_def_delim = true) : table_(use_def_delim) { output_buffer_ = std::make_unique<char[]>(output_buffer_size_); }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `output_buffer_cursor_`

```

    inline size_t GetLength() { return output_buffer_cursor_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `output_buffer_size_`

```
public:
    Tokenizer(bool use_def_delim = true) : table_(use_def_delim) { output_buffer_ = std::make_unique<char[]>(output_buffer_size_); }

```

[↑ Back to docs](tokenizer_cppm_docs.md)


## P

### `param`

```
    /// \brief set the user defined char types
    /// \param list char type option list
    void SetConfig(const TokenizeConfig &conf);
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `prim_terms`

```

    bool Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `primary`

```

    /// \brief tokenize the input text, output two term lists: raw term list and primary term list
    bool Tokenize(const std::string &input_string,...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `private`

```

private:
    bool GrowOutputBuffer();
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `public`

```
export class TokenizeConfig {
public:
    void AddAllows(std::string astr) { allows_ += astr; }
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## R

### `raw`

```

    /// \brief tokenize the input text, remove the space chars, output raw term list
    bool TokenizeWhite(const std::string &input_string, TermList...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `raw_terms`

```
    /// \brief tokenize the input text, remove the space chars, output raw term list
    bool TokenizeWhite(const std::string &input_string, TermList ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `regular`

```

export extern const CharType ALLOW_CHR;     /// < regular term
export extern const CharType DELIMITER_CHR; /// < delimiter
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `remove`

```

    /// \brief tokenize the input text, remove the space chars, output raw term list
    bool TokenizeWhite(const std::string &input_string, TermList...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `result`

```

    /// \brief tokenize the input text, call nextToken(), getToken(), getLength() to get the result.
    /// \param input input text string
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `return`

```

    CharType GetType(u8 c) { return char_type_table_[c]; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## S

### `SPACE_CHR`

```
export extern const CharType DELIMITER_CHR; /// < delimiter
export extern const CharType SPACE_CHR;     /// < space term
export extern const CharType ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `SetConfig`

```

    void SetConfig(const TokenizeConfig &conf);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `set`

```

    /// \brief set the user defined char types
    /// \param list char type option list
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `size_t`

```

    inline size_t GetLength() { return output_buffer_cursor_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `space`

```

namespace infinity {
constexpr unsigned BYTE_MAX = 255;
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `special_terms`

```

    bool Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `string`

```
public:
    void AddAllows(std::string astr) { allows_ += astr; }
    void AddDivides(std::string dstr) { divides_ += dstr; }
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## T

### `TermList`

```

    bool Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `Tokenize`

```

export class TokenizeConfig {
public:
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `TokenizeConfig`

```

export class TokenizeConfig {
public:
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `TokenizeWhite`

```
    /// \brief tokenize the input text, remove the space chars, output raw term list
    bool TokenizeWhite(const std::string &input_string, TermList ...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `Tokenizer`

```

export class Tokenizer {
public:
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `table_`

```
export class CharTypeTable {
    CharType char_type_table_[BYTE_MAX];

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `term`

```

import :term;
import :infinity_type;
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `text`

```

    /// \brief tokenize the input text, call nextToken(), getToken(), getLength() to get the result.
    /// \param input input text string
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `token_start_cursor_`

```

    inline size_t GetTokenStartCursor() const { return token_start_cursor_; }

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `tokenize`

```

export module infinity_core:tokenizer;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `tokenizer`

```

export module infinity_core:tokenizer;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `true`

```
public:
    CharTypeTable(bool use_def_delim = true);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `two`

```

    /// \brief tokenize the input text, output two term lists: raw term list and primary term list
    bool Tokenize(const std::string &input_string,...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `type`

```
import :term;
import :infinity_type;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `typedef`

```

export typedef unsigned char CharType;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `types`

```

    /// \brief set the user defined char types
    /// \param list char type option list
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## U

### `UNITE_CHR`

```
export extern const CharType SPACE_CHR;     /// < space term
export extern const CharType UNITE_CHR;     /// < united term

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<char[]> output_buffer_;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `united`

```
export extern const CharType SPACE_CHR;     /// < space term
export extern const CharType UNITE_CHR;     /// < united term

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `unites_`

```
    void AddDivides(std::string dstr) { divides_ += dstr; }
    void AddUnites(std::string ustr) { unites_ += ustr; }
    std::string allows_;
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `unsigned`

```
namespace infinity {
constexpr unsigned BYTE_MAX = 255;

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `use_def_delim`

```
public:
    CharTypeTable(bool use_def_delim = true);

```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `user`

```

    /// \brief set the user defined char types
    /// \param list char type option list
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `ustr`

```
    void AddDivides(std::string dstr) { divides_ += dstr; }
    void AddUnites(std::string ustr) { unites_ += ustr; }
    std::string allows_;
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `void`

```
public:
    void AddAllows(std::string astr) { allows_ += astr; }
    void AddDivides(std::string dstr) { divides_ += dstr; }
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tokenizer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
