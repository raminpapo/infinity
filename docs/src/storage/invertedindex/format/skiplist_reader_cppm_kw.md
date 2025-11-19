# Keywords Index: skiplist_reader.cppm

**Source:** `src/storage/invertedindex/format/skiplist_reader.cppm`
**Total Keywords:** 161

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `ByteSlice`

```

export class SkipListReaderByteSlice final : public SkipListReader {
public:
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `ByteSliceList`

```

    void Load(const ByteSliceList *byte_slice_list, u32 start, u32 end);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `ByteSliceReader`

```

    ByteSliceReader byte_slice_reader_;
    u32 start_ = 0;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `block`

```
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has_block_m...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `block_max_tf_buffer_`

```
        if (has_block_max_) {
            block_max_tf_buffer_ = std::make_unique<u32[]>(SKIP_LIST_BUFFER_SIZE);
            block_max_tf_percentage_b...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `block_max_tf_percentage_buffer_`

```
            block_max_tf_buffer_ = std::make_unique<u32[]>(SKIP_LIST_BUFFER_SIZE);
            block_max_tf_percentage_buffer_ = std::make_unique<u16[...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `bool`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `byte_slice`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `byte_slice_list`

```

    void Load(const ByteSliceList *byte_slice_list, u32 start, u32 end);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `byte_slice_reader`

```
import :byte_slice;
import :byte_slice_reader;
import :index_defines;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `byte_slice_reader_`

```

    const ByteSliceList *GetByteSliceList() const { return byte_slice_reader_.GetByteSliceList(); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `ceil`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const { ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `class`

```

export class SkipListReader {
public:
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `const`

```
public:
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `current_block_max_tf_`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const { return {current_block_max...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `current_block_max_tf_percentage_`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const { return {current_block_max...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `current_cursor_`

```
    u32 prev_ttf_ = 0;
    u32 current_cursor_ = 0;
    u32 num_in_buffer_ = 0;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `current_doc_id_`

```

    u32 GetCurrentDocId() const { return current_doc_id_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `current_offset_`

```
    u32 current_doc_id_ = 0;
    u32 current_offset_ = 0;
    u32 current_ttf_ = 0;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `current_ttf_`

```

    u32 GetCurrentTTF() const { return current_ttf_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## D

### `DocListFormatOption`

```
public:
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `default`

```

    virtual ~SkipListReader() = default;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `delta`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `doc`

```
import :index_defines;
import :doc_list_format_option;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `doc_id`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `doc_id_buffer_`

```
    u32 num_in_buffer_ = 0;
    u32 doc_id_buffer_[SKIP_LIST_BUFFER_SIZE] = {};
    u32 offset_buffer_[SKIP_LIST_BUFFER_SIZE] = {};
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `doc_list_format_option`

```
import :index_defines;
import :doc_list_format_option;
import :posting_byte_slice;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `end`

```

    void Load(const ByteSliceList *byte_slice_list, u32 start, u32 end);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `end_`

```

    u32 GetEnd() const { return end_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `explicit`

```
public:
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `export`

```

export module infinity_core:skiplist_reader;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## F

### `false`

```

    const bool has_tf_list_ = false;
    const bool has_block_max_ = false;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `final`

```

export class SkipListReaderByteSlice final : public SkipListReader {
public:
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## G

### `GetBlockMaxInfo`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const { return {current_block_max...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetByteSliceList`

```

    const ByteSliceList *GetByteSliceList() const { return byte_slice_reader_.GetByteSliceList(); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetCurrentDocId`

```

    u32 GetCurrentDocId() const { return current_doc_id_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetCurrentKey`

```

    u32 GetCurrentKey() const { return GetCurrentDocId(); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetCurrentTTF`

```

    u32 GetCurrentTTF() const { return current_ttf_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetEnd`

```

    u32 GetEnd() const { return end_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetLastKeyInBuffer`

```

    u32 GetLastKeyInBuffer() const;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetLastValueInBuffer`

```

    u32 GetLastValueInBuffer() const;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetPrevDocId`

```

    u32 GetPrevDocId() const { return prev_doc_id_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetPrevKey`

```

    u32 GetPrevKey() const { return GetPrevDocId(); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetPrevTTF`

```

    u32 GetPrevTTF() const { return prev_ttf_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetSkippedItemCount`

```

    i32 GetSkippedItemCount() const { return std::max(static_cast<i32>(skipped_item_count_) - 1, 0); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `GetStart`

```

    u32 GetStart() const { return start_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## H

### `HasBlockMax`

```
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has_block_m...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `HasTfList`

```
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has_block_m...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `has_block_max_`

```
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has_block_m...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `has_tf_list_`

```
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has_block_m...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `i32`

```

    i32 GetSkippedItemCount() const { return std::max(static_cast<i32>(skipped_item_count_) - 1, 0); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `import`

```

import :byte_slice;
import :byte_slice_reader;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `index_defines`

```
import :byte_slice_reader;
import :index_defines;
import :doc_list_format_option;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `infinity`

```

export module infinity_core:skiplist_reader;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:skiplist_reader;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `int`

```
protected:
    virtual std::pair<int, bool> LoadBuffer() = 0;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `Load`

```
protected:
    virtual std::pair<int, bool> LoadBuffer() = 0;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `LoadBuffer`

```
protected:
    virtual std::pair<int, bool> LoadBuffer() = 0;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `length`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const { ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## M

### `make_unique`

```
        if (has_tf_list_) {
            ttf_buffer_ = std::make_unique<u32[]>(SKIP_LIST_BUFFER_SIZE);
        }
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `max`

```
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
        : has_tf_list_(doc_list_format_option.HasTfList()), has_block_m...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `module`

```

export module infinity_core:skiplist_reader;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `nullptr`

```
private:
    PostingByteSlice *skiplist_buffer_ = nullptr;
    PostingByteSliceReader skiplist_reader_;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `num_in_buffer_`

```
    u32 current_cursor_ = 0;
    u32 num_in_buffer_ = 0;
    u32 doc_id_buffer_[SKIP_LIST_BUFFER_SIZE] = {};
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `numeric_limits`

```
    // u32: block max tf
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const { ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `offset`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `offset_buffer_`

```
    u32 doc_id_buffer_[SKIP_LIST_BUFFER_SIZE] = {};
    u32 offset_buffer_[SKIP_LIST_BUFFER_SIZE] = {};
    std::unique_ptr<u32[]> ttf_buffer_;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `override`

```

    ~SkipListReaderByteSlice() override = default;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## P

### `PositionListFormatOption`

```

    explicit SkipListReader(const PositionListFormatOption &doc_list_format_option) {}

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `PostingByteSlice`

```

export class SkipListReaderPostingByteSlice final : public SkipListReader {
public:
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `PostingByteSliceReader`

```
    PostingByteSlice *skiplist_buffer_ = nullptr;
    PostingByteSliceReader skiplist_reader_;
};
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `pair`

```
    // u16: block max (ceil(tf / doc length) * numeric_limits<u16>::max())
    std::pair<u32, u16> GetBlockMaxInfo() const { return {current_block_max...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `pos_list_format_option`

```

    explicit SkipListReaderByteSlice(const PositionListFormatOption &pos_list_format_option) : SkipListReader(pos_list_format_option) {}

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `position_list_format_option`

```
import :posting_byte_slice_reader;
import :position_list_format_option;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `posting_buffer`

```

    void Load(const PostingByteSlice *posting_buffer);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `posting_byte_slice`

```
import :doc_list_format_option;
import :posting_byte_slice;
import :posting_byte_slice_reader;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `posting_byte_slice_reader`

```
import :posting_byte_slice;
import :posting_byte_slice_reader;
import :position_list_format_option;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `prev_doc_id`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `prev_doc_id_`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &offset, u32 &delta) { return SkipTo(query_doc_id, doc_id, prev_doc_id_, offset, delta); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `prev_offset_`

```
    u32 prev_doc_id_ = 0;
    u32 prev_offset_ = 0;
    u32 prev_ttf_ = 0;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `prev_ttf_`

```

    u32 GetPrevTTF() const { return prev_ttf_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `private`

```

private:
    PostingByteSlice *skiplist_buffer_ = nullptr;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `protected`

```

protected:
    virtual std::pair<int, bool> LoadBuffer() = 0;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `public`

```
export class SkipListReader {
public:
    explicit SkipListReader(const DocListFormatOption &doc_list_format_option)
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## Q

### `query_doc_id`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## R

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `return`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &offset, u32 &delta) { return SkipTo(query_doc_id, doc_id, prev_doc_id_, offset, delta); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## S

### `SKIP_LIST_BUFFER_SIZE`

```
        if (has_tf_list_) {
            ttf_buffer_ = std::make_unique<u32[]>(SKIP_LIST_BUFFER_SIZE);
        }
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `SkipListReader`

```

export class SkipListReader {
public:
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `SkipListReaderByteSlice`

```

export class SkipListReaderByteSlice final : public SkipListReader {
public:
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `SkipListReaderPostingByteSlice`

```

export class SkipListReaderPostingByteSlice final : public SkipListReader {
public:
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `SkipTo`

```

    bool SkipTo(u32 query_doc_id, u32 &doc_id, u32 &prev_doc_id, u32 &offset, u32 &delta);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `skiplist_buffer_`

```
private:
    PostingByteSlice *skiplist_buffer_ = nullptr;
    PostingByteSliceReader skiplist_reader_;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `skiplist_reader`

```

export module infinity_core:skiplist_reader;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `skiplist_reader_`

```
    PostingByteSlice *skiplist_buffer_ = nullptr;
    PostingByteSliceReader skiplist_reader_;
};
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `skipped_item_count_`

```

    i32 GetSkippedItemCount() const { return std::max(static_cast<i32>(skipped_item_count_) - 1, 0); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `start`

```

    void Load(const ByteSliceList *byte_slice_list, u32 start, u32 end);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `start_`

```

    u32 GetStart() const { return start_; }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `static_cast`

```

    i32 GetSkippedItemCount() const { return std::max(static_cast<i32>(skipped_item_count_) - 1, 0); }

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `std`

```
        if (has_tf_list_) {
            ttf_buffer_ = std::make_unique<u32[]>(SKIP_LIST_BUFFER_SIZE);
        }
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `ttf_buffer_`

```
        if (has_tf_list_) {
            ttf_buffer_ = std::make_unique<u32[]>(SKIP_LIST_BUFFER_SIZE);
        }
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `u16`

```
            block_max_tf_buffer_ = std::make_unique<u32[]>(SKIP_LIST_BUFFER_SIZE);
            block_max_tf_percentage_buffer_ = std::make_unique<u16[...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `u32`

```
        if (has_tf_list_) {
            ttf_buffer_ = std::make_unique<u32[]>(SKIP_LIST_BUFFER_SIZE);
        }
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `unique_ptr`

```
    u32 offset_buffer_[SKIP_LIST_BUFFER_SIZE] = {};
    std::unique_ptr<u32[]> ttf_buffer_;
    std::unique_ptr<u32[]> block_max_tf_buffer_;
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `virtual`

```

    virtual ~SkipListReader() = default;

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `void`

```

    void Load(const ByteSliceList *byte_slice_list, u32 start, u32 end);

```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](skiplist_reader_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
