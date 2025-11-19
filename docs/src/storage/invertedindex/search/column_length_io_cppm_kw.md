# Keywords Index: column_length_io.cppm

**Source:** `src/storage/invertedindex/search/column_length_io.cppm`
**Total Keywords:** 118

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `ascending`

```
    const std::string &index_dir_;
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascending order
    std::shared_ptr<Me...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `assert`

```

#include <cassert>

```

[↑ Back to docs](column_length_io_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `BufferHandle`

```
    u32 current_chunk_row_count_{0};
    BufferHandle current_chunk_buffer_handle_{};
};
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `base_rowid`

```
    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_r...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `buffer_handle`

```
import :buffer_obj;
import :buffer_handle;
import :column_index_reader;
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `buffer_obj`

```
import :memory_indexer;
import :buffer_obj;
import :buffer_handle;
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `ColumnIndexReader`

```
public:
    explicit FullTextColumnLengthReader(ColumnIndexReader *reader);

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `ColumnReaderChunkInfo`

```
class FileSystem;
struct ColumnReaderChunkInfo;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `cassert`

```

#include <cassert>

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `chunk_doc_cnt_`

```
    std::shared_ptr<MemoryIndexer> memory_indexer_{};
    size_t chunk_doc_cnt_{};
    size_t chunk_term_cnt_{};
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `chunk_index_meta_infos_`

```
    const std::string &index_dir_;
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascending order
    std::shared_ptr<Me...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `chunk_term_cnt_`

```
    size_t chunk_doc_cnt_{};
    size_t chunk_term_cnt_{};

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `class`

```
namespace infinity {
class FileSystem;
struct ColumnReaderChunkInfo;
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `column_index_reader`

```
import :buffer_handle;
import :column_index_reader;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `column_length_io`

```

export module infinity_core:column_length_io;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `column_lengths_`

```
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_row_count_) [[likely]] {
            assert(colu...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `const`

```

    std::pair<u64, u64> GetDocTermCount() const;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `current_chunk_base_rowid_`

```
    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_r...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `current_chunk_buffer_handle_`

```
    u32 current_chunk_row_count_{0};
    BufferHandle current_chunk_buffer_handle_{};
};
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `current_chunk_row_count_`

```
    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_r...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## D

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `doc_count`

```
            RowID base_rowid = memory_indexer_->GetBeginRowID();
            u32 doc_count = memory_indexer_->GetDocCount();
            if (row_id >=...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `explicit`

```
public:
    explicit FullTextColumnLengthReader(ColumnIndexReader *reader);

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `export`

```

export module infinity_core:column_length_io;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## F

### `FileSystem`

```
namespace infinity {
class FileSystem;
struct ColumnReaderChunkInfo;
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `FullTextColumnLengthReader`

```

export class FullTextColumnLengthReader {
public:
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## G

### `GetBeginRowID`

```
        if (memory_indexer_.get() != nullptr) {
            RowID base_rowid = memory_indexer_->GetBeginRowID();
            u32 doc_count = memory_in...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `GetColumnLength`

```

    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `GetDocCount`

```
            RowID base_rowid = memory_indexer_->GetBeginRowID();
            u32 doc_count = memory_indexer_->GetDocCount();
            if (row_id >=...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `GetDocTermCount`

```

    std::pair<u64, u64> GetDocTermCount() const;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `get`

```
        }
        if (memory_indexer_.get() != nullptr) {
            RowID base_rowid = memory_indexer_->GetBeginRowID();
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `import`

```

import :index_defines;
import :memory_indexer;
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `include`

```

#include <cassert>

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `index_defines`

```

import :index_defines;
import :memory_indexer;
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `index_dir_`

```
    u32 SeekFile(RowID row_id);
    const std::string &index_dir_;
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascend...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `infinity`

```

export module infinity_core:column_length_io;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:column_length_io;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `inline`

```

    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](column_length_io_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `likely`

```
    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_r...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_length_io_cppm_docs.md)


## M

### `MemoryIndexer`

```
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascending order
    std::shared_ptr<MemoryIndexer> memory_indexer_{};
   ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `memory_indexer`

```
import :index_defines;
import :memory_indexer;
import :buffer_obj;
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `memory_indexer_`

```
        }
        if (memory_indexer_.get() != nullptr) {
            RowID base_rowid = memory_indexer_->GetBeginRowID();
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `module`

```

module;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `must`

```
    const std::string &index_dir_;
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascending order
    std::shared_ptr<Me...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## N

### `namespace`

```

namespace infinity {
class FileSystem;
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `nullptr`

```
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_row_count_) [[likely]] {
            assert(colu...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## O

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `order`

```
    const std::string &index_dir_;
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascending order
    std::shared_ptr<Me...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## P

### `pair`

```

    std::pair<u64, u64> GetDocTermCount() const;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `private`

```

private:
    u32 SeekFile(RowID row_id);
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `public`

```
export class FullTextColumnLengthReader {
public:
    explicit FullTextColumnLengthReader(ColumnIndexReader *reader);
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## R

### `RowID`

```

    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `reader`

```
import :buffer_handle;
import :column_index_reader;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `return`

```
            assert(column_lengths_ != nullptr);
            return column_lengths_[row_id - current_chunk_base_rowid_];
        }
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `row_id`

```

    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `SeekFile`

```
        }
        return SeekFile(row_id);
    }
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `shared_ptr`

```
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascending order
    std::shared_ptr<MemoryIndexer> memory_indexer_{};
   ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `size_t`

```
    std::shared_ptr<MemoryIndexer> memory_indexer_{};
    size_t chunk_doc_cnt_{};
    size_t chunk_term_cnt_{};
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `std`

```

    std::pair<u64, u64> GetDocTermCount() const;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `string`

```
    u32 SeekFile(RowID row_id);
    const std::string &index_dir_;
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascend...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `struct`

```
class FileSystem;
struct ColumnReaderChunkInfo;

```

[↑ Back to docs](column_length_io_cppm_docs.md)


## T

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `u32`

```

    inline u32 GetColumnLength(RowID row_id) {
        if (row_id >= current_chunk_base_rowid_ && row_id < current_chunk_base_rowid_ + current_chunk_...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `u64`

```

    std::pair<u64, u64> GetDocTermCount() const;

```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `vector`

```
    const std::string &index_dir_;
    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_{}; // must in ascending order
    std::shared_ptr<Me...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_length_io_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_length_io_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
