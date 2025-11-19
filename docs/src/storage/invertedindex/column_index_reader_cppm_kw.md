# Keywords Index: column_index_reader.cppm

**Source:** `src/storage/invertedindex/column_index_reader.cppm`
**Total Keywords:** 204

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `all`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `analyzer`

```

    inline std::string GetAnalyzer() const { return analyzer_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `analyzer_`

```

    inline std::string GetAnalyzer() const { return analyzer_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `auto`

```
    ColumnIndexReader *GetColumnIndexReader(const std::string &column_name, const std::string &index_name = "") const {
        const auto &column_ind...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `BufferObj`

```
class TableIndexMeta;
class BufferObj;
struct SegmentIndexFtInfo;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `base_rowid_`

```
    BufferObj *index_buffer_ = nullptr;
    RowID base_rowid_{};
    size_t row_cnt_{};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `based`

```
export struct IndexReader {
    // Get a index reader on a column based on hints.
    // If no such column exists, return nullptr.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `begin`

```
        if (index_name.length() == 0) {
            auto it = indices_map.begin();
            return it->second.get();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `bool`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `but`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `ChunkID`

```
    SegmentID segment_id_ = 0;
    ChunkID chunk_id_ = 0;
};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `ColumnIndexReader`

```

export class ColumnIndexReader {
public:
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `ColumnReaderChunkInfo`

```

struct ColumnReaderChunkInfo {
    BufferObj *index_buffer_ = nullptr;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `cache_column_readers_`

```
    TxnTimeStamp cache_ts_ = UNCOMMIT_TS;
    std::map<std::string, std::map<std::string, std::shared_ptr<ColumnIndexReader>>> cache_column_readers_;
...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `cache_ts_`

```

    TxnTimeStamp cache_ts_ = UNCOMMIT_TS;
    std::map<std::string, std::map<std::string, std::shared_ptr<ColumnIndexReader>>> cache_column_readers_;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `call`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `chunk_id`

```
    SegmentID segment_id_ = 0;
    ChunkID chunk_id_ = 0;
};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `chunk_id_`

```
    SegmentID segment_id_ = 0;
    ChunkID chunk_id_ = 0;
};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `chunk_index_meta_infos_`

```

    std::vector<ColumnReaderChunkInfo> chunk_index_meta_infos_;
};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `class`

```
namespace infinity {
export class TermDocIterator;
class NewTxn;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `column`

```

export module infinity_core:column_index_reader;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `column_index_map`

```
    ColumnIndexReader *GetColumnIndexReader(const std::string &column_name, const std::string &index_name = "") const {
        const auto &column_ind...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `column_index_reader`

```

export module infinity_core:column_index_reader;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `column_index_readers_`

```
    ColumnIndexReader *GetColumnIndexReader(const std::string &column_name, const std::string &index_name = "") const {
        const auto &column_ind...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `column_name`

```

    inline std::string GetColumnName() const { return column_name_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `column_name_`

```

    inline std::string GetColumnName() const { return column_name_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `const`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## D

### `db_id_str`

```
public:
    TableIndexReaderCache(const std::string &db_id_str, const std::string &table_id_str, const std::string &table_name)
        : db_id_str_(d...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `db_id_str_`

```
    TableIndexReaderCache(const std::string &db_id_str, const std::string &table_id_str, const std::string &table_name)
        : db_id_str_(db_id_str...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `default_values`

```
import :status;
import :default_values;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `detail`

```

namespace detail {
template <class T>
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `else`

```
            return it->second.get();
        } else {
            auto it = indices_map.find(index_name);
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `emplace`

```
            }
            rst.emplace(column_name, index2Analyzer);
        }
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `empty`

```
        const auto &column_index_map = column_index_readers_.find(column_name);
        // if no fulltext index exists, or the map is empty.
        i...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `end`

```
        // if no fulltext index exists, or the map is empty.
        if (column_index_map == column_index_readers_.end() || column_index_map->second.e...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `exists`

```
    // Get a index reader on a column based on hints.
    // If no such column exists, return nullptr.
    // If column exists, but no index with a hi...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `export`

```

export module infinity_core:column_index_reader;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## F

### `fetch_position`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `files`

```
    std::string analyzer_;
    // for loading column length files
    std::string index_dir_;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `find`

```
    ColumnIndexReader *GetColumnIndexReader(const std::string &column_name, const std::string &index_name = "") const {
        const auto &column_ind...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `finished`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `first`

```
        for (const auto &column_index_map : column_index_readers_) {
            const std::string &column_name = column_index_map.first;
            ...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `flag`

```

    Status Open(optionflag_t flag, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `flag_`

```

    Status Open(optionflag_t flag, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `found`

```
    // If no such column exists, return nullptr.
    // If column exists, but no index with a hint name is found, return a random one.
    ColumnIndex...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `fulltext`

```
        const auto &column_index_map = column_index_readers_.find(column_name);
        // if no fulltext index exists, or the map is empty.
        i...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `function`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## G

### `Get`

```

    optionflag_t GetOptionFlag() const { return flag_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `GetAnalyzer`

```

    inline std::string GetAnalyzer() const { return analyzer_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `GetColumn2Analyzer`

```
    // column_name -> [index_name -> analyzer]
    std::map<std::string, std::map<std::string, std::string>> GetColumn2Analyzer() const {
        std:...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `GetColumnIndexReader`

```
    // If column exists, but no index with a hint name is found, return a random one.
    ColumnIndexReader *GetColumnIndexReader(const std::string &c...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `GetColumnName`

```

    inline std::string GetColumnName() const { return column_name_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `GetIndexName`

```

    inline std::string GetIndexName() const { return index_name_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `GetIndexReader`

```

    std::shared_ptr<IndexReader> GetIndexReader(NewTxn *txn);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `GetOptionFlag`

```

    optionflag_t GetOptionFlag() const { return flag_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `get`

```
            auto it = indices_map.begin();
            return it->second.get();
        } else {
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## H

### `Hash`

```
template <class T>
struct Hash {
    inline size_t operator()(const T &val) const { return val; }
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `have`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `hint`

```
export struct IndexReader {
    // Get a index reader on a column based on hints.
    // If no such column exists, return nullptr.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `hints`

```
export struct IndexReader {
    // Get a index reader on a column based on hints.
    // If no such column exists, return nullptr.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## I

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `IndexReader`

```

export class ColumnIndexReader {
public:
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `IndexSegmentReader`

```
    optionflag_t flag_;
    std::vector<std::shared_ptr<IndexSegmentReader>> segment_readers_;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `Invalidate`

```

    void InvalidateSegment(SegmentID segment_id);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `InvalidateChunk`

```

    void InvalidateChunk(SegmentID segment_id, ChunkID chunk_id);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `InvalidateSegment`

```

    void InvalidateSegment(SegmentID segment_id);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `import`

```

import :segment_posting;
import :index_segment_reader;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `index`

```

export module infinity_core:column_index_reader;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `index_buffer_`

```
struct ColumnReaderChunkInfo {
    BufferObj *index_buffer_ = nullptr;
    RowID base_rowid_{};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `index_defines`

```
import :posting_iterator;
import :index_defines;
import :logger;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `index_dir_`

```
    // for loading column length files
    std::string index_dir_;
    std::shared_ptr<MemoryIndexer> memory_indexer_{nullptr};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `index_name`

```

    inline std::string GetIndexName() const { return index_name_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `index_name_`

```

    inline std::string GetIndexName() const { return index_name_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `index_segment_reader`

```
import :segment_posting;
import :index_segment_reader;
import :posting_iterator;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `indices_map`

```

        auto &indices_map = column_index_map->second;
        if (indices_map.empty()) {
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `infinity`

```

export module infinity_core:column_index_reader;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:column_index_reader;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `inline`

```

    inline std::string GetColumnName() const { return column_name_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `Lookup`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `length`

```
    std::string analyzer_;
    // for loading column length files
    std::string index_dir_;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `loading`

```
    std::string analyzer_;
    // for loading column length files
    std::string index_dir_;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `logger`

```
import :index_defines;
import :logger;
import :status;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## M

### `MemoryIndexer`

```
class NewTxn;
class MemoryIndexer;
class TableIndexMeta;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `map`

```
    ColumnIndexReader *GetColumnIndexReader(const std::string &column_name, const std::string &index_name = "") const {
        const auto &column_ind...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `memory_indexer_`

```
    std::string index_dir_;
    std::shared_ptr<MemoryIndexer> memory_indexer_{nullptr};

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `module`

```

export module infinity_core:column_index_reader;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `mutex`

```
private:
    std::mutex mutex_;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `mutex_`

```
private:
    std::mutex mutex_;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## N

### `NewTxn`

```
export class TermDocIterator;
class NewTxn;
class MemoryIndexer;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `name`

```

namespace infinity {
export class TermDocIterator;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `namespace`

```

namespace infinity {
export class TermDocIterator;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `nullptr`

```
struct ColumnReaderChunkInfo {
    BufferObj *index_buffer_ = nullptr;
    RowID base_rowid_{};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## O

### `Open`

```

    Status Open(optionflag_t flag, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `once`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `one`

```
    // If no such column exists, return nullptr.
    // If column exists, but no index with a hint name is found, return a random one.
    ColumnIndex...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `only`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `operator`

```
struct Hash {
    inline size_t operator()(const T &val) const { return val; }
};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `optionflag_t`

```

    Status Open(optionflag_t flag, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## P

### `PostingIterator`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `posting_iterator`

```
import :index_segment_reader;
import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `private`

```

private:
    std::mutex mutex_;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `public`

```
export class ColumnIndexReader {
public:
    ~ColumnIndexReader();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## R

### `RowID`

```
    BufferObj *index_buffer_ = nullptr;
    RowID base_rowid_{};
    size_t row_cnt_{};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `random`

```
    // If no such column exists, return nullptr.
    // If column exists, but no index with a hint name is found, return a random one.
    ColumnIndex...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `reader`

```

export module infinity_core:column_index_reader;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `return`

```

    optionflag_t GetOptionFlag() const { return flag_; }

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `row_cnt_`

```
    RowID base_rowid_{};
    size_t row_cnt_{};
    size_t term_cnt_{};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `rst`

```
    std::map<std::string, std::map<std::string, std::string>> GetColumn2Analyzer() const {
        std::map<std::string, std::map<std::string, std::st...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `SegmentID`

```
    size_t term_cnt_{};
    SegmentID segment_id_ = 0;
    ChunkID chunk_id_ = 0;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `SegmentIndexFtInfo`

```
class BufferObj;
struct SegmentIndexFtInfo;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `Status`

```

    Status Open(optionflag_t flag, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `second`

```
        // if no fulltext index exists, or the map is empty.
        if (column_index_map == column_index_readers_.end() || column_index_map->second.e...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `segment_id`

```
    size_t term_cnt_{};
    SegmentID segment_id_ = 0;
    ChunkID chunk_id_ = 0;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `segment_id_`

```
    size_t term_cnt_{};
    SegmentID segment_id_ = 0;
    ChunkID chunk_id_ = 0;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `segment_posting`

```

import :segment_posting;
import :index_segment_reader;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `segment_readers_`

```
    optionflag_t flag_;
    std::vector<std::shared_ptr<IndexSegmentReader>> segment_readers_;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `shall`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `shared_ptr`

```
    optionflag_t flag_;
    std::vector<std::shared_ptr<IndexSegmentReader>> segment_readers_;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `size_t`

```
    RowID base_rowid_{};
    size_t row_cnt_{};
    size_t term_cnt_{};
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `status`

```
import :logger;
import :status;
import :default_values;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `std`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `string`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `struct`

```
class BufferObj;
struct SegmentIndexFtInfo;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `such`

```
    // Get a index reader on a column based on hints.
    // If no such column exists, return nullptr.
    // If column exists, but no index with a hi...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## T

### `T`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `TableIndexMeta`

```
class MemoryIndexer;
class TableIndexMeta;
class BufferObj;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `TableIndexReaderCache`

```

export class TableIndexReaderCache {
public:
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `TermDocIterator`

```
namespace infinity {
export class TermDocIterator;
class NewTxn;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `TxnTimeStamp`

```

    TxnTimeStamp cache_ts_ = UNCOMMIT_TS;
    std::map<std::string, std::map<std::string, std::shared_ptr<ColumnIndexReader>>> cache_column_readers_;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `table_id_str`

```
public:
    TableIndexReaderCache(const std::string &db_id_str, const std::string &table_id_str, const std::string &table_name)
        : db_id_str_(d...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `table_id_str_`

```
    TableIndexReaderCache(const std::string &db_id_str, const std::string &table_id_str, const std::string &table_name)
        : db_id_str_(db_id_str...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `table_index_meta`

```

    Status Open(optionflag_t flag, TableIndexMeta &table_index_meta);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `table_name`

```
public:
    TableIndexReaderCache(const std::string &db_id_str, const std::string &table_id_str, const std::string &table_name)
        : db_id_str_(d...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `table_name_`

```
    TableIndexReaderCache(const std::string &db_id_str, const std::string &table_id_str, const std::string &table_name)
        : db_id_str_(db_id_str...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `template`

```
namespace detail {
template <class T>
struct Hash {
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `term`

```
    size_t row_cnt_{};
    size_t term_cnt_{};
    SegmentID segment_id_ = 0;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `term_cnt_`

```
    size_t row_cnt_{};
    size_t term_cnt_{};
    SegmentID segment_id_ = 0;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `third_party`

```

import third_party;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `transactions`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `true`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `txn`

```

    std::shared_ptr<IndexReader> GetIndexReader(NewTxn *txn);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## U

### `UNCOMMIT_TS`

```

    TxnTimeStamp cache_ts_ = UNCOMMIT_TS;
    std::map<std::string, std::map<std::string, std::shared_ptr<ColumnIndexReader>>> cache_column_readers_;
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `User`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<PostingIterator> Lookup(const std::string &term, bool fetch_position = true);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `using`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `val`

```
import :status;
import :default_values;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `vector`

```
    optionflag_t flag_;
    std::vector<std::shared_ptr<IndexSegmentReader>> segment_readers_;

```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `void`

```

    void InvalidateSegment(SegmentID segment_id);

```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `when`

```

    // User shall call this function only once when all transactions using `GetIndexReader()` have finished.
    void Invalidate();
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_index_reader_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
