# Keywords Index: tokenizer_impl.cpp

**Source:** `src/common/analyzer/tokenizer_impl.cpp`
**Total Keywords:** 160

---


## A

### `ALLOW_CHR`

```

const CharType ALLOW_CHR = 0;     /// < regular term
const CharType DELIMITER_CHR = 1; /// < delimiter
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `all`

```
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are allows
    if (!use_def_delim)
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `allows`

```
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are allows
    if (!use_def_delim)
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `allows_`

```

    str = conf.allows_;
    if (!str.empty()) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `always`

```

    for (char_off = 0; char_off < len;) // char_off++ )   // char_off is always incremented inside
    {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `BYTE_MAX`

```
CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are a...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `begin_`

```
            it = prim_terms.insert(prim_terms.end(), t);
            // it->begin_ = char_off;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `bit`

```
        return;
    // set the lower 4 bit to record default char type
    for (u8 i = 0; i < BYTE_MAX; i++) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `bool`

```

CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `break`

```
                } else if (cur_type == SPACE_CHR || cur_type == DELIMITER_CHR) {
                    break;
                }
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `CharType`

```

const CharType ALLOW_CHR = 0;     /// < regular term
const CharType DELIMITER_CHR = 1; /// < delimiter
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `CharTypeTable`

```

CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `char`

```
CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are a...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `char_off`

```

    unsigned int word_off = 0, char_off = 0;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `char_type_table_`

```
CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are a...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `characters`

```
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are allows
    if (!use_def_delim)
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `clear`

```
bool Tokenizer::Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms) {
    special_terms.clear();
    prim_terms.c...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `compat`

```

import std.compat;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `conf`

```

void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `const`

```

const CharType ALLOW_CHR = 0;     /// < regular term
const CharType DELIMITER_CHR = 1; /// < delimiter
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `continue`

```
        if (std::isalnum(i) || i > 127)
            continue;
        else if (std::isspace(i))
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `cur_char`

```

    char cur_char;
    CharType cur_type;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `cur_type`

```
        while (input_cursor_ < input_->length()) {
            CharType cur_type = table_.GetType(input_->at(input_cursor_));
            if (cur_type...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## D

### `DELIMITER_CHR`

```
const CharType ALLOW_CHR = 0;     /// < regular term
const CharType DELIMITER_CHR = 1; /// < delimiter
const CharType SPACE_CHR = 2;     /// < space t...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `default`

```
        return;
    // set the lower 4 bit to record default char type
    for (u8 i = 0; i < BYTE_MAX; i++) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `defined`

```
void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
    std::string str; // why...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `delimiter`

```
const CharType ALLOW_CHR = 0;     /// < regular term
const CharType DELIMITER_CHR = 1; /// < delimiter
const CharType SPACE_CHR = 2;     /// < space t...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `divides_`

```

    str = conf.divides_;
    if (!str.empty()) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `else`

```
            continue;
        else if (std::isspace(i))
            char_type_table_[i] = SPACE_CHR;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `empty`

```
    str = conf.divides_;
    if (!str.empty()) {
        for (unsigned int j = 0; j < str.length(); j++) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `end`

```
        if (cur_type == ALLOW_CHR || cur_type == UNITE_CHR) {
            it = prim_terms.insert(prim_terms.end(), t);

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `erase`

```
            if (it->text_.length() == 0) {
                prim_terms.erase(it);
                continue;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## F

### `false`

```
    if (input_cursor_ == input_->length())
        return false;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## G

### `GetType`

```
bool Tokenizer::NextToken() {
    while (input_cursor_ < input_->length() && table_.GetType(input_->at(input_cursor_)) == SPACE_CHR) {
        input_c...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `GrowOutputBuffer`

```
    if (output_buffer_cursor_ >= output_buffer_size_) {
        GrowOutputBuffer();
    }
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## H

### `higher`

```
void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
    std::string str; // why...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `import`

```

import :term;
import :tokenizer;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `incremented`

```

    for (char_off = 0; char_off < len;) // char_off++ )   // char_off is always incremented inside
    {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:tokenizer.impl;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:tokenizer.impl;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `input`

```

void Tokenizer::Tokenize(const std::string &input) {
    input_ = (std::string *)&input;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `input_`

```
void Tokenizer::Tokenize(const std::string &input) {
    input_ = (std::string *)&input;
    input_cursor_ = 0;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `input_cursor_`

```
    input_ = (std::string *)&input;
    input_cursor_ = 0;
}
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `input_string`

```

bool Tokenizer::Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms) {
    special_terms.clear();
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `insert`

```
        if (cur_type == ALLOW_CHR || cur_type == UNITE_CHR) {
            it = prim_terms.insert(prim_terms.end(), t);

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `inside`

```

    for (char_off = 0; char_off < len;) // char_off++ )   // char_off is always incremented inside
    {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `int`

```
    if (!str.empty()) {
        for (unsigned int j = 0; j < str.length(); j++) {
            char_type_table_[(u8)str[j]] = DELIMITER_CHR;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `is_delimiter_`

```
        ++input_cursor_;
        is_delimiter_ = true;
        return true;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `isalnum`

```
    for (u8 i = 0; i < BYTE_MAX; i++) {
        if (std::isalnum(i) || i > 127)
            continue;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `isspace`

```
            continue;
        else if (std::isspace(i))
            char_type_table_[i] = SPACE_CHR;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `iterator`

```
    Term t;
    TermList::iterator it;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `len`

```
    if (!str.empty()) {
        for (unsigned int j = 0; j < str.length(); j++) {
            char_type_table_[(u8)str[j]] = DELIMITER_CHR;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `length`

```
    if (!str.empty()) {
        for (unsigned int j = 0; j < str.length(); j++) {
            char_type_table_[(u8)str[j]] = DELIMITER_CHR;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `lower`

```
        return;
    // set the lower 4 bit to record default char type
    for (u8 i = 0; i < BYTE_MAX; i++) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## M

### `make_unique`

```
    output_buffer_size_ *= 2;
    output_buffer_ = std::make_unique<char[]>(output_buffer_size_);
    return true;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `memset`

```
CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are a...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `module`

```

module infinity_core:tokenizer.impl;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## N

### `NextToken`

```

bool Tokenizer::NextToken() {
    while (input_cursor_ < input_->length() && table_.GetType(input_->at(input_cursor_)) == SPACE_CHR) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `need`

```
    // set the higher 4 bit to record user defined option type
    std::string str; // why need to copy?

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `nothing`

```
            // char_off--;
        } else { // SPACE_CHR  nothing to do
            char_off++;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `option`

```
void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
    std::string str; // why...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `output_buffer_`

```

    output_buffer_cursor_ = 0;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `output_buffer_cursor_`

```

    output_buffer_cursor_ = 0;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `output_buffer_size_`

```

    if (output_buffer_cursor_ >= output_buffer_size_) {
        GrowOutputBuffer();
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## P

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `prim_terms`

```

bool Tokenizer::Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms) {
    special_terms.clear();
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## R

### `raw_terms`

```

bool Tokenizer::TokenizeWhite(const std::string &input_string, TermList &raw_terms) {
    raw_terms.clear();
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `record`

```
        return;
    // set the lower 4 bit to record default char type
    for (u8 i = 0; i < BYTE_MAX; i++) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `regular`

```

const CharType ALLOW_CHR = 0;     /// < regular term
const CharType DELIMITER_CHR = 1; /// < delimiter
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `return`

```
    if (!use_def_delim)
        return;
    // set the lower 4 bit to record default char type
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## S

### `SPACE_CHR`

```
const CharType DELIMITER_CHR = 1; /// < delimiter
const CharType SPACE_CHR = 2;     /// < space term
const CharType UNITE_CHR = 3;     /// < united te...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `SetConfig`

```

void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `set`

```
CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are a...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `size_t`

```

    size_t len = input_string.length();
    if (len == 0)
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `space`

```

namespace infinity {

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `special_terms`

```

bool Tokenizer::Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms) {
    special_terms.clear();
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `std`

```

import std.compat;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `str`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `string`

```
    // set the higher 4 bit to record user defined option type
    std::string str; // why need to copy?

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## T

### `Term`

```

bool Tokenizer::Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms) {
    special_terms.clear();
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `TermList`

```

bool Tokenizer::Tokenize(const std::string &input_string, TermList &special_terms, TermList &prim_terms) {
    special_terms.clear();
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `Tokenize`

```

void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `TokenizeConfig`

```

void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `TokenizeWhite`

```

bool Tokenizer::TokenizeWhite(const std::string &input_string, TermList &raw_terms) {
    raw_terms.clear();
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `Tokenizer`

```

void Tokenizer::SetConfig(const TokenizeConfig &conf) { table_.SetConfig(conf); }

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `table_`

```
CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are a...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `term`

```

import :term;
import :tokenizer;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `text_`

```
                if (cur_type == ALLOW_CHR) {
                    it->text_ += cur_char;
                } else if (cur_type == SPACE_CHR || cur_type =...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `token_start_cursor_`

```
    }
    token_start_cursor_ = input_cursor_;
    output_buffer_[output_buffer_cursor_++] = input_->at(input_cursor_);
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `tokenizer`

```

module infinity_core:tokenizer.impl;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `true`

```
        ++input_cursor_;
        is_delimiter_ = true;
        return true;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `type`

```
CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
    // if use_def_delim is set, all the characters are a...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## U

### `UNITE_CHR`

```
const CharType SPACE_CHR = 2;     /// < space term
const CharType UNITE_CHR = 3;     /// < united term

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `united`

```
const CharType SPACE_CHR = 2;     /// < space term
const CharType UNITE_CHR = 3;     /// < united term

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `unites_`

```

    str = conf.unites_;
    if (!str.empty()) {
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `unsigned`

```
    if (!str.empty()) {
        for (unsigned int j = 0; j < str.length(); j++) {
            char_type_table_[(u8)str[j]] = DELIMITER_CHR;
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `use_def_delim`

```

CharTypeTable::CharTypeTable(bool use_def_delim) {
    memset(char_type_table_, 0, BYTE_MAX);
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `user`

```
void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
    std::string str; // why...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `void`

```

void CharTypeTable::SetConfig(const TokenizeConfig &conf) {
    // set the higher 4 bit to record user defined option type
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `while`

```
bool Tokenizer::NextToken() {
    while (input_cursor_ < input_->length() && table_.GetType(input_->at(input_cursor_)) == SPACE_CHR) {
        input_c...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `why`

```
    // set the higher 4 bit to record user defined option type
    std::string str; // why need to copy?

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `word_off`

```

    unsigned int word_off = 0, char_off = 0;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `word_offset_`

```

            it->word_offset_ = word_off++;

```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](tokenizer_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
