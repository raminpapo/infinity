# Keywords Index: memory_indexer.cppm

**Source:** `src/storage/invertedindex/memory_indexer.cppm`
**Total Keywords:** 291

---


## A

### `ANY`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `All`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Apache`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `AppendMemIndexBatch`

```

struct AppendMemIndexBatch;
class AppendMemIndexTask;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `AppendMemIndexTask`

```
struct AppendMemIndexBatch;
class AppendMemIndexTask;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ApplyMemUseChange`

```
public:
    void ApplyMemUseChange(MemUsageChange mem_change);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `AsyncInsert`

```

    void AsyncInsertTop(AppendMemIndexTask *);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `AsyncInsertBottom`

```

    void AsyncInsertBottom(const std::shared_ptr<ColumnVector> &column_vector,
                           u32 row_offset,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `AsyncInsertTop`

```

    void AsyncInsertTop(AppendMemIndexTask *);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `abnormal`

```

    // InsertGap insert some empty documents. This is for abnormal case.
    void InsertGap(u32 row_count);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `after`

```

    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `agreed`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `all`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `allow`

```

    // A MemoryIndexer is allow to load iff it's empty or spilled.
    void Load();
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `analyzer`

```

    MemoryIndexer(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag, const std::string &analyzer);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `analyzer_`

```
    PostingFormat posting_format_;
    std::string analyzer_;
    ctpl::thread_pool &inverting_thread_pool_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `and`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `apache`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `append_batch`

```
                           u32 doc_count,
                           AppendMemIndexBatch *append_batch);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `applicable`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `atomic`

```
    VectorWithLock<u32> column_lengths_;
    std::atomic<u32> term_cnt_{0};

```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## B

### `BASIS`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `BaseMemIndex`

```

export class MemoryIndexer final : public BaseMemIndex {
public:
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `BufWriter`

```
    size_t spill_buffer_size_{0};
    std::unique_ptr<BufWriter> buf_writer_;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `background`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `base_memindex`

```
import :persistence_manager;
import :base_memindex;
import :memindex_tracer;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `base_name`

```

    MemoryIndexer(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag, const std::string &analyzer);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `base_name_`

```

    std::string GetBaseName() const { return base_name_; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `base_row_id`

```

    MemoryIndexer(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag, const std::string &analyzer);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `base_row_id_`

```

    RowID GetBeginRowID() const override { return base_row_id_; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `batch`

```
                           u32 doc_count,
                           AppendMemIndexBatch *append_batch);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `between`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `binary_semaphore`

```

    std::unique_ptr<std::binary_semaphore> AsyncInsert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `blocking`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `bool`

```
    struct KeyComp {
        bool operator()(const std::string &lhs, const std::string &rhs) const;
    };
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `buf`

```
import :vector_with_lock;
import :buf_writer;
import :posting_list_format;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `buf_writer`

```
import :vector_with_lock;
import :buf_writer;
import :posting_list_format;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `buf_writer_`

```
    size_t spill_buffer_size_{0};
    std::unique_ptr<BufWriter> buf_writer_;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `building`

```

    u32 num_runs_{0};                  // For offline index building
    FILE *spill_file_handle_{nullptr}; // Temp file for offline external merge s...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## C

### `CONDITIONS`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Caller`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ColumnInverter`

```

    // CommitOffline is for offline case. It spill a batch of ColumnInverter. Returns the size of the batch.
    size_t CommitOffline(size_t wait_if_...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ColumnVector`

```
    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector,...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Commit`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `CommitOffline`

```

    // CommitOffline is for offline case. It spill a batch of ColumnInverter. Returns the size of the batch.
    size_t CommitOffline(size_t wait_if_...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `CommitSync`

```

    // CommitSync is for online case. It sort a batch of inverters, then generate posting for a batch of inverters.
    // Returns the batch size of ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Copyright`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `call`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `called`

```

    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `calling`

```
    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
    vo...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `case`

```

    // InsertGap insert some empty documents. This is for abnormal case.
    void InsertGap(u32 row_count);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `char`

```
    // spill file write buf
    std::unique_ptr<char[]> spill_buffer_{};
    size_t spill_buffer_size_{0};
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `chunk_index_meta`

```
import :mem_usage_change;
import :chunk_index_meta;
import :rcu_multimap;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `class`

```
struct AppendMemIndexBatch;
class AppendMemIndexTask;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `column`

```
import :posting_writer;
import :column_vector;
import :column_inverter;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `column_inverter`

```
import :column_vector;
import :column_inverter;
import :ring;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `column_lengths_`

```

    u32 GetColumnLength(u32 doc_id) { return column_lengths_.Get(doc_id); }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `column_vector`

```
import :posting_writer;
import :column_vector;
import :column_inverter;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `commiting_thread_pool_`

```
    ctpl::thread_pool &inverting_thread_pool_;
    ctpl::thread_pool &commiting_thread_pool_;
    u32 doc_count_{0};
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `compat`

```

import std.compat;
import third_party;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `compliance`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `condition_variable`

```
    u64 inflight_tasks_{0};
    std::condition_variable cv_;
    mutable std::mutex mutex_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `const`

```
    struct KeyComp {
        bool operator()(const std::string &lhs, const std::string &rhs) const;
    };
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `copy`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ctpl`

```
    std::string analyzer_;
    ctpl::thread_pool &inverting_thread_pool_;
    ctpl::thread_pool &commiting_thread_pool_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `cv_`

```
    u64 inflight_tasks_{0};
    std::condition_variable cv_;
    mutable std::mutex mutex_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## D

### `DecreaseMemoryUsage`

```
    // call with write lock
    void DecreaseMemoryUsage(size_t mem);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Don`

```
    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
    vo...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Dump`

```

    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `distributed`

```
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `doc_count`

```
                           u64 seq_inserted,
                           u32 doc_count,
                           AppendMemIndexBatch *append_batch);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `doc_count_`

```
        std::unique_lock<std::mutex> lock(mutex_);
        return doc_count_;
    }
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `doc_id`

```

    u32 GetColumnLength(u32 doc_id) { return column_lengths_.Get(doc_id); }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `documents`

```

    // InsertGap insert some empty documents. This is for abnormal case.
    void InsertGap(u32 row_count);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## E

### `each`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `either`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `empty`

```

    // InsertGap insert some empty documents. This is for abnormal case.
    void InsertGap(u32 row_count);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ensure`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `except`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `export`

```

export module infinity_core:memory_indexer;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `express`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `external`

```
import :posting_list_format;
import :external_sort_merger;
import :persistence_manager;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `external_sort_merger`

```
import :posting_list_format;
import :external_sort_merger;
import :persistence_manager;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## F

### `FILE`

```
    u32 num_runs_{0};                  // For offline index building
    FILE *spill_file_handle_{nullptr}; // Temp file for offline external merge so...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `FinalSpillFile`

```

    void FinalSpillFile();

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `For`

```
    optionflag_t flag_;
    PostingFormat posting_format_;
    std::string analyzer_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `false`

```
    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector,...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `file`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `final`

```

export class MemoryIndexer final : public BaseMemIndex {
public:
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `flag`

```

    MemoryIndexer(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag, const std::string &analyzer);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `flag_`

```

    MemoryIndexer(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag, const std::string &analyzer);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `for`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## G

### `Get`

```

    size_t GetInflightTasks() {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetBaseName`

```

    std::string GetBaseName() const { return base_name_; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetBeginRowID`

```

    RowID GetBeginRowID() const override { return base_row_id_; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetChunkIndexMetaInfo`

```

    const ChunkIndexMetaInfo GetChunkIndexMetaInfo() const override;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetColumnLength`

```

    u32 GetColumnLength(u32 doc_id) { return column_lengths_.Get(doc_id); }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetDocCount`

```

    u32 GetDocCount() const {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetDocTermCount`

```

    std::pair<size_t, size_t> GetDocTermCount() const {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetInflightTasks`

```

    size_t GetInflightTasks() {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetInfo`

```

    MemIndexTracerInfo GetInfo() const override;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetOrAddPosting`

```

    std::shared_ptr<PostingWriter> GetOrAddPosting(const std::string &term);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `GetPostingTable`

```

    std::shared_ptr<PostingTable> GetPostingTable() { return posting_table_; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `gap`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `generate`

```

    // CommitSync is for online case. It sort a batch of inverters, then generate posting for a batch of inverters.
    // Returns the batch size of ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `generated`

```
    // CommitSync is for online case. It sort a batch of inverters, then generate posting for a batch of inverters.
    // Returns the batch size of g...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `governing`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## H

### `https`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## I

### `INVALID_ROWID`

```
    std::string base_name_;
    RowID base_row_id_{INVALID_ROWID};
    optionflag_t flag_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Inc`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `IncreaseMemoryUsage`

```
    // call with write lock
    void IncreaseMemoryUsage(size_t mem);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `InfiniFlow`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Insert`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `InsertGap`

```

    // InsertGap insert some empty documents. This is for abnormal case.
    void InsertGap(u32 row_count);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `iff`

```

    // A MemoryIndexer is allow to load iff it's empty or spilled.
    void Load();
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `implied`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `import`

```

import :index_defines;
import :posting_writer;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `index`

```

export module infinity_core:memory_indexer;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `index_defines`

```

import :index_defines;
import :posting_writer;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `index_dir`

```

    MemoryIndexer(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag, const std::string &analyzer);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `index_dir_`

```
private:
    std::string index_dir_;
    std::string base_name_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `infinity`

```

export module infinity_core:memory_indexer;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `infinity_core`

```

export module infinity_core:memory_indexer;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `inflight_tasks_`

```
        std::unique_lock<std::mutex> lock(mutex_);
        return inflight_tasks_;
    }
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `info`

```

    // for column length info
    VectorWithLock<u32> column_lengths_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `insert`

```
                           u32 row_count,
                           u64 seq_inserted,
                           u32 doc_count,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `inserting`

```

    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `internal_types`

```

import internal_types;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `inverters`

```

    // CommitSync is for online case. It sort a batch of inverters, then generate posting for a batch of inverters.
    // Returns the batch size of ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `inverting_thread_pool_`

```
    std::string analyzer_;
    ctpl::thread_pool &inverting_thread_pool_;
    ctpl::thread_pool &commiting_thread_pool_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `is_spilled_`

```

    bool is_spilled_{false};

```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## K

### `KIND`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `KeyComp`

```

    struct KeyComp {
        bool operator()(const std::string &lhs, const std::string &rhs) const;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## L

### `LICENSE`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `License`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Licensed`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Load`

```
    // A MemoryIndexer is allow to load iff it's empty or spilled.
    void Load();

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `language`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `law`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `length`

```

    u32 GetColumnLength(u32 doc_id) { return column_lengths_.Get(doc_id); }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `lhs`

```
    struct KeyComp {
        bool operator()(const std::string &lhs, const std::string &rhs) const;
    };
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `licenses`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `limitations`

```
// See the License for the specific language governing permissions and
// limitations under the License.

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `load`

```

    // A MemoryIndexer is allow to load iff it's empty or spilled.
    void Load();
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `lock`

```
import :skiplist;
import :map_with_lock;
import :vector_with_lock;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## M

### `MapWithLock`

```
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
    // using PostingTableStore = MapWithLock<std::string, PostingPtr>;
  ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `MemIndexTracerInfo`

```

    MemIndexTracerInfo GetInfo() const override;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `MemUsageChange`

```
public:
    void ApplyMemUseChange(MemUsageChange mem_change);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `MemUsed`

```

    size_t MemUsed() const;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `MemoryIndexer`

```

export class MemoryIndexer final : public BaseMemIndex {
public:
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `map_with_lock`

```
import :skiplist;
import :map_with_lock;
import :vector_with_lock;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `may`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mem`

```

export module infinity_core:memory_indexer;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mem_change`

```
public:
    void ApplyMemUseChange(MemUsageChange mem_change);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mem_usage_change`

```
import :memindex_tracer;
import :mem_usage_change;
import :chunk_index_meta;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mem_used_`

```

    std::atomic<size_t> mem_used_{0};
};
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `memindex_tracer`

```
import :base_memindex;
import :memindex_tracer;
import :mem_usage_change;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `memory_indexer`

```

export module infinity_core:memory_indexer;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `merge`

```
import :posting_list_format;
import :external_sort_merger;
import :persistence_manager;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `merger`

```
import :posting_list_format;
import :external_sort_merger;
import :persistence_manager;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `method`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `module`

```

export module infinity_core:memory_indexer;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `must`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mutable`

```
    std::condition_variable cv_;
    mutable std::mutex mutex_;
    std::mutex mutex_commit_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mutex`

```
    size_t GetInflightTasks() {
        std::unique_lock<std::mutex> lock(mutex_);
        return inflight_tasks_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mutex_`

```
    size_t GetInflightTasks() {
        std::unique_lock<std::mutex> lock(mutex_);
        return inflight_tasks_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mutex_commit_`

```
    mutable std::mutex mutex_;
    std::mutex mutex_commit_;
    std::shared_mutex mutex_commit_sync_share_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `mutex_commit_sync_share_`

```
    std::mutex mutex_commit_;
    std::shared_mutex mutex_commit_sync_share_;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## N

### `Number`

```
    std::string spill_full_path_;      // Path of spill file
    u64 tuple_count_{0};               // Number of tuples for external merge sort

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `namespace`

```

namespace infinity {

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `non`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `not`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `nullptr`

```
    std::shared_ptr<PostingTable> posting_table_;
    PostingPtr prepared_posting_{nullptr};
    Ring<std::shared_ptr<ColumnInverter>> ring_sorted_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `num_runs_`

```

    u32 num_runs_{0};                  // For offline index building
    FILE *spill_file_handle_{nullptr}; // Temp file for offline external merge s...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## O

### `OfflineDump`

```

    void OfflineDump();

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `obtain`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `offline`

```
    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector,...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `once`

```

    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `online`

```

    // CommitSync is for online case. It sort a batch of inverters, then generate posting for a batch of inverters.
    // Returns the batch size of ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `only`

```

    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `operator`

```
    struct KeyComp {
        bool operator()(const std::string &lhs, const std::string &rhs) const;
    };
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `optionflag_t`

```

    MemoryIndexer(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag, const std::string &analyzer);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `org`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `override`

```

    RowID GetBeginRowID() const override { return base_row_id_; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## P

### `Path`

```
    FILE *spill_file_handle_{nullptr}; // Temp file for offline external merge sort
    std::string spill_full_path_;      // Path of spill file
    u...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `PostingFormat`

```
    optionflag_t flag_;
    PostingFormat posting_format_;
    std::string analyzer_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `PostingPtr`

```

    using PostingPtr = std::shared_ptr<PostingWriter>;
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `PostingTable`

```
    using PostingPtr = std::shared_ptr<PostingWriter>;
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
    // using Posti...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `PostingTableStore`

```
    using PostingPtr = std::shared_ptr<PostingWriter>;
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
    // using Posti...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `PostingWriter`

```

    using PostingPtr = std::shared_ptr<PostingWriter>;
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `PrepareSpillFile`

```

    void PrepareSpillFile();

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `pair`

```

    std::pair<size_t, size_t> GetDocTermCount() const {
        std::unique_lock<std::mutex> lock(mutex_);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `permissions`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `persistence_manager`

```
import :external_sort_merger;
import :persistence_manager;
import :base_memindex;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `posting`

```
import :index_defines;
import :posting_writer;
import :column_vector;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `posting_format_`

```
    optionflag_t flag_;
    PostingFormat posting_format_;
    std::string analyzer_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `posting_list_format`

```
import :buf_writer;
import :posting_list_format;
import :external_sort_merger;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `posting_table_`

```

    std::shared_ptr<PostingTable> GetPostingTable() { return posting_table_; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `posting_writer`

```
import :index_defines;
import :posting_writer;
import :column_vector;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `prepared_posting_`

```
    std::shared_ptr<PostingTable> posting_table_;
    PostingPtr prepared_posting_{nullptr};
    Ring<std::shared_ptr<ColumnInverter>> ring_sorted_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `private`

```

private:
    // call with write lock
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ptr`

```

    using PostingPtr = std::shared_ptr<PostingWriter>;
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `public`

```

export class MemoryIndexer final : public BaseMemIndex {
public:
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## R

### `RcuMap`

```
    // using PostingTableStore = MapWithLock<std::string, PostingPtr>;
    using PostingTableStore = RcuMap<std::string, PostingPtr>;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ReadU32LE`

```

    u32 ReadU32LE(const u8 *ptr) { return *(u32 *)ptr; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ReadU64LE`

```

    u64 ReadU64LE(const u8 *ptr) { return *(u64 *)ptr; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Reset`

```

    void Reset();

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Returns`

```
    // CommitSync is for online case. It sort a batch of inverters, then generate posting for a batch of inverters.
    // Returns the batch size of g...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Ring`

```
    PostingPtr prepared_posting_{nullptr};
    Ring<std::shared_ptr<ColumnInverter>> ring_sorted_;
    u64 seq_inserted_{0};
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `RowID`

```

    MemoryIndexer(const std::string &index_dir, const std::string &base_name, RowID base_row_id, optionflag_t flag, const std::string &analyzer);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `rcu_multimap`

```
import :chunk_index_meta;
import :rcu_multimap;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `regularly`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `required`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `reserved`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `return`

```
        std::unique_lock<std::mutex> lock(mutex_);
        return inflight_tasks_;
    }
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `reuse`

```
    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
    vo...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `rhs`

```
    struct KeyComp {
        bool operator()(const std::string &lhs, const std::string &rhs) const;
    };
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `rights`

```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ring`

```
import :column_inverter;
import :ring;
import :skiplist;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `ring_sorted_`

```
    PostingPtr prepared_posting_{nullptr};
    Ring<std::shared_ptr<ColumnInverter>> ring_sorted_;
    u64 seq_inserted_{0};
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `row_count`

```
    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector,...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `row_offset`

```
    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector,...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## S

### `See`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `SkipList`

```
    using PostingPtr = std::shared_ptr<PostingWriter>;
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
    // using Posti...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `SortMergerTermTuple`

```

    void TupleListToIndexFile(std::unique_ptr<SortMergerTermTuple<TermTuple, u32>> &merger);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `safe`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `seq_inserted`

```
                           u32 row_count,
                           u64 seq_inserted,
                           u32 doc_count,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `seq_inserted_`

```
    Ring<std::shared_ptr<ColumnInverter>> ring_sorted_;
    u64 seq_inserted_{0};
    u64 inflight_tasks_{0};
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `shall`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `shared_mutex`

```
    std::mutex mutex_commit_;
    std::shared_mutex mutex_commit_sync_share_;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `shared_ptr`

```

    using PostingPtr = std::shared_ptr<PostingWriter>;
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `size`

```
    // CommitSync is for online case. It sort a batch of inverters, then generate posting for a batch of inverters.
    // Returns the batch size of g...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `size_t`

```
    // Returns the batch size of generated posting.
    size_t CommitSync(size_t wait_if_empty_ms = 0);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `skiplist`

```
import :ring;
import :skiplist;
import :map_with_lock;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `software`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `some`

```

    // InsertGap insert some empty documents. This is for abnormal case.
    void InsertGap(u32 row_count);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `sort`

```
import :posting_list_format;
import :external_sort_merger;
import :persistence_manager;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `specific`

```
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `spill`

```
    // WARN: Don't reuse MemoryIndexer after calling Dump!
    void Dump(bool offline = false, bool spill = false);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `spill_buffer_`

```
    // spill file write buf
    std::unique_ptr<char[]> spill_buffer_{};
    size_t spill_buffer_size_{0};
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `spill_buffer_size_`

```
    std::unique_ptr<char[]> spill_buffer_{};
    size_t spill_buffer_size_{0};
    std::unique_ptr<BufWriter> buf_writer_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `spill_file_handle_`

```
    u32 num_runs_{0};                  // For offline index building
    FILE *spill_file_handle_{nullptr}; // Temp file for offline external merge so...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `spill_full_path_`

```
    FILE *spill_file_handle_{nullptr}; // Temp file for offline external merge sort
    std::string spill_full_path_;      // Path of spill file
    u...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `spilled`

```

    // A MemoryIndexer is allow to load iff it's empty or spilled.
    void Load();
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `std`

```

import std.compat;
import third_party;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `store_`

```
        PostingTable();
        PostingTableStore store_;
    };
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `string`

```
    struct KeyComp {
        bool operator()(const std::string &lhs, const std::string &rhs) const;
    };
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `struct`

```

struct AppendMemIndexBatch;
class AppendMemIndexTask;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## T

### `Temp`

```
    u32 num_runs_{0};                  // For offline index building
    FILE *spill_file_handle_{nullptr}; // Temp file for offline external merge so...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `TermTuple`

```

    void TupleListToIndexFile(std::unique_ptr<SortMergerTermTuple<TermTuple, u32>> &merger);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `There`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `This`

```

    // InsertGap insert some empty documents. This is for abnormal case.
    void InsertGap(u32 row_count);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `TupleListToIndexFile`

```

    void TupleListToIndexFile(std::unique_ptr<SortMergerTermTuple<TermTuple, u32>> &merger);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `term`

```
        std::unique_lock<std::mutex> lock(mutex_);
        return {doc_count_, term_cnt_.load()};
    }
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `term_cnt_`

```
        std::unique_lock<std::mutex> lock(mutex_);
        return {doc_count_, term_cnt_.load()};
    }
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `the`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `then`

```

    // CommitSync is for online case. It sort a batch of inverters, then generate posting for a batch of inverters.
    // Returns the batch size of ...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `there`

```

    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `third_party`

```
import std.compat;
import third_party;

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `this`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `thread`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `thread_pool`

```
    std::string analyzer_;
    ctpl::thread_pool &inverting_thread_pool_;
    ctpl::thread_pool &commiting_thread_pool_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `tuple_count_`

```
    std::string spill_full_path_;      // Path of spill file
    u64 tuple_count_{0};               // Number of tuples for external merge sort

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `tuples`

```
    std::string spill_full_path_;      // Path of spill file
    u64 tuple_count_{0};               // Number of tuples for external merge sort

```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## U

### `Unless`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `u32`

```
    // Insert is non-blocking. Caller must ensure there's no RowID gap between each call.
    void Insert(std::shared_ptr<ColumnVector> column_vector,...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `u64`

```
                           u32 row_count,
                           u64 seq_inserted,
                           u32 doc_count,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `u8`

```

    u32 ReadU32LE(const u8 *ptr) { return *(u32 *)ptr; }

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `under`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `unique_lock`

```
    size_t GetInflightTasks() {
        std::unique_lock<std::mutex> lock(mutex_);
        return inflight_tasks_;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `unique_ptr`

```

    std::unique_ptr<std::binary_semaphore> AsyncInsert(std::shared_ptr<ColumnVector> column_vector, u32 row_offset, u32 row_count);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `use`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `using`

```

    using PostingPtr = std::shared_ptr<PostingWriter>;
    // using PostingTableStore = SkipList<std::string, PostingPtr, KeyComp>;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## V

### `VectorWithLock`

```
    // for column length info
    VectorWithLock<u32> column_lengths_;
    std::atomic<u32> term_cnt_{0};
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `Version`

```
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `vector_with_lock`

```
import :map_with_lock;
import :vector_with_lock;
import :buf_writer;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `void`

```
public:
    void ApplyMemUseChange(MemUsageChange mem_change);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## W

### `WARN`

```
    // Dump is blocking and shall be called only once after inserting all documents.
    // WARN: Don't reuse MemoryIndexer after calling Dump!
    vo...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `WARRANTIES`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `WITHOUT`

```
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// Se...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `WaitInflightTasks`

```

    void WaitInflightTasks() {
        while (GetInflightTasks() > 0) {
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `wait_if_empty_ms`

```
    // Returns the batch size of generated posting.
    size_t CommitSync(size_t wait_if_empty_ms = 0);

```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `which`

```

    // Commit is non-blocking and thread-safe. There shall be a background thread which call this method regularly.
    void Commit(bool offline = fa...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `while`

```
    void WaitInflightTasks() {
        while (GetInflightTasks() > 0) {
            CommitSync(100);
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `with`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `write`

```
import :index_defines;
import :posting_writer;
import :column_vector;
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `writing`

```
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `www`

```
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


## Y

### `You`

```
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
```

[↑ Back to docs](memory_indexer_cppm_docs.md)

### `you`

```
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obta...
```

[↑ Back to docs](memory_indexer_cppm_docs.md)


---
*Generated by Repo Book Generator v1.0.0*
