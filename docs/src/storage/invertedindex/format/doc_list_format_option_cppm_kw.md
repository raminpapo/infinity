# Keywords Index: doc_list_format_option.cppm

**Source:** `src/storage/invertedindex/format/doc_list_format_option.cppm`
**Total Keywords:** 152

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `also`

```
        unused_ = 0;
        // when has_block_max_ is set, has_tf_list_ must also be set
        if (has_block_max_ and !has_tf_list_) {
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `block`

```
        short_list_vbyte_compress_ = 0;
        has_block_max_ = (option_flag & of_block_max) ? 1 : 0;
        unused_ = 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `block_max`

```
        short_list_vbyte_compress_ = 0;
        has_block_max_ = (option_flag & of_block_max) ? 1 : 0;
        unused_ = 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `bool`

```

    bool HasTF() const { return has_tf_ == 1; }
    bool HasTfList() const { return has_tf_list_ == 1; }
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `class`

```

export class DocListFormatOption {
public:
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `const`

```

    bool HasTF() const { return has_tf_ == 1; }
    bool HasTfList() const { return has_tf_list_ == 1; }
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## D

### `DocListFormat`

```

export class DocListFormatOption {
public:
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `DocListFormatOption`

```

export class DocListFormatOption {
public:
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `DocSkipListFormat`

```

export class DocSkipListFormat : public PostingFields {
public:
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `default`

```

    ~DocListFormatOption() = default;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `delete`

```
        if (skiplist_format_) {
            delete skiplist_format_;
            skiplist_format_ = nullptr;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `doc_id_field`

```
        {
            // NoCompressPostingValue<u32> *doc_id_field = new NoCompressPostingValue<u32>;
            TypedPostingField<u32> *doc_id_field...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `doc_len`

```
            offset += sizeof(u32);
            // max_percentage in a block (max tf / doc_len, quantized to u16)
            TypedPostingField<u16> *m...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `doc_list_format_option`

```

export module infinity_core:doc_list_format_option;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `doc_payload_value`

```
        if (option.HasDocPayload()) {
            PostingField *doc_payload_value = new TypedPostingField<u16>;
            doc_payload_value->locatio...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `else`

```
            has_tf_list_ = 1;
        } else {
            has_tf_ = 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `encoder_`

```
            doc_id_field->offset_ = offset;
            doc_id_field->encoder_ = GetSkipListEncoder();
            values_.push_back(doc_id_field);
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `explicit`

```
public:
    explicit DocListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `export`

```

export module infinity_core:doc_list_format_option;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## F

### `false`

```
private:
    bool has_tf_list_ = false;
    bool has_block_max_ = false;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `flag`

```
public:
    explicit DocListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `frequency`

```
        has_doc_payload_ = option_flag & of_doc_payload ? 1 : 0;
        if (option_flag & of_term_frequency) {
            has_tf_ = 1;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## G

### `GetDocIDEncoder`

```
            doc_id_field->offset_ = offset;
            doc_id_field->encoder_ = GetDocIDEncoder();
            values_.push_back(doc_id_field);
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `GetDocSkipListFormat`

```

    const DocSkipListFormat *GetDocSkipListFormat() const { return skiplist_format_; }
    const DocListFormatOption GetOption() const { return optio...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `GetOption`

```
    const DocSkipListFormat *GetDocSkipListFormat() const { return skiplist_format_; }
    const DocListFormatOption GetOption() const { return option...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `GetSkipListEncoder`

```
            doc_id_field->offset_ = offset;
            doc_id_field->encoder_ = GetSkipListEncoder();
            values_.push_back(doc_id_field);
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `GetTFEncoder`

```
            tf_field->offset_ = offset;
            tf_field->encoder_ = GetTFEncoder();
            values_.push_back(tf_field);
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `GetTermPercentageEncoder`

```
            max_percentage_field->offset_ = offset;
            max_percentage_field->encoder_ = GetTermPercentageEncoder();
            values_.push_...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## H

### `HasBlockMax`

```
    bool HasDocPayload() const { return has_doc_payload_ == 1; }
    bool HasBlockMax() const { return has_block_max_ == 1; }
    bool operator==(cons...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `HasDocPayload`

```
    bool HasTfList() const { return has_tf_list_ == 1; }
    bool HasDocPayload() const { return has_doc_payload_ == 1; }
    bool HasBlockMax() const...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `HasTF`

```

    bool HasTF() const { return has_tf_ == 1; }
    bool HasTfList() const { return has_tf_list_ == 1; }
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `HasTfList`

```
    bool HasTF() const { return has_tf_ == 1; }
    bool HasTfList() const { return has_tf_list_ == 1; }
    bool HasDocPayload() const { return has_d...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `has_block_max_`

```
        short_list_vbyte_compress_ = 0;
        has_block_max_ = (option_flag & of_block_max) ? 1 : 0;
        unused_ = 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `has_doc_payload_`

```
    inline void Init(optionflag_t option_flag) {
        has_doc_payload_ = option_flag & of_doc_payload ? 1 : 0;
        if (option_flag & of_term_fr...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `has_tf_`

```
        if (option_flag & of_term_frequency) {
            has_tf_ = 1;
            has_tf_list_ = 1;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `has_tf_list_`

```
            has_tf_ = 1;
            has_tf_list_ = 1;
        } else {
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `Init`

```
public:
    explicit DocListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `Invalid`

```
        if (has_block_max_ and !has_tf_list_) {
            UnrecoverableError("Invalid option flag: block_max must be used with term frequency list."...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `IsShortListVbyteCompress`

```
    }
    bool IsShortListVbyteCompress() const { return short_list_vbyte_compress_ == 1; }
    void SetShortListVbyteCompress(bool flag) { short_list...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `import`

```

import :posting_field;
import :index_defines;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `index_defines`

```
import :posting_field;
import :index_defines;
import :infinity_exception;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `infinity`

```

export module infinity_core:doc_list_format_option;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:doc_list_format_option;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `infinity_exception`

```
import :index_defines;
import :infinity_exception;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `inline`

```

    inline void Init(optionflag_t option_flag) {
        has_doc_payload_ = option_flag & of_doc_payload ? 1 : 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `list`

```

export module infinity_core:doc_list_format_option;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `location_`

```
            TypedPostingField<u32> *doc_id_field = new TypedPostingField<u32>;
            doc_id_field->location_ = row_count++;
            doc_id_f...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## M

### `max`

```
        short_list_vbyte_compress_ = 0;
        has_block_max_ = (option_flag & of_block_max) ? 1 : 0;
        unused_ = 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `max_percentage`

```
            offset += sizeof(u32);
            // max_percentage in a block (max tf / doc_len, quantized to u16)
            TypedPostingField<u16> *m...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `max_percentage_field`

```
            // max_percentage in a block (max tf / doc_len, quantized to u16)
            TypedPostingField<u16> *max_percentage_field = new TypedPost...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `max_tf`

```
            has_block_max_ = true;
            // max_tf in a block
            TypedPostingField<u32> *max_tf_field = new TypedPostingField<u32>;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `max_tf_field`

```
            // max_tf in a block
            TypedPostingField<u32> *max_tf_field = new TypedPostingField<u32>;
            max_tf_field->location_ = ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `module`

```

export module infinity_core:doc_list_format_option;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `must`

```
        unused_ = 0;
        // when has_block_max_ is set, has_tf_list_ must also be set
        if (has_block_max_ and !has_tf_list_) {
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## N

### `NoCompressPostingValue`

```
        {
            // NoCompressPostingValue<u32> *doc_id_field = new NoCompressPostingValue<u32>;
            TypedPostingField<u32> *doc_id_field...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `new`

```
        {
            // NoCompressPostingValue<u32> *doc_id_field = new NoCompressPostingValue<u32>;
            TypedPostingField<u32> *doc_id_field...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `nullptr`

```
public:
    explicit DocListFormat(const DocListFormatOption &option) : option_(option), skiplist_format_(nullptr) { Init(option_); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## O

### `OPTION_FLAG_ALL`

```
public:
    explicit DocListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `of_block_max`

```
        short_list_vbyte_compress_ = 0;
        has_block_max_ = (option_flag & of_block_max) ? 1 : 0;
        unused_ = 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `of_doc_payload`

```
    inline void Init(optionflag_t option_flag) {
        has_doc_payload_ = option_flag & of_doc_payload ? 1 : 0;
        if (option_flag & of_term_fr...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `of_term_frequency`

```
        has_doc_payload_ = option_flag & of_doc_payload ? 1 : 0;
        if (option_flag & of_term_frequency) {
            has_tf_ = 1;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `offset`

```
        u8 row_count = 0;
        u32 offset = 0;
        {
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `offset_`

```
            doc_id_field->location_ = row_count++;
            doc_id_field->offset_ = offset;
            doc_id_field->encoder_ = GetSkipListEncoder...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `offset_field`

```
        {
            TypedPostingField<u32> *offset_field = new TypedPostingField<u32>;
            offset_field->location_ = row_count++;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `operator`

```
    bool HasBlockMax() const { return has_block_max_ == 1; }
    bool operator==(const DocListFormatOption &right) const {
        return has_tf_ == r...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `option`

```

export module infinity_core:doc_list_format_option;

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `option_`

```
public:
    explicit DocListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `option_flag`

```
public:
    explicit DocListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `optionflag_t`

```
public:
    explicit DocListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## P

### `PostingField`

```

export class DocSkipListFormat : public PostingFields {
public:
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `PostingFields`

```

export class DocSkipListFormat : public PostingFields {
public:
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `posting_field`

```

import :posting_field;
import :index_defines;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `private`

```

private:
    u8 has_tf_ : 1;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `public`

```
export class DocListFormatOption {
public:
    explicit DocListFormatOption(optionflag_t option_flag = OPTION_FLAG_ALL) { Init(option_flag); }
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `push_back`

```
            doc_id_field->encoder_ = GetSkipListEncoder();
            values_.push_back(doc_id_field);
            offset += sizeof(u32);
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## Q

### `quantized`

```
            offset += sizeof(u32);
            // max_percentage in a block (max tf / doc_len, quantized to u16)
            TypedPostingField<u16> *m...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `return`

```

    bool HasTF() const { return has_tf_ == 1; }
    bool HasTfList() const { return has_tf_list_ == 1; }
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `row_count`

```
    void Init(const DocListFormatOption &option) {
        u8 row_count = 0;
        u32 offset = 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `SetShortListVbyteCompress`

```
    bool IsShortListVbyteCompress() const { return short_list_vbyte_compress_ == 1; }
    void SetShortListVbyteCompress(bool flag) { short_list_vbyte...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `set`

```
        unused_ = 0;
        // when has_block_max_ is set, has_tf_list_ must also be set
        if (has_block_max_ and !has_tf_list_) {
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `short_list_vbyte_compress_`

```
        }
        short_list_vbyte_compress_ = 0;
        has_block_max_ = (option_flag & of_block_max) ? 1 : 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `sizeof`

```
            values_.push_back(doc_id_field);
            offset += sizeof(u32);
        }
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `skiplist_format_`

```
public:
    explicit DocListFormat(const DocListFormatOption &option) : option_(option), skiplist_format_(nullptr) { Init(option_); }

```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## T

### `TypedPostingField`

```
            // NoCompressPostingValue<u32> *doc_id_field = new NoCompressPostingValue<u32>;
            TypedPostingField<u32> *doc_id_field = new Typ...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `term`

```
        has_doc_payload_ = option_flag & of_doc_payload ? 1 : 0;
        if (option_flag & of_term_frequency) {
            has_tf_ = 1;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `tf_field`

```
            has_tf_list_ = true;
            TypedPostingField<u32> *tf_field = new TypedPostingField<u32>;
            tf_field->location_ = row_coun...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `true`

```
        if (option.HasTfList()) {
            has_tf_list_ = true;
            TypedPostingField<u32> *tf_field = new TypedPostingField<u32>;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `UnrecoverableError`

```
        if (has_block_max_ and !has_tf_list_) {
            UnrecoverableError("Invalid option flag: block_max must be used with term frequency list."...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `u16`

```
            offset += sizeof(u32);
            // max_percentage in a block (max tf / doc_len, quantized to u16)
            TypedPostingField<u16> *m...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `u32`

```
        u8 row_count = 0;
        u32 offset = 0;
        {
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `unused_`

```
        has_block_max_ = (option_flag & of_block_max) ? 1 : 0;
        unused_ = 0;
        // when has_block_max_ is set, has_tf_list_ must also be s...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `used`

```
        has_block_max_ = (option_flag & of_block_max) ? 1 : 0;
        unused_ = 0;
        // when has_block_max_ is set, has_tf_list_ must also be s...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `values_`

```
            doc_id_field->encoder_ = GetSkipListEncoder();
            values_.push_back(doc_id_field);
            offset += sizeof(u32);
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `void`

```

    inline void Init(optionflag_t option_flag) {
        has_doc_payload_ = option_flag & of_doc_payload ? 1 : 0;
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `when`

```
        unused_ = 0;
        // when has_block_max_ is set, has_tf_list_ must also be set
        if (has_block_max_ and !has_tf_list_) {
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](doc_list_format_option_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
