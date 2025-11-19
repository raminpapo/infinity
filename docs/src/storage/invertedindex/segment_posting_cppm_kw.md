# Keywords Index: segment_posting.cppm

**Source:** `src/storage/invertedindex/segment_posting.cppm`
**Total Keywords:** 133

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `ByteSliceList`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `base_row_id`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `base_row_id_`

```

    RowID GetBeginRowID() const { return base_row_id_; }
    void SetBaseRowId(RowID base_row_id) { base_row_id_ = base_row_id; }
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `bool`

```
    const std::shared_ptr<PostingWriter> &GetInMemPostingWriter() const { return posting_writer_; }
    bool IsInMemorySegment() const { return postin...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `byte_slice`

```

import :byte_slice;
import :posting_list_format;
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `class`

```

export class SegmentPosting {
public:
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `const`

```
              u64 pos_size,
              const std::shared_ptr<FileReader> &posting_reader);
    // for in memory segment posting
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## D

### `df_t`

```
    void GetInMemTermMeta(TermMeta &tm) {
        df_t df = posting_writer_->GetDF();
        tf_t ttf = posting_writer_->GetTotalTF();
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `disk`

```

    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `doc_count`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `doc_count_`

```

    u32 GetDocCount() const { return doc_count_; }
    void SetDocCount(const u32 doc_count) { doc_count_ = doc_count; }
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `doc_slice_list`

```
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
    void Init(std::shared_ptr<ByteSli...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `doc_slice_list_`

```

    const std::shared_ptr<ByteSliceList> &GetDocSliceListPtr() const { return doc_slice_list_; }

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `doc_start_`

```
    u64 pos_size_ = 0;
    u64 doc_start_ = 0;
};
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `export`

```

export module infinity_core:segment_posting;

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## F

### `FileReader`

```
              u64 pos_size,
              const std::shared_ptr<FileReader> &posting_reader);
    // for in memory segment posting
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `file_reader`

```
import :index_defines;
import :file_reader;

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## G

### `GetBeginRowID`

```

    RowID GetBeginRowID() const { return base_row_id_; }
    void SetBaseRowId(RowID base_row_id) { base_row_id_ = base_row_id; }
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetDF`

```
    void GetInMemTermMeta(TermMeta &tm) {
        df_t df = posting_writer_->GetDF();
        tf_t ttf = posting_writer_->GetTotalTF();
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetDocCount`

```

    u32 GetDocCount() const { return doc_count_; }
    void SetDocCount(const u32 doc_count) { doc_count_ = doc_count; }
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetDocSliceListPtr`

```

    const std::shared_ptr<ByteSliceList> &GetDocSliceListPtr() const { return doc_slice_list_; }

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetInMemPostingWriter`

```

    const std::shared_ptr<PostingWriter> &GetInMemPostingWriter() const { return posting_writer_; }
    bool IsInMemorySegment() const { return posti...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetInMemTermMeta`

```

    void GetInMemTermMeta(TermMeta &tm) {
        df_t df = posting_writer_->GetDF();
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetPosSliceListPtr`

```

    const std::shared_ptr<ByteSliceList> &GetPosSliceListPtr();

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetSliceListPtr`

```

    const std::shared_ptr<ByteSliceList> &GetSliceListPtr() const { return slice_list_; }

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetTermMeta`

```

    const TermMeta &GetTermMeta() const { return term_meta_; }

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `GetTotalTF`

```
        df_t df = posting_writer_->GetDF();
        tf_t ttf = posting_writer_->GetTotalTF();
        tm.SetDocFreq(df);
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `get`

```
    const std::shared_ptr<PostingWriter> &GetInMemPostingWriter() const { return posting_writer_; }
    bool IsInMemorySegment() const { return postin...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## I

### `INVALID_ROWID`

```
    std::shared_ptr<ByteSliceList> pos_slice_list_{nullptr};
    RowID base_row_id_ = INVALID_ROWID;
    u32 doc_count_ = 0;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `Init`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `IsInMemorySegment`

```
    const std::shared_ptr<PostingWriter> &GetInMemPostingWriter() const { return posting_writer_; }
    bool IsInMemorySegment() const { return postin...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `import`

```

import :byte_slice;
import :posting_list_format;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `index_defines`

```
import :term_meta;
import :index_defines;
import :file_reader;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `infinity`

```

export module infinity_core:segment_posting;

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:segment_posting;

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](segment_posting_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](segment_posting_cppm_docs.md)


## M

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `memory`

```
              const std::shared_ptr<FileReader> &posting_reader);
    // for in memory segment posting
    void Init(RowID base_row_id, const std::sha...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `module`

```

export module infinity_core:segment_posting;

```

[↑ Back to docs](segment_posting_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `nullptr`

```
private:
    std::shared_ptr<ByteSliceList> slice_list_{nullptr};
    std::shared_ptr<ByteSliceList> doc_slice_list_{nullptr};
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## P

### `PostingWriter`

```
    // for in memory segment posting
    void Init(RowID base_row_id, const std::shared_ptr<PostingWriter> &posting_writer);

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `path_`

```
    std::shared_ptr<FileReader> posting_reader_{nullptr};
    std::string *path_ = nullptr;
    u64 pos_begin_ = 0;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `pos_begin`

```
              TermMeta &term_meta,
              u64 pos_begin,
              u64 pos_size,
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `pos_begin_`

```
    std::string *path_ = nullptr;
    u64 pos_begin_ = 0;
    u64 pos_size_ = 0;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `pos_size`

```
              u64 pos_begin,
              u64 pos_size,
              const std::shared_ptr<FileReader> &posting_reader);
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `pos_size_`

```
    u64 pos_begin_ = 0;
    u64 pos_size_ = 0;
    u64 doc_start_ = 0;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `pos_slice_list`

```
    void Init(std::shared_ptr<ByteSliceList> doc_slice_list,
              std::shared_ptr<ByteSliceList> pos_slice_list,
              RowID base_row...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `pos_slice_list_`

```
    std::shared_ptr<ByteSliceList> doc_slice_list_{nullptr};
    std::shared_ptr<ByteSliceList> pos_slice_list_{nullptr};
    RowID base_row_id_ = INV...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `posting`

```

export module infinity_core:segment_posting;

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `posting_list_format`

```
import :byte_slice;
import :posting_list_format;
import :posting_writer;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `posting_reader`

```
              u64 pos_size,
              const std::shared_ptr<FileReader> &posting_reader);
    // for in memory segment posting
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `posting_reader_`

```
    std::shared_ptr<PostingWriter> posting_writer_{nullptr};
    std::shared_ptr<FileReader> posting_reader_{nullptr};
    std::string *path_ = nullpt...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `posting_writer`

```
import :posting_list_format;
import :posting_writer;
import :term_meta;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `posting_writer_`

```

    const std::shared_ptr<PostingWriter> &GetInMemPostingWriter() const { return posting_writer_; }
    bool IsInMemorySegment() const { return posti...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `private`

```

private:
    std::shared_ptr<ByteSliceList> slice_list_{nullptr};
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `public`

```
export class SegmentPosting {
public:
    SegmentPosting() {};
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## R

### `RowID`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `return`

```

    RowID GetBeginRowID() const { return base_row_id_; }
    void SetBaseRowId(RowID base_row_id) { base_row_id_ = base_row_id; }
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `SegmentPosting`

```

export class SegmentPosting {
public:
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `SetBaseRowId`

```
    RowID GetBeginRowID() const { return base_row_id_; }
    void SetBaseRowId(RowID base_row_id) { base_row_id_ = base_row_id; }

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `SetDocCount`

```
    u32 GetDocCount() const { return doc_count_; }
    void SetDocCount(const u32 doc_count) { doc_count_ = doc_count; }

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `SetDocFreq`

```
        tf_t ttf = posting_writer_->GetTotalTF();
        tm.SetDocFreq(df);
        tm.SetTotalTermFreq(ttf);
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `SetTotalTermFreq`

```
        tm.SetDocFreq(df);
        tm.SetTotalTermFreq(ttf);
    }
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `segment`

```

export module infinity_core:segment_posting;

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `segment_posting`

```

export module infinity_core:segment_posting;

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `shared_ptr`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `slice_list`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `slice_list_`

```

    const std::shared_ptr<ByteSliceList> &GetSliceListPtr() const { return slice_list_; }

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `std`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `string`

```
    std::shared_ptr<FileReader> posting_reader_{nullptr};
    std::string *path_ = nullptr;
    u64 pos_begin_ = 0;
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## T

### `TermMeta`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `term_meta`

```
import :posting_writer;
import :term_meta;
import :index_defines;
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `term_meta_`

```

    const TermMeta &GetTermMeta() const { return term_meta_; }

```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `tf_t`

```
        df_t df = posting_writer_->GetDF();
        tf_t ttf = posting_writer_->GetTotalTF();
        tm.SetDocFreq(df);
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `ttf`

```
        df_t df = posting_writer_->GetDF();
        tf_t ttf = posting_writer_->GetTotalTF();
        tm.SetDocFreq(df);
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `u32`

```

    u32 GetDocCount() const { return doc_count_; }
    void SetDocCount(const u32 doc_count) { doc_count_ = doc_count; }
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `u64`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `void`

```
    // for on disk segment posting
    void Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta);
  ...
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_posting_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
