# Keywords Index: segment_posting_impl.cpp

**Source:** `src/storage/invertedindex/segment_posting_impl.cpp`
**Total Keywords:** 118

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `ByteSlice`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `ByteSliceList`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `base_row_id`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `base_row_id_`

```
    slice_list_ = std::move(slice_list);
    base_row_id_ = base_row_id;
    doc_count_ = doc_count;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `byte_slice`

```
import :segment_posting;
import :byte_slice;
import :posting_list_format;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `byte_slice_reader`

```
import :term_meta;
import :byte_slice_reader;
import :index_defines;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `CreateSlice`

```
    if (pos_slice_list_.get() == nullptr) {
        ByteSlice *pos_slice = ByteSlice::CreateSlice(pos_size_);

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `char`

```
        posting_reader_->Seek(doc_start_ + pos_begin_);
        posting_reader_->Read((char *)pos_slice->data_, pos_size_);

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `const`

```

void SegmentPosting::Init(RowID base_row_id, const std::shared_ptr<PostingWriter> &posting_writer) {
    base_row_id_ = base_row_id;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## D

### `data_`

```
        posting_reader_->Seek(doc_start_ + pos_begin_);
        posting_reader_->Read((char *)pos_slice->data_, pos_size_);

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `doc_count`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `doc_count_`

```
    base_row_id_ = base_row_id;
    doc_count_ = doc_count;
    term_meta_ = term_meta;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `doc_slice_list`

```

void SegmentPosting::Init(std::shared_ptr<ByteSliceList> doc_slice_list,
                          std::shared_ptr<ByteSliceList> pos_slice_list,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `doc_slice_list_`

```
                          const std::shared_ptr<FileReader> &posting_reader) {
    doc_slice_list_ = std::move(doc_slice_list);
    pos_slice_list_ = ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `doc_start_`

```
    term_meta_ = term_meta;
    doc_start_ = term_meta.doc_start_;
    posting_writer_ = nullptr;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## F

### `FileReader`

```
                          u64 pos_size,
                          const std::shared_ptr<FileReader> &posting_reader) {
    doc_slice_list_ = std::move...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `file_reader`

```
import :index_defines;
import :file_reader;

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## G

### `GetDF`

```
    base_row_id_ = base_row_id;
    doc_count_ = posting_writer->GetDF();
    posting_writer_ = posting_writer;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `GetInMemTermMeta`

```
    posting_writer_ = posting_writer;
    GetInMemTermMeta(term_meta_);
}
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `GetPosSliceListPtr`

```

const std::shared_ptr<ByteSliceList> &SegmentPosting::GetPosSliceListPtr() {
    if (pos_slice_list_.get() == nullptr) {
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `get`

```
const std::shared_ptr<ByteSliceList> &SegmentPosting::GetPosSliceListPtr() {
    if (pos_slice_list_.get() == nullptr) {
        ByteSlice *pos_slice ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `Init`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `import`

```

import :segment_posting;
import :byte_slice;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `index_defines`

```
import :byte_slice_reader;
import :index_defines;
import :file_reader;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:segment_posting.impl;

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:segment_posting.impl;

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## M

### `make_shared`

```
    pos_size_ = pos_size;
    posting_reader_ = std::make_shared<FileReader>(posting_reader->path_, 1024);
}
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `module`

```

module infinity_core:segment_posting.impl;

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `move`

```
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
    slice_list_ = std::m...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `nullptr`

```
    term_meta_ = term_meta;
    posting_writer_ = nullptr;
    posting_reader_ = nullptr;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## P

### `PostingWriter`

```

void SegmentPosting::Init(RowID base_row_id, const std::shared_ptr<PostingWriter> &posting_writer) {
    base_row_id_ = base_row_id;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `path_`

```
    pos_size_ = pos_size;
    posting_reader_ = std::make_shared<FileReader>(posting_reader->path_, 1024);
}
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `pos_begin`

```
                          TermMeta &term_meta,
                          u64 pos_begin,
                          u64 pos_size,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `pos_begin_`

```
    posting_writer_ = nullptr;
    pos_begin_ = pos_begin;
    pos_size_ = pos_size;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `pos_size`

```
                          u64 pos_begin,
                          u64 pos_size,
                          const std::shared_ptr<FileReader> &posting_...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `pos_size_`

```
    pos_begin_ = pos_begin;
    pos_size_ = pos_size;
    posting_reader_ = std::make_shared<FileReader>(posting_reader->path_, 1024);
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `pos_slice`

```
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> doc_slice_list,
                          std::shared_ptr<ByteSliceList> pos_slice_list,
    ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `pos_slice_list`

```
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> doc_slice_list,
                          std::shared_ptr<ByteSliceList> pos_slice_list,
    ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `pos_slice_list_`

```
    doc_slice_list_ = std::move(doc_slice_list);
    pos_slice_list_ = std::move(pos_slice_list);
    base_row_id_ = base_row_id;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `posting_list_format`

```
import :byte_slice;
import :posting_list_format;
import :posting_writer;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `posting_reader`

```
    posting_writer_ = nullptr;
    posting_reader_ = nullptr;
}
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `posting_reader_`

```
    posting_writer_ = nullptr;
    posting_reader_ = nullptr;
}
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `posting_writer`

```
import :posting_list_format;
import :posting_writer;
import :term_meta;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `posting_writer_`

```
    term_meta_ = term_meta;
    posting_writer_ = nullptr;
    posting_reader_ = nullptr;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## R

### `Read`

```
                          u64 pos_size,
                          const std::shared_ptr<FileReader> &posting_reader) {
    doc_slice_list_ = std::move...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `RowID`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `return`

```
    }
    return pos_slice_list_;
}
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `Seek`

```

        posting_reader_->Seek(doc_start_ + pos_begin_);
        posting_reader_->Read((char *)pos_slice->data_, pos_size_);
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `SegmentPosting`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `segment_posting`

```

module infinity_core:segment_posting.impl;

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `shared_ptr`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `slice_list`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `slice_list_`

```
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
    slice_list_ = std::m...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `std`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## T

### `TermMeta`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `term_meta`

```
import :posting_writer;
import :term_meta;
import :byte_slice_reader;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `term_meta_`

```
    doc_count_ = doc_count;
    term_meta_ = term_meta;
    posting_writer_ = nullptr;
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `u64`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `void`

```
namespace infinity {
void SegmentPosting::Init(std::shared_ptr<ByteSliceList> slice_list, RowID base_row_id, u64 doc_count, TermMeta &term_meta) {
   ...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](segment_posting_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
