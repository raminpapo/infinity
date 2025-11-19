# Keywords Index: column_length_io_impl.cpp

**Source:** `src/storage/invertedindex/search/column_length_io_impl.cpp`
**Total Keywords:** 119

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `auto`

```
    chunk_index_meta_infos_ = reader->chunk_index_meta_infos_;
    for (const auto &chunk_meta_info : chunk_index_meta_infos_) {
        chunk_doc_cnt...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `BufferHandle`

```
    // determine the chunk index which contains row_id
    current_chunk_buffer_handle_.~BufferHandle();
    size_t left = 0;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `base_rowid_`

```
        size_t mid = left + (right - left) / 2;
        if (chunk_index_meta_infos_[mid].base_rowid_ > row_id) {
            right = mid;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `break`

```
            current_chunk = mid;
            break;
        }
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `buffer_obj`

```
import :memory_indexer;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `ColumnIndexReader`

```

FullTextColumnLengthReader::FullTextColumnLengthReader(ColumnIndexReader *reader)
    : index_dir_(reader->index_dir_), memory_indexer_(reader->memor...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `chunk`

```
    : index_dir_(reader->index_dir_), memory_indexer_(reader->memory_indexer_) {
    chunk_index_meta_infos_ = reader->chunk_index_meta_infos_;
    fo...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `chunk_doc_cnt_`

```
    for (const auto &chunk_meta_info : chunk_index_meta_infos_) {
        chunk_doc_cnt_ += chunk_meta_info.row_cnt_;
        chunk_term_cnt_ += chunk...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `chunk_index_meta_infos_`

```
    : index_dir_(reader->index_dir_), memory_indexer_(reader->memory_indexer_) {
    chunk_index_meta_infos_ = reader->chunk_index_meta_infos_;
    fo...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `chunk_meta_info`

```
    chunk_index_meta_infos_ = reader->chunk_index_meta_infos_;
    for (const auto &chunk_meta_info : chunk_index_meta_infos_) {
        chunk_doc_cnt...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `chunk_term_cnt_`

```
        chunk_doc_cnt_ += chunk_meta_info.row_cnt_;
        chunk_term_cnt_ += chunk_meta_info.term_cnt_;
    }
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `column`

```

module infinity_core:column_length_io.impl;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `column_index_reader`

```
import :column_length_io;
import :column_index_reader;
import :memory_indexer;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `column_length_io`

```

module infinity_core:column_length_io.impl;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `column_lengths_`

```
    current_chunk_buffer_handle_ = chunk_index_meta_infos_[current_chunk].index_buffer_->Load();
    column_lengths_ = (const u32 *)current_chunk_buff...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `const`

```
    chunk_index_meta_infos_ = reader->chunk_index_meta_infos_;
    for (const auto &chunk_meta_info : chunk_index_meta_infos_) {
        chunk_doc_cnt...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `contains`

```
u32 FullTextColumnLengthReader::SeekFile(RowID row_id) {
    // determine the chunk index which contains row_id
    current_chunk_buffer_handle_.~Buff...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `current_chunk`

```
    // determine the chunk index which contains row_id
    current_chunk_buffer_handle_.~BufferHandle();
    size_t left = 0;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `current_chunk_base_rowid_`

```
    column_lengths_ = (const u32 *)current_chunk_buffer_handle_.GetData();
    current_chunk_base_rowid_ = chunk_index_meta_infos_[current_chunk].base...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `current_chunk_buffer_handle_`

```
    // determine the chunk index which contains row_id
    current_chunk_buffer_handle_.~BufferHandle();
    size_t left = 0;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `current_chunk_row_count_`

```
    current_chunk_base_rowid_ = chunk_index_meta_infos_[current_chunk].base_rowid_;
    current_chunk_row_count_ = chunk_index_meta_infos_[current_chu...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## D

### `default`

```

FullTextColumnLengthReader::~FullTextColumnLengthReader() = default;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `determine`

```
u32 FullTextColumnLengthReader::SeekFile(RowID row_id) {
    // determine the chunk index which contains row_id
    current_chunk_buffer_handle_.~Buff...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `doc_cnt_len`

```
    if (memory_indexer_ != nullptr) {
        std::pair<size_t, size_t> doc_cnt_len = memory_indexer_->GetDocTermCount();
        doc_cnt_len.first +=...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `else`

```
            right = mid;
        } else if (chunk_index_meta_infos_[mid].base_rowid_ + chunk_index_meta_infos_[mid].row_cnt_ <= row_id) {
            ...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## F

### `FullTextColumnLengthReader`

```

FullTextColumnLengthReader::FullTextColumnLengthReader(ColumnIndexReader *reader)
    : index_dir_(reader->index_dir_), memory_indexer_(reader->memor...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `first`

```
        std::pair<size_t, size_t> doc_cnt_len = memory_indexer_->GetDocTermCount();
        doc_cnt_len.first += chunk_doc_cnt_;
        doc_cnt_len.s...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## G

### `GetData`

```
    current_chunk_buffer_handle_ = chunk_index_meta_infos_[current_chunk].index_buffer_->Load();
    column_lengths_ = (const u32 *)current_chunk_buff...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `GetDocTermCount`

```

std::pair<size_t, size_t> FullTextColumnLengthReader::GetDocTermCount() const {
    if (memory_indexer_ != nullptr) {
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `import`

```

import :column_length_io;
import :column_index_reader;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `index`

```
import :column_length_io;
import :column_index_reader;
import :memory_indexer;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `index_buffer_`

```
    // Load the column-length file of the chunk index
    current_chunk_buffer_handle_ = chunk_index_meta_infos_[current_chunk].index_buffer_->Load();...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `index_dir_`

```
FullTextColumnLengthReader::FullTextColumnLengthReader(ColumnIndexReader *reader)
    : index_dir_(reader->index_dir_), memory_indexer_(reader->memory...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_length_io.impl;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_length_io.impl;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `Load`

```

    // Load the column-length file of the chunk index
    current_chunk_buffer_handle_ = chunk_index_meta_infos_[current_chunk].index_buffer_->Load()...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `left`

```
    current_chunk_buffer_handle_.~BufferHandle();
    size_t left = 0;
    size_t right = chunk_index_meta_infos_.size();
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `length`

```

module infinity_core:column_length_io.impl;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## M

### `max`

```
    size_t right = chunk_index_meta_infos_.size();
    size_t current_chunk = std::numeric_limits<size_t>::max();
    while (left < right) {
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `memory_indexer`

```
import :column_index_reader;
import :memory_indexer;
import :buffer_obj;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `memory_indexer_`

```
FullTextColumnLengthReader::FullTextColumnLengthReader(ColumnIndexReader *reader)
    : index_dir_(reader->index_dir_), memory_indexer_(reader->memory...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `mid`

```
    while (left < right) {
        size_t mid = left + (right - left) / 2;
        if (chunk_index_meta_infos_[mid].base_rowid_ > row_id) {
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `module`

```

module infinity_core:column_length_io.impl;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## N

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `nullptr`

```
std::pair<size_t, size_t> FullTextColumnLengthReader::GetDocTermCount() const {
    if (memory_indexer_ != nullptr) {
        std::pair<size_t, size_t...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `numeric_limits`

```
    size_t right = chunk_index_meta_infos_.size();
    size_t current_chunk = std::numeric_limits<size_t>::max();
    while (left < right) {
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## P

### `pair`

```

std::pair<size_t, size_t> FullTextColumnLengthReader::GetDocTermCount() const {
    if (memory_indexer_ != nullptr) {
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## R

### `RowID`

```

u32 FullTextColumnLengthReader::SeekFile(RowID row_id) {
    // determine the chunk index which contains row_id
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `reader`

```
import :column_length_io;
import :column_index_reader;
import :memory_indexer;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `return`

```
    if (current_chunk == std::numeric_limits<size_t>::max()) {
        return 0;
    }
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `right`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `row_cnt_`

```
    for (const auto &chunk_meta_info : chunk_index_meta_infos_) {
        chunk_doc_cnt_ += chunk_meta_info.row_cnt_;
        chunk_term_cnt_ += chunk...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `row_id`

```

import row_id;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `SeekFile`

```

u32 FullTextColumnLengthReader::SeekFile(RowID row_id) {
    // determine the chunk index which contains row_id
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `second`

```
        doc_cnt_len.first += chunk_doc_cnt_;
        doc_cnt_len.second += chunk_term_cnt_;
        return doc_cnt_len;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `size`

```
    current_chunk_buffer_handle_.~BufferHandle();
    size_t left = 0;
    size_t right = chunk_index_meta_infos_.size();
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `size_t`

```
    current_chunk_buffer_handle_.~BufferHandle();
    size_t left = 0;
    size_t right = chunk_index_meta_infos_.size();
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `std`

```

import std;

```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## T

### `term_cnt_`

```
        chunk_doc_cnt_ += chunk_meta_info.row_cnt_;
        chunk_term_cnt_ += chunk_meta_info.term_cnt_;
    }
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `u32`

```

u32 FullTextColumnLengthReader::SeekFile(RowID row_id) {
    // determine the chunk index which contains row_id
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `which`

```
u32 FullTextColumnLengthReader::SeekFile(RowID row_id) {
    // determine the chunk index which contains row_id
    current_chunk_buffer_handle_.~Buff...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `while`

```
    size_t current_chunk = std::numeric_limits<size_t>::max();
    while (left < right) {
        size_t mid = left + (right - left) / 2;
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
