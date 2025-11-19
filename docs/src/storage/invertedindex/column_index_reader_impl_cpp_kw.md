# Keywords Index: column_index_reader_impl.cpp

**Source:** `src/storage/invertedindex/column_index_reader_impl.cpp`
**Total Keywords:** 265

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `act_begin_row_id`

```
            if (memory_indexer && memory_indexer->GetDocCount() != 0) {
                RowID act_begin_row_id = memory_indexer->GetBeginRowID();
    ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `analyzer_`

```
        column_index_reader->index_name_ = index_name_str;
        column_index_reader->analyzer_ = index_full_text->analyzer_;
        column_index_m...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `are`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ascending`

```
    }
    // need to ensure that segment_id is in ascending order
    for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `assert`

```

        // assert(table_index_entry->GetFulltextSegmentUpdateTs() <= last_known_update_ts_);
        const IndexFullText *index_full_text = reinterpr...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `auto`

```
        SegmentPosting seg_posting;
        auto ret = segment_readers_[i]->GetSegmentPosting(term, seg_posting, fetch_position);
        if (ret) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `BeginTS`

```
std::shared_ptr<IndexReader> TableIndexReaderCache::GetIndexReader(NewTxn *txn) {
    TxnTimeStamp begin_ts = txn->BeginTS();
    std::shared_ptr<Inde...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `BufferObj`

```

            BufferObj *index_buffer = nullptr;
            status = chunk_index_meta.GetIndexBuffer(index_buffer);
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `base_name_`

```
                                                                                                              *index_dir,
                            ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `base_row_id_`

```
                                                                                                              chunk_info_ptr->base_name_,
            ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `begin`

```

        RowID exp_begin_row_id = INVALID_ROWID;
        for (ChunkID chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `begin_ts`

```
std::shared_ptr<IndexReader> TableIndexReaderCache::GetIndexReader(NewTxn *txn) {
    TxnTimeStamp begin_ts = txn->BeginTS();
    std::shared_ptr<Inde...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `bool`

```

std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPos...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `buffer_handle`

```
import :new_catalog;
import :buffer_handle;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `build`

```
    if (begin_ts >= cache_ts_) [[likely]] {
        // no need to build, use cache
        LOG_INFO(fmt::format("DEBUG: Using cached index readers for...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ChunkID`

```
        std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegmentIndexDir();
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
     ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ChunkIndexMeta`

```
        for (ChunkID chunk_id : *chunk_ids_ptr) {
            ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
            ChunkIndexMet...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ChunkIndexMetaInfo`

```
            ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ColumnIndexReader`

```

ColumnIndexReader::~ColumnIndexReader() = default;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ColumnReaderChunkInfo`

```
            exp_begin_row_id = chunk_info_ptr->base_row_id_ + chunk_info_ptr->row_cnt_;
            chunk_index_meta_infos_.emplace_back(ColumnReaderC...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `cache`

```
    std::scoped_lock lock(mutex_);
    if (begin_ts >= cache_ts_) [[likely]] {
        // no need to build, use cache
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `cache_column_readers_`

```
        LOG_INFO(fmt::format("DEBUG: Using cached index readers for table_id: '{}'", table_id_str_));
        index_reader->column_index_readers_ = ca...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `cache_ts_`

```
    std::scoped_lock lock(mutex_);
    if (begin_ts >= cache_ts_) [[likely]] {
        // no need to build, use cache
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `cached`

```
        // no need to build, use cache
        LOG_INFO(fmt::format("DEBUG: Using cached index readers for table_id: '{}'", table_id_str_));
        i...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `chunk_id`

```
        std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegmentIndexDir();
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
     ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `chunk_id_`

```
    for (auto iter = chunk_index_meta_infos_.begin(); iter != chunk_index_meta_infos_.end();) {
        if ((*iter).segment_id_ == segment_id && (*ite...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `chunk_ids_ptr`

```
        std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegmentIndexDir();
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
     ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `chunk_index_meta`

```
import :segment_index_meta;
import :chunk_index_meta;
import :new_txn;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `chunk_index_meta_infos_`

```
            exp_begin_row_id = chunk_info_ptr->base_row_id_ + chunk_info_ptr->row_cnt_;
            chunk_index_meta_infos_.emplace_back(ColumnReaderC...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `chunk_info_ptr`

```
            ChunkIndexMeta chunk_index_meta(chunk_id, segment_index_meta);
            ChunkIndexMetaInfo *chunk_info_ptr = nullptr;
            {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `clear`

```
    cache_ts_ = UNCOMMIT_TS;
    cache_column_readers_.clear();
}
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `column`

```

module infinity_core:column_index_reader.impl;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `column_index_map`

```
        }
        auto &column_index_map = index_reader->column_index_readers_[column_name];

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `column_index_reader`

```

module infinity_core:column_index_reader.impl;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `column_index_readers_`

```
        LOG_INFO(fmt::format("DEBUG: Using cached index readers for table_id: '{}'", table_id_str_));
        index_reader->column_index_readers_ = ca...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `column_name`

```

        std::string column_name = index_base->column_name();
        if (index_reader->column_index_readers_.find(column_name) == index_reader->colum...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `column_name_`

```
        column_index_reader->Open(flag, table_index_meta);
        column_index_reader->column_name_ = column_name;
        column_index_reader->index...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `const`

```

std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPos...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `continue`

```
            // non-fulltext index
            continue;
        }
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `create_index_info`

```

import create_index_info;
import internal_types;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## D

### `DEBUG`

```
        // no need to build, use cache
        LOG_INFO(fmt::format("DEBUG: Using cached index readers for table_id: '{}'", table_id_str_));
        i...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `DiskIndexSegmentReader`

```
            }
            std::shared_ptr<DiskIndexSegmentReader> segment_reader = std::make_shared<DiskIndexSegmentReader>(segment_id,
              ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `db_id_str_`

```

    TableMeta table_meta(db_id_str_, table_id_str_, table_name_, txn);
    std::vector<std::string> *index_id_strs = nullptr;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `default`

```
import :term_doc_iterator;
import :default_values;
import :logger;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `default_values`

```
import :term_doc_iterator;
import :default_values;
import :logger;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `definition`

```
        if (!index_status.ok()) {
            UnrecoverableError("Fail to get index definition");
        }
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `dict_reader`

```
import :memory_indexer;
import :dict_reader;
import :posting_list_format;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `disk_index_segment_reader`

```
import :index_defines;
import :disk_index_segment_reader;
import :inmem_index_segment_reader;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## E

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `else`

```
            iter = segment_readers_.erase(iter);
        } else {
            ++iter;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `emplace_back`

```
            exp_begin_row_id = chunk_info_ptr->base_row_id_ + chunk_info_ptr->row_cnt_;
            chunk_index_meta_infos_.emplace_back(ColumnReaderC...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `empty`

```
    }
    if (segment_ids_ptr->empty()) {
        KVInstance &kv_instance = table_index_meta.kv_instance();
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `end`

```
    }
    // need to ensure that segment_id is in ascending order
    for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ensure`

```
    }
    // need to ensure that segment_id is in ascending order
    for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `erase`

```
        if ((*iter)->segment_id() == segment_id) {
            iter = segment_readers_.erase(iter);
        } else {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `exp_begin_row_id`

```

        RowID exp_begin_row_id = INVALID_ROWID;
        for (ChunkID chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## F

### `Fail`

```
        if (!index_status.ok()) {
            UnrecoverableError("Fail to get index definition");
        }
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `failed`

```
        if (!status.ok()) {
            UnrecoverableError("GetIndexIDs failed");
        }
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `fetch_position`

```

std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPos...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `find`

```
        std::string column_name = index_base->column_name();
        if (index_reader->column_index_readers_.find(column_name) == index_reader->column...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `flag`

```

Status ColumnIndexReader::Open(optionflag_t flag, TableIndexMeta &table_index_meta) {
    flag_ = flag;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `flag_`

```

Status ColumnIndexReader::Open(optionflag_t flag, TableIndexMeta &table_index_meta) {
    flag_ = flag;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `fmt`

```
        KVInstance &kv_instance = table_index_meta.kv_instance();
        LOG_INFO(fmt::format("All kv_instance key and value: {}", kv_instance.ToStri...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `format`

```
import :dict_reader;
import :posting_list_format;
import :infinity_exception;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `fulltext`

```
        if (index_base->index_type_ != IndexType::kFullText) {
            // non-fulltext index
            continue;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## G

### `GetBeginRowID`

```
            if (memory_indexer && memory_indexer->GetDocCount() != 0) {
                RowID act_begin_row_id = memory_indexer->GetBeginRowID();
    ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetChunkIDs1`

```
        std::vector<ChunkID> *chunk_ids_ptr = nullptr;
        std::tie(chunk_ids_ptr, status) = segment_index_meta.GetChunkIDs1();
        if (!statu...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetChunkInfo`

```
            {
                status = chunk_index_meta.GetChunkInfo(chunk_info_ptr);
                if (!status.ok()) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetDocCount`

```
            std::shared_ptr<MemoryIndexer> memory_indexer = mem_index == nullptr ? nullptr : mem_index->GetFulltextIndex();
            if (memory_ind...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetFulltextIndex`

```
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<MemoryIndexer> memory_indexer = mem_in...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetFulltextSegmentUpdateTs`

```

        // assert(table_index_entry->GetFulltextSegmentUpdateTs() <= last_known_update_ts_);
        const IndexFullText *index_full_text = reinterpr...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetIndexBase`

```
        TableIndexMeta table_index_meta(index_id_str, index_name_str, table_meta);
        auto [index_base, index_status] = table_index_meta.GetIndex...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetIndexBuffer`

```
            BufferObj *index_buffer = nullptr;
            status = chunk_index_meta.GetIndexBuffer(index_buffer);
            if (!status.ok()) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetIndexIDs`

```
    {
        Status status = table_meta.GetIndexIDs(index_id_strs, &index_name_strs);
        if (!status.ok()) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetIndexReader`

```

std::shared_ptr<IndexReader> TableIndexReaderCache::GetIndexReader(NewTxn *txn) {
    TxnTimeStamp begin_ts = txn->BeginTS();
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetMemIndex`

```
        {
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<MemoryIndexer> memory_indexe...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetSegmentIndexDir`

```
        SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
        std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegm...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetSegmentIndexIDs1`

```
    {
        std::tie(segment_ids_ptr, status) = table_index_meta.GetSegmentIndexIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `GetSegmentPosting`

```
        SegmentPosting seg_posting;
        auto ret = segment_readers_[i]->GetSegmentPosting(term, seg_posting, fetch_position);
        if (ret) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `get`

```
                }
                std::shared_ptr<InMemIndexSegmentReader> segment_reader = std::make_shared<InMemIndexSegmentReader>(segment_id, memo...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## I

### `INVALID_ROWID`

```

        RowID exp_begin_row_id = INVALID_ROWID;
        for (ChunkID chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `InMemIndexSegmentReader`

```
                }
                std::shared_ptr<InMemIndexSegmentReader> segment_reader = std::make_shared<InMemIndexSegmentReader>(segment_id, memo...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `IndexFullText`

```
        // assert(table_index_entry->GetFulltextSegmentUpdateTs() <= last_known_update_ts_);
        const IndexFullText *index_full_text = reinterpre...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `IndexReader`

```

ColumnIndexReader::~ColumnIndexReader() = default;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `IndexType`

```
        }
        if (index_base->index_type_ != IndexType::kFullText) {
            // non-fulltext index
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Init`

```
    u32 state_pool_size = 0; // TODO
    iter->Init(std::move(seg_postings), state_pool_size);
    return iter;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Invalidate`

```

void ColumnIndexReader::InvalidateSegment(SegmentID segment_id) {
    for (auto iter = segment_readers_.begin(); iter != segment_readers_.end();) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `InvalidateChunk`

```

void ColumnIndexReader::InvalidateChunk(SegmentID segment_id, ChunkID chunk_id) {
    for (auto iter = segment_readers_.begin(); iter != segment_read...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `InvalidateSegment`

```

void ColumnIndexReader::InvalidateSegment(SegmentID segment_id) {
    for (auto iter = segment_readers_.begin(); iter != segment_readers_.end();) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `idx`

```
    size_t index_count = index_id_strs->size();
    for (size_t idx = 0; idx < index_count; ++idx) {
        const std::string &index_id_str = index_i...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `impl`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `import`

```

import :column_index_reader;
import :segment_posting;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index`

```

module infinity_core:column_index_reader.impl;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_base`

```
import :infinity_exception;
import :index_base;
import :index_full_text;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_buffer`

```

            BufferObj *index_buffer = nullptr;
            status = chunk_index_meta.GetIndexBuffer(index_buffer);
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_count`

```
    }
    size_t index_count = index_id_strs->size();
    for (size_t idx = 0; idx < index_count; ++idx) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_defines`

```
import :posting_iterator;
import :index_defines;
import :disk_index_segment_reader;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_dir`

```
        SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
        std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegm...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_full_text`

```
import :index_base;
import :index_full_text;
import :term_doc_iterator;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_id_str`

```
    TableMeta table_meta(db_id_str_, table_id_str_, table_name_, txn);
    std::vector<std::string> *index_id_strs = nullptr;
    std::vector<std::str...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_id_strs`

```
    TableMeta table_meta(db_id_str_, table_id_str_, table_name_, txn);
    std::vector<std::string> *index_id_strs = nullptr;
    std::vector<std::str...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_name_`

```
    std::vector<std::string> *index_id_strs = nullptr;
    std::vector<std::string> *index_name_strs = nullptr;
    {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_name_str`

```
    std::vector<std::string> *index_id_strs = nullptr;
    std::vector<std::string> *index_name_strs = nullptr;
    {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_name_strs`

```
    std::vector<std::string> *index_id_strs = nullptr;
    std::vector<std::string> *index_name_strs = nullptr;
    {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_reader`

```

module infinity_core:column_index_reader.impl;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_segment_reader`

```
import :segment_posting;
import :index_segment_reader;
import :posting_iterator;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_status`

```
        TableIndexMeta table_index_meta(index_id_str, index_name_str, table_meta);
        auto [index_base, index_status] = table_index_meta.GetIndex...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `index_type_`

```
        }
        if (index_base->index_type_ != IndexType::kFullText) {
            // non-fulltext index
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `infinity`

```

module infinity_core:column_index_reader.impl;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `infinity_core`

```

module infinity_core:column_index_reader.impl;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `infinity_exception`

```
import :posting_list_format;
import :infinity_exception;
import :index_base;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `inmem_index_segment_reader`

```
import :disk_index_segment_reader;
import :inmem_index_segment_reader;
import :memory_indexer;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `internal_types`

```
import create_index_info;
import internal_types;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `iter`

```
import :index_segment_reader;
import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `KVInstance`

```
    if (segment_ids_ptr->empty()) {
        KVInstance &kv_instance = table_index_meta.kv_instance();
        LOG_INFO(fmt::format("All kv_instance ke...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `key`

```
        KVInstance &kv_instance = table_index_meta.kv_instance();
        LOG_INFO(fmt::format("All kv_instance key and value: {}", kv_instance.ToStri...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `kv_instance`

```
    if (segment_ids_ptr->empty()) {
        KVInstance &kv_instance = table_index_meta.kv_instance();
        LOG_INFO(fmt::format("All kv_instance ke...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `kv_store`

```
import :mem_index;
import :kv_store;
import :new_catalog;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `LOG_INFO`

```
        KVInstance &kv_instance = table_index_meta.kv_instance();
        LOG_INFO(fmt::format("All kv_instance key and value: {}", kv_instance.ToStri...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `LOG_WARN`

```
                if (exp_begin_row_id != INVALID_ROWID && exp_begin_row_id != act_begin_row_id) {
                    LOG_WARN(
                       ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Lookup`

```

std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPos...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `last_known_update_ts_`

```

        // assert(table_index_entry->GetFulltextSegmentUpdateTs() <= last_known_update_ts_);
        const IndexFullText *index_full_text = reinterpr...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `length`

```
                segment_readers_.push_back(std::move(segment_reader));
                // for loading column length file
                memory_indexe...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `likely`

```
    std::scoped_lock lock(mutex_);
    if (begin_ts >= cache_ts_) [[likely]] {
        // no need to build, use cache
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `loading`

```
                segment_readers_.push_back(std::move(segment_reader));
                // for loading column length file
                memory_indexe...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `lock`

```
    std::shared_ptr<IndexReader> index_reader = std::make_shared<IndexReader>();
    std::scoped_lock lock(mutex_);
    if (begin_ts >= cache_ts_) [[l...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `logger`

```
import :default_values;
import :logger;
import :table_meta;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## M

### `MemIndex`

```
        {
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<MemoryIndexer> memory_indexe...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `MemoryIndexer`

```
            std::shared_ptr<MemIndex> mem_index = segment_index_meta.GetMemIndex();
            std::shared_ptr<MemoryIndexer> memory_indexer = mem_in...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `make_shared`

```
            }
            std::shared_ptr<DiskIndexSegmentReader> segment_reader = std::make_shared<DiskIndexSegmentReader>(segment_id,
              ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `make_unique`

```
    }
    auto iter = std::make_unique<PostingIterator>(flag_);
    u32 state_pool_size = 0; // TODO
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `map`

```
        if (index_reader->column_index_readers_.find(column_name) == index_reader->column_index_readers_.end()) {
            index_reader->column_ind...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `mem_index`

```
import :disk_index_segment_reader;
import :inmem_index_segment_reader;
import :memory_indexer;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `memory_indexer`

```
import :inmem_index_segment_reader;
import :memory_indexer;
import :dict_reader;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `memory_indexer_`

```
                // for loading column length file
                memory_indexer_ = memory_indexer;
            }
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `module`

```

module infinity_core:column_index_reader.impl;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `move`

```
                                                                                                              flag);
            segment_readers_.push...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `mutex_`

```
    std::shared_ptr<IndexReader> index_reader = std::make_shared<IndexReader>();
    std::scoped_lock lock(mutex_);
    if (begin_ts >= cache_ts_) [[l...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## N

### `NewTxn`

```

std::shared_ptr<IndexReader> TableIndexReaderCache::GetIndexReader(NewTxn *txn) {
    TxnTimeStamp begin_ts = txn->BeginTS();
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `need`

```
    }
    // need to ensure that segment_id is in ascending order
    for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `new`

```
import :chunk_index_meta;
import :new_txn;
import :status;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `new_catalog`

```
import :kv_store;
import :new_catalog;
import :buffer_handle;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `new_txn`

```
import :chunk_index_meta;
import :new_txn;
import :status;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `non`

```
        if (index_base->index_type_ != IndexType::kFullText) {
            // non-fulltext index
            continue;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `nullptr`

```

    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## O

### `Open`

```

Status ColumnIndexReader::Open(optionflag_t flag, TableIndexMeta &table_index_meta) {
    flag_ = flag;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `optionflag_t`

```

Status ColumnIndexReader::Open(optionflag_t flag, TableIndexMeta &table_index_meta) {
    flag_ = flag;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `order`

```
    }
    // need to ensure that segment_id is in ascending order
    for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## P

### `PostingIterator`

```

std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPos...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `posting_iterator`

```
import :index_segment_reader;
import :posting_iterator;
import :index_defines;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `posting_list_format`

```
import :dict_reader;
import :posting_list_format;
import :infinity_exception;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `push_back`

```
                                                                                                              flag);
            segment_readers_.push...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## R

### `RowID`

```

        RowID exp_begin_row_id = INVALID_ROWID;
        for (ChunkID chunk_id : *chunk_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `readers`

```
                                                                                                              flag);
            segment_readers_.push...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `reinterpret_cast`

```
        // assert(table_index_entry->GetFulltextSegmentUpdateTs() <= last_known_update_ts_);
        const IndexFullText *index_full_text = reinterpre...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ret`

```
        if (!status.ok()) {
            return status;
        }
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `return`

```
        if (!status.ok()) {
            return status;
        }
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `row_cnt_`

```

            exp_begin_row_id = chunk_info_ptr->base_row_id_ + chunk_info_ptr->row_cnt_;
            chunk_index_meta_infos_.emplace_back(ColumnReader...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `rows`

```
                    LOG_WARN(
                        fmt::format("ColumnIndexReader::Open rows [{}, {}) are skipped", exp_begin_row_id.ToUint64(), ac...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `SegmentID`

```

    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `SegmentIndexMeta`

```
    for (SegmentID segment_id : *segment_ids_ptr) {
        SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
        std::shared_ptr...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `SegmentPosting`

```
std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPost...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Status`

```

Status ColumnIndexReader::Open(optionflag_t flag, TableIndexMeta &table_index_meta) {
    flag_ = flag;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `scoped_lock`

```
    std::shared_ptr<IndexReader> index_reader = std::make_shared<IndexReader>();
    std::scoped_lock lock(mutex_);
    if (begin_ts >= cache_ts_) [[l...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `seg_posting`

```
std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPost...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `seg_postings`

```
std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPost...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `segment_id`

```

    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `segment_id_`

```
    for (auto iter = chunk_index_meta_infos_.begin(); iter != chunk_index_meta_infos_.end();) {
        if ((*iter).segment_id_ == segment_id) {
     ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `segment_ids_ptr`

```

    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `segment_index_meta`

```
import :table_index_meta;
import :segment_index_meta;
import :chunk_index_meta;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `segment_posting`

```
import :column_index_reader;
import :segment_posting;
import :index_segment_reader;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `segment_reader`

```
import :segment_posting;
import :index_segment_reader;
import :posting_iterator;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `segment_readers_`

```
                                                                                                              flag);
            segment_readers_.push...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `shared_ptr`

```
        SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
        std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegm...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `size`

```
    std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>();
    for (u32 i = 0; i < segment_reade...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `size_t`

```
    }
    size_t index_count = index_id_strs->size();
    for (size_t idx = 0; idx < index_count; ++idx) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `skipped`

```
                    LOG_WARN(
                        fmt::format("ColumnIndexReader::Open rows [{}, {}) are skipped", exp_begin_row_id.ToUint64(), ac...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `state_pool_size`

```
    auto iter = std::make_unique<PostingIterator>(flag_);
    u32 state_pool_size = 0; // TODO
    iter->Init(std::move(seg_postings), state_pool_size...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `status`

```
import :new_txn;
import :status;
import :mem_index;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `std`

```

import std;
import third_party;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `string`

```
        SegmentIndexMeta segment_index_meta(segment_id, table_index_meta);
        std::shared_ptr<std::string> index_dir = segment_index_meta.GetSegm...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## T

### `TODO`

```
    auto iter = std::make_unique<PostingIterator>(flag_);
    u32 state_pool_size = 0; // TODO
    iter->Init(std::move(seg_postings), state_pool_size...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `TableIndexMeta`

```

Status ColumnIndexReader::Open(optionflag_t flag, TableIndexMeta &table_index_meta) {
    flag_ = flag;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `TableIndexReaderCache`

```

std::shared_ptr<IndexReader> TableIndexReaderCache::GetIndexReader(NewTxn *txn) {
    TxnTimeStamp begin_ts = txn->BeginTS();
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `TableMeta`

```

    TableMeta table_meta(db_id_str_, table_id_str_, table_name_, txn);
    std::vector<std::string> *index_id_strs = nullptr;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ToString`

```
        KVInstance &kv_instance = table_index_meta.kv_instance();
        LOG_INFO(fmt::format("All kv_instance key and value: {}", kv_instance.ToStri...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `ToUint64`

```
                    LOG_WARN(
                        fmt::format("ColumnIndexReader::Open rows [{}, {}) are skipped", exp_begin_row_id.ToUint64(), ac...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `TxnTimeStamp`

```
std::shared_ptr<IndexReader> TableIndexReaderCache::GetIndexReader(NewTxn *txn) {
    TxnTimeStamp begin_ts = txn->BeginTS();
    std::shared_ptr<Inde...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `table_id`

```
        // no need to build, use cache
        LOG_INFO(fmt::format("DEBUG: Using cached index readers for table_id: '{}'", table_id_str_));
        i...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `table_id_str_`

```
        // no need to build, use cache
        LOG_INFO(fmt::format("DEBUG: Using cached index readers for table_id: '{}'", table_id_str_));
        i...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `table_index_entry`

```

        // assert(table_index_entry->GetFulltextSegmentUpdateTs() <= last_known_update_ts_);
        const IndexFullText *index_full_text = reinterpr...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `table_index_meta`

```
import :table_meta;
import :table_index_meta;
import :segment_index_meta;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `table_meta`

```
import :logger;
import :table_meta;
import :table_index_meta;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `table_name_`

```

    TableMeta table_meta(db_id_str_, table_id_str_, table_name_, txn);
    std::vector<std::string> *index_id_strs = nullptr;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `term`

```
import :index_full_text;
import :term_doc_iterator;
import :default_values;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `term_cnt_`

```
                                                                       chunk_info_ptr->row_cnt_,
                                                     ...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `term_doc_iterator`

```
import :index_full_text;
import :term_doc_iterator;
import :default_values;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `that`

```
    }
    // need to ensure that segment_id is in ascending order
    for (SegmentID segment_id : *segment_ids_ptr) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `third_party`

```
import std;
import third_party;

```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `tie`

```
    {
        std::tie(segment_ids_ptr, status) = table_index_meta.GetSegmentIndexIDs1();
        if (!status.ok()) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `txn`

```
import :chunk_index_meta;
import :new_txn;
import :status;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## U

### `UNCOMMIT_TS`

```

    if (cache_ts_ == UNCOMMIT_TS || begin_ts > cache_ts_) {
        // need to update cache
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `UnrecoverableError`

```
        if (!status.ok()) {
            UnrecoverableError("GetIndexIDs failed");
        }
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `Using`

```
        // no need to build, use cache
        LOG_INFO(fmt::format("DEBUG: Using cached index readers for table_id: '{}'", table_id_str_));
        i...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `u32`

```
    std::shared_ptr<std::vector<SegmentPosting>> seg_postings = std::make_shared<std::vector<SegmentPosting>>();
    for (u32 i = 0; i < segment_reade...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `unique_ptr`

```

std::unique_ptr<PostingIterator> ColumnIndexReader::Lookup(const std::string &term, bool fetch_position) {
    std::shared_ptr<std::vector<SegmentPos...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `update`

```

        // assert(table_index_entry->GetFulltextSegmentUpdateTs() <= last_known_update_ts_);
        const IndexFullText *index_full_text = reinterpr...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## V

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `value`

```
import :term_doc_iterator;
import :default_values;
import :logger;
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `vector`

```

    std::vector<SegmentID> *segment_ids_ptr = nullptr;
    {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `void`

```

void ColumnIndexReader::InvalidateSegment(SegmentID segment_id) {
    for (auto iter = segment_readers_.begin(); iter != segment_readers_.end();) {
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## W

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](column_index_reader_impl_cpp_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
